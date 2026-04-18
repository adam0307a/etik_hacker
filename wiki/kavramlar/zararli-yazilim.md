---
baslik: "Zararlı Yazılım (Malware) Türleri"
etiketler: [kavram, malware, zararli-yazilim, virus, trojan, backdoor]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 4
ilgili_kaynaklar: [101 Antivirüse Yakalanmama Teknikleri.txt, 107 Zararlı Yazılım Türleri.txt, 110 Görsel ve Backdoor Birleştirmek.txt, 111 Trojan Denemesi.txt]
---

# Zararlı Yazılım (Malware) Türleri

Bilgisayarlara veya ağlara sızmak, zarar vermek veya bilgi sızdırmak amacıyla oluşturulan tüm kötü amaçlı kodlara geniş haliyle **Malware (Zararlı Yazılım)** denir. Antivirüs yazılımları bu tehditleri veritabanlarındaki "imzalarla" veya şüpheli "davranış analizleri" ile tespit etmeye çalışır.

Siber güvenlik terminolojisinde sıklıkla karşılaşılan zararlı yazılım alt türleri şunlardır:

## 1. Ransomware (Fidye Yazılımı)
Sisteme bulaştığında kullanıcının en kritik dosyalarını (resim, doküman vb.) şifreler (kriptolar) ve ulaşılamaz hale getirir. Parolanın veya deşifre anahtarının alınabilmesi için kullanıcıdan Bitcoin/Kripto ile fidye talep edilir.

## 2. Spyware (Casus Yazılım)
Sistemde gizlice çalışır ve donanımsal kaynakları bozmaz. Temel amacı hedefin eylemlerini (kameradan, mikrofondan, basılan tuşlardan - keylogger) takip edip saldırgana düzenli bir şekilde yollamaktır.

## 3. Adware (Reklam Zararlısı)
Kullanıcının isteği dışında saldırganın çıkarı doğrultusunda agresif pop-up reklamlar, tarayıcı pencere yönlendirmeleri vb. göstererek hedefe rahatsızlık veren ama genelde yıkıcı olmayan virüslerdir.

## 4. Worm (Solucan)
Bir kez ağa veya siteme girdiğinde kendini kopyalayarak **kullanıcı etkileşimine gerek duymadan** bağımsız bir şekilde ağ içindeki diğer zafiyetli makinelere yayılabilen yazılımlardır. Geleneksel "Virüslerden" farkı budur (Virüslerin çalışması ve yayılması için insana/tetikleyiciye ihtiyacı vardır).

## 5. Botnet (Zombi Ağı)
Saldırganın tek bir sunucu üzerinden (C&C Server) uzaktan haberleşerek yönetebildiği devasa "enfekte edilmiş cihazlar (zombiler)" ağıdır. Zamanı geldiğinde hep birlikte ortak bir hedefe DDoS vb. saldırı düzenlemek için bekletilirler.

## 6. Backdoor (Arka Kapı)
Hedef makinede genellikle gizli bir dinleme noktası (port) açarak veya dışarıya (saldırganın sunucusuna) köprü oluşturarak istendiği an sızmak için sistemin arkasında açık bir kapı bırakan yazılımlardır. Metasploit bileşenleri ile yaygın olarak üretilir (Örn: Reverse TCP bağlantıları).

## 7. Trojan (Truva Atı)
Kendini sosyal mühendislik yöntemleriyle (sahte PDF, sahte JPEG, crackli lisanslı yazılım vb.) masum bir araç gibi gösteren fakat çalıştırıldığında içinden çıkan/inen zararlı (ör. Backdoor) ile arka planda sistemi ele geçiren sinsi yazılımlardır.

## Antivirüslere Yakalanmamak (FUD)

- **FUD (Fully Undetectable):** Geleneksel güvenlik duvarı veya antivirüs ürünlerini tamamen atlatabilen virüslere denir.
- Kodların şifrelenmesi (Crypting), karıştırılması (Obfuscation), parça parça çağrılması (Stageless/Staged ayrımı) virüsleri antivirüslerden koruyan taktiklerdir. (Bkz. [[thefatrat]])
- AntiScan.me gibi no-distribute zararlı tespit sitelerinde yazılımlar test edilir. (Virustotal'e yüklenen dosyalar veritabanına kaydedileceği için doğrudan ihbar niteliği taşır).

## İlgili Sayfalar

- [[sosyal-muhendislik]] — Truva atları, kurbana yedirilmek için sosyal mühendisliğe ihtiyaç duyar.
- [[thefatrat]] — Backdoor oluşturan popüler araç.
