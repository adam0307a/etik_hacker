---
baslik: "SQL (Structured Query Language)"
etiketler: [kavram, sql, veritabani, kodlama]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 4
ilgili_kaynaklar: [178 Veritabanı ve SQL.txt, 179 Veritabanı Yapısı.txt, 180 Veritabanına Yeni Değer Eklemek.txt, 181 Değerleri Silmek ve Güncellemek.txt]
---

# SQL (Yapılandırılmış Sorgu Dili)

**SQL**, modern uygulamaların arka planındaki veritabanlarıyla iletişim kurmak, onlara veri eklemek, güncellemek ve veri okumak için kullanılan endüstri standardı bir veritabanı sorgu dilidir.

Siber güvenliğin özellikle [[sql-enjeksiyonu]] tarafını anlayabilmek ve arka planda hatanın neden oluştuğunu kavrayabilmek adına hackerların bilmesi gereken temel bir kavramdır.

## Veritabanı Yapısı Mantığı
Bir veritabanını (Örn: MySQL) dev bir Excel Dosyası (Database) olarak düşünebiliriz.
- **Tablolar (Tables):** O dosyanın içindeki çalışma sayfalarıdır (Kullanıcılar Sayfası, Sepettekiler Sayfası vs.)
- **Sütun/Satırlar (Columns/Rows):** Her değişkenin (ID, Name vb.) barındırıldığı veri silsilesidir. 

## Temel SQL Operasyonları (CRUD)

- **Okumak (SELECT):** `SELECT * FROM tabloAdi WHERE isim='Admin'`
*(İsmi admin olan satırın verilerini getir)*
- **Ekleme (INSERT):** `INSERT INTO tabloAdi (id, isim) VALUES (20, 'James')` 
*(1. ve 2. sütunlarına o verileri ekle)*
- **Silmek (DELETE):** `DELETE FROM tabloAdi WHERE isim='Ahmet'`
*(Ahmet adında olan verilerin tüm kaydını yok et)*
- **Güncelleme (UPDATE):** `UPDATE tabloAdi SET id=90 WHERE isim='Ahmet'`
*(Ahmet'i bul ve onun ID rakamını 90 yap)*

Yazılımcılar bu dildeki hataları veya kaçış karakterlerini (Tırnak vb.) ön görmedikleri için `WHERE isim=' ` girdisini son kullanıcıya tamamen bıraktıklarında güvenlik büyük ölçüde delinir.
