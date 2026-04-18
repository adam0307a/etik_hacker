---
baslik: "Dosya Barındırma Açığı (LFI)"
etiketler: [kavram, lfi, dosya-barindirma, web-hacking, dizin-gecisi]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [171 Dosya Barındırma Açıkları.txt]
---

# Dosya Barındırma Açığı (Local File Inclusion / LFI)

Web sitelerinin, kendi iç sayfalarını gösterirken kullandıkları yönlendirme modüllerinin dinamik değerlerini dışarıya (URL üzerinde) açık etmesi sonucu, saldırganların URL'yi manipüle ederek sunucudaki yasaklı kritik konfigürasyon dosyalarını tarayıcı üzerinden açabilmesi zafiyetidir.

## Sömürülme Mantığı

Eğer bir sitede adres çubuğu `hedef.com/index.php?page=iletisim.php` şeklinde bir sorguya giriyorsa, sunucu gidip arka taraftaki dizinlerden `iletisim.php`yi okur ve ekrana basar.

LFI açığı tam olarak bu zayıf doğrulama sisteminde belirir. Saldırgan `iletisim.php` kısmını sildikten sonra Dizin Geçişi (Directory Traversal `../`) teknikleriyle adres çubuğunu şöyle manipüle eder:
`hedef.com/index.php?page=../../../../etc/passwd`

Eğer yeterli koruma yoksa web sunucu istenileni yapar; adım adım sunucunun kalbine gider (linux `var/www/` dizininden çıkıp ana diske ulaşır) ve sistemdeki tüm yönetici hesap ve parolalarının saklandığı `/etc/passwd` belgesini aynen web sitesindeymiş gibi tarayıcı ortasında gösterir.
Yasakların bu tarz aşılmasına LFI saldırısı denir.

## İlgili Sayfalar
- [[bilgi-toplama]] — Bu metot en sık hedefin şifreleri okumak için pasif bilgi toplama stratejisinde kullanılır.
