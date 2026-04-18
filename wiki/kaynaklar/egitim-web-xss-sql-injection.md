---
baslik: "Eğitim: Web Zafiyetleri — XSS & SQL Injection (Kaynak Özeti)"
etiketler: [kaynak, web-hacking, xss, sql-injection, sqli, sqlmap, zap]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: [172 XSS Giriş.txt, 173 XSS Nedir.txt, 174 URL ile XSS.txt, 175 Kayıtlı XSS.txt, 176 XSS İle Gerçek Hacking Deneyimi.txt, 177 XSS'den Nasıl Korunurum.txt, 178 Veritabanı ve SQL.txt, 179 Veritabanı Yapısı.txt, 180 Veritabanına Yeni Değer Eklemek.txt, 181 Değerleri Silmek ve Güncellemek.txt, 182 Filtreleme.txt, 184 SQL Enjeksiyon Giriş.txt, 185 Metasploitable İçindeki Veritabanları.txt, 186 Mutillidae Veritabanı.txt, 187 Açıkları Aramak.txt, 188 SQL Enjeksiyon Post Metodu.txt, 189 SQL Enjeksiyon Get Metodu.txt, 190 Veritabanındaki Tüm Verileri Çalmak.txt, 191 Veritabanı İsmini Öğrenmek.txt, 192 Daha Derinlere İnmek.txt, 193 Herşeyi Ele Geçirmek.txt, 194 Pentesting Araçlar Giriş.txt, 195 Sqlmap.txt, 196 Zap.txt, 197 Zap Analizi.txt]
---

# Eğitim: Web Zafiyetleri — XSS & SQL Injection

> **Kaynak dosyalar:** Ders 172–197 (25 dosya)
> **İşlenme tarihi:** 2026-04-08

## Özet

Bu eğitim bloğu, OWASP Top 10 listesinin zirvesinde yer alan iki büyük web zafiyetine (XSS ve SQL Injection) odaklanmıştır. Eğitim, önce zafiyetin teorik arka planını (SQL tabloları, veritabanı sorguları, JavaScript'in tarayıcıdaki rolü) anlatmış, ardından manuel Bypass (Atlatma) taktikleri uygulamış ve finalde de endüstri standardı araçlar olan `SQLMap` ve `OWASP ZAP` ile bu işlemlerin nasıl otomatikleştirilebileceğini göstermiştir.

## Temel Çıkarımlar

1. **Önce Teori ([[sql]]):** Bir veritabanının `SELECT`, `INSERT`, `UPDATE`, `DELETE` komutlarıyla nasıl davrandığı, `WHERE` veya `LIKE` ile verilerin nasıl süzüldüğü test edilmiştir.
2. **[[xss]] (Cross Site Scripting):** Hedef sitenin arka plan kodlarına değil, doğrudan **Siteyi ziyaret eden kullanıcıların tarayıcısına** zararlı JavaScript kodu sokma zafiyetidir. Reflected (Yansıyan - sadece linke tıklayanı ezer) ve Stored (Kalıcı - sayfaya giren herkesi ezer) türleri incelenmiş, XSS üzerinden kurbanlar [[beef]] paneline bağlanmıştır.
3. **[[sql-enjeksiyonu]] (SQLi):** Web sitesindeki formlara (Username, Password vb.) veya URL parametrelerine `' AND 1=1 #` gibi zehirli karakterler sokarak veritabanına "Parola yanlış olsa bile 1=1 kuralıyla beni içeri al" demektir. Eğitimde veritabanı adı, tablolar (`INFORMATION_SCHEMA`) ve içindeki kredi kartı detayları terminal üzerinden `UNION SELECT` parametreleriyle manuel olarak çıkartılmıştır. 
4. **Otomasyon ve Güvenlik Taramaları:** Hackerların yüzlerce sayfa tabloyu elleriyle çekmek yerine kullandığı [[sqlmap]] ve tüm yapıyı fuzzer yetkisiyle komple tarayıp raporlayan [[owasp-zap]] (Zed Attack Proxy) ile modern sızma testi (Pentest) pratikleri tamamlanmıştır.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- **Kavramlar:** [[xss]], [[sql-enjeksiyonu]], [[sql]]
- **Varlıklar:** [[sqlmap]], [[owasp-zap]]
