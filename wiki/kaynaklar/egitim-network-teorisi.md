---
baslik: "İleri Ağ Teorisi"
etiketler: [network, ag-teorisi, osi-modeli, ip, subnet, binary]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 4
ilgili_kaynaklar: ["212 Network Teorisi Giriş.txt", "213 OSI Modeli Nedir.txt", "214 Binary Nedir.txt", "215 IP Ileri Seviye.txt"]
---

# İleri Ağ Teorisi

Bu kaynak, daha önce sadece pratik olarak bahsedilen MAC adresi, IP adresi ve Ağ protokollerinin arka planındaki matematiksel ve donanımsal teori olan OSI Modelini ve IPv4 hiyerarşisini işler.

## Temel Bulgular

1. **OSI Modeli (Open Systems Interconnection):** Sistemlerin birbiriyle haberleşmesini standardize eden 7 katmanlı mimaridir.
   - *Layer 1 (Fiziksel):* Fiber, kablo (Bit- düzeyinde aktarım)
   - *Layer 2 (Veri):* MAC, Switch, ARP (Çerçeve düzeyinde aktarım)
   - *Layer 3 (Ağ):* IPv4/IPv6, Router (Paket düzeyinde aktarım)
   - *Layer 4 (Taşıma):* TCP ve UDP (Segment/Datagram)
   - *Layer 7 (Uygulama):* HTTP, FTP, SMTP
2. **Binary Karşılık:** Bilgisayar IP adreslerini 10'luk (decimal) değil 2'lik (binary) okur. Her IP adresi 8 bit formunda dört adet byttan oluşur (Örn: 192.168.1.1).
3. **IPv4 Sınırları ve IPv6:** 32-bit'lik diziler toplam 4.3 Milyar civarında IP adresleme imkânı sunar, bu bitmek üzere olduğundan adres uzayı daha geniş IPv6 oluşturulmuştur.
4. **Subnetting (Alt Ağ Oluşturma):** Bütün her şeyin çakışmasını engellemek için NAT (Network Address Translation) işlemi ve `255.255.255.0` formatında sınıf ağ geçidi filtreleriyle yerel adreslemeler izole edilir.

## İlgili Sayfalar

- [[ag-teorisi]]
- [[internet-aglari-nasil-calisir]]
- [[ortadaki-adam-saldirisi]]
