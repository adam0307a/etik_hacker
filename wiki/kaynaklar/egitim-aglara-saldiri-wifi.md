---
baslik: "Eğitim: Ağlara Saldırı & Wi-Fi (Kaynak Özeti)"
etiketler: [kaynak, wifi, ag-saldiri, wep, wpa, monitor-modu, egitim]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: [35 Ağlara Saldırı Giriş_480p.txt, 36 Network Penetration Nedir_480p.txt, 38 Wi-fi Kart Seçimi_480p.txt, 40 Wi-fi Kartı Bağlamak_480p.txt, 41 MAC Adresi Nedir_480p.txt, 42 Monitor ve Managed Modları_480p.txt, 43 Ağ Bilgileri Giriş_480p.txt, 44 Ağları İncelemek_480p.txt, 45 Belli Bir Ağa Özel Bilgi Edinmek.txt, 46 Deauth Saldırısı.txt, 47 Ağlara Saldırmak Giriş.txt, 48 WEP Ayarları.txt, 49 WEP Çalışma Mantığı.txt, 50 WEP Şifrelerini Kırmak.txt, 51 Sahte Yetkilendirme.txt, 52 WPA Nasıl Çalışır.txt, 53 Handshake Yakalamak.txt, 54 WPA Kırmak.txt]
---

# Eğitim: Ağlara Saldırı & Wi-Fi

> **Kaynak dosyalar:** Ders 35–54 (18 dosya)
> **İşlenme tarihi:** 2026-04-08

## Özet

Bu ders grubu, kablosuz ağlara yönelik [[penetrasyon-testi|penetrasyon testini]] kapsar: USB Wi-Fi kart seçimi, [[mac-adresi|MAC adresi]] kavramı, [[monitor-modu|monitor/managed modları]], [[airodump-ng]] ile keşif, [[deauth-saldirisi|deauthentication saldırısı]], [[wep|WEP]] ve [[wpa|WPA/WPA2]] şifreleme algoritmalarının kırılması.

## Temel Çıkarımlar

1. **USB Wi-Fi kart gerekli** — Sanal makinede kablosuz ağ testleri için monitor mod ve paket enjeksiyonu destekleyen bir USB adaptör gerekir.
2. **Chipset önemli:** Atheros AR9271, Ralink RT3070/3572 gibi chipset'ler Kali uyumludur.
3. **MAC adresi (Media Access Control)** — Her ağ cihazının üreticisi tarafından atanan fiziksel adres. `macchanger` veya `ifconfig` ile değiştirilebilir.
4. **Monitor mod vs. Managed mod:** Monitor modda bağlı olmadığınız ağları dinleyebilirsiniz; managed modda internete bağlanırsınız.
5. **Airodump-ng** ile çevredeki tüm ağların BSSID, kanal, şifreleme türü ve bağlı cihazları toplanır.
6. **Deauth saldırısı** (aireplay-ng --deauth) ile cihazlar ağdan düşürülebilir — parola bilmeden yapılabilir.
7. **WEP güvensizdir** — 24-bit IV'ler tekrar eder, Aircrack-ng ile saniyeler içinde kırılır.
8. **WPA/WPA2 daha güvenli** — Handshake yakalanıp wordlist (sözlük) saldırısıyla kırılır. Crunch aracı ile wordlist oluşturulur.
9. **Handshake yakalama:** Aerodump-ng + küçük deauth saldırısı → cihaz tekrar bağlanır → handshake yakalanır.
10. **WPA kırmak garanti değil** — Wordlist'te parola yoksa kırılamaz; güçlü parolalar korunur.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- [[mac-adresi]] — Kavram sayfası
- [[monitor-modu]] — Kavram sayfası
- [[deauth-saldirisi]] — Kavram sayfası
- [[wep]] — Kavram sayfası
- [[wpa]] — Kavram sayfası
- [[aircrack-ng]] — Varlık sayfası (Aircrack-ng suite: airodump, aireplay, aircrack, airmon)
- [[wireshark]] — Varlık sayfası

## İlgili Sayfalar

- [[kali-linux]] — Tüm testlerin yapıldığı işletim sistemi
- [[penetrasyon-testi]] — Bu bölümün kapsamı
- [[ag-tarama]] — Ağ keşfi kavramı
