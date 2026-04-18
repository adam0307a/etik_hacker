---
baslik: "VPN"
etiketler: [kavram, vpn, anonimlik, ag-guvenligi, sifreleme]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 4
ilgili_kaynaklar: [27_VPN_ve_DNS.md, 28 VPN Kullanımı_480p.txt, 29 DNS Değiştirme_480p.txt, 30 Sorun Çözümleri ve Pratik VPN Kullanımları_480p.txt]
---

# VPN (Virtual Private Network)

**VPN (Virtual Private Network — Sanal Özel Ağ)**, internet trafiğinizi şifreleyerek uzaktaki bir sunucu üzerinden yönlendiren teknolojidir. Bu sayede gerçek [[ip-adresi|IP adresiniz]] gizlenir ve farklı bir konumdan bağlanıyormuş gibi görünürsünüz.

## Nasıl Çalışır?

1. Cihazınız VPN sunucusuna şifrelenmiş bir tünel kurar
2. Tüm internet trafiğiniz bu tünelden geçer
3. Web siteleri VPN sunucusunun IP adresini görür, sizinkini değil
4. Sunucu sizin adınıza istekleri yapar ve yanıtları size iletir

## Ne İçin Kullanılır?

- **[[anonimlik|Anonimlik]]:** Gerçek IP adresini gizleme
- **Coğrafi kısıtlamaları aşma:** Farklı ülke sunucusu üzerinden erişim
- **Güvenli bağlantı:** Özellikle açık Wi-Fi ağlarında veri şifreleme
- **Kurumsal kullanım:** Farklı ofislerdeki çalışanların şirket ağına güvenli erişimi (VPN'in orijinal amacı)

## Kali Linux'te VPN Kullanımı (OpenVPN)

[[kali-linux|Kali Linux]]'te OpenVPN önceden yüklü gelir. Ücretsiz VPN kitapları (VPN Books) ile kullanılır:

```bash
# VPNBook.com'dan VPN kitaplarını indir ve zipten çıkar
# OpenVPN ile bağlan
openvpn vpnbook-us1-tcp443.ovpn

# Kullanıcı adı: vpnbook
# Parola: (VPNBook.com'dan güncel parolayı al)

# Bağlantıyı kesmek için
Ctrl+C
```

### Sorun Giderme

| Sorun | Çözüm |
|-------|-------|
| Auth Failed hatası | Kullanıcı adı/parola yanlış — VPNBook.com'dan güncel parolayı kontrol edin |
| SSL hatası | `.ovpn` dosyasına `tls-cipher "DEFAULT:@SECLEVEL=0"` satırı ekleyin |
| Bağlanıyor ama internet yok | [[dns|DNS]] değiştirmeyi deneyin (8.8.8.8) |
| Hiçbiri çalışmıyor | Ana bilgisayarda VPN kullanın (Hotspot Shield, ProtonVPN vb.) |

## Popüler VPN Servisleri

| Servis | Ücretsiz | Notlar |
|--------|----------|--------|
| **VPNBook** | ✅ | OpenVPN kitapları, yavaş olabilir |
| **ProtonVPN** | ✅ Kısmen | Ücretsiz plan mevcut |
| **Hotspot Shield** | ❌ | Hızlı, ücretli |
| **NordVPN** | ❌ | Popüler ücretli servis |

## Önemli Uyarılar

> **%100 anonimlik yoktur.** Devletler VPN sunucu sahipleriyle iletişime geçerek gerçek IP adreslerini elde edebilir. VPN, yasa dışı faaliyetler için "görünmez" kılmaz.

> VPN kullanmak kurs boyunca sadece [[tor-browser|Tor Browser]] indirirken gereklidir. Diğer derslerde VPN'e ihtiyaç yoktur.

## İlgili Sayfalar

- [[dns]] — VPN ile birlikte değiştirilmesi önerilen servis
- [[anonimlik]] — VPN'in sağladığı gizlilik düzeyi
- [[ip-adresi]] — VPN'in gizlediği bilgi
- [[tor-browser]] — VPN ile birlikte kullanılabilen araç
- [[dark-web]] — VPN'in erişim kolaylaştırdığı alan
- [[kali-linux]] — VPN'in uygulandığı ortam
