---
baslik: "Weevely (PHP Backdoor Üreteci)"
etiketler: [arac, php, weevely, backdoor, dosya-yukleme-acigi]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [170 Dosya Yükleme Açıkları.txt]
---

# Weevely

**Weevely**, hackerların ve penetrasyon test uzmanlarının bir web sunucusuna (Özellikle [[dosya-yukleme-acigi]] aracılığıyla) koyacakları küçük ve gizli yapılı `.php` arka kapılarını (Web Shell) hızla oluşturmak ve yönetmek üzere kullandıkları komut satırı programıdır.

Metasploit'teki kocaman .exe tabanlı payloadlara (`msfvenom`) kıyasla Weevely, sadece web sitelerini sömürmek ve minimal kalmak için tasarlanmıştır.

## İş Akışı
1. Üretim: Saldırgan öncelikle `weevely generate parola123 benimKapi.php` diyerek bir ters bağlantı sayfası yaratır. Weevely, Antivirüs algılamaması için (FUD) dosyanın içindeki php kodunu oldukça karmaşık ve obfuscated bir karakter yığınına çevirir.
2. Yükleme: Oluşan `benimKapi.php` zafiyet taşıyan siteye yüklenir.
3. Kontrol: Saldırgan tekrar terminalden `weevely site.com/uploads/benimKapi.php parola123` bağlantısına gider. Karşısına anında hedef bilgisayarın web root dosyalarının olduğu terminal yetkisi düşer. (Reverse Shell elde edilmiş olur).

## İlgili Sayfalar
- [[dosya-yukleme-acigi]] — Weevely üretimi dosyaların asıl hedefe ulaştırılma metodu.
- [[reverse-shell]] — Bu PHP yazılımlarının hedeflenen amacıdır.
