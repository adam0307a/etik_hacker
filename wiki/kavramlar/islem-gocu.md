---
baslik: "İşlem Göçü (Process Migration)"
etiketler: [kavram, post-exploitation, islem-gocu, savunma-atlatma, meterpreter]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [149 İşlem Göçü.txt]
---

# İşlem Göçü (Process Migration)

Siber saldırılarda, hedefe indirilen ve bir miktar sömürü süreci barındıran zararlı çalıştırılabilir kod bloğunun (Örn: `virüs.exe`), Görev Yöneticisi'nde (Task Manager) çalışıyor görünerek kurbanı şüphelendirmemesi adına; hafızadaki zararlı kodların kopyalanıp mevcut masum bir uygulamanın (Process) alanına sızmasına **İşlem Göçü (Process Migration)** denir.

## Uygulanma Mantığı ve Gücü

Hedef makinede terminalde `ps` yazdığınızda sistemde koşan tüm uygulamaları ID'si ile birlikte görürsünüz (Örn. `explorer.exe - ID: 2824`).
Saldırganlar, kendi açtıkları Meterpreter komutundan `migrate 2824` kodunu yazarlar. Sistem zararlının bağlamını tamamen orijinal `explorer.exe`nin RAM bloklarına kopyalayarak taşır ve bizim zararlımız artık "Windows Gezgini" içindeymiş gibi arka planda görünmez bir şekilde işlemlerini yürütmeye (Ekran dinleme, dosya sömürüsü) devam eder.

Kullanıcı "bilgisayarım kasıyor" diye Görev Yöneticisi'ne baksa bile her zaman olması gereken servisleri görecektir. Ayrıca bu göç işlemleri, bazı durumlarda yetki yükseltme (Privilege Escalation) için üst düzey programların (`services.exe`) içerisine gömülerek de yapılır.

## İlgili Sayfalar
- [[post-exploitation]] — Kendini gizleme ve genişleme metodu.
- [[meterpreter]] — İşlem göçü yapabilme teknolojisine sahip en modüler platform.
