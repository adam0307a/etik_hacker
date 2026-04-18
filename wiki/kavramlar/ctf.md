---
baslik: "CTF (Capture The Flag)"
etiketler: [ctf, hack-the-box, yarisma, pratik]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 3
ilgili_kaynaklar: [91 ChatGPT ve CTF'ler.txt, 92 ChatGPT ile nmap Sonuçları.txt, 93 Makineyi Hack'lemek.txt]
---

# CTF (Capture The Flag — Bayrak Yakalama)

CTF, siber güvenlik becerilerini pratik etmek için tasarlanmış yarışma ve laboratuvar ortamlarıdır. Amaç, kasıtlı olarak zafiyetli bırakılmış sistemleri hackleyerek **flag** (bayrak) denilen kanıt metinlerini bulmaktır.

## CTF Türleri

| Tür | Açıklama |
|-----|----------|
| **Jeopardy** | Kategorilere ayrılmış bağımsız sorular (web, crypto, forensics vb.) |
| **Attack-Defense** | Takımlar birbirinin sistemlerini hackler |
| **Boot2Root** | Makine hackleme (Hack The Box, TryHackMe tarzı) |

## Boot2Root Metodolojisi

1. **Bilgi Toplama:** [[nmap]] ile port tarama
2. **Servis Analizi:** Açık portlardaki servislerin versiyon kontrolü
3. **Zafiyet Arama:** Versiyon bazlı exploit araştırması
4. **Exploitation:** İçeri girme (exploit çalıştırma)
5. **User Flag:** Normal kullanıcı olarak bayrak bulma
6. **[[yetki-yukseltme]]:** Root olma
7. **Root Flag:** Root bayrağını bulma

## Popüler Platformlar

- **Hack The Box** (hackthebox.com) — VPN ile bağlanılan canlı makineler
- **TryHackMe** — Adım adım rehberli odalar
- **VulnHub** — İndirilebilir sanal makineler

### Hack The Box Bağlantısı
```bash
# VPN dosyasını indir ve çalıştır
openvpn lab_kullanici.ovpn

# Makineye erişimi doğrula
ping <makine_ip>
```

## ChatGPT ile CTF Çözme

Üretken yapay zekâ (ChatGPT, Claude, Gemini) CTF çözerken yardımcı olarak kullanılabilir:

- Bir sonraki adımın ne olması gerektiğini sormak
- [[nmap]] sonuçlarını analiz ettirmek
- Bilinmeyen servisleri araştırmak
- Exploit stratejileri hakkında fikir almak

> ⚠️ ChatGPT bir kısayol değildir — temel bilgileri öğrenmeden kullanmak fayda sağlamaz. Temelleri öğrendikten sonra hızlanma aracı olarak kullanılmalıdır.

## İlgili Sayfalar

- [[nmap]]
- [[metasploit]]
- [[yetki-yukseltme]]
- [[bilgi-toplama]]
- [[ag-tarama]]
- [[post-exploitation]]
