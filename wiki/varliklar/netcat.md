---
baslik: "Netcat"
etiketler: [netcat, nc, baglanti, dinleme, arac]
kategori: varlik
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 1
ilgili_kaynaklar: [89 Manuel Hackleme.txt]
---

# Netcat (nc)

Netcat, TCP/UDP bağlantıları üzerinden veri okuma ve yazma yapabilen basit ama güçlü bir ağ aracıdır. "İsviçre çakısı" olarak bilinir.

## Temel Kullanım

### Bağlantı Dinleme (Listener)
```bash
nc -nvlp <port>
```

| Parametre | Anlam |
|-----------|-------|
| `-n` | DNS çözümlemesi yapma (IP kullan) |
| `-v` | Detaylı çıktı (verbose) |
| `-l` | Dinleme modu (listen) |
| `-p` | Port belirt |

### Bağlantı Gönderme
```bash
nc <hedef_ip> <port>
```

## Kullanım Alanları

- Manuel exploit sonrası [[reverse-shell]] bağlantısı alma
- Dosya transferi
- Port tarama (`nc -zv <ip> 1-1000`)
- Basit chat sunucusu

## Exploit ile Birlikte Kullanım

Manuel exploit çalıştırılmadan önce Netcat ile dinleme başlatılır:
```bash
# Terminal 1 — Dinleme
nc -nvlp 9999

# Terminal 2 — Exploit çalıştır
python3 exploit.py <hedef_ip>
```

## İlgili Sayfalar

- [[reverse-shell]]
- [[metasploit]]
- [[backdoor]]
- [[port]]
