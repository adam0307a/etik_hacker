---
baslik: "MAC Adresi"
etiketler: [kavram, mac-adresi, ag, fiziksel-adres]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [41 MAC Adresi Nedir_480p.txt, 44 Ağları İncelemek_480p.txt]
---

# MAC Adresi (Media Access Control Address)

**MAC adresi**, her ağ cihazının üreticisi tarafından atanan benzersiz fiziksel adrestir. Ağ içi iletişimde cihazları tanımlamak için kullanılır.

## Yapı

- 6 çift heksadesimal sayıdan oluşur: `00:C0:CA:92:8F:6E`
- İlk 3 çift → üretici tanımlayıcısı (OUI)
- Son 3 çift → cihaza özgü numara
- [[ip-adresi|IP adresinden]] farklı olarak donanım seviyesinde atanır

## IP Adresi ile Farkı

| Özellik | MAC Adresi | IP Adresi |
|---------|-----------|-----------|
| **Atayan** | Üretici (donanımsal) | Modem/DHCP (yazılımsal) |
| **Değişir mi?** | Normalde değişmez (yazılımla değiştirilebilir) | Her ağda farklı olabilir |
| **Seviye** | OSI Layer 2 (Data Link) | OSI Layer 3 (Network) |
| **Kullanım** | Yerel ağ iletişimi | İnternet iletişimi |

## MAC Adresi Değiştirme

Etik hacking'de MAC adresi iz bırakmamak için değiştirilebilir:

```bash
# Yöntem 1: macchanger (önerilen)
ifconfig wlan0 down
macchanger --random wlan0
ifconfig wlan0 up

# Yöntem 2: ifconfig ile manuel
ifconfig wlan0 down
ifconfig wlan0 hw ether 00:00:11:11:00:00
ifconfig wlan0 up

# Ağ servisini yeniden başlat
service NetworkManager restart
```

## Siber Güvenlikte Önemi

- [[airodump-ng]] ile ağ taramada modeme ait BSSID ve bağlı cihaz MAC adresleri görünür
- [[deauth-saldirisi|Deauth saldırısında]] hedef cihaz MAC adresi ile belirlenir
- [[wep|WEP]] kırmada fake authentication için MAC adresi gerekir

## İlgili Sayfalar

- [[ip-adresi]] — Ağ seviyesinde tanımlayıcı
- [[monitor-modu]] — MAC adreslerini görmek için gerekli mod
- [[aircrack-ng]] — MAC adresi kullanan araç paketi
- [[deauth-saldirisi]] — MAC adresine yönelik saldırı
