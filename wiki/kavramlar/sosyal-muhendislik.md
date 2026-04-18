---
baslik: "Sosyal Mühendislik"
etiketler: [kavram, sosyal-muhendislik, siber-saldiri, osint, insan-psikolojisi]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 5
ilgili_kaynaklar: [103 Sosyal Mühendislik Giriş.txt, 104 Sadece Link ile Cihazlara Ulaşmak.txt, 108 Bilgi Toplama Araçları.txt, 109 Saldırı Stratejisi Oluşturmak.txt, 113 Emailleri Değiştirmek.txt]
---

# Sosyal Mühendislik (Social Engineering)

**Sosyal Mühendislik**, sistemlerin teknik zafiyetlerinden ziyade insan psikolojisini ve güvenlik algısındaki zayıflıkları kullanarak sisteme yetkisiz erişim sağlama sürecidir. 

Siber savunma ne kadar güçlü olursa olsun, zincirin en zayıf halkası genellikle güvenlik farkındalığı olmayan kullanıcılardır.

## İş Akışı ve Strateji

Başarılı bir sosyal mühendislik saldırısı şu aşamalardan geçer:

1. **Bilgi Toplama (Reconnaissance - OSINT):**
   Hedef hakkında (kişi veya kurum) dijital ayak izi toplanır.
   - Hangi etkinliklere katılıyor? Nelerden hoşlanıyor? Hangi hizmetleri kullanıyor?
   - Kullanılan yöntemler: Google dorking, doğrudan sosyal medya incelemesi.
   - Özel Araçlar: `Sherlock` (kullanıcı adına göre hesap tespiti), `Maltego` (bilgilerin haritalanması/bağlantı analizi).

2. **Saldırı Stratejisi & Senaryo Oluşturma:**
   Elde edilen bilgiyle kişiyi tuzağa düşürecek inandırıcı bir bahane veya aciliyet durumu yaratılır.
   - "Udemy'den gelmiş gibi görünen destek e-postası."
   - "Kargo takip formunu acil doldurunuz."

3. **Araç Geliştirme (Silahlandırma):**
   Senaryoya uygun araçlar hazırlanır.
   - Zararlı bir [[zararli-yazilim|truva atı (Trojan)]] oluşturup bir JPEG/PDF içerisine gizlemek.
   - Eğlenceli bir görsel filtresi gibi davranan [[stormbreaker]] linkleri üretmek.

4. **Kandırma (Oltalama - Phishing):**
   Hedefle sahte kimliklerle ("Email Spoofing") iletişim kurulur ve tuzağa düşmesi (dosyayı açması veya linke tıklaması) sağlanır.

## Yaygın Teknikler

- **Oltalama (Phishing):** Genellikle sahte e-postalar aracılığıyla kitleleri hedefler.
- **Hedefli Oltalama (Spear Phishing):** Doğrudan spesifik bir kişi veya kurumu detaylı araştırarak yapılan yüksek profilli oltalama saldırılarıdır.
- **Baiting (Yemleme):** Hedefin merakını veya açgözlülüğünü (Örn: Üzerinde "Maaş Bordroları" yazan yere bırakılmış USB bellek) kullanma.

## Uzantı Değiştirme (Uzantı Manipülasyonu)

Etkili bir sosyal mühendislik saldırısı sırasında dosyalar inandırıcı olmalıdır. Zararlı bir `.exe` dosyası şüphe çeker. 
- Windows ortamında **"Right-to-Left Override" (U+202E)** Unicode karakteri kullanılarak kelimelerin okunuş yönü sağdan sola çevrilebilir.
- Böylece `Trojan_gpj.exe` ismindeki bir dosyanın uzantısı Windows'ta `Trojan_exe.jpg` olarak görünür, böylece hedefin bunu zararsız bir görüntü dosyası sanması sağlanır.

## İlgili Sayfalar

- [[zararli-yazilim]] — Sosyal mühendislikte hedefte çalıştırılmak istenen tehditler.
- [[stormbreaker]] — Sadece bir link kullanılarak yapılan oltalama senaryolarında kullanılan araç.
