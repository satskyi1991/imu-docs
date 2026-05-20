

Bootloader v1 — фінальна специфікація
bootloader - програма у самому початку flash-пам'яті плати, яка стартує першою при включенні. Її задача:

запустити основну прошивку, або
прийняти нову прошивку через USB і записати її у flash
Що зараз працює
USB DFU upload через bootloader. Партнер шле бінарний файл через USB, bootloader пише його у flash. CRC ловить пошкодження передачі.

Усе нижче — треба зробити і протестувати на залізі.

Фіча 1 — Rollback + Backup
Захищає від: прошивки що зависає або падає в init → плата йде у boot loop → "брикується".

Як працює
RTC backup пам'ять зберігає два числа:

BOOT_ATTEMPT_COUNT — лічильник спроб завантажитись
BOOT_HEALTHY — прапор "прошивка працює"
Bootloader на кожному старті:


читає лічильник
якщо >= 3 невдалих спроб поспіль:
    відновлює прошивку з backup-партиції
    reset
інакше:
    лічильник++, стрибок у прошивку
Прошивка коли запустилась:


через 30 с стабільної роботи:
    лічильник := 0
    BOOT_HEALTHY := MAGIC
Якщо прошивка робоча → 30 с пройшло → лічильник скинутий.
Якщо падає до 30 с → лічильник лишається ≥1 → bootloader додає → 3 фейли → відкат.

Backup-партиція: 512 KB flash (sectors 9-12, 0x08120000) під копію останньої робочої прошивки. Створюється самим bootloader-ом (не прошивкою — бо ~8 с блокує main loop).

Параметри:

MAX_BOOT_ATTEMPTS = 3
BOOT_HEALTH_UPTIME_THRESHOLD_MS = 30000

Фіча 2 — Anti-downgrade
Захищає від: встановлення старої версії з відомою вразливістю.

Як працює
Кожна прошивка має номер версії: 1.0.0 → 1.0.1 → 1.0.2 → ... (один uint32).

Плата запам'ятовує встановлену версію у RTC backup слоті FIRMWARE_VERSION. Тільки bootloader пише туди, прошивка не може.

При оновленні bootloader:

нова версія ≥ збереженої → OK
нова < збереженої → DOWNGRADE_REJECTED
свіжа плата (збережено 0) → приймає будь-яку
Якщо треба легітимний downgrade: випустити вищу версію з кодом старшої (1.2.4 = 1.2.2 + fix). Або руками через ST-Link на нашому стенді стерти слот версії. Force-downgrade команди у v1 нема, або можна реалізувати за допомогою прапорця спеціального.

Фіча 3 — AES-128-GCM шифрування
Захищає від: перехоплення прошивки в каналі, підміни байтів, клонування.

Як працює
Один симетричний ключ 16 байт:

зберігається у нас на ПК: secrets/dev_aes_key.bin (gitignored, локально у кожного розробника)
вшитий у bootloader на compile-time
партнеру не даємо
Шифрування на ПК:


python tools/firmware_pack/encrypt.py \
    --in build/firmware.bin \
    --version 0x01020003 \
    --key secrets/dev_aes_key.bin \
    --out firmware.enc
Wire format:

[header 40 байт]  [ciphertext]  [GCM tag 16 байт]

Розшифрування на bootloader:

читає header
стрімить ciphertext через GCM decrypt
пише plaintext прямо у FW-партицію (sector-aligned 32 B flashwords)
перевіряє GCM tag в кінці
tag mismatch → erase FW, відмова, наступний boot → DFU
tag OK → FIRMWARE_VERSION := header.version, скидання лічильників, jump
Plaintext НІКОЛИ не торкається UPDATE staging-партиції — staging тримає тільки ciphertext.

Фіча 4 — RDP Level 1
Захищає від: партнер відкрив плату → підключив ST-Link → зчитав прошивку напряму з flash.

Як працює
STM32H7 має апаратний read-out protection. Три рівні:

Level 0 (default) — повний debug-доступ
Level 1 — debug відключений, flash недосяжний. Відкат можливий, але викликає mass-erase усього flash
Level 2 — назавжди. Не чіпаємо
Виставляємо Level 1.

Коли виставляємо
При заводській збірці — після прошивки bootloader + firmware на нашому стенді. Одноразова операція перед відправкою плати партнеру.

Як виставляємо
Новий скрипт tools/set_rdp_level1.sh:
# Виставляє RDP Level 1 на платі через ST-Link.
# ПРОЦЕДУРА БЕЗ ВІДКОТУ — після цього debug-доступ зникає.
# Запускати ТІЛЬКИ на партнерських платах перед відправкою.

Партнер може
    Оновлювати прошивку через USB-DFU (RDP не блокує цей шлях)
не може
    Підключитись через ST-Link і прочитати flash
    Якщо знизить RDP → весь flash стирається, плата стає порожньою

Dev vs Partner build
Розрізняємо через compile-flag PARTNER_BUILD=1

Лабораторні плати збираються без --partner. ST-Link debug працює, RDP=0, можна тестувати швидко.

CI partner-білд — пізніше, коли почнуть йти партнерські релізи. Зараз робимо локально з compile-flag.

RTC Backup persistent slots (підсумок)
Слот	Назва	               Хто пише
0	   RESET_REASON	      Скидається на POR, ставиться bootloader
1	   BOOT_ATTEMPT_COUNT	Bumped bootloader, cleared app після 30 с
2	   BOOT_HEALTHY	      Magic, ставиться app після 30 с
3	   FIRMWARE_VERSION	   Тільки bootloader при successful commit
План тестування (валідація)
Кожна фіча тестується на залізі окремо:

Rollback — прошити прошивку з while(1){} → power-cycle × 3 → перевірити що bootloader відкочується до backup
Backup creation — прошити нову прошивку → дочекатись 30 с → power-cycle → перевірити що backup перестворився
Anti-downgrade — встановити 0x01020003 → спробувати 0x01020002 → перевірити відмову
Encryption — правильний .enc приймає, переверни 1 байт → GCM tag mismatch → відмова
RDP Level 1 — виставити RDP, спробувати STM32_Programmer_CLI read → відмова


5. Acceptance outcome
Специфікація вважається успішною якщо з partner-distributed bootloader + firmware:

зависла прошивка автоматично відновлюється у попередню версію за \~10 с і 3 reboot-цикли, без втручання оператора
партнер не може випадково або зловмисно зробити downgrade встановленої прошивки через документований update-шлях
партнер не може витягти plaintext образ через wire-протокол або staging-партицію (витягання з активної firmware-партиції залишається можливим до додавання RDP — окрема специфікація)
усі поточні фічі (400 Hz IMU streaming, heater, STC калібровка) працюють без змін після bootloader-фіч
