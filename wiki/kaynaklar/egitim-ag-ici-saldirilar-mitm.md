---
baslik: "Ağ İçi Saldırılar — ARP, MitM & Sniffing"
etiketler: [kaynak, egitim, arp, mitm, sniffing, bettercap, wireshark]
kategori: kaynak
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 8
ilgili_kaynaklar: [55 Wordlist Alternatifleri.txt, 56 Daha Güvenli Bir Ağ.txt, 59 nmap Kullanmak.txt, 60 ARP Nedir.txt, 61 ARP Poison.txt, 63 Wireshark İnceleme.txt, 64 Bettercap Giriş.txt, 66 Parolaları Ele Geçirmek.txt]
---

# Ağ İçi Saldırılar — ARP, MitM & Sniffing (Ders 55-66)

Bu kaynak grubu, Wi-Fi parola kırma bölümünden sonra **ağ içi saldırılara** geçişi kapsar. ARP protokolünün zafiyetleri, Man-in-the-Middle saldırıları ve paket dinleme (sniffing) teknikleri anlatılır.

## Kapsanan Konular

### Wordlist Alternatifleri (Ders 55)
- Kali'deki hazır [[wordlist]]'ler: `fasttrack.txt`, `rockyou.txt`
- Türkçe wordlist kaynakları (GitHub)
- `aircrack-ng` ile wordlist kullanarak WPA kırma
- Parola kontrol komutu: `cat wordlist.txt | grep "parola"`

### Daha Güvenli Bir Ağ (Ders 56)
- WPA2 kullanımı (WEP'ten kaçınmak)
- SSID yayınını gizleme (hide broadcast — ama hackerlara karşı etkisiz)
- Karmaşık ve uzun parola seçimi
- WPS PIN zafiyeti ve push-button vs PIN modları

### Nmap ile Ağ İçi Tarama (Ders 59)
- [[nmap]] ile CIDR notasyonunda tarama (`nmap 10.0.2.0/24`)
- IP ve MAC eşleşmesi, açık port keşfi
- Nmap'in net.discover'a alternatif olarak kullanımı

### ARP Protokolü (Ders 60)
- [[arp]] protokolünün çalışma mantığı (Who has / Who is)
- Port kavramının tekrar açıklanması
- ARP'nin güvenlik zafiyeti: soru sormadan cevap alabilme
- [[ortadaki-adam-saldirisi]] teorisi

### ARP Poisoning Pratiği (Ders 61)
- `arpspoof` aracıyla saldırı
- IP Forwarding (`echo 1 > /proc/sys/net/ipv4/ip_forward`)
- Windows'ta `arp -a` ile saldırı doğrulama
- Saldırı durdurulunca doğru bilgilerin otomatik iletilmesi

### Wireshark ile Paket Analizi (Ders 63)
- HTTP filtresi ile paket daraltma
- POST isteklerinde kullanıcı adı/parola arama
- HTML form verisi içinde credential bulma
- HTTPS trafiğinin okunamayacağı gerçeği

### Bettercap Girişi (Ders 64)
- [[bettercap]]'in MITMf'in yerine geçen modern araç olduğu
- `bettercap -iface eth0` ile başlatma
- Modül sistemi: ARP Spoof, Net Recon, BLE scanner vb.
- `help` komutuyla mevcut modülleri görme

### Parolaları Ele Geçirmek (Ders 66)
- Bettercap parametreleri: `set arp.spoof.fullduplex true`
- `net.sniff on` ile otomatik traffic sniffing
- HTTP sitelerden kullanıcı adı ve parola yakalama
- HTTPS bağlantılarının şifreli olduğunun gösterilmesi

## Oluşturulan / Güncellenen Sayfalar

- [[arp]] — Yeni kavram sayfası
- [[ortadaki-adam-saldirisi]] — Yeni kavram sayfası
- [[wordlist]] — Yeni kavram sayfası
- [[bettercap]] — Mevcut sayfa zenginleştirildi
- [[wireshark]] — Mevcut sayfa zenginleştirildi
- [[nmap]] — Çapraz referans eklendi

## İlgili Sayfalar

- [[egitim-aglara-saldiri-wifi]]
- [[mac-adresi]]
- [[ip-adresi]]
- [[port]]
- [[kaba-kuvvet-saldirisi]]
