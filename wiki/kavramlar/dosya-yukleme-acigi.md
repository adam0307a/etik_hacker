---
baslik: "Dosya Yükleme Açığı (File Upload)"
etiketler: [kavram, dosya-yukleme-acigi, file-upload, weevely, backdoor]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [170 Dosya Yükleme Açıkları.txt]
---

# Dosya Yükleme Açıkları (File Upload Vulnerabilities)

Web sitelerinde bulunan fotoğraf yükleme (Profil avatarı vs.) ya da döküman ekleme formlarının, kullanıcının yüklemeye çalıştığı dosyayı güvenlik süzgecinden (Örn: Uzantı `.jpeg` olmak zorunda filtresi) doğru ayıklayamaması sebebiyle sunucuya doğrudan "Çalıştırılabilir zararlı yazılım" barındırılmasına yol açan web ataklarıdır.

## Hedef ve Uygulama

Saldırganlar, site sadece "Görsel" beklerken, oluşturdukları özel bir `.php` (veya sunucu yapısına göre .asp/.exe) dosyasını foruma yüklerler. Eğer zafiyet varsa site bu dosyayı kabul edip, sunucunun bir kenarındaki varlık (uploads) klasörüne bırakır.
Saldırgan kendi yüklediği dosyanın o klasördeki `hedef.com/uploads/zararli.php` adresini tarayıcıda çağırır. O uzantı açıldığında içindeki kod doğrudan sunucu tarafından derlenip çalışacağı için sistemde aniden bir arka kapı veya [[reverse-shell]] oluşur.

*Profesyonel Hackerlar: Görsel uzantı isteyen basit güvenlikli formlara `.php` yerine `.phtml`, `.php5` ya da `zararli.php.jpg` yükleyerek yükleme yasağını Bypass (Atlatma) ederler.*

## İlgili Sayfalar
- [[weevely]] — Yüklenecek olan PHP backdoor dosyalarının mimarisini birkaç saniyede şifreli şekilde üreten komut framework'ü.
