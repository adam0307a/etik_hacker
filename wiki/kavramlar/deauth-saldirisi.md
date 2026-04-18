---
baslik: "Deauthentication Saldırısı"
etiketler: [kavram, deauth, dos, wifi, saldiri]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [46 Deauth Saldırısı.txt, 53 Handshake Yakalamak.txt]
---

# Deauthentication Saldırısı (Deauth Attack)

**Deauthentication saldırısı**, bir kablosuz ağdaki cihazları zorla ağdan düşüren bir DoS (Denial of Service) saldırı türüdür. Hedef cihaza sahte "yetkisizlendirme" (deauth) paketleri gönderilir.

## Nasıl Çalışır?

1. Saldırgan [[monitor-modu|monitor modda]] olmalıdır
2. `aireplay-ng --deauth` komutu ile hedef modeme veya belirli bir cihaza deauth paketleri gönderilir
3. Hedef cihaz ağ bağlantısını kaybeder
4. Saldırı durdurulduğunda cihaz tekrar bağlanabilir

## Kullanım

```bash
# Tüm ağı hedef al (tüm cihazlar düşer)
aireplay-ng --deauth 10000 -a <modem_MAC> wlan0mon

# Belirli bir cihazı hedef al (daha etkili)
aireplay-ng --deauth 10000 -a <modem_MAC> -c <hedef_MAC> wlan0mon

# Kısa deauth (handshake yakalamak için)
aireplay-ng --deauth 5 -a <modem_MAC> -c <hedef_MAC> wlan0mon
```

## Parametreler

| Parametre | Açıklama |
|-----------|----------|
| `--deauth N` | Gönderilecek deauth paket sayısı |
| `-a` | Access point (modem) [[mac-adresi|MAC adresi]] (BSSID) |
| `-c` | Client (hedef cihaz) MAC adresi |
| Arayüz | Monitor moddaki arayüz adı (ör. wlan0mon) |

## Kullanım Alanları

1. **Handshake yakalama:** [[wpa|WPA]] kırarken kısa deauth (5 paket) → cihaz düşer → tekrar bağlanır → [[aircrack-ng|4-yollu handshake]] yakalanır
2. **DoS saldırısı:** Büyük paket sayısıyla (10.000+) ağdan sürekli düşürme
3. **Güvenlik testi:** Modem'in DoS korumasını test etme

## Korunma

- Bazı modemler DoS koruması sunsa da çoğu zaman etkisiz kalır
- **802.11w (Protected Management Frames)** desteği olan modemler daha dayanıklıdır
- Güçlü şifreleme ([[wpa|WPA2/WPA3]]) kullanılması tek başına yetmez

> **Uyarı:** İzinsiz deauth saldırısı yapmak yasa dışıdır. Yalnızca kendi ağınızda test edin.

## İlgili Sayfalar

- [[aircrack-ng]] — Deauth saldırısının yapıldığı araç paketi
- [[monitor-modu]] — Saldırı için gerekli mod
- [[wpa]] — Handshake yakalamak için deauth kullanılır
- [[mac-adresi]] — Hedef belirleme bilgisi
