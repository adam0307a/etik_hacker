---
baslik: "Oltalama (Phishing)"
etiketler: [kavram, oltalama, phishing, sosyal-muhendislik, webhook]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 3
ilgili_kaynaklar: [124 Instagram Oltalama Saldırıları Nasıl Çalışır.txt, 125 Discord Webhook Bağlantıları.txt, 126 Canlıya Almak ve Kendimizi Koruma.txt]
---

# Oltalama (Phishing)

Siber dünyada kullanıcıların parola, T.C. kimlik numarası, kredi kartı gibi aşırı hassas verilerini teknolojik altyapıları hackleyerek *değil*, tamamen kişinin safça veya dikkatsizce bir yemi yutmasını sağlayarak avlayan [[sosyal-muhendislik]] tekniğine **Oltalama (Phishing)** denir.

## Saldırı Vektörleri ve Metotları

1. **İkiz Web Siteleri (Sahte Klonlar):**
   Instagram, Twitter, Banka web sayfası gibi dünyaca popüler portalların HTML/CSS birebir kopyası yapılarak saldırganların sunucularında yayımlanır (`free-web-hosting` sitelerinde, `Ngrok` tünellerinde vb). Sahte bir alan adı (domain) tutulur (Örn: `instagram-blue-badge-verify.com`).
   
2. **Tuzağa Düşürme (Yem Atma):**
   - Kurbana resmi logoların kullanıldığı bir e-posta (Email Spoofing) atılır ("*Mavi Tık başvurunuz onaylanmıştır, devam etmek için tıklayın*").
   - Sahte bağlantıları gizlemek için URL Kısaltıcılar (`TinyURL` vb.) kullanılır.

3. **Veri Hırsızlığı:**
   Kullanıcı bu sahte sayfaya saflık/telaş/heves içinde girdiğinde, şifresini yazar ve "Giriş Yap"a tıklar. Sayfadaki JavaScript kodları (JS Enjeksiyonu vb.) yazdığı bu iki anahtar bilgiyi arka tarafta hackerlerin veritabanına yollar. İnandırıcılığı sağlamak adına da saniyeler içerisinde kullanıcıyı gerçek `instagram.com`a yönlendirir ki sistemde geçici bir hata olduğunu zannetsin.

4. **Veri Depolama (Webhook Kullanımı):**
   Toplanılan veriler, maliyetsiz bir altyapı için **Discord Webhook** veya Slack entegrasyonlarına sessiz bir JSON "POST" HTTP talebiyle anında düşürülür. Çoğu hackerın sunucusunda koca bir çalıntı log kanalı vardır.

## Savunma Analizi
- Alan adı her zaman kontrol edilmelidir! (SSL sertifikası olan `https` dahi %100 güvenlik belirtisi değildir; saldırganlar sahte sitelerine ücretsiz şifreleme de alırlar. Asıl nokta URL çubuğunda birebir "instagram.com" yazıp yazmadığıdır).
- Güçlü kurum verileri her zaman [[iki-faktorlu-dogrulama|İki Faktörlü Doğrulama (2FA)]] destekli kullanılmalıdır. 

## İlgili Sayfalar
- [[sosyal-muhendislik]] — Oltalamanın temel insan psikolojisi felsefesi.
- [[stormbreaker]] — Konum / Kamera çalmak için oltalama oluşturan bir sistem.
