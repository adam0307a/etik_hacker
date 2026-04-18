---
baslik: "Dirb (Dizin Tarayıcı)"
etiketler: [arac, dirb, web-hacking, brute-force, fuzzing]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [165 Robots.txt]
---

# Dirb

**Dirb**, web sitelerindeki hiçbir menüde veya linkte referans gösterilmeyen, bu sebeple normal Google / Arama motorları tarafından ulaşılamayan *gizli klasörleri ve dosyaları* bulmak için kullanılan bir web fuzzer (brute-force) aracıdır.

## Çalışma Mantığı ve Tespiti

Birçok yönetici, güvenlik zafiyeti sanarak şifrelerini veya yönetim panel yapılandırmalarını (Örn: `admin.php`, `/backups`, `/passwords.txt`) "Kimse URL'sini bilmediği sürece bulamaz" mantığıyla sunucuda saklar (Security through obscurity).

Dirb, elindeki kocaman bir kelime listesini (Wordlist) sırayla URL'nin sonuna ekleyip sunucuya ateşler (`hedef.com/admin`, `hedef.com/login` vs.).
- Döndürülen cevap **404 Not Found** ise pas geçer.
- Döndürülen cevap **200 OK** veya izin verilmeyen bir yönlendirme ise, *"Burada gizli bir klasör buldum!"* diye saldırgana sonuç döndürür.

Bunun haricinde her sitede standart bulunan ve yöneticilerin "Google buralara girmesin" diye direktif bıraktığı masum `robots.txt` dosyası da Dirb ile çekilerek, bizzat saklanmak istenen dosyaların adresleri öğrenilebilir.

## İlgili Sayfalar
- [[bilgi-toplama]] — Dirb bu sürecin aktif dinleme fuzzer'ıdır ve site loglarında bir sürü 404 hatası bırakarak çok ses çıkarır.
