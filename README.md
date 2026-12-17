# UZCON SCADA – İndirmeler / Downloads

**UZCON SCADA**, Denizli'de geliştirilen **web tabanlı yerli (Türk) SCADA / HMI yazılımıdır**. Windows, Linux (x64) ve ARM64 (Raspberry Pi) üzerinde çalışır, PLC'lere ve saha cihazlarına 14 dahili sürücüyle doğrudan bağlanır ve tesis ekranlarını internet bağlantısı gerekmeden herhangi bir web tarayıcısında gösterir.

**UZCON SCADA** is **web-based SCADA / HMI software** developed by UZCON in Denizli, Türkiye. It runs on Windows, Linux (x64) and ARM64 (Raspberry Pi), connects directly to PLCs and field devices with 14 built-in drivers and shows plant screens in any web browser without an internet connection.

- 🌐 Web sitesi / Website: **https://uzcon.com** · [English](https://uzcon.com/en/)
- ⬇️ Ücretsiz demo / Free demo: **https://uzcon.com/indir/** · [English](https://uzcon.com/en/download/)
- 📱 Android uygulaması / Android app: [UZCON SCADA Mobile](https://github.com/uzcon-scada/uzcon-android-releases)
- ✉️ info@uzcon.com

Bu depo yalnızca kurulum paketlerini barındırır; kaynak kod içermez. Tüm sürümler: **[Releases](https://github.com/uzcon-scada/uzcon-releases/releases)**.
This repository only hosts the installation packages; it contains no source code. All versions: **[Releases](https://github.com/uzcon-scada/uzcon-releases/releases)**.

---

## Türkçe

### UZCON SCADA nedir?
UZCON SCADA, kendi sunucunuzda (yerel ağda) çalışan bir SCADA / HMI yazılımıdır. Ekranlar tarayıcıda çizilir ve tarayıcıda izlenir; operatörler bilgisayar, tablet ya da telefondan bağlanır. Bulut veya internet bağlantısı gerekmez. Türkçe arayüz ve Türkiye'de yerel teknik destek sunar.

### Öne çıkanlar
- Tarayıcıda çalışan ekran editörü, 650'den fazla endüstriyel sembol (pompa, vana, tank, motor, konveyör, GES, HVAC, kazan)
- E-posta ve Telegram bildirimli alarmlar
- Canlı ve geçmiş trendler; zamanlanmış PDF / Excel raporları
- Reçeteler, zamanlayıcı, sunucu tarafı scriptler, REST API
- Kullanıcı ve yetki yönetimi, zincirlenmiş (hash) denetim kaydı
- Veritabanı: dahili SQLite, Microsoft SQL Server, PostgreSQL
- Yedekli çalışma (ana + yedek sunucu), uzak tesisler için Edge / Merkez mimarisi

### Dahili sürücüler
Siemens S7 (S7-300/400/1200/1500, LOGO! 8) · Modbus TCP / RTU · OPC UA · MQTT · BACnet/IP · Allen-Bradley EtherNet/IP · Omron FINS ve EtherNet/IP · Mitsubishi MELSEC · Beckhoff ADS · Web API (REST) · Redis · SQL veritabanları · IP kamera · Raspberry Pi GPIO

### Kullanım alanları
- Su ve atık su arıtma tesisleri, terfi ve pompa istasyonları, depolar
- Fabrika ve üretim hattı izleme, OEE, reçeteler, enerji maliyeti takibi
- Güneş enerjisi santrali (GES) izleme: invertör, ışınım, trafo, batarya
- BACnet/IP ve Modbus ile bina otomasyonu ve HVAC

### Hangi dosyayı indirmeliyim?
| Platform | Dosya | Gereksinim |
|---|---|---|
| Windows | `UZCON-v<sürüm>-windows.exe` | Windows 10 (1809+), 11, Server 2019+, 64-bit |
| Linux (x64) | `UZCON-v<sürüm>-linux.deb` | Debian 11+ / Ubuntu 20.04+, systemd |
| ARM64 | `UZCON-v<sürüm>-arm64.deb` | Raspberry Pi 4 / 5, CM4 / CM5, 64-bit Debian 11+ |

En güncel sürümü her zaman **https://uzcon.com/indir/** adresinden indirebilirsiniz. Eski sürümler, belirli bir sürümle uyumluluk gerektiğinde buradan alınabilir.

### Lisans
Demo, tüm özellikleri sınırlı tag sayısıyla denemenizi sağlar. Proje geliştirme ve test için ücretsiz Developer lisansı verilir. Ticari paketler: Basic, Standard, Professional, Ultimate (yedekli) ve Merkez / Edge. Ayrıntılar: https://uzcon.com/lisans/

---

## English

### What is UZCON SCADA?
UZCON SCADA is SCADA / HMI software that runs on your own server in the local network. Screens are drawn and viewed in the browser; operators connect from a PC, tablet or phone. No cloud or internet connection is needed. Turkish and English interface, local technical support in Türkiye.

### Highlights
- Browser-based screen editor with more than 650 industrial symbols (pumps, valves, tanks, motors, conveyors, solar, HVAC, boilers)
- Alarms with e-mail and Telegram notification
- Live and historical trends; scheduled PDF / Excel reports
- Recipes, scheduler, server-side scripts, REST API
- Users and permissions, hash-chained audit log
- Databases: built-in SQLite, Microsoft SQL Server, PostgreSQL
- Redundancy (primary + standby server) and Edge / Central architecture for remote sites

### Built-in drivers
Siemens S7 (S7-300/400/1200/1500, LOGO! 8) · Modbus TCP / RTU · OPC UA · MQTT · BACnet/IP · Allen-Bradley EtherNet/IP · Omron FINS and EtherNet/IP · Mitsubishi MELSEC · Beckhoff ADS · Web API (REST) · Redis · SQL databases · IP camera · Raspberry Pi GPIO

### Typical uses
- Water and wastewater treatment plants, pump and lift stations, reservoirs
- Factory and production line monitoring, OEE, recipes, energy cost tracking
- Solar power plant monitoring: inverters, irradiance, transformer, battery storage
- Building automation and HVAC over BACnet/IP and Modbus

### Which file do I need?
| Platform | File | Requirements |
|---|---|---|
| Windows | `UZCON-v<version>-windows.exe` | Windows 10 (1809+), 11, Server 2019+, 64-bit |
| Linux (x64) | `UZCON-v<version>-linux.deb` | Debian 11+ / Ubuntu 20.04+, systemd |
| ARM64 | `UZCON-v<version>-arm64.deb` | Raspberry Pi 4 / 5, CM4 / CM5, 64-bit Debian 11+ |

The latest version is always at **https://uzcon.com/en/download/**. Older versions are kept here for compatibility with existing projects.

### Licensing
The demo lets you try every feature with a limited tag count. A free Developer license is available for development and testing. Commercial packages: Basic, Standard, Professional, Ultimate (redundancy) and Central / Edge. Details: https://uzcon.com/en/pricing/

---

© UZCON · Denizli, Türkiye · https://uzcon.com
