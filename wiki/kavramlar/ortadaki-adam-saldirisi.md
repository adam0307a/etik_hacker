---
baslik: "Ortadaki Adam Saldırısı"
etiketler: [mitm, man-in-the-middle, arp, sniffing, ag-ici]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 4
ilgili_kaynaklar: [60 ARP Nedir.txt, 61 ARP Poison.txt, 63 Wireshark İnceleme.txt, 66 Parolaları Ele Geçirmek.txt]
---

# Ortadaki Adam Saldırısı (Man-in-the-Middle — MitM)

Ortadaki Adam Saldırısı (Man-in-the-Middle Attack), saldırganın kendisini ağdaki iki cihaz arasına konumlandırarak tüm trafiği üzerinden geçirmesi tekniğidir.

## Çalışma Mantığı

Normal akış:
```
Bilgisayar → Modem → İnternet → Modem → Bilgisayar
```

MitM saldırısı sonrası:
```
Bilgisayar → [Saldırgan] → Modem → İnternet → Modem → [Saldırgan] → Bilgisayar
```

Saldırgan kendisini ortaya konumlandırarak:
- Giden/gelen tüm paketleri **okuyabilir**
- HTTP trafiğindeki kullanıcı adı ve parolaları **çalabilir**
- İçerikleri **değiştirebilir** (kod enjeksiyonu)

## Ön Koşullar

1. Saldırgan ve hedef **aynı ağda** olmalı
2. [[arp]] Spoofing ile kendisini modem olarak tanıtmalı
3. **IP Forwarding** etkin olmalı (yoksa hedefin bağlantısı kesilir)

## HTTP vs HTTPS

| Durum | Sonuç |
|-------|-------|
| **HTTP** trafik | Kullanıcı adı ve parola **düz metin** olarak okunabilir |
| **HTTPS** trafik | Paketler şifrelidir, içerik **okunamaz** (hangi siteye gidildiği görülebilir) |

> ⚠️ HTTPS trafiğinde saldırgan hedefin hangi sitelere girdiğini görebilir ama yapılan işlemlerin içeriğini göremez.

## Sniffing (Koklama)

MitM saldırısı aktifken paketleri yakalayıp analiz etmeye **sniffing** denir:

- [[wireshark]] ile paket analizi (HTTP POST isteklerinde kullanıcı adı/parola aranır)
- [[bettercap]] ile otomatik sniffing (`net.sniff on` modülü)
- Bettercap, Wireshark'a göre daha özet ve temiz sonuç verir

## Araçlar

| Araç | Kullanım |
|------|----------|
| **arpspoof** | Manuel ARP zehirleme (eski yöntem) |
| [[bettercap]] | Otomatik ARP Spoof + Sniff (modern standart) |
| [[wireshark]] | Detaylı paket analizi |
| **MITMf** | Eski framework (artık güncellenmiyor, Python 2) |

## İlgili Sayfalar

- [[arp]]
- [[bettercap]]
- [[wireshark]]
- [[javascript-enjeksiyonu]]
- [[port]]
- [[ag-tarama]]
