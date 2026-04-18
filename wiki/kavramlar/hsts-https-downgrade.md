---
baslik: "HSTS ve HTTPS Downgrade"
etiketler: [hsts, https, http, downgrade, guvenlik]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 2
ilgili_kaynaklar: [67 HTTPS.txt, 68 Caplet Değiştirmek.txt]
---

# HSTS ve HTTPS Downgrade

HSTS (HTTP Strict Transport Security), web sitelerinin tarayıcılara "beni her zaman HTTPS ile aç" diye zorunluluk bildirdiği bir güvenlik mekanizmasıdır.

## HTTP vs HTTPS

| Özellik | HTTP | HTTPS |
|---------|------|-------|
| **Şifreleme** | Yok — düz metin | TLS/SSL ile şifreli |
| **MitM riski** | Yüksek — parolalar okunabilir | Düşük — içerik okunamaz |
| **Port** | 80 | 443 |

## HTTPS Downgrade Saldırısı

[[ortadaki-adam-saldirisi]] sırasında HTTPS bağlantısını HTTP'ye düşürme girişimidir:

- Amaç: Şifreli trafiği şifresiz hale getirip credential çalmak
- [[bettercap]] içindeki **HSTS Hijack** caplet'i ile denenir
- Modern tarayıcılar ve HSTS koruması bunu çoğu zaman engeller

### HSTS Hijack Yöntemi

```bash
# Bettercap içinde caplet çalıştırma
bettercap -iface eth0
hsts-hijack/hsts-hijack
```

Caplet, domain adını değiştirerek tarayıcıyı kandırmaya çalışır:
- `twitter.com` → `twitter.corn` (HTTP olarak açılır)
- Kullanıcı URL'deki farkı fark etmeyebilir

### Neden Çoğunlukla Çalışmaz?

1. **HSTS preload listeleri:** Büyük siteler tarayıcılara önceden bildirilir
2. **HSTS pinning:** Tarayıcı hiçbir koşulda HTTP'ye düşmez
3. **Sertifika kontrolü:** Tarayıcılar sahte sertifikaları reddeder

> ⚠️ HTTPS downgrade %100 çalışan bir yöntem değildir. Daha çok küçük ve HSTS kullanmayan sitelerde işe yarar.

## Korunma Yöntemleri

- Her zaman HTTPS sitelerini kullanmak
- HTTPS → HTTP'ye düştüyse hemen çıkmak
- Şüpheli ağlarda [[vpn]] kullanmak
- `arp -a` ile [[arp]] tablosunu kontrol etmek
- Kamu ağlarından uzak durmak, kendi mobil hotspot'u tercih etmek

## İlgili Sayfalar

- [[ortadaki-adam-saldirisi]]
- [[bettercap]]
- [[arp]]
- [[vpn]]
