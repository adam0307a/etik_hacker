---
baslik: "Tor Browser"
etiketler: [arac, tor, dark-web, anonimlik, tarayici]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 3
ilgili_kaynaklar: [32 Dark Web Nedir_480p.txt, 33 Tor Browser Yüklemek_480p.txt, 34 Dark Web'de Gezinmek_480p.txt]
---

# Tor Browser

**Tor Browser**, [[dark-web|dark web]]'e erişim sağlayan ve kullanıcı [[anonimlik|anonimliğini]] artıran özel bir web tarayıcısıdır. Tor (The Onion Router) ağı üzerinden çalışır.

## Genel Bilgiler

| Özellik | Değer |
|---------|-------|
| **Tam adı** | The Onion Router Browser |
| **Geliştirici** | Tor Project |
| **Lisans** | Açık kaynak, ücretsiz |
| **Resmi site** | torproject.org |
| **Platformlar** | Windows, macOS, Linux |
| **Desteklenen uzantı** | .onion siteleri |

## Nasıl Çalışır?

Tor, trafiği birden fazla sunucu (relay/node) üzerinden yönlendirerek anonimlik sağlar:

1. **Giriş düğümü (Entry node):** IP adresinizi bilir ama ne yaptığınızı bilmez
2. **Ara düğüm (Middle relay):** Ne sizi ne de hedefi bilir
3. **Çıkış düğümü (Exit node):** Hedef siteye bağlanır ama sizi bilmez

Bu "soğan katmanları" (onion layers) yapısı sayesinde tek bir düğüm tüm bilgiyi göremez.

## Kali Linux'te Kurulum

```bash
# 1. Tor servisini yükle
apt-get install tor -y

# 2. Tor Browser'ı torproject.org'dan indir (Linux sürümü)

# 3. İndirilen .tar dosyasını çıkar
# Sağ tık → Extract Here veya:
tar -xf tor-browser-*.tar.xz

# 4. Root kontrolünü kaldır (root olarak çalıştırmak için)
# tor-browser/Browser/start-tor-browser dosyasını aç
# "Tor Browser should not be run as root" içeren if bloğunu sil

# 5. Çalıştır
cd tor-browser
./start-tor-browser.desktop
```

## Güvenlik Ayarları

| Seviye | JavaScript | Koruma |
|--------|-----------|--------|
| **Standard** | ✅ Etkin | En düşük güvenlik, tüm siteler çalışır |
| **Safer** | ❌ Devre dışı | Önerilen — [[xss|XSS]] ve kötü amaçlı scriptlerden koruma |
| **Safest** | ❌ Devre dışı | En yüksek güvenlik, birçok site düzgün çalışmaz |

> **Dark web'de gezinirken "Safer" seviyesinin kullanılması önerilir.**

## Bağlantı Sorunları

- **Tor ağı sansürlü:** [[vpn|VPN]] aktif edin
- **Bağlantı takılıyor:** Configure → "Tor is censored in my country" → Bridge seçin (ör. obfs4)
- **Yavaş bağlantı:** Tor ağı doğası gereği yavaştır — farklı bridge'ler deneyin

## Arama Motoru

Tor Browser'da varsayılan arama motoru **DuckDuckGo**'dur:
- Kullanıcı verilerini kaydetmez
- .onion sitelerini de indexler
- `duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion`

## İlgili Sayfalar

- [[dark-web]] — Tor Browser ile erişilen gizli web
- [[vpn]] — Tor ile birlikte kullanılabilen anonimlik aracı
- [[anonimlik]] — Tor'un sağladığı gizlilik düzeyi
- [[kali-linux]] — Kurulumun yapıldığı işletim sistemi
