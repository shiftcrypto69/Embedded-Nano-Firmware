# ⚡ Embedded-Nano-Firmware: The Pulse of Hardware

![Arch](https://img.shields.io/badge/Architecture-ARM%20%7C%20AVR-blue?style=for-the-badge)
![Tech](https://img.shields.io/badge/Stack-Bare--Metal%20%7C%20C-red?style=for-the-badge)
![License](https://img.shields.io/badge/Standard-Industrial-gold?style=for-the-badge)

> **"Where the code meets the copper."** > Repository ini didedikasikan untuk pembangunan firmware tahap rendah (low-level). Fokus utama adalah memahami bagaimana perisian mengawal perkakasan melalui manipulasi register, pengurusan memori, dan kawalan input/output.

---

## 🎯 Fokus Pembelajaran

### 1. Register-Level Programming
Bukan sekadar menggunakan library sedia ada (seperti Arduino HAL), tetapi belajar memetakan alamat memori ke fungsi fizikal mikropengawal mengikut *datasheet*.

### 2. Bootloaders & Memory Maps
Memahami apa yang berlaku sebaik sahaja kuasa elektrik dialirkan ke cip silikon.
* **SRAM vs Flash.**
* **Interrupt Vector Tables.**
* **Stack & Heap management.**

### 3. Protokol Komunikasi (Nano-Link)
Implementasi manual protokol tanpa library:
- **UART:** Komunikasi siri asas.
- **I2C:** Antaramuka dua wayar untuk sensor.
- **SPI:** Komunikasi berkelajuan tinggi untuk paparan/memori.

---

## 🛠️ Toolchain (Linux/WSL Environment)

Untuk memulakan pembangunan firmware dalam persekitaran Linux anda, pasangkan alat berikut:

```bash
# Untuk AVR (ATMega328p/Arduino)
sudo apt install gcc-avr binutils-avr avr-libc avrdude

# Untuk ARM (STM32)
sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi openocd

🔬 Latihan Utama: Manual Register Access
Di dalam repository ini, anda akan menemui contoh kod yang menunjukkan cara mengawal pin GPIO tanpa menggunakan fungsi digitalWrite(), tetapi menggunakan alamat memori asal yang diterangkan dalam Ground-Zero-Semiconductor.
🔗 Ekosistem Mastery
 * Physical Layer: Ground-Zero-Semiconductor
 * Integration Hub: Mastery-Core-Central
Architect: shiftcrypto69
"Mastering the small to control the large."

---
