---
baslik: "Ağ İçi İleri Konular & Sızma Testine Giriş"
etiketler: [kaynak, egitim, netdiscover, wireshark, bettercap, hsts, nmap, exploit, telnet, ssh]
kategori: kaynak
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 14
ilgili_kaynaklar: [57 Bağlantı Sonrası Giriş.txt, 58 Netdiscover.txt, 62 Wireshark Nedir.txt, 65 ARP Spoof.txt, 67 HTTPS.txt, 68 Caplet Değiştirmek.txt, 70 Ortadaki Adamdan Korunmak.txt, 71 Bilgisayara Saldırı Giriş.txt, 72 Sızma Testlerine Giriş.txt, 74 nMap Nedir.txt, 75 Tarama Yapmak.txt, 76 nMap Sonuçları.txt, 78 İlk Hack'leme.txt, 79 Telnet ve SSH.txt]
---

# Ağ İçi İleri Konular & Sızma Testine Giriş (Ders 57-79)

Bu kaynak grubu, ağ içi saldırıların ileri detaylarını (Netdiscover, Wireshark, Bettercap ARP Spoof, HSTS Hijack) ve bilgisayarlara saldırı / sızma testi (penetration testing) konusuna giriş derslerini kapsar.

## Kapsanan Konular

### Bağlantı Sonrası Giriş (Ders 57)
- Ağ içi saldırı bölümüne geçiş
- [[ortadaki-adam-saldirisi]], [[arp]] saldırısı kavramlarına giriş

### Netdiscover ile Ağ Keşfi (Ders 58)
- [[netdiscover]] aracı ile ağdaki cihazları bulma
- `ifconfig` ile kendi IP ve arayüz bilgisi
- CIDR notasyonu (`10.0.2.0/24`) açıklaması
- IP-MAC eşleşme tablosu oluşturma
- Windows'ta `ipconfig` ile doğrulama

### Wireshark Nedir? (Ders 62)
- [[wireshark]]'ın bir hacking aracı değil, ağ analiz aracı olduğu
- Paket yakalama ve filtreleme temeleri
- ARP isteklerinin ve DNS sorgularının izlenmesi
- [[ortadaki-adam-saldirisi]] sırasında paket yakalama

### Bettercap ARP Spoof Detayları (Ders 65)
- [[bettercap]] modülleri: `net.probe`, `net.recon`, `arp.spoof`, `arp.ban`
- `net.show` ile keşfedilen cihaz listesi
- ARP Spoof parametreleri:
  - `fullduplex`: Hem modem hem hedef (true önerilir)
  - `internal`: İç ağ bağlantıları da dahil edilsin mi
  - `skip_restore`: Saldırı durduğunda doğru ARP bildirilsin mi
- Hedef listesi (virgülle birden fazla IP) ve whitelist

### HTTPS Downgrade & HSTS (Ders 67)
- [[hsts-https-downgrade]] kavramı
- HTTPS vs HTTP güvenlik farkı
- HSTS Hijack caplet'i ile HTTPS kırma girişimi
- `twitter.com` → `twitter.corn` tarzı domain değiştirme
- Büyük sitelerde çoğunlukla çalışmadığı gerçeği
- GitHub'dan özel caplet indirme

### Caplet Düzenleme (Ders 68)
- Cap dosyası yapısı: Target + Replacement çiftleri
- `/usr/share/bettercap/caplets/` dizini
- Nano ile caplet düzenleme
- Özel domain ekleme

### Ortadaki Adamdan Korunma (Ders 70)
- HTTP'den kaçınma, HTTPS kullanma
- HTTPS → HTTP düşersee hemen çıkma
- `arp -a` ile ARP tablosu kontrolü
- [[vpn]] kullanımı (trafiği şifrelemek için)
- Kamu ağlarından uzak durma, kişisel hotspot tercih etme

### Bilgisayara Saldırı Giriş (Ders 71)
- Sızma testleri bölümüne giriş
- Sunucu/bilgisayar hackleme kavramı

### Sızma Testlerine Giriş (Ders 72)
- [[sizma-testi-metodolojisi]] — Hacker metodolojisi adımları
- Recon → Tarama → Exploit → Post-Exploitation → Raporlama
- [[metasploit]] ve [[metasploitable]] tanıtımı
- **Nessus**: Profesyonel zafiyet tarayıcısı (Rapid7/Tenable)
- [[ctf]] kavramının açıklanması

### Nmap Nedir? (Ders 74)
- [[nmap]] detaylı tanıtım
- Cheat sheet kaynakları (station-x, geekflare)
- Servis versiyon tespiti (`-sV`) ve zafiyet arama mantığı
- Zamanlama parametreleri (T4 vs T5)
- Zenmap (GUI alternatif, artık sorunlu)

### Nmap ile Tarama (Ders 75)
- İlk nmap taraması: `-vv -sS -A -T4 <ip>`
- TCP SYN tarama (-sS), UDP tarama (-sU)
- Top port tarama (`--top-ports 2000`)
- Version intensity seviyeleri
- Script çalıştırma (`--script`)
- Sonuçları dosyaya kaydetme

### Nmap Sonuçlarını Okuma (Ders 76)
- Port durumları: açık portlar ve servisleri
- FTP (21), SSH (22), Telnet (23), SMTP (25), HTTP (80), MySQL (3306)
- Versiyon bilgisi ile zafiyet arama mantığı
- Anonymous FTP login tespiti
- SSH ve Telnet güvenlik farkı

### İlk Hackleme — vsFTPd Exploit (Ders 78)
- Anonymous FTP login denemesi
- vsFTPd 2.3.4 versiyonunda backdoor zafiyeti
- ExploitDB ve Rapid7'dan exploit kodu bulma
- [[metasploit]] ile exploit çalıştırma:
  - `use exploit/unix/ftp/vsftpd_234_backdoor`
  - `set RHOSTS`, `show options`, `exploit -j -z`
- Session yönetimi: `sessions -l`, `sessions <id>`
- `uname -a` ile hacklenen sistem doğrulama

### Telnet vs SSH (Ders 79)
- [[telnet-ssh]] güvenlik karşılaştırması
- [[wireshark]] ile Telnet trafiğinde düz metin credential görme
- SSH trafiğinin şifreli olduğunun gösterilmesi
- Telnet açık bir sunucunun kritik risk olduğu

## Oluşturulan / Güncellenen Sayfalar

- [[sizma-testi-metodolojisi]] — Yeni kavram sayfası
- [[hsts-https-downgrade]] — Yeni kavram sayfası
- [[telnet-ssh]] — Yeni kavram sayfası
- [[netdiscover]] — Yeni varlık sayfası

## İlgili Sayfalar

- [[egitim-ag-ici-saldirilar-mitm]]
- [[egitim-metasploitable-nmap-ileri]]
- [[arp]]
- [[ortadaki-adam-saldirisi]]
- [[nmap]]
- [[metasploit]]
- [[metasploitable]]
