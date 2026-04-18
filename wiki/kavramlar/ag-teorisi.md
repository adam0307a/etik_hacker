---
baslik: "Ağ Teorisi Teorisi (Network Theory)"
etiketler: [network, ag-teorisi, osi-modeli, alt-ag-subnet, binary-ikilik]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: ["egitim-network-teorisi"]
---

# Ağ Teorisi (Network Theory)

Network (Ağ) teorisi, internet veya lokal ağda (LAN) çalışan, kendi aralarında iletişim kuran farklı tipteki donanımların, cihazların yazılımla etkileşimini şekillendiren veri taşıma sistemleridir.

## OSI Modeli

Dünyadaki standart iletişim için Open Systems Interconnection (OSI), verilerin iletildiği protokol yığınını yedi katmana böler. 

1. **Layer 1 - Fiziksel (Physical):** Kablolar, bağlantılar (Bit).
2. **Layer 2 - Veri Bağlantısı (Data Link):** Ağa doğrudan bağlanan donanımlar, Switch, MAC. (Çerçeve).
3. **Layer 3 - Ağ (Network):** Hedef arası yönlendirmeler, Router, IPv4 / IPv6 işlemleri.
4. **Layer 4 - Taşıma (Transport):** Verilerin hedefe nasıl varacağı protokolleri (TCP ve UDP).
5. **Layer 5 - Oturum (Session):** Bağlantı sağlama ve koparma süreci.
6. **Layer 6 - Sunum (Presentation):** İşletim sisteminin anlayacağı veri tipleri.
7. **Layer 7 - Uygulama (Application):** En üst seviye tarayıcı işlemleri, sunulan servis protokolleri (HTTP vb).

## İkili Sistem (Binary)

Bilgisayar dilinde veri yapısı `1` ve `0` tabanındadır. 8 adet Bit birleşerek 1 Byte'lık diziler kurarlar. Ağ (Network) cihazlarındaki 10 tabanındaki (decimal) sayılar (örn `192.168...`) makineler arası ağ geçişi planlamasında Binary karşılıklarla işlenir.

## IP, IPv4, IPv6 ve Subnet

- **IPv4:** Geleneksel sistemde $2^{32}$ (yaklaşık 4.3 milyar) sınırına sahiptir. Cihazlara global atama için bu miktar zamanla bitmiştir.
- **IPv6:** Çözüm olarak geliştirilen 128-bit heksadesimal sistem $2^{128}$ adet ip kombinasyonuna olanak sunar.
- **Subnet (Alt Ağlar):** Şirket ve evlerin (NAT) içinde IP adreslerinin iç haberleşmesini düzenlemek için `255.255.255.0` formatındaki alt ağ maskelerdir. İlgili aralıkları filtreleyip yasadışı ip kullanımını kısıtlar.

## İlgili Sayfalar

- [[internet-aglari-nasil-calisir]]
- [[ipv4-ipv6]]
- [[egitim-network-teorisi]]
