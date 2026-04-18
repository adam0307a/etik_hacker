# Etik Hacker — LLM Wiki Şeması

> Bu dosya, LLM'in wiki'yi nasıl oluşturacağını, güncelleyeceğini ve bakımını yapacağını tanımlar.
> Kullanıcı ve LLM bu dosyayı birlikte geliştirir.

---

## 1. Proje Tanımı

Bu wiki, **Etik Hacking (Ethical Hacking)** konusunda kişisel, sürekli büyüyen bir bilgi tabanıdır. Kapsamı:

- Penetrasyon testi (Penetration Testing)
- Ağ güvenliği (Network Security)
- Web uygulama güvenliği (Web Application Security)
- Zafiyet analizi (Vulnerability Assessment)
- Araçlar (Nmap, Burp Suite, Metasploit, Wireshark, vb.)
- Sertifikalar (CEH, OSCP, CompTIA Security+, vb.)
- Savunma teknikleri (Defense Techniques)
- Sosyal mühendislik (Social Engineering)
- Kriptografi (Cryptography)
- Adli bilişim (Digital Forensics)

**Dil:** Türkçe. Teknik terimlerin İngilizce orijinali ilk kullanımda parantez içinde verilir.
Örnek: "Ağ tarama (Network Scanning), hedef sistemdeki açık portları tespit etme sürecidir."

---

## 2. Dizin Yapısı

```
etik_hacker/
├── raw/                    # Ham kaynaklar — SALT OKUNUR, LLM asla değiştirmez
│   ├── assets/             # Görseller, ekran görüntüleri, diyagramlar
│   └── *.md / *.pdf / ...  # Kaynak dosyaları (makaleler, notlar, transkriptler)
├── wiki/                   # LLM tarafından oluşturulan ve güncellenen sayfalar
│   ├── kaynaklar/          # Her ham kaynağın özet sayfası
│   ├── kavramlar/          # Kavram ve konu sayfaları
│   ├── varliklar/          # Araç, kişi, organizasyon, sertifika sayfaları
│   └── analizler/          # Sorulardan doğan analiz ve karşılaştırma sayfaları
├── index.md                # Wiki içerik dizini
├── log.md                  # Kronolojik işlem kaydı
└── AGENTS.md               # Bu dosya — şema ve kurallar
```

### Kurallar

- `raw/` → **Dokunulmaz.** LLM yalnızca okur, asla yazmaz veya değiştirmez.
- `wiki/` → **LLM'e ait.** LLM oluşturur, günceller, siler. Kullanıcı okur ama elle düzenlemez (tutarlılık için).
- `index.md` → Her işlemden sonra güncellenir.
- `log.md` → Her işlemden sonra yeni giriş eklenir (append-only).

---

## 3. Sayfa Formatı

Her wiki sayfası aşağıdaki YAML frontmatter ile başlar:

```yaml
---
baslik: "Sayfa Başlığı"
etiketler: [etiket1, etiket2, etiket3]
kategori: kavram | varlik | kaynak | analiz
olusturulma: YYYY-MM-DD
guncelleme: YYYY-MM-DD
kaynak_sayisi: 0
ilgili_kaynaklar: []
---
```

### Frontmatter Alanları

| Alan | Açıklama |
|------|----------|
| `baslik` | Sayfanın tam başlığı |
| `etiketler` | Obsidian etiketleri (Dataview uyumlu) |
| `kategori` | Sayfa türü: `kavram`, `varlik`, `kaynak`, `analiz` |
| `olusturulma` | İlk oluşturulma tarihi |
| `guncelleme` | Son güncellenme tarihi |
| `kaynak_sayisi` | Bu sayfayı destekleyen kaynak sayısı |
| `ilgili_kaynaklar` | Kaynak dosya adları listesi |

---

## 4. Adlandırma Kuralları

- Dosya adları: **küçük harf**, kelimeler **tire (-)** ile ayrılır
  - ✅ `ag-tarama.md`, `nmap.md`, `brute-force-saldirilari.md`
  - ❌ `Ağ Tarama.md`, `NMAP.md`, `brute_force.md`
- Türkçe karakterler kullanılabilir: `zafiyet-degerlendirme.md`
- Wikilink'te sayfa adı dosya adıyla eşleşir: `[[ag-tarama]]`

---

## 5. Link Kuralları

- **Her zaman `[[wikilinks]]` formatı kullan.** Standart markdown linkleri (`[text](path)`) kullanılmaz.
- Başka bir sayfaya referans: `[[sayfa-adi]]`
- Görünen metin farklıysa: `[[sayfa-adi|Görünen Metin]]`
- Bir kavramdan ilk kez bahsedildiğinde mutlaka link verilir.
- Henüz sayfası olmayan kavramlar için de link verilir (Obsidian bunları otomatik olarak "oluşturulmamış sayfa" olarak gösterir — ileride doldurabiliriz).
- Her sayfanın sonunda `## İlgili Sayfalar` bölümü bulunur.

---

## 6. İş Akışları

### 6.1 Ingest (Veri Alma)

Kullanıcı yeni bir kaynak eklediğinde veya bir konuyu işlememizi istediğinde:

1. **Oku:** Kaynağı baştan sona oku ve anla.
2. **Tartış:** Kullanıcıyla temel çıkarımları tartış, neyin önemli olduğunu belirle.
3. **Özet sayfası oluştur:** `wiki/kaynaklar/kaynak-adi.md` — kaynağın yapılandırılmış özeti.
4. **Kavram sayfaları güncelle/oluştur:** Kaynakta geçen önemli kavramlar için `wiki/kavramlar/` altında sayfa oluştur veya mevcut sayfaları güncelle.
5. **Varlık sayfaları güncelle/oluştur:** Araçlar, kişiler, organizasyonlar için `wiki/varliklar/` altında sayfa oluştur veya mevcut sayfaları güncelle.
6. **Çapraz referansları ekle:** Tüm ilgili sayfalara `[[wikilinks]]` ekle.
7. **index.md güncelle:** Yeni sayfaları dizine ekle.
8. **log.md güncelle:** İşlemi kronolojik kayda ekle.

> Tek bir kaynak 5-15 wiki sayfasını etkileyebilir.

### 6.2 Query (Sorgulama)

Kullanıcı bir soru sorduğunda:

1. **index.md oku:** İlgili sayfaları bul.
2. **İlgili sayfaları incele:** Detaylı bilgiyi topla.
3. **Sentezle:** Kaynakları çapraz referanslarla bir araya getirerek yanıt oluştur.
4. **Dosyala (isteğe bağlı):** Değerli analizleri `wiki/analizler/` altına yeni sayfa olarak kaydet.
5. **index.md ve log.md güncelle.**

### 6.3 Lint (Bakım)

Periyodik olarak veya kullanıcı istediğinde:

1. **Çelişki taraması:** Sayfalar arası tutarsızlıkları tespit et.
2. **Yetim sayfa tespiti:** Hiçbir sayfadan link almayan sayfaları bul.
3. **Eksik sayfalar:** Linkli ama henüz oluşturulmamış sayfaları listele.
4. **Eksik çapraz referanslar:** Olması gereken ama eksik olan linkleri ekle.
5. **Güncellik kontrolü:** Eski bilgi içeren sayfaları işaretle.
6. **Yeni soru önerileri:** Araştırılması gereken boşlukları öner.
7. **Sonuçları raporla ve log.md'ye kaydet.**

---

## 7. index.md Formatı

```markdown
# 📚 Etik Hacker Wiki — İçerik Dizini

## Kavramlar
- [[kavram-adi]] — Kısa açıklama

## Araçlar & Varlıklar
- [[arac-adi]] — Kısa açıklama

## Kaynak Özetleri
- [[kaynak-adi]] — Kısa açıklama

## Analizler
- [[analiz-adi]] — Kısa açıklama
```

---

## 8. log.md Formatı

```markdown
## [YYYY-MM-DD] islem_turu | Başlık
- Yapılan işlemlerin listesi
- Etkilenen sayfalar: [[sayfa1]], [[sayfa2]]
```

İşlem türleri: `kurulum`, `ingest`, `query`, `lint`, `guncelleme`

---

## 9. Genel Kurallar

1. **Tutarlılık:** Aynı kavram her yerde aynı adla anılır.
2. **Atomiklik:** Her sayfa tek bir konuya odaklanır. Bir araç bir sayfa, bir kavram bir sayfa.
3. **Bağlamsallık:** Her sayfada yeterli bağlam verilir — sayfayı okuyan biri konunun ne olduğunu anlar.
4. **Güncellik:** Yeni bilgi geldiğinde eski sayfalar güncellenir, çelişkiler not edilir.
5. **Dürüstlük:** Emin olunmayan bilgiler "(doğrulanması gerekir)" notu ile işaretlenir.
6. **Katkı:** Kullanıcının sorduğu iyi bir soru ve yanıtı, wiki'ye yeni sayfa olarak dosyalanır.
