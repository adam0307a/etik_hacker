---
baslik: "OWASP ZAP (Zed Attack Proxy)"
etiketler: [arac, owasp-zap, zap, scanner, web-hacking, pentest, zafiyet-tarama]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [196 Zap.txt, 197 Zap Analizi.txt]
---

# OWASP ZAP (Zed Attack Proxy)

**OWASP ZAP**, dünyanın en çok kullanılan, tamamen ücretsiz (açık kaynak) ve çok yönlü web uygulama güvenlik zafiyeti tarayıcısıdır. Bir pentesterın, sistemdeki bilindik sorunları (Açık porttan fazlası; açık web zafiyetleri — Örn: [[xss]], [[sql-enjeksiyonu]], [[dosya-barindirma-acigi]]) manuel olarak tek tek denemeden raporlaması için özel olarak tasarlanmıştır.

## İşleyiş Mantığı
Kullanımı esnektir ve iki ana modu bulunur:
1. **Passif Gezinme (Proxy Mode):** Tarayıcı ZAP üzerinden geçirilir. Saldırgan normal bir kullanıcı gibi sitede (düğmelere basa basa) gezinir. ZAP arkada bu giden isteklerin, sunucudan dönen yanıtların ve kalkan formların haritasını (Sitemap) çıkarır.
2. **Aktif Tarama (Active Scan):** Harita çıkartıldıktan ya da doğrudan Target URL girildikten sonra çalışır. ZAP kendi içerisindeki binlerce exploit kalıbını (Payloads) siteye fırlatmaya başlar. Formlara tırnak işareti, `<script>` etiketleri doldurur.

## Çıktı ve Raporlama (Alerts)
Tarama analizini risk ağırlıklarına (High, Medium, Low) göre derecelendirir.
Eğer High statüsünde bir Cross Site Scripting uyarısı verdiyse ZAP; saldırgana *"Ben ilgili forma `alert(1)` vurdum, sunucu bana filtrelemeden geri çevirdi. Buyur bu adresten aynısını sen de test et"* diyerek teknik kanıt ve onarım yönergesi de sunar.
Müşteri (Kurumsal) raporlamalarında grafikli ZAP çıktıları standart kabul edilir.
