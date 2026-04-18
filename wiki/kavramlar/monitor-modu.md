---
baslik: "Monitor Modu"
etiketler: [kavram, monitor-modu, wifi, kablosuz-ag, dinleme]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [42 Monitor ve Managed Modları_480p.txt, 38 Wi-fi Kart Seçimi_480p.txt]
---

# Monitor Modu (Monitor Mode)

**Monitor modu**, Wi-Fi kartının bağlı olmadığı kablosuz ağlar hakkında bilgi toplamasını sağlayan çalışma modudur. Normal "managed" moddan farklı olarak, tüm havadaki paketleri yakalayabilir.

## Monitor vs. Managed Mod

| Özellik | Managed Mod | Monitor Mod |
|---------|-------------|-------------|
| **Amaç** | İnternete bağlanma | Paket yakalama |
| **İnternet** | ✅ Var | ❌ Yok |
| **Bağlantı** | Bir ağa bağlı olmalı | Bağlantı gerekmez |
| **Kullanım** | Günlük kullanım | [[penetrasyon-testi]] |
| **Görünen bilgi** | Sadece bağlı ağ | Çevredeki tüm ağlar |

## Monitor Moda Geçiş

```bash
# Yöntem 1: airmon-ng (önerilen)
airmon-ng start wlan0
# → Arayüz adı wlan0mon olur

# Kontrol
iwconfig
# Mode: Monitor olmalı

# Managed moda dönüş
airmon-ng stop wlan0mon

# Yöntem 2: ifconfig (her zaman çalışmaz)
ifconfig wlan0 down
ifconfig wlan0 mode monitor
ifconfig wlan0 up
```

## Gereksinimler

Monitor mod desteği olan bir USB Wi-Fi kartı gereklidir:
- Chipset'ler: Atheros AR9271, Ralink RT3070/3572
- Paket enjeksiyonu (Packet Injection) desteği
- Linux/Kali uyumluluğu

## Monitor Moddayken Yapılanlar

1. **[[airodump-ng]]** ile çevredeki ağları tarama
2. **[[deauth-saldirisi]]** ile cihaz düşürme
3. **Handshake yakalama** ([[wpa]] kırmak için)
4. **WEP IV toplama** ([[wep]] kırmak için)

## İlgili Sayfalar

- [[aircrack-ng]] — Monitor modda kullanılan araç paketi
- [[mac-adresi]] — Monitor modda görünen bilgi
- [[wep]] — Monitor modda kırılan şifreleme
- [[wpa]] — Monitor modda handshake yakalama
- [[kali-linux]] — Monitor mod uygulamasının yapıldığı ortam
