---
baslik: "XSS (Cross Site Scripting)"
etiketler: [kavram, xss, web-hacking, javascript, jquery, beef]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 5
ilgili_kaynaklar: [173 XSS Nedir.txt, 174 URL ile XSS.txt, 175 Kayıtlı XSS.txt, 176 XSS İle Gerçek Hacking Deneyimi.txt, 177 XSS'den Nasıl Korunurum.txt]
---

# XSS (Cross Site Scripting)

**XSS (Siteler Arası Betik Çalıştırma)**, bir web uygulamasının kullanıcıdan aldığı verileri / girdileri (Yorumlar, Arama çubuğu ifadeleri vs.) yeterince temizlemeden (Sanitize) tarayıcıya geri yansıtmasından doğan bir zafiyettir. 

Saldırganlar, bu zafiyeti kullanarak kurbanın cihazına değil; **kurbanın ziyaret ettiği güvenilir siteye** zararlı JavaScript kodu enjekte ederler. Tarayıcı, sayfayı okurken enjekte edilmiş kodu sitenin masum bir parçası sanarak çalıştırır.

## XSS Türleri

### 1. Reflected XSS (Yansıyan / Yönlendirilmiş)
Zararlı kod (Payload) kalıcı bir veritabanında tutulmaz. Kod, genellikle URL içindeki bir parametreye gömülür (`site.com/?isim=<script>alert("hack")</script>`). 
Bu açığı sömürmek için saldırganın bu zehirli URL bağlantısını çeşitli sosyal mühendislik yollarıyla kurbana **tıklatması** ve hedef web sitesine bağlanmasını sağlaması gerekir.

### 2. Stored XSS (Kalıcı / Kayıtlı)
Saldırı kodu doğrudan uygulamanın **veritabanına** gömülür (Örneğin açık bulunan bir yorumlar kutusuna ya da misafir defterine kodun yazılıp gönderilmesiyle). 
O andan itibaren o sayfayı görüntüleyen **herhangi bir kullanıcının** tarayıcısında bu zararlı betik otomatik çalışır. Çok tehlikelidir ve Reflected versiyonundan daha yıkıcıdır.

## XSS ile Gerçek Dünyada Neler Yapılır?
XSS genelde tehlikesiz `alert(1)` pencereleriyle kanıtlansada gerçek hackerlar bu sayede şunları yapar:
- **Cookie hırsızlığı:** Adminin girdiği session çerezleri alıp saldırgana sessizce yollar (Session Hijacking).
- **Sayfa Yönlendirme:** Siteyi ziyaret edeni bir anda dolandırıcı bir adresi fırlatır.
- **[[beef]] Hook:** Kurbanın tarayıcısını doğrudan BeEF çerçevesine takarak, kendi ağı üzerinden kod manipülasyonu ya da dosya sömürüsü oluşturur.

## Nasıl Korunulur?
- Yazılımcılar tüm inputları (kullanıcı girdilerini) escape etmeli (Örn: `<script>` yazıldığında onu HTML Entity olarak `&lt;script&gt;` formatına çevirmelidir).
- Tarayıcı istemci bazında, güvenilmeyen siteler için (Google Chrome ayarlarından) Javascript derlemesi kapatılabilir veya Tor'da "Yalnızca HTTPS ve Güvenli scriptler" modu açılabilir.
