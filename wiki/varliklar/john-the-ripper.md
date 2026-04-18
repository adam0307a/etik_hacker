---
baslik: "John The Ripper"
etiketler: [john-the-ripper, zip2john, parola-kirma, cracking, arac]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: ["egitim-parola-kirma-kriptografi"]
---

# John The Ripper

Parolaları ele geçirmek için tasarlanmış oldukça klasik, çok amaçlı kırma araçlarından biridir. Windows, UNIX/Ağ yapıları ve döküman şifrelerine ek olarak "Zip" şifrelerinin tespitini destekler.

## Kullanımı (Zip2John Örneği)

John The Ripper çok fazla modüle sahiptir. Parola kırmak için örneğin ZIP dosyalarının içindeki gizli "hash" dizilimi tespit edilerek işe başlanmalıdır. Bunu ayırmak için `zip2john` aracı şifrenin çıkartımında oldukça başarılıdır.

```bash
# Şifrelenmiş MySecret Zip dosyasını okuyup loglamak
zip2john MySecret.zip > zip-ozet.txt

# Çıkan zip-ozet.txt üzerindeki hash deşifresi ile "hashcat" aracı birleştirilip sonuç bulunur
hashcat -m 13600 zip-ozet.txt /usr/share/wordlists/fasttrack.txt
```

## İlgili Sayfalar

- [[hashcat]]
- [[kriptografi-hash]]
- [[egitim-parola-kirma-kriptografi]]
