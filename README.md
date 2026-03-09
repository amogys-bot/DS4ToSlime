[README.md](https://github.com/user-attachments/files/25841938/README.md)
# DS4 → SlimeVR Bridge 🎮

> **[English](#english) | [Русский](#русский)**

---

## English

### What is this?
A Python GUI app that turns your **DualShock 4 controller** into a **SlimeVR IMU tracker** over UDP. Use your PS4 controller as a full-body tracking device in VRChat, NeosVR, and other SlimeVR-compatible games — no extra hardware needed.

### Features
- 🎮 **Dual DS4 support** — connect two controllers simultaneously as separate trackers
- 🧊 **3D cube visualization** — real-time wireframe cube showing tracker rotation
- 📊 **Drift statistics** — live yaw drift graph for the whole session
- ⚙️ **Madgwick AHRS fusion** — gyro + accelerometer sensor fusion
- 🔇 **3-layer noise filtering** — low-pass + dead zone + soft zone
- 📱 **Phone magnetometer** — optional yaw correction via Android (Sensor Server app)
- 💾 **Settings profiles** — save/load slider settings per tracker
- 🔄 **Auto-calibration** — optional automatic calibration on connect
- ⌨️ **Hotkeys** — `Space` = calibrate all, `F5` = refresh devices
- 🌙 **Glassmorphism UI** — dark glass-style interface

### Requirements
- Python 3.10+
- DualShock 4 connected via **Bluetooth**
- [SlimeVR Server](https://github.com/SlimeVR/SlimeVR-Server) running

### Installation
```bash
pip install hidapi websocket-client
```

### Usage
```bash
python ds4_slimevr_gui.py
```

1. Start **SlimeVR Server**
2. Run the script
3. Select your DS4 from the dropdown
4. Click **▶ Connect**
5. Wait for auto-calibration (keep controller still for 10 seconds)
6. Your tracker will appear in SlimeVR automatically

### Optional: Phone Magnetometer (yaw drift correction)
1. Install **Sensor Server** app on your Android phone (free on Google Play)
2. Connect phone and PC to the same WiFi
3. Enter phone IP in the bottom panel → click **Connect**

### Slider reference
| Slider | Description | Recommended |
|--------|-------------|-------------|
| Сглаж. гиро | Gyro low-pass smoothing | 0.03–0.06 |
| Beta Madgwick | AHRS correction strength (higher = more accel influence) | 0.05–0.15 |
| Сглаж. акселя | Accelerometer smoothing (reduces shake at high beta) | 0.06–0.12 |
| Плавность (визуал) | Display-only SLERP smoothing | 0.10–0.20 |

### Notes
- DS4 must be connected via **Bluetooth**, not USB
- Keep controller still during calibration
- Ping < 15ms = green, < 40ms = orange, > 40ms = red

---

## Русский

### Что это такое?
Python GUI приложение, которое превращает **DualShock 4** в **SlimeVR IMU трекер** через UDP протокол. Используй PS4 контроллер для фулл-боди трекинга в VRChat, NeosVR и других играх с поддержкой SlimeVR — без дополнительного железа.

### Возможности
- 🎮 **Два DS4 одновременно** — два контроллера как два отдельных трекера
- 🧊 **3D визуализация** — вращающийся каркасный куб в реальном времени
- 📊 **Статистика дрифта** — график дрейфа по Yaw за всю сессию
- ⚙️ **Фильтр Madgwick** — слияние гироскопа и акселерометра
- 🔇 **3-слойная фильтрация шума** — low-pass + мёртвая зона + мягкая зона
- 📱 **Магнетометр телефона** — опциональная коррекция Yaw через Android
- 💾 **Профили настроек** — сохранение/загрузка параметров
- 🔄 **Авто-калибровка** — автоматическая калибровка при подключении
- ⌨️ **Горячие клавиши** — `Space` = калибровка всех, `F5` = обновить устройства
- 🌙 **Glassmorphism интерфейс** — тёмный стеклянный дизайн

### Требования
- Python 3.10 и выше
- DualShock 4 подключён через **Bluetooth**
- Запущенный [SlimeVR Server](https://github.com/SlimeVR/SlimeVR-Server)

### Установка
```bash
pip install hidapi websocket-client
```

### Запуск
```bash
python ds4_slimevr_gui.py
```

1. Запусти **SlimeVR Server**
2. Запусти скрипт
3. Выбери DS4 из выпадающего списка
4. Нажми **▶ Connect**
5. Жди авто-калибровку (держи контроллер неподвижно 10 секунд)
6. Трекер появится в SlimeVR автоматически

### Опционально: магнетометр телефона (коррекция дрифта Yaw)
1. Установи приложение **Sensor Server** на Android (бесплатно в Google Play)
2. Подключи телефон и ПК к одной WiFi сети
3. Введи IP телефона в нижней панели → нажми **Подключить**

### Справка по слайдерам
| Слайдер | Описание | Рекомендуется |
|---------|----------|---------------|
| Сглаж. гиро | Сглаживание гироскопа | 0.03–0.06 |
| Beta Madgwick | Сила коррекции AHRS (выше = больше влияние акселя) | 0.05–0.15 |
| Сглаж. акселя | Сглаживание акселя (убирает тряску при высокой бете) | 0.06–0.12 |
| Плавность (визуал) | SLERP сглаживание только для отображения | 0.10–0.20 |

### Заметки
- DS4 должен быть подключён через **Bluetooth**, не USB
- Держи контроллер неподвижно во время калибровки
- Пинг < 15мс = зелёный, < 40мс = оранжевый, > 40мс = красный

---

### License / Лицензия
MIT — свободное использование, модификация и распространение.

### Credits
Built with [hidapi](https://github.com/trezor/cython-hidapi), [Madgwick AHRS](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/), [SlimeVR UDP protocol](https://github.com/SlimeVR/SlimeVR-Server).
