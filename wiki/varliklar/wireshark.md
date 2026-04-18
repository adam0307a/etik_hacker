---
baslik: "Wireshark"
etiketler: [arac, wireshark, paket-analizi, ag, dinleme]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-10
kaynak_sayisi: 5
ilgili_kaynaklar: [45 Belli Bir Ağa Özel Bilgi Edinmek.txt, 63 Wireshark İnceleme.txt, 93 Makineyi Hack'lemek.txt, 62 Wireshark Nedir.txt, 79 Telnet ve SSH.txt]
---

# Wireshark

**Wireshark**, ağ trafiğini yakalamak ve analiz etmek için kullanılan açık kaynaklı bir paket analiz aracıdır. Siber güvenlik uzmanları ve ağ yöneticileri tarafından yaygın olarak kullanılır.

## Genel Bilgiler

| Özellik | Değer |
|---------|-------|
| **Geliştirici** | Wireshark Foundation |
| **Lisans** | Açık kaynak (GPLv2) |
| **Platformlar** | Windows, macOS, Linux |
| **Resmi site** | wireshark.org |

## Temel Özellikler

- Ağ arayüzlerinden canlı paket yakalama
- `.cap` ve `.pcap` dosyalarını açma ve inceleme
- Protokol bazlı filtreleme
- Paket içeriklerini detaylı görüntüleme (kaynak, hedef, protokol, veri)
- Renkli kodlama ile farklı protokolleri ayırt etme

## Kurulum (Kali Linux)

```bash
apt install wireshark -y
# veya
sudo apt install wireshark

# Çalıştırma
wireshark
```

## Siber Güvenlikte Kullanımı

- **CAP dosyası analizi:** [[aircrack-ng|Airodump-ng]] ile yakalanan paketleri detaylı inceleme
- **Ağ içi dinleme:** Bağlı olduğunuz ağdaki trafiği izleme
- **Şifresiz trafik yakalama:** HTTP üzerinden giden parolaları görme
- **[[penetrasyon-testi]]:** Ortadaki adam saldırısı sonrası trafik analizi

## MitM Sonrası Paket Analizi

[[ortadaki-adam-saldirisi]] sonrası yakalanan paketlerde credential arama:

1. **HTTP filtresi** uygula: `http.request.method == POST`
2. İlgili paketin üzerine tıkla
3. **HTML Form URL Encoded** bölümünde kullanıcı adı ve parola ara
4. HTTPS paketleri şifrelidir ve okunamaz

## PCAP Dosyası Analizi (CTF)

İndirilen `.pcap` dosyalarını Wireshark'ta açarak:
- FTP trafiğinde düz metin kullanıcı adı/parola bulma
- HTTP POST isteklerinde credential yakalama
- Protokol sütununa tıklayarak servislere göre sıralama

## İlgili Sayfalar

- [[aircrack-ng]] — CAP dosyaları üreten araç paketi
- [[kali-linux]] — Wireshark'ın çalıştığı ortam
- [[ag-tarama]] — Ağ analizi kavramı
- [[arp]] — ARP Spoofing ile MitM saldırısı
- [[ortadaki-adam-saldirisi]] — Wireshark'ın analiz aracı olarak kullanıldığı saldırı
- [[bettercap]] — Otomatik ARP Spoof + Sniff aracı
- [[ctf]] — PCAP dosya analizi senaryosu
