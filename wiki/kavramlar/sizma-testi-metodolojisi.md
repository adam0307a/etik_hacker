---
baslik: "Sızma Testi Metodolojisi"
etiketler: [penetrasyon-testi, metodoloji, recon, exploit, post-exploitation]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 2
ilgili_kaynaklar: [72 Sızma Testlerine Giriş.txt, 71 Bilgisayara Saldırı Giriş.txt]
---

# Sızma Testi Metodolojisi (Penetration Testing Methodology)

Sızma testi (Penetration Testing), bir sistemin güvenlik açıklarını yetkili olarak test etme sürecidir. Belirli bir metodoloji izlenerek sistematik şekilde gerçekleştirilir.

## Temel Adımlar

```
1. İzin Alma (Authorization)
   ↓
2. Bilgi Toplama (Reconnaissance)
   ↓
3. Tarama & Zafiyet Analizi (Scanning)
   ↓
4. Sömürü (Exploitation)
   ↓
5. Erişim Sonrası İşlemler (Post-Exploitation)
   ↓
6. Raporlama (Reporting)
```

### 1. İzin Alma
- Yazılı izin (ROE — Rules of Engagement) alınmalıdır
- İzinsiz tarama bile yasal sorun oluşturabilir
- **UYARI:** [[nmap]] taraması bile izinsiz sistemlerde yasadışı olabilir

### 2. Bilgi Toplama (Recon)
İki türe ayrılır:

| Tür | Açıklama | Araçlar |
|-----|----------|---------|
| **Pasif** | Hedefle doğrudan etkileşim yok | Google dork, [[shodan]], WHOIS |
| **Aktif** | Hedefle etkileşim var (tespit edilebilir) | [[nmap]], Netdiscover |

### 3. Tarama & Zafiyet Analizi
- Port tarama ([[nmap]])
- Servis ve versiyon tespiti (`nmap -sV`)
- Zafiyet veritabanı kontrolü (ExploitDB, Rapid7)

### 4. Sömürü (Exploitation)
- Bulunan zafiyeti kullanarak erişim sağlama
- [[metasploit]] ile otomatik exploit çalıştırma
- Manuel exploit (Python/Ruby script'leri)

### 5. Erişim Sonrası İşlemler
- [[yetki-yukseltme]] — Root/admin olmak
- [[post-exploitation]] — Bilgi toplama, kalıcılık sağlama
- Log temizleme

### 6. Raporlama
- İzlenen adımların detaylı dokümantasyonu
- Bulunan zafiyetler ve risk seviyeleri
- Çözüm önerileri

## Profesyonel Araçlar

| Araç | Kullanım | Fiyat |
|------|----------|-------|
| [[nmap]] | Tarama & keşif | Ücretsiz |
| [[metasploit]] | Exploit framework | Ücretsiz (Community) |
| **Nessus** | Profesyonel zafiyet tarayıcısı | Ücretli (Tenable) |

## İlgili Sayfalar

- [[nmap]]
- [[metasploit]]
- [[bilgi-toplama]]
- [[ag-tarama]]
- [[yetki-yukseltme]]
- [[post-exploitation]]
- [[ctf]]
