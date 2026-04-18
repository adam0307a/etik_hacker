---
baslik: "Dark Web"
etiketler: [kavram, dark-web, tor, anonimlik, istihbarat]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 3
ilgili_kaynaklar: [32 Dark Web Nedir_480p.txt, 33 Tor Browser Yüklemek_480p.txt, 34 Dark Web'de Gezinmek_480p.txt]
---

# Dark Web

**Dark Web**, normal tarayıcılarla (Chrome, Firefox vb.) erişilemeyen, özel yazılımlar ([[tor-browser|Tor Browser]] gibi) gerektiren internet alanıdır. `.onion` uzantılı sitelerden oluşur.

## Web Katmanları

| Katman | Açıklama | Erişim |
|--------|----------|--------|
| **Surface Web (Görünür Web)** | Google, Facebook, Twitter — herkesin erişebildiği siteler | Normal tarayıcı |
| **Deep Web** | Admin panelleri, veritabanları — indekslenmemiş içerik | Yetkilendirme gerekir |
| **Dark Web** | .onion siteleri — anonim, genellikle yasa dışı içerik | [[tor-browser]] gerekir |

## Neden Öğreniyoruz?

Siber güvenlik profesyonelleri için dark web'in kullanım alanları:

- **İstihbarat toplama:** Hacker forumlarını takip etme, yeni saldırı yöntemlerini öğrenme
- **Veri sızıntısı kontrolü:** Çalınan kredi kartları, parolalar, kurumsal verilerin dark web'de satılıp satılmadığını kontrol etme
- **Tehdit analizi:** Yeni zararlı yazılımlar ve exploit'lerin satışını izleme

## Erişim

1. [[vpn|VPN]] aktif edin (Tor ağları bazı ülkelerde sansürlüdür)
2. [[tor-browser|Tor Browser]]'ı indirin ve kurun
3. Güvenlik seviyesini "Safer" yapın (JavaScript devre dışı)
4. **Hidden Wiki** veya DuckDuckGo .onion adresi üzerinden gezinmeye başlayın

## Hidden Wiki

Hidden Wiki, dark web'deki `.onion` sitelerinin kategorilere ayrılmış dizinidir. İçerikler:

- Forumlar — hacker tartışmaları, istihbarat kaynakları
- Marketplace — yasa dışı ticaret (kredi kartları, sahte belgeler vb.)
- Bloglar — anonim yazarların içerikleri
- Arama motorları — DuckDuckGo .onion sürümü

> **Uyarı:** Hidden Wiki adresleri sürekli değişir. Birden fazla kaynak denemek gerekebilir (`hiddenwiki.org`, `hiddenwiki.me`, `hiddenwiki.tor` vb.).

## Güvenlik Kuralları

1. **Hiçbir dosya indirmeyin** — zararlı yazılım içerebilir
2. **Hiçbir hizmet satın almayın** — yasa dışı ve dolandırıcılık riski yüksek
3. **Kişisel bilgi paylaşmayın** — anonim kalın
4. **JavaScript'i devre dışı bırakın** — [[xss|XSS]] saldırılarından korunma
5. **VPN kullanın** — ek anonimlik katmanı
6. **Sanal makine kullanın** — [[sanal-makine|sanal makine]] içinde gezinin, ana sisteminizi riske atmayın

> **%100 anonimlik diye bir şey yoktur.** Yasa dışı faaliyetlerde bulunmayın.

## İlgili Sayfalar

- [[tor-browser]] — Dark web'e erişim aracı
- [[vpn]] — Ek anonimlik katmanı
- [[anonimlik]] — Dark web'in temel prensibi
- [[sosyal-muhendislik]] — Dark web'de kullanılan taktikler
