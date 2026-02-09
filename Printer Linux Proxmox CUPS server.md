# 🖨 USB Printer → Proxmox → Debian CUPS → Network Printing

Настройка USB-принтера (пример: **HP LaserJet M1212nf**) через **Proxmox VM** с **CUPS print-server** для печати по локальной сети.

---

## 📦 Архитектура

USB Printer
↓
Proxmox Host
↓ USB Passthrough
Debian VM (CUPS + HPLIP)
↓
LAN (IPP / AirPrint / Windows / Linux / macOS)

---

## ✅ Требования

- Proxmox VE
- Debian 12 / 13 (VM)
- Root доступ
- USB-принтер (HP — через HPLIP)

---

## 1️⃣ USB Passthrough в Proxmox

**Web UI:**

VM → Hardware → Add → USB Device


Выбрать:
Use USB Vendor/Device ID


После добавления **перезагрузить VM**.

---

## 2️⃣ Установка CUPS и драйверов

```bash
apt update
apt install -y cups hplip printer-driver-hpcups cups-filters
```


3️⃣ Настройка сетевого доступа CUPS
Редактирование конфига
nano /etc/cups/cupsd.conf

Минимально рабочий конфиг
Port 631
Listen /run/cups/cups.sock

Browsing Yes
BrowseLocalProtocols dnssd
DefaultShared Yes

WebInterface Yes
DefaultAuthType Basic

<Location />
  Order allow,deny
  Allow @LOCAL
</Location>

<Location /admin>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow @LOCAL
</Location>

<Location /admin/conf>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow @LOCAL
</Location>

Перезапуск CUPS
systemctl restart cups

4️⃣ Проверка USB принтера
lpinfo -v


Ожидаемый вывод:

direct hp:/usb/HP_LaserJet_Professional_M1212nf_MFP?serial=XXXX

5️⃣ Добавление принтера через Web UI

Открыть в браузере:

http://SERVER_IP:631


Перейти:

Administration → Add Printer

🔗 Connection (ВАЖНО)

Использовать hp:/usb, НЕ usb://

Пример:

hp:/usb/HP_LaserJet_Professional_M1212nf_MFP?serial=XXXX

📝 Параметры

Name

hp1212


Description

HP LaserJet M1212


Sharing

✔ Share This Printer

🧠 Driver

Выбрать:

HP LaserJet Professional M1212nf MFP (hpcups)

6️⃣ Тест печати
echo "CUPS OK" | lp

7️⃣ Подключение клиентов
🪟 Windows (IPP)
http://SERVER_IP:631/printers/hp1212

🐧 Linux
ipp://SERVER_IP:631/printers/hp1212

🍎 macOS / iOS

Автообнаружение через Bonjour / AirPrint
или добавление вручную по IPP.

⚠️ Важно

НЕ использовать:

Fax (HPLIP)

IPP / JetDirect / LPD Network Printers

Если принтер подключён по USB — использовать только:

hp:/usb/

🔧 Полезные команды
Статус принтеров
lpstat -t

Проверка USB
lsusb

Статус CUPS
systemctl status cups

🧠 Почему hp:/usb лучше usb://

Корректные статусы принтера

Меньше проблем с драйверами

Лучшая совместимость с HP

🚀 Результат

✔ USB-принтер доступен по сети
✔ Работает IPP
✔ Работает AirPrint
✔ Совместим с Windows / Linux / macOS
✔ Минимальная нагрузка на VM
