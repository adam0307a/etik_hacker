---
baslik: "Wordlist (Parola Listesi)"
etiketler: [wordlist, parola-kirma, brute-force, dictionary]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 1
ilgili_kaynaklar: [55 Wordlist Alternatifleri.txt]
---

# Wordlist (Parola Listesi)

Wordlist (kelime listesi), parola kırma ve brute-force saldırılarında kullanılan, olası parolaları içeren metin dosyalarıdır.

## Kali Linux'taki Hazır Wordlist'ler

Kali Linux'ta `/usr/share/wordlist/` dizini altında hazır listeler bulunur:

| Dosya | Boyut | İçerik |
|-------|-------|--------|
| `fasttrack.txt` | ~2 KB | En çok kullanılan 100-200 parola |
| `rockyou.txt` | ~133 MB | Milyonlarca sızdırılmış parola (zip'li gelir) |

### rockyou.txt Kullanımı
```bash
# Zip'ten çıkartma
gunzip /usr/share/wordlist/rockyou.txt.gz

# Wordlist ile WPA kırma
aircrack-ng handshake.cap -w /usr/share/wordlist/rockyou.txt
```

## Türkçe Wordlist

Türkçe parolalar için GitHub'da bulunan özel wordlist'ler kullanılabilir:
```bash
git clone https://github.com/<kullanici>/turkce-wordlist
```

> **İpucu:** Kendi parolanızın bu listelerde olup olmadığını kontrol etmek için `cat wordlist.txt | grep "parolaniz"` komutunu kullanabilirsiniz.

## Wordlist vs Crunch

| Yöntem | Avantaj | Dezavantaj |
|--------|---------|------------|
| **Wordlist** (hazır liste) | Hızlı, gerçekçi parolalar | Listede olmayan parolalar bulunamaz |
| **Crunch** (üretici) | Tüm kombinasyonları dener | Çok yer kaplar, çok uzun sürer |

> CTF yarışmalarında ve gerçek sızma testlerinde genellikle **hazır wordlist'ler** tercih edilir.

## Kullanım Alanları

- WPA/WPA2 parola kırma ([[aircrack-ng]])
- SSH brute-force ([[metasploit]])
- VNC brute-force
- Web login brute-force
- [[kriptografi-hash]] kırma ([[hashcat]], [[john-the-ripper]])

## İlgili Sayfalar

- [[kriptografi-hash]]
- [[aircrack-ng]]
- [[hashcat]]
- [[john-the-ripper]]
- [[wpa]]
- [[kaba-kuvvet-saldirisi]]
