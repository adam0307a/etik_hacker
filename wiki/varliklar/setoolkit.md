---
baslik: "SEToolkit (Social Engineering Toolkit)"
etiketler: [arac, setoolkit, python, phising, oltalama, sahtekarlik]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 4
ilgili_kaynaklar: [143 Setoolkit Nedir.txt, 144 Setoolkit Modülleri.txt, 145 Hacker'lar Gmail Hesaplarını Nasıl Ele Geçiriyor.txt, 146 Fake Email Nasıl Yolluyorlar.txt]
---

# SEToolkit (Social Engineering Toolkit)

Kali Linux üzerinde ön yüklü olarak gelen (veya Github'dan çekilebilen), temeli açık kaynaklı ve Python tabanlı sosyal mühendislik senaryoları simüle eden gelişmiş bir komut satırı aracıdır.

Siber suçluların ve Penetrasyon test uzmanlarının en sık yararlandığı; sahte sosyal medya klonları üretme (Web Site Attack Vectors -> Credential Harvester) ya da ikna edici ve virüslü PDF belgeleri göndererek (Spear Phishing Attacks) kurbanı kandırma noktasında devasa bir menü bütünü sunar.

## Temel Kapasiteleri

- **Site Klonlama (Credential Harvester):** Orijinal (Örn: Twitter, Google) giriş sayfalarının görünüm kodlarını saniyeler içinde çekip, kurban adı/parola kısımlarını manipüle ederek Kali Linux üzerinde bir sunucu yayınlar. Gelişmiş saldırganlar buraya [[tunneling]] yardımıyla dünyadan kullanıcıları sivilmiş gibi bağlarlar.
- **Spear Phishing (Zıpkın Oltalama):** Standart `sendmail` SMTP istemcileri kurarak sahte bir gönderen kimlikli (`admin@facebook.com`) inandırıcı e-postalar hazırlar.
- **Payloader'lar:** İçinde MSFVenom entegrasyonu mevcuttur; e-postaların veya sahte güncellemelerin içine zararlı gömebilir.

**Analiz Notu:** Yıllar geçtikçe bulut tabanlı modern E-posta filtreleri (Gmail, Outlook vs.) bu tarz sahte "sendmail" headerlarına kolayca takılıp bunları SPAM'e düşürdüğü için araca olan güven azalmıştır. Ancak hala şirket iç ağlarında testler için ideal bir platformdur.

## İlgili Sayfalar
- [[oltalama]] — Oltalama simülasyonlarının en klasikleşmiş yaratıcısı.
- [[sosyal-muhendislik]] — Her şeyden önce yazılımın temel motivasyonudur.
