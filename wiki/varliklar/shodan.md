---
baslik: "Shodan"
etiketler: [arac, shodan, osint, bilgi-toplama, iot]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 4
ilgili_kaynaklar: [153 Shodan Giriş.txt, 154 Shodan Nedir.txt, 156 Filtreleme.txt, 158 Terminalden Çalıştırmak.txt]
---

# Shodan

**Shodan**, IP tahsis edilmiş tüm nesneleri (Sunucular, Web Kameraları, Trafik Işıkları, Hastane cihazları, Uydu sistemleri) periyodik olarak tarayıp açık portlarını ve güvenlik zafiyetlerini fişleyen, siber güvenliğin en ünlü arama motorudur. O karanlık dünyanın Google'ı gibidir.

Geleneksel arama motorları web sitelerinin sadece içerik metinlerini örümcekle (Crawler) tararken, Shodan doğrudan makinelerin HTTP, SSH, FTP gibi port başlıklarına (Banner Grabbing) bağlanır. 

## Filtreleme Komutları
Web arayüzünde ya da terminal (Command Line - `pip install shodan`) üzerinden kullanıldığında inanılmaz esnektir.
- **`os:"Windows XP"`** => Hala aktif olan ve muhtemelen açık dolu olan Windows XP işletim sistemli IP'leri listeler.
- **`port:22 country:"TR"`** => Türkiye'de SSH portu (22) internete dünyaya açık olan bilgisayarları bulur.
- **`webcamxp` veya `vsat`** => Açık Web kameralarını veya uydu antenlerine ait yönetim panellerini getirir. Çoğu kez *admin/admin* ile cihaza erişilebilir.

*Analiz Notu: Shodan'dan sadece cihaz bulunduğunu tespit etmek suç değildir ancak bulunan açık IP'lere sızmaya çalışmak ağır siber suçtur.*

## İlgili Sayfalar
- [[bilgi-toplama]] — Shodan pasif keşfin şahıdır çünkü portları sizin yerinize "geçmiş zamanda" taramıştır, hedefe siz gitmezsiniz.
