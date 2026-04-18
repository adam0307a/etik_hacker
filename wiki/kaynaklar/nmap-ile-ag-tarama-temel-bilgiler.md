---
baslik: "Nmap ile Ağ Tarama — Temel Bilgiler (Kaynak Özeti)"
etiketler: [kaynak, nmap, ag-tarama]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: []
---

# Nmap ile Ağ Tarama — Temel Bilgiler

> **Kaynak dosya:** `raw/nmap-ile-ag-tarama-temel-bilgiler.md`
> **İşlenme tarihi:** 2026-04-08

## Özet

Bu kaynak, [[nmap|Nmap]] aracının temel kullanımını, tarama türlerini, NSE (Nmap Scripting Engine) motorunu ve [[port|port]] durumlarını ele almaktadır. Nmap'in [[penetrasyon-testi|penetrasyon testindeki]] rolü ve [[ag-tarama|ağ taramanın]] pratik yönleri detaylı örneklerle açıklanmıştır.

## Temel Çıkarımlar

1. **Nmap, 1997'den beri en yaygın ağ tarama aracıdır** — Gordon Lyon (Fyodor) tarafından geliştirilmiştir.
2. **Dört temel tarama türü vardır:** TCP SYN (-sS), TCP Connect (-sT), UDP (-sU) ve Ping (-sn).
3. **NSE, Nmap'i genişletilebilir yapar** — Lua scriptleri ile zafiyet tespiti ve otomatik testler yapılabilir.
4. **Altı port durumu tanımlanır:** open, closed, filtered, unfiltered, open|filtered, closed|filtered.
5. **Etik uyarı:** İzinsiz tarama yasadışıdır, her zaman yazılı izin (ROE) gerekir.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- [[nmap]] — Araç sayfası oluşturuldu
- [[ag-tarama]] — Kavram sayfası oluşturuldu
- [[port]] — Kavram sayfası oluşturuldu

## İlgili Sayfalar

- [[nmap]] — Bu kaynağın ana konusu
- [[ag-tarama]] — Kaynağın kapsadığı temel kavram
- [[port]] — Tarama sonuçlarının odak noktası
