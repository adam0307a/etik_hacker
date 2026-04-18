---
baslik: "Hashcat"
etiketler: [hashcat, parola-kirma, brute-force, dictionary-attack, arac]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: ["egitim-parola-kirma-kriptografi"]
---

# Hashcat

Dünyanın en hızlı ve en çok tercih edilen parola (Hash) kırma aracıdır. Özellikle şifreleri çözerken CPU yerine, makinedeki ana Ekran Kartını (GPU) kullanabilme yapısı ile paralelleştirme konusunda ve binlerce opsiyonda inanılmaz başarılar sağlar.

## Kullanım Mantığı

Hem "brute-force" (kaba kuvvet) karakter denemelerini hem de `rockyou.txt` sözlük tabanlı taramaları birleştirip melez olarak da işleyebilen bir sisteme sahiptir. 

Aşağıda standart kullanımı gösterilir.
Sistem, kırılan şifreleri kaydetmesi ve aynı işi tekrarlamaması için cache gibi yapılarla barındırır.
Hashcat komutlarının içeriğindeki `-m` argümanı ve peşindeki sayılar (örn `1800`), araca hangi algoritmayı beklediğimizi bildirmektir.
Örneğin $LINUX$/ETC/SHADOW$ dosyasından gelen MD5 ($) ve SHA formatını `1800` gibi kodlar sembolize eder.
Windows'un NTLM algoritması için `1000` kullanılır. WinZIP için ise `13600`.

```bash
# Temel sözcük tabanlı hash kırma aracı (Seviye m opsiyonu)
hashcat -m 1800 hash-dosyasi.txt /usr/share/wordlists/fasttrack.txt
```

## İlgili Sayfalar

- [[kriptografi-hash]]
- [[john-the-ripper]]
- [[egitim-parola-kirma-kriptografi]]
