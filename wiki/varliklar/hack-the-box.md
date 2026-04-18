---
baslik: "Hack The Box"
etiketler: [hack-the-box, ctf, platform, pratik]
kategori: varlik
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 3
ilgili_kaynaklar: [91 ChatGPT ve CTF'ler.txt, 92 ChatGPT ile nmap Sonuçları.txt, 93 Makineyi Hack'lemek.txt]
---

# Hack The Box (HTB)

Hack The Box, siber güvenlik becerilerini pratik etmek için tasarlanmış bir **online penetrasyon testi platformudur**. Kasıtlı olarak zafiyetli bırakılmış sanal makineler üzerinde [[ctf]] çözülür.

## Bağlantı

1. hackthebox.com'da hesap oluştur
2. "Connect to HTB" → OpenVPN dosyasını indir
3. Kali'de VPN'i başlat:
```bash
openvpn lab_kullanici.ovpn
```
4. Makineye `ping` atarak bağlantıyı doğrula

## Makine Çözme Adımları

1. **Join Machine** ile makineyi başlat (IP adresi alınır)
2. [[nmap]] ile port tarama
3. Servisleri analiz et
4. Zafiyet bul ve exploit et
5. **User flag** bul (`cat user.txt`)
6. [[yetki-yukseltme]] yap
7. **Root flag** bul (`cat root.txt`)

## Modlar

- **Guided Mode:** Adım adım ipuçları verilir (yeni başlayanlar için)
- **Adventure Mode:** Hiçbir ipucu yoktur

## İlgili Sayfalar

- [[ctf]]
- [[nmap]]
- [[metasploit]]
- [[yetki-yukseltme]]
- [[bilgi-toplama]]
