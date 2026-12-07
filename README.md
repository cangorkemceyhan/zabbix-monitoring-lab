Zabbix 7.4 ile Sunucu İzleme Laboratuvarı






Proje özeti


VMware Workstation üzerinde iki sanal makineden oluşan bir izleme laboratuvarı kurdum:

OracleServer: Oracle Linux 8.10 üzerinde Zabbix Server 7.4, MySQL 8.0 ve Apache
ZabbixPC: Zabbix Agent çalışan Windows 10 istemcisi

Windows makinesinin CPU, bellek, disk ve servis durumunu Zabbix ile izledim, kendi template'imi oluşturdum ve iki kademeli alarmlar tasarladım. Kurulum sırasında yaşadığım ağ, servis ve güvenlik duvarı sorunlarını log okuyarak teşhis edip çözdüm.






Mimari

Ana bilgisayar → OracleServer, HTTP 80, Zabbix web arayüzüne tarayıcıdan erişim
OracleServer → ZabbixPC, TCP 10050, Zabbix Server, agent'a değerleri sorar






Ortam

Sanallaştırma: VMware Workstation
Zabbix sunucusu (VM): Oracle Linux Server 8.10, 2 vCPU, 3 GB RAM, 20 GB disk
Sunucu IP'si: 192.168.127.50/24 (statik), ağ geçidi 192.168.127.2
İzlenen istemci (VM): Windows 10 (build 19045), 2 vCPU, 2 GB RAM, 60 GB disk
İstemci IP'si: 192.168.127.143 (DHCP), Zabbix Server ve Frontend 7.4.16, Windows Agent 7.4.5
Veritabanı / Web sunucusu: MySQL 8.0 / Apache httpd
Ağ: VMware NAT (VMnet8), 192.168.127.0/24, ana bilgisayar 192.168.127.1
İzleme yöntemi: Passive check, TCP 10050




Neler yaptım

* Oracle Linux VM kurulumu ve `nmcli` ile statik IP yapılandırması
* MySQL, Apache ve Zabbix Server/Frontend kurulumu, servislerin `systemctl enable` ile kalıcı hale getirilmesi
* Web arayüzü ilk yapılandırması, kullanıcı ve rol yönetimi (ayrı yönetici kullanıcı, guest hesabının devre dışı bırakılması)
* Windows 10 VM hazırlama (full clone) ve Zabbix Agent MSI kurulumu
* Host ekleme ve `Windows by Zabbix agent` template'inin bağlanması
* Zabbix sunucusunun kendisinin Linux template'i ile izlenmesi
* CPU, bellek, disk ve servis izleme için trigger uygulamaları
* Özel template oluşturma: `CanWinTemplate\_Alarm`
* Ağ, servis ve güvenlik duvarı sorunlarının teşhisi ve çözümü






Ekran görüntüleri


Dashboard: iki host da erişilebilir durumda; CPU, bellek grafikleri ve aktif problemler tek ekranda.

Hostlar: her iki host için agent bağlantısı yeşil (`ZBX`). ZabbixPC, kendi oluşturduğum `CanWinTemplate\_Alarm` template'ine bağlı.

Özel template: hazır `Windows by Zabbix agent` template'inden türettiğim template: 34 item, 14 trigger, 5 grafik.

Tetiklenen alarmlar: trigger'ların gerçekten çalıştığının kanıtı: yüksek CPU, bellek ve bilgi seviyesinde bir alarm.

Kullanıcılar ve roller: süper yönetici, yönetici rolünde ayrı bir kullanıcı ve devre dışı bırakılmış guest hesabı.

Alarm tasarımı: iki kademeli CPU trigger'ı






CPU için iki ayrı trigger tanımladım:

CPU yüksek (uyarı): Warning|'{$CPU.UTIL.WARN}'
CPU yüksek (kritik): High|'{$CPU.UTIL.CRIT}'





Tasarım kararları:

Makro kullanımı: eşik değerleri ifadeye gömülü değil, makrolarda. Template birçok hosta bağlansa bile eşik tek yerden (veya host bazında) değiştirilebilir.
`min(...,5m)`: CPU anlık sıçrama yaptığında değil, 5 dakika boyunca eşiğin üstünde kaldığında alarm verir. Yanlış alarm sayısı azalır.
Bağımlılık (dependency): Uyarı trigger'ı kritik trigger'a bağlı. Kritik alarm aktifken aynı sorun için ikinci bir alarm üretilmez.
Okunabilir olay adı: `Event name` alanı makroyu kullanır, alarm ekranında eşik değeri görünür.





Öğrendiklerim

* Ağ sorunlarını katman katman teşhis etmek: IP, ağ, port, servis, güvenlik duvarı
* Log okumanın tahmin yürütmekten daha hızlı olduğunu görmek (`journalctl`, `zabbix\_server.log`)
* Bridged ve NAT arasındaki farkın statik IP kararlarını nasıl etkilediği
* `systemctl enable` ile `start` farkı; servislerin yeniden başlatmada ayakta kalması
* Passive ve active agent çalışma mantığı
* Template, makro, trigger ve bağımlılık ile ölçeklenebilir alarm tasarlamak
* Sorunun sunucuda mı istemcide mi olduğunu izole ederek bulmak





Güvenlik notları

* Depoya şifre, anahtar ya da gerçek yapılandırma dosyası eklenmedi; örnek dosyalarda yer tutucu kullanıldı.
* Varsayılan `Admin` web şifresi değiştirildi, `guest` hesabı devre dışı.
* Laboratuvar, dışarıya kapalı özel bir NAT ağında çalışıyor.
* Agent trafiği bu laboratuvarda şifresiz (`Agent encryption: None`). Üretim ortamında PSK veya sertifika kullanılmalı; bu, sonraki adımlar arasında.





Sonraki adımlar

* Active check yapılandırması ve passive ile karşılaştırma
* E-posta veya Telegram ile bildirim aksiyonu (Action)
* Agent ile sunucu arasında PSK şifrelemesi
* Oracle sunucusuna ayrı bir Linux agent kurulumu ve Linux alarmları
* İkinci bir Windows host ekleyip host grupları ve template devralma pratiği
* Zabbix sürüm yükseltme prosedürü (dashboard'da "Outdated" uyarısı var)

