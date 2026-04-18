---
baslik: "SQL Enjeksiyonu (SQLi)"
etiketler: [kavram, sql-injection, sqli, veritabani-acigi, sqlmap, sql]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 5
ilgili_kaynaklar: [184 SQL Enjeksiyon Giriş.txt, 187 Açıkları Aramak.txt, 188 SQL Enjeksiyon Post Metodu.txt, 192 Daha Derinlere İnmek.txt, 193 Herşeyi Ele Geçirmek.txt]
---

# SQL Enjeksiyonu (SQL Injection - SQLi)

**SQL Enjeksiyonu**, kullanıcıdan gelen girdi verileriyle arkadaki veritabanını konuştururken uygulamanın verileri güvenlik duvarından süzmemesinden ortaya çıkan zafiyettir. Girdi alanına veri yerine doğrudan veritabanının anlayacağı [[sql]] mantıksal komutları (`OR`, `AND`, `UNION SELECT`) enjekte edilir.

Amaç: Parolaları atlamak, yetki yükseltmek veya sunucudaki tüm gizli veri tabanı tablolarını okuyup indirmektir.

## Temel Sömürü Aşamaları ve Mantığı

Sistem şu kodu kullanarak oturumu açmayı planlar:
`SELECT * FROM users WHERE user='[GİRDİ]' AND pass='[GİRDİ]'`

### Parolasız Giriş (Authentication Bypass)
Saldırgan Parola alanına `' OR 1=1 #` yazar. (Tırnak açık olan sorguyu kapatır, OR ile şart ekler, # ile geri kalan gerçek şifre sorgusunu iptal eder - yorum satırına çevirir).
Sorgu şuna döner:
`SELECT * FROM users WHERE user='admin' AND pass='' OR 1=1`
Sistem bakar parolayı bilmez ama "1 eşittir 1" mantıksal ifadesi her zaman `TRUE` (doğru) döndürdüğü için kilit kırılır ve sistemi saldırgana açar. URL üzerinden de URL-Encoded edilerek (Örn: `#` işareti `%23` olarak) aktarılabilir.

### Verileri Çekmek (Union Tabanlı SQLi)
Eğer saldırgan sisteme giriş yaptıysa ama tüm tabloları görmek istiyorsa `ORDER BY 3` gibi süzgeçlerle arka planda kaç adet sütun ekranda dönebiliyor (yansıyor) diye deneme yanılma yapar. 
Ardından boşluk bulduğu aralıklara `UNION SELECT 1,2,database(),4,version() #` yazar. Uygulama kendi kullanıcı adını ve hemen yanında o an kullanılan veritabanının adını ekrana basar.

### Deep Recon (Derin Keşif)
Saldırgan veritabanı adını (Örn: `OWASP_10`) ve MySQL varsayılan tablolarını kullanarak (`information_schema.tables`) sitedeki gizli diğer tabloların kodlarına da ulaşır. Kredi kartları, e-postalar vesaire tamamen tek bir web formu zafiyetiyle çalınabilir.

## İlgili Araçlar
- [[sqlmap]] — Saatler süren veritabanı keşfini dakikalara indiren ve tüm Payloadları (otomatik SQL iğnelerini) denetleyen araçtır.
- [[owasp-zap]] — Güvenli olmayan linkleri yakalayarak otomatik SQLi var mı tespit edebilen web denetimcisi.
