---
baslik: "Anonimlik"
etiketler: [kavram, anonimlik, gizlilik, vpn, tor, dns]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 5
ilgili_kaynaklar: [26_Internet_Ağları_Nasıl_Çalışır.md, 27_VPN_ve_DNS.md, 28 VPN Kullanımı_480p.txt, 29 DNS Değiştirme_480p.txt, 34 Dark Web'de Gezinmek_480p.txt]
---

# Anonimlik (Anonymity)

**Anonimlik**, internet üzerinde kimliğinizi, konumunuzu ve aktivitelerinizi gizleme yeteneğidir. Etik hacking'de hem saldırganların hem savunucuların anlaması gereken temel bir kavramdır.

## Anonimlik Katmanları

İnternette farklı seviyelerde anonimlik sağlanabilir:

| Katman | Yöntem | Gizlenen Bilgi |
|--------|--------|----------------|
| 1 | [[vpn]] kullanımı | Public [[ip-adresi|IP adresi]] |
| 2 | [[dns]] değiştirme | Ziyaret edilen siteler (ISP'den) |
| 3 | [[tor-browser]] kullanımı | Trafik yönlendirme zinciri |
| 4 | [[dark-web]] üzerinden erişim | Hem kaynak hem hedef gizlenir |

## IP Adresi Türleri

| Tür | Örnek | Açıklama |
|-----|-------|----------|
| **Public IP** | 85.x.x.x | Modeme ait, dışarıdan görünen — gizlenmesi gereken adres |
| **Lokal/Yerel IP** | 192.168.1.x | İç ağda geçerli, dışarıdan erişilemez |

```bash
# Public IP öğrenme: Google'da "what is my IP" arayın
# Lokal IP öğrenme:
ifconfig  # Linux/Mac
ipconfig  # Windows
```

## Önemli Gerçekler

- **%100 anonimlik yoktur** — devletler VPN sağlayıcılarıyla işbirliği yapabilir
- **VPN tek başına yeterli değildir** — DNS sızıntıları (DNS leak) oluşabilir
- **Tor daha güçlüdür** ama yine de kesin gizlilik garantisi vermez
- **Anonim olmak ≠ yasa dışı** — anonimlik bir haktır, suç değil

## İlgili Sayfalar

- [[vpn]] — IP gizleme aracı
- [[dns]] — Ziyaret bilgilerini gizleme
- [[tor-browser]] — Çok katmanlı anonimlik aracı
- [[dark-web]] — Anonimliğin yoğun kullanıldığı alan
- [[ip-adresi]] — Gizlenmesi gereken temel bilgi
