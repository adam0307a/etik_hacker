---
baslik: "DNS"
etiketler: [kavram, dns, ag, domain, cozumleme]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 3
ilgili_kaynaklar: [27_VPN_ve_DNS.md, 29 DNS Değiştirme_480p.txt, 30 Sorun Çözümleri ve Pratik VPN Kullanımları_480p.txt]
---

# DNS (Domain Name System)

**DNS (Domain Name System — Alan Adı Sistemi)**, domain adlarını (ör. `google.com`) [[ip-adresi|IP adreslerine]] (ör. `172.217.169.206`) çözümleyen sistemdir. İnternetin "telefon rehberi" olarak düşünülebilir.

## Nasıl Çalışır?

1. Tarayıcıya `google.com` yazarsınız
2. Bilgisayarınız DNS sunucusuna sorar: "google.com hangi IP'de?"
3. DNS sunucusu yanıt verir: `172.217.169.206`
4. Tarayıcınız bu IP adresine bağlanır

```bash
# Kali Linux'te bir domainin IP adresini öğrenmek:
ping google.com
# Çıktı: 172.217.169.206
```

## Neden DNS Değiştirmek İsteyebiliriz?

- **Gizlilik:** Varsayılan DNS sunucusu internet sağlayıcınıza aittir — hangi sitelere gittiğinizi görebilir
- **VPN sorunları:** [[vpn|VPN]] kullanırken DNS çözümleme başarısız olabilir
- **Hız:** Bazı DNS sunucuları daha hızlı çözümleme yapar
- **Sansür aşma:** Engelli sitelere erişim

## Popüler DNS Sunucuları

| Sağlayıcı | Birincil | İkincil | Notlar |
|-----------|----------|---------|--------|
| **Google** | 8.8.8.8 | 8.8.4.4 | En yaygın kullanılan |
| **Cloudflare** | 1.1.1.1 | 1.0.0.1 | Hıza odaklı |
| **Quad9** | 9.9.9.9 | — | Güvenliğe odaklı |

## Kali Linux'te DNS Değiştirmek

DNS ayarları `/etc/resolv.conf` dosyasında tutulur:

```bash
# 1. Dosyayı düzenlenebilir hale getir (gerekirse)
chattr -i /etc/resolv.conf

# 2. Nano ile aç
nano /etc/resolv.conf

# 3. Mevcut nameserver satırlarının başına # koy (yorum yap)
# nameserver 192.168.1.1

# 4. Yeni DNS ekle
nameserver 8.8.8.8
nameserver 8.8.4.4

# 5. Kaydet: Ctrl+O, Enter, Ctrl+X

# 6. (Opsiyonel) Tekrar yazılamaz yap
chattr +i /etc/resolv.conf
```

> **İpucu:** Eski DNS ayarlarını silmek yerine `#` ile yorum yapın — böylece geri dönmek kolaylaşır.

## İlgili Sayfalar

- [[ip-adresi]] — DNS'in çözümlediği adres türü
- [[vpn]] — DNS ile birlikte değiştirmek anonimliği artırır
- [[anonimlik]] — DNS gizliliğinin rolü
- [[kali-linux]] — DNS değişikliğinin yapıldığı ortam
