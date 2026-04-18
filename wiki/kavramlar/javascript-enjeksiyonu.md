---
baslik: "JavaScript Enjeksiyonu"
etiketler: [kavram, javascript, mitm, web-hacking, beef, bettercap]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [118 JS Enjeksiyonu.txt, 117 Hedefi Oltaya Takmak.txt]
---

# JavaScript Enjeksiyonu (JS Injection)

Siber güvenlikte, hedefin normalde güvendiği ve girdiği bir web sitesinin (gerçek bir haber sitesi, blog vb.) kaynak koduna havadan, araya girerek veya doğrudan sunucu üstünden saldırganın kendi hazırladığı zararlı betikleri (JavaScript kodları) yerleştirme işlemi **JavaScript Enjeksiyonu** olarak adlandırılmaktadır.

Bu işlem en çok **Ortadaki Adam Saldırıları (MITM)** ağ topolojilerinde pratik olarak koşturulur. (Çünkü HTTP trafiğini havada editlemek en basiti). 

## Ağ Formatında JS Enjeksiyonu
Saldırgan (Örn: Kafe wifi'sinde), kurbanın tüm ağ trafiğini kendi üzerinden geçirir (ARP Spoofing vb.). Kurban HTTP protokollü (Şifrelenmemiş) `orneksite.com` adresini açarken, giden HTML dokümanı daha tarayıcıya yansımadan saldırgan araya bir `<script>` ekler. Kurban bunu ruhu bile duymadan tarayıcısında çalıştırır.

Bu tarz saldırılarda kullanılan sömürü çerçeveleri şunlardır:
1. [[bettercap]]: (Bettercap Caplet scriptleri kullanılarak otomatik enjeksiyon yapılır).
2. Man-in-the-Middle Framework (MITMf)

## JS Enjeksiyonunun Amacı ve Gücü
- Browser'da pop-up ve uyarılar göstermek (Örn. `alert('Hacklendiniz');` komutu atmak).
- Keylogger mantığı ile HTML formlarında basılan her bir tuşu dinlemek ve dış sunucuya yollamak.
- Kullanıcıyı arka planda (hijacking) başka zararlı bir web sayfasına gizlice bağlamak.
- [[beef|BeEF Framework]] kancasını (hook.js) sisteme entegre edip tam kontrol sağlamak. 

*Not: Modern siber güvenlik savunmalarında (Örn: HTTPS, SSL şifrelemeleri ve HSTS politikaları) internet kodları şifrelendiği için Ortadaki Adam saldırılarının havadan (Ağ üstünden) düz metin olan trafik gibi JavaScript enjekte etmesi ciddi ölçüde zorlaşmış ve engellenmiştir.*

## İlgili Sayfalar
- [[beef]] — JS enjeksiyonunun arkasından hedefe saplanan sömürü modülü.
- [[bettercap]] — Bu enjeksiyonu pratikleştiren AĞ aracı.
