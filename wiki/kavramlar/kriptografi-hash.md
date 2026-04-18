---
baslik: "Kriptografi ve Hash (Özetleme)"
etiketler: [kriptografi, hash, md5, sha-256, sha-512, parola-kirma]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: ["egitim-parola-kirma-kriptografi"]
---

# Kriptografi ve Hash (Özetleme)

Güvenlik bağlamında kimlik saptama, parolaların saklanması ve veri bütünlüğünün sağlanması için kriptografik Hash (Özet) algoritmaları kullanılır. Parolalar, düz metin (plaintext) formatında tutulmak yerine; ancak girdi yönünde çalışan, tersine "çözülemeyen" fonksiyonlarla şifrelenir.

## Popüler Hash Algoritmaları

- **MD5:** Girdinin mesaj özetini (128-bit) çıkarır, zayıf sayılır ve kırılması epey kolaydır.
- **SHA Algoritmaları:** SHA-1, SHA-256 ve SHA-512 olarak değişen ve uzunluk artışıyla güvenliği de yükselten algoritmalar ailesidir. Girdi miktarına bakılmaksızın her zaman standart boyutta özetler çıkartırlar.
- **LM ve NTLM:** Windows makinelerinde parola koruması için eski adıyla LanMan (LM) ve güvenliği güncellenmiş haliyle NTLM yapısı tercih edilmektedir.

## Parola Kırma (Cracking) Süreci ve Yöntemleri

Hashleri tekrar orijinal şifreye dönüştürebilecek bir matematiksel işlem olmadığı için kırma yöntemleri özet üretip eşleştirme temeline dayanır:

1. **Brute Force (Kaba Kuvvet):** Seçili olan alfabeye ve formata bağlı kalıp olasılık dizisindeki bütün kelimelerin sırasıyla tek tek denenmesidir. Geniş uzunluklarda pratik değildir.
2. **Dictionary Attack (Sözlük Saldırısı):** En çok tercih edilen paroların yer aldığı metin dosyaları kullanılarak (`rockyou.txt` gibi) yapılan filtre edilmiş denemeler bütünüdür. Çok daha kısa sürede test edilebildiği için çok daha pratiktir.

## İlgili Sayfalar

- [[hashcat]]
- [[john-the-ripper]]
- [[egitim-parola-kirma-kriptografi]]
