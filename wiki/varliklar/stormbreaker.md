---
baslik: "Stormbreaker"
etiketler: [arac, stormbreaker, oltalama, phishing, sosyal-muhendislik, ngrok]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [104 Sadece Link ile Cihazlara Ulaşmak.txt, 106 Kamera Konum ve Mikrofon Ele Geçirmek.txt]
---

# Stormbreaker

**Stormbreaker**, özellikle [[sosyal-muhendislik]] testleri için oluşturulmuş, sadece sahte bir web linki (URL) üzerinden kullanıcının izinler istemesiyle lokasyon (konum), mikrofon ve IP telefonu kamerasına erişmeye yarayan açık kaynaklı bir kimlik avı aracıdır. Zafiyet (malware) dosyası sızdırmadan web yetkilendirmesi hileleriyle çalışır.

Kali Linux'ta çalıştırıldığında lokalde mini bir web-server (admin paneli ve hedefin göreceği arayüz) başlatır.

## Temel Özellikler

1. **Near You Görev Modülü:** "Yakınınızdaki arkadaşları bulun" şablonuyla karşı taraftan coğrafi konum onayı koparmayı (boylam, enlem tespiti) hedefler.
2. **Kamera Görev Modülü:** "Selfie kamerası/Filtre sitesi" şablonuyla karşı taraftan kamera kullanımı ister. Sürekli fotoğraf yakalar ve saldırganın paneline kaydeder.
3. **Mikrofon Modülü:** Açık kaldığı süre boyunca hedef makinenin ses dinlemesini (mikrofon izni varsa) yapıp `.wav` formatında saldırgana aktarır. 

*Not: Ücretsiz [[ngrok]] tünellemelerinde bu linklere tıklandığında "Kötü amaçlı yazılım ihbarı - Bu bir Phishing (oltalama) sayfası olabilir" gibi sistem uyarı ekranları hedef sisteme çıkabilmektedir.*

## Kurulum ve Örnek Çalıştırma

```bash
# Kurulum
git clone https://github.com/ultrasecurity/Storm-Breaker.git
cd Storm-Breaker

# Gerekli bağımlılıkları çalıştır (Python sanal çevre ihtiyacı olabilir)
sudo bash install.sh
python3 -m pip install -r requirements.txt

# Panel başlatma işlemi (Genelde web arabirimi localhost'ta ayağa kalkacaktır)
python3 st.py
```

### Dış Ağa Çıkış ([[ngrok]] ile)
Ağ dışındaki birisine bu aracı yollayabilmek için [[ngrok]] entegrasyonu gereklidir (Stormbreaker bunu otomatik algılayabilir):

```bash
# Ayrı terminal sekmesinde 2525 numaralı porta HTTP tünellemesi:
./ngrok http 2525
```
Ngrok'un sağladığı (örn. `https://1234abcd.ngrok-free.app`) URL, hedef kurbana sosyal mühendislik becerileriyle gönderilmek üzere kopyalanır.

## İlgili Sayfalar
- [[sosyal-muhendislik]] — Bu aracın başarılı olması tamamen senaryonun gücüne bağlıdır.
- [[ngrok]] — Aracı yerel ağın dışındaki internet hedeflerine açmak için kullanılır.
