---
baslik: "Maltego"
etiketler: [arac, maltego, osint, bilgi-toplama, ag-analizi]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [161 Yeniden Maltego.txt]
---

# Maltego

**Maltego**, siber tehdit istihbaratı ve [[bilgi-toplama]] (OSINT) safhasında, birbirleriyle en ufak teknik veya sosyal yapı bağı (Email, IP, Domain, Sosyal Medya hesabı) bulunan varlıkları çekerek kompleks bir **ilişki ağ haritasına (Zihin Haritası)** çeviren analiz otomasyon yazılımıdır. 

Siber analistler karmaşık text verilerine boğulmak yerine "Bu IP'den çıkan DNS hangisi? Bu e-posta adresinden alınan diğer alan adları neler?" gibi zincirleri (Transforms komutlarıyla) saniyeler içinde şemalaştırırlar.

## Yetenekleri
1. Sadece Domain verilir. Çalıştırıldığında (Transform): 
2. Domain'e bağlı alt domainler, sunucu IP aralıkları belirlenir.
3. Sunucu IP aralığının sahibi olan şirketin kayıtlı e-postası çözümlenir.
4. E-postayı kullanan yöneticinin başka hangi siteleri açtığı ve olası kişisel hesapları çıkartılır.

Çoğunlukla bu devasa harita elde edildikten sonra "En düşük dirençli nokta (Zafiyetli bir alt yapı veya phishing'e kanabilecek dikkatsiz bir çalışan)" seçilerek saldırı oradan başlatılır. (Bkz: [[sosyal-muhendislik]])
