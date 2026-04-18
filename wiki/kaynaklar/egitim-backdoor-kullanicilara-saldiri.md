---
baslik: "Backdoor Oluşturma & Kullanıcılara Saldırı"
etiketler: [kaynak, egitim, backdoor, msfvenom, meterpreter, sosyal-muhendislik]
kategori: kaynak
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 6
ilgili_kaynaklar: [95 Kullanıcılara Saldırmak Giriş.txt, 96 Backdoor Nedir.txt, 97 Msfvenom.txt, 98 Backdoor Oluşturmak.txt, 99 Web Sunucusu Çalıştırmak.txt, 100 Ekran Görüntülerini Ele Geçirmek.txt]
---

# Backdoor Oluşturma & Kullanıcılara Saldırı (Ders 95-100)

Bu kaynak grubu, sunucu değil **kullanıcı bilgisayarlarına** yönelik saldırıların temellerini kapsar. [[backdoor]] kavramı, [[msfvenom]] ile payload üretimi ve [[meterpreter]] session yönetimi anlatılır.

## Kapsanan Konular

### Kullanıcılara Saldırmak — Giriş (Ders 95)
- Sunucu saldırıları vs kullanıcı saldırıları farkı
- [[sosyal-muhendislik]] ile kullanıcıyı kandırma ihtiyacı
- Birden fazla alternatif yöntem (ağ içi ve ağ dışı)

### Backdoor Nedir? (Ders 96)
- [[backdoor]] kavramı: EXE dosya → çift tıkla → bağlantı düşer
- RAT (Remote Access Tool) açıklaması
- Araç geçmişi: Veil (artık güncellenmiyor) → [[msfvenom]], [[thefatrat]]
- Platform/Tip/Protokol seçimi

### MSFVenom Detayları (Ders 97)
- `msfvenom --list payloads` — 975+ hazır payload
- Payload isimlendirme: `<platform>/<tip>/<protokol>`
- Meterpreter vs Shell karşılaştırması
- Reverse vs Bind bağlantı farkı
- TCP, UDP, HTTP, HTTPS protokol seçenekleri
- `--list-options` ile configürasyon

### Backdoor Oluşturmak (Ders 98)
- MSFVenom ile .exe oluşturma komutu
- LHOST (saldırgan IP) ve LPORT (port) ayarı
- Format ve output dosya adı belirleme
- İlk denemede çalışmazsa alternatif payload/port deneme

### Web Sunucusu ile Dosya Aktarma (Ders 99)
- Apache2 web sunucusu: `service apache2 start`
- `/var/www/html/` dizinine dosya koyma
- Python HTTP server: `python3 -m http.server 8080`
- Windows'ta Chrome ile indirme ve güvenlik uyarıları
- Windows Defender kapatma (test ortamı)

### Ekran Görüntüsü ve Tam Kontrol (Ders 100)
- [[metasploit]] Multi/Handler ile bağlantı dinleme
- `exploit -j -z` ile arka plan dinleme
- Meterpreter session sonrası yetenekler:
  - `screenshot` — ekran görüntüsü
  - `webcam_snap` — kamera
  - `record_mic` — mikrofon
  - `sysinfo` — sistem bilgisi
  - `ls`, `cd`, `download`, `upload` — dosya operasyonları
- Çalışmazsa alternatif backdoor oluşturma (HTTPS, farklı port)

## Oluşturulan / Güncellenen Sayfalar

- [[backdoor]] — Yeni kavram sayfası
- [[metasploit]] — Yeni varlık sayfası

## İlgili Sayfalar

- [[msfvenom]]
- [[meterpreter]]
- [[thefatrat]]
- [[sosyal-muhendislik]]
- [[zararli-yazilim]]
- [[reverse-shell]]
