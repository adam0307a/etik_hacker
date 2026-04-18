---
baslik: "Metasploitable, Nmap İleri & Sızma Testi Pratiği"
etiketler: [kaynak, egitim, metasploitable, nmap, nse, exploit, meterpreter]
kategori: kaynak
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 10
ilgili_kaynaklar: [73 Metasploitable Yüklemesi.txt, 81 Meterpreter.txt, 82 Nmap Detayları.txt, 83 Script Çalıştırmak.txt, 84 Script Argümanları.txt, 85 Session Açmak.txt, 86 SMTP.txt, 87 SSH.txt, 88 VNC.txt, 89 Manuel Hackleme.txt]
---

# Metasploitable, Nmap İleri & Sızma Testi Pratiği (Ders 73, 81-89)

Bu kaynak grubu, [[metasploitable]] sanal makinesinin kurulumu, [[nmap]]'in ileri kullanımı ([[nse]] script'leri dahil) ve farklı servislerin (FTP, SSH, SMTP, VNC, PostgreSQL, distccd, Samba) exploit edilmesini kapsar.

## Kapsanan Konular

### Metasploitable Kurulumu (Ders 73)
- VMDK dosyasıyla [[virtualbox]]'ta kurulum
- NAT Network yapılandırması
- Varsayılan giriş: `msfadmin:msfadmin`
- CTF konsepti ve laboratuvar ortamı

### Meterpreter Session (Ders 81)
- PostgreSQL exploit'u üzerinden [[meterpreter]] session açma
- Meterpreter komutları: upload, download, webcam, mikrofon, kill, shell
- Reverse TCP vs Bind TCP farkı
- Session yönetimi: `sessions -l`, `sessions -i <id>`

### Nmap İleri Detaylar (Ders 82)
- TCP vs UDP tarama (`-sT`, `-sU`)
- Zamanlama parametreleri (T0-T5): T0 paranoyak, T5 agresif
- Tüm portları tarama (`-p-`)
- OS tespit (`-O`), versiyon tespit (`-sV`)
- Agresif tarama (`-A`)

### NSE Script Çalıştırma (Ders 83)
- [[nse]] (Nmap Scripting Engine) kullanımı
- `--script` parametresi ile belirli script çalıştırma
- `-sC` ve `-A` ile otomatik script çalıştırma
- nmap.org'dan script arama
- Sonuçları dosyaya kaydetme (`-oN`)

### NSE Script Argümanları (Ders 84)
- `--script-args` ile argüman verme
- distccd zafiyeti örneği (CVE-2004-2687)
- `metasploit search` ile modül arama

### Session Açma (Ders 85)
- distccd exploit'u ile session açma
- Payload seçimi: `show payloads`, `set payload`
- Reverse vs bind deneme stratejisi

### SMTP Enumeration (Ders 86)
- `smtp-user-enum` ile kullanıcı adı keşfi
- VRFY modu ile kullanıcı doğrulama
- Wordlist tabanlı enumeration

### SSH Brute Force (Ders 87)
- [[kaba-kuvvet-saldirisi]] ile SSH hackle
- `auxiliary/scanner/ssh/ssh_login` modülü
- Özel parola dosyası oluşturma
- Rate limiting ve banlanma riski

### VNC Brute Force (Ders 88)
- `auxiliary/scanner/vnc/vnc_login` modülü
- VNC Viewer ile bağlantı
- Varsayılan parola listesi kullanımı

### Manuel Hackleme — Samba (Ders 89)
- GitHub'dan exploit kodu bulma ve değerlendirme
- Python 2 → Python 3 çevirisi (print, decode)
- [[msfvenom]] ile shellcode üretme
- [[netcat]] ile bağlantı dinleme

## Oluşturulan / Güncellenen Sayfalar

- [[metasploitable]] — Yeni varlık sayfası
- [[metasploit]] — Yeni varlık sayfası
- [[netcat]] — Yeni varlık sayfası
- [[nse]] — Yeni kavram sayfası
- [[kaba-kuvvet-saldirisi]] — Yeni kavram sayfası

## İlgili Sayfalar

- [[nmap]]
- [[meterpreter]]
- [[msfvenom]]
- [[reverse-shell]]
- [[port]]
