---
baslik: "No IP (Dinamik DNS Servisi)"
etiketler: [arac, no-ip, ddns, domain, dns, phishing]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [140 No IP Nedir.txt]
---

# No IP

**No IP**, siber güvenlikte "Dinamik IP" problemlerini çözmek ve rastgele sayısal IP dizilimlerini inandırıcı sahte birer alan adına (Domain name) bağlamak için kullanılan ücretsiz bir DDNS (Dinamik DNS) servisidir.

## Genel IT Kullanımı vs Hacker Kullanımı

**Normal (IT) Kullanım Amacı:** 
Evdeki bir bilgisayar (Kamera, Web sunucu) kapatılıp açıldığında Telekom şirketi tarafından yeni bir IP alır (Dinamik IP). "No IP" arka planda bir servis olarak çalışarak "Artık IP adresim budur" diye ana sunucuya sürekli ping atar. Böylece IP sürekli değişse de sistem sabit bir statik alan adına (Örn: `evim.ddns.net`) bağlı kalır.

**Siber Güvenlikteki Amacı (Oltalama & C&C):**
Hackerların oluşturduğu [[oltalama]] sahte siteleri, sunuculara yüklendiğinde `134.209.205.177` gibi tamamen şüpheli IP adreslerinden yayın yapar. Kurbanların bu IP'ye tıklayıp "Bedava oyun", "Hesap kurtarma sayfası" gibi senaryolara inanma ihtimali yoktur.
- Saldırgan, *No IP* servisine kaydolup o IP adesrini `free2048game.ddns.net` gibi okunaklı ve ikna edici karakterlere sahip bir DNS ismine (Hostname) şifreler.

## İlgili Sayfalar
- [[dns]] — No IP'nin dayandığı Alan adı isim altyapısı.
- [[oltalama]] — Oltalama kurbanlarında en önemli adım URL (Bağlantı) kısmındaki inandırıcılıktır.
