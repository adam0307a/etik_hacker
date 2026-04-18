---
baslik: "Eğitim: BeEF Framework & Web Sömürü Temelleri (Kaynak Özeti)"
etiketler: [kaynak, beef, phishing, oltalama, javascript-enjeksiyonu, sosyal-medya]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: [114 Beef Giriş.txt, 115 Beef Nedir.txt, 116 Beef Kali Linux'te Hazır Yüklü Değilse.txt, 117 Hedefi Oltaya Takmak.txt, 118 JS Enjeksiyonu.txt, 119 Ekran Görüntülerini Almak.txt, 120 Hacker'lar Facebook Şifrelerini Nasıl Çalar.txt, 121 Backdoor İletme Yöntemi.txt, 122 Kendimizi Nasıl Koruruz.txt, 123 Sosyal Medya Giriş.txt, 124 Instagram Oltalama Saldırıları Nasıl Çalışır.txt, 125 Discord Webhook Bağlantıları.txt, 126 Canlıya Almak ve Kendimizi Koruma.txt]
---

# Eğitim: BeEF Framework & Web Sömürü Temelleri

> **Kaynak dosyalar:** Ders 114–126 (13 dosya)
> **İşlenme tarihi:** 2026-04-08

## Özet

Bu bölüm, ağ üzerindeki hedeflerin web tarayıcılarını (browser) nasıl istismar edebileceğimizi ve ele geçirebileceğimizi anlatan [[beef|BeEF (Browser Exploitation Framework)]] aracıyla başlamaktadır. Ayrıca sosyal medya hesaplarının, özel webhook'lar ve sahte giriş (login) ekranlarıyla nasıl kurbanlara "oltalandığı" ([[oltalama|Phishing]]) ve bu tarz saldırılardan korunmak için nelere dikkat edilmesi gerektiği (Örn: [[iki-faktorlu-dogrulama]]) detaylandırılmıştır.

## Temel Çıkarımlar

1. **BeEF (Browser Exploitation Framework):** Kurbanın tarayıcısında (Chrome, Firefox vb.) özel bir JavaScript (hook.js) çalıştırarak sistemi geçici ve bazen kalıcı olarak kontrol etmeyi sağlar.
2. **Hooking (Oltaya Takmak):** BeEF, kurbanı istismar edebilmesi için öncelikle kurbanın zararlı JavaScript kodunun bulunduğu hedefe girmesini bekler. Ağ içinde aynı kod, **Ortadaki Adam (MITM)** saldırılarında [[bettercap]] veya benzeri araçlarla HTTP sitelerinde havadan enjekte edilebilir ([[javascript-enjeksiyonu]]).
3. **BeEF Yetenekleri:** BeEF üzerinden karşı tarafın ekran görüntüsü (screenshot) alınabilir, sahte sosyal medya (Facebook, YouTube) giriş ekranı çıkarılarak parolalar çalınabilir (Pretty Theft modülü) veya sahte bir "Eklenti yüklemeniz gerekiyor" pop-up'ı (Fake Notification Bar) gösterilerek arka planda gerçek bir arka kapı ([[zararli-yazilim|Backdoor]]) sisteme sızdırılabilir.
4. **Oltalama (Phishing) Mekanizması:** Sosyal medya hesap hırsızlığı çoğu zaman "Bedava Mavi Tık", "Hesap Doğrulama" gibi sahte e-postalarla veya reklamlarla (Sosyal Mühendislik) kandırılan kurbanların, gerçeğiyle aynı görünen sahte sitelere parola girmesiyle sağlanır.
5. **Veri Toplama (Webhook):** Hackerlar çoğu zaman çaldıkları bu kullanıcı adı ve parolalarını kendi veritabanlarına kaydetmek yerine [[webhook]] entegrasyonlarını kullanarak anında kendi Discord / Slack sunucularındaki bir kanala bot/mesaj olarak düşmesini sağlarlar.
6. **Savunma Önlemleri:** 
   - İndirilen dosyaların uzantılarına (`Right-to-Left Override` hilesi olup olmadığına) dikkat edilmeli.
   - Parolalar mutlaka sadece gerçek alan adlarında (`instagram.com`, `facebook.com`) girilmeli.
   - Tüm sosyal ağ ve mail hesaplarında **[[iki-faktorlu-dogrulama|2FA (İki Faktörlü Doğrulama)]]** aktif hale getirilmeli.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- [[beef]] — Varlık sayfası
- [[bettercap]] — Varlık sayfası
- [[oltalama]] — Kavram sayfası
- [[javascript-enjeksiyonu]] — Kavram sayfası
- [[iki-faktorlu-dogrulama]] — Kavram sayfası
