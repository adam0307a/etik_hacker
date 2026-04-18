---
baslik: "TheFatRat"
etiketler: [arac, thefatrat, malware, trojan, backdoor, fud]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [101 Antivirüse Yakalanmama Teknikleri.txt, 102 FatRat Kullanımı.txt]
---

# TheFatRat

**TheFatRat**, popüler antivirüs motorlarını (Windows Defender vb.) atlatabilmek üzere otomatik olarak karartılmış (obfuscated) veya şifrelenmiş (crypting) FUD (Fully Undetectable) [[zararli-yazilim|backdoor'lar (Arka Kapı)]] oluşturan açık kaynaklı bir siber güvenlik aracıdır.

Saldırganlar manuel FUD Payload'lar yazmak veya ciddi paralarla satılan (Cobalt Strike gibi) Red Team araçlarına para ödememek için MSFvenom üzerinde bu tip ekleyici framework'ler kullanırlar. (Fakat FatRat gibi popüler public araçların güncel antivirüs veritabanlarına yakalanma süresi oldukça kısadır).

## Temel Özellikleri
- Farklı formatlarda truva atları oluşturur (exe, apk, bat, ps1, py vb.).
- Java gerektirmesi nedeniyle Android platformları için zararlı APP üretim modülleri barındırır.
- MSFVenom'u kullanarak C dilinde derlenebilir veya powershell scripti üstünden hafızadan çalışan zararlılar inşaa edebilir.

## Kurulum Sorunları
Bir Bash script menüsüne sahip oldukça ağır bir araçtır.

```bash
git clone https://github.com/Screetsec/TheFatRat.git
cd TheFatRat
chmod +x setup.sh
sudo ./setup.sh
```

Yükleme sırasında Linux paketlerindeki çakışmalar nedeniyle sıklıkla `Ruby`, `Java`, veya `xterm` vb. bağımlılık hataları verir. Bunları çözmeden (`gem update bundler` vb.) FatRat asla düzgün backdoor çıkartamaz.

## İş Akışı
1. `fatrat` komutuyla konsol çalıştırılır.
2. Gelen araç menüsünden Payload Türü seçilir (Örn: `[2] Create a FUD payload in C`).
3. Saldırı yapılacak LHOST (Dinleyecek bilgisayar IP'si) ve LPORT girilir.
4. Çıktı mimarisi (32-bit / 64-bit) ve Dinleme protokolu (örn: Reverse TCP / HTTPS) seçilir.
5. Obfuscation motoru backdoor'unu üretip `/TheFatRat/fatrat_generated` dizinine kaydeder.
6. `msfconsole` kullanılarak uyumlu Handler açılarak Windows hedefte zararlının tetiklenmesi beklenir.

## İlgili Sayfalar
- [[zararli-yazilim]] — Aracın temel varlık amacı (Malware üretimi).
- [[sosyal-muhendislik]] — Çıkan EXE dosyasının hedefe sunulma süreci.
