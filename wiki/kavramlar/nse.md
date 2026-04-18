---
baslik: "NSE (Nmap Scripting Engine)"
etiketler: [nmap, nse, script, tarama]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 2
ilgili_kaynaklar: [83 Script Çalıştırmak.txt, 84 Script Argümanları.txt]
---

# NSE (Nmap Scripting Engine)

NSE, [[nmap]]'in kendi script motoru olup, tarama sırasında **yüzlerce önceden yazılmış script** çalıştırarak hedef hakkında derinlemesine bilgi toplamaya olanak tanır.

## Temel Kullanım

### Varsayılan Script'leri Çalıştırma
```bash
nmap -sC <hedef_ip>              # En bilinen script'leri çalıştır
nmap -A <hedef_ip>               # Agresif tarama (script + versiyon + OS)
```

### Belirli Bir Script Çalıştırma
```bash
nmap --script http-enum <hedef_ip>
nmap --script http-sql-injection <hedef_ip>
```

### Script Argümanları
Bazı script'ler ek argüman alır:
```bash
nmap --script distccd-cve2004-2687 \
     --script-args distccd-cve2004-2687.cmd=id \
     -p 3632 <hedef_ip>
```

## Script Kaynakları

- **nmap.org** → Script kütüphanesi (yüzlerce script)
- Script'ler `.nse` uzantısıyla `/usr/share/nmap/scripts/` dizininde bulunur
- `Control+F` ile nmap.org'da aranabilir

## Sonuçları Kaydetme

```bash
nmap --script http-enum <ip> -oN nmap_sonuc.txt
```
`-oN` parametresi çıktıyı dosyaya kaydeder.

## Popüler Script Kategorileri

| Kategori | Örnek Script | Amaç |
|----------|-------------|------|
| **http** | `http-enum` | Web dizin keşfi |
| **sql** | `http-sql-injection` | SQL injection testi |
| **ftp** | `ftp-anon` | Anonim FTP erişimi kontrolü |
| **smb** | `smb-vuln-*` | SMB zafiyetleri |

## İlgili Sayfalar

- [[nmap]]
- [[ag-tarama]]
- [[bilgi-toplama]]
- [[port]]
- [[sql-enjeksiyonu]]
