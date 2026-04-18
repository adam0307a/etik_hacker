---
baslik: "Parola Kırma ve Kriptografi Temelleri"
etiketler: [kriptografi, hash, parola-kirma, hashcat, john-the-ripper]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 8
ilgili_kaynaklar: ["204 Parola & Hash Kırma Giriş.txt", "205 Parola  Hash Kırma Nedir.txt", "206 Linux ve Windows Hash'leri.txt", "207 Hash'leri Toparlama.txt", "208 Hashcat Yükleme ve Kurulum.txt", "209 Linux Parolasını Kırmak.txt", "210 Windows Parolasını Kırmak.txt", "211 Zip Şifrelerini Kırmak.txt"]
---

# Parola Kırma ve Kriptografi Temelleri

Bu kaynak, şifrelerin nasıl tutulduğunu, hash (özetleme) algoritmalarını ve bu şifrelerin kaba kuvvet (brute force) ile ya da sözlük (dictionary) saldırıları ile nasıl kırılabileceğini anlatır.

## Temel Bulgular

1. **Hash Kavramı:** Sistemler parolaları düz metin (plaintext) olarak değil, geri döndürülemez format olan Hash (MD5, SHA-256, SHA-512) formatlarında saklar.
2. **İşletim Sistemi Hashleri:** Linux parolaları `/etc/shadow` dosyasında (genelde SHA-512) saklar. Windows ise LM ve NTLM algoritmalarını kullanır.
3. **Online vs Offline Kırma:** Bir sisteme dışarıdan (örneğin FTP veya SSH'a bot ile) sürekli deneme yapılması "online", hash verisi alındıktan sonra kişinin kendi makinesinde kırma çalışması "offline" saldırıdır.
4. **Parola Kırma Araçları:**
   - **Hashcat:** GPU desteği ile en hızlı kırma işlemlerini yapabilen sektörel araç.
   - **John the Ripper:** Çeşitli formatları destekleyen bir sistem aracı (`zip2john` aracı zip şifre hashlerini çıkarmak için kullanılır).

## Güvenlik Önlemleri

- **Karmaşık Parola (Complexity):** Yüksek bit karakter (Büyük/küçük kelime, sembol, sayı) içeren uzun parolalar.
- **Tuzlama (Salting):** Hash şifrelerinin yanına ekstra bir değer eklenerek Rainbow Table (Gökkuşağı Tablosu) tabanlı sözlük saldırılarının engellenmesi.
- 14 karakterden uzun NTLM şifrelerin kullanılması.

## İlgili Sayfalar

- [[kriptografi-hash]]
- [[hashcat]]
- [[john-the-ripper]]
- [[linux-yetkileri-ve-kullanici-yapisi]]
