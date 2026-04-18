---
baslik: "Netdiscover"
etiketler: [netdiscover, arac, ag-tarama, arp, kesfif]
kategori: varlik
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 1
ilgili_kaynaklar: [58 Netdiscover.txt]
---

# Netdiscover

Netdiscover, ARP istekleri göndererek yerel ağdaki cihazları keşfeden basit bir ağ tarama aracıdır. [[nmap]]'e alternatif olarak hızlı ağ haritalama için kullanılır.

## Kullanım

```bash
netdiscover -i eth0 -r 10.0.2.0/24 -c 10
```

| Parametre | Açıklama |
|-----------|----------|
| `-i` | Ağ arayüzü (eth0, wlan0) |
| `-r` | IP aralığı (CIDR notasyonu) |
| `-c` | Kaç kere istek atılacağı |

## Çıktı

```
IP             MAC Address        Count    Len    MAC Vendor
10.0.2.1       08:00:27:xx:xx:xx  1        60     Cadmus
10.0.2.6       08:00:27:yy:yy:yy  1        60     Cadmus
```

- **İlk IP (x.x.x.1):** Genellikle modem/router
- Diğer IP'ler: Ağdaki cihazlar
- MAC adresiyle birlikte üretici bilgisi gösterilir

## CIDR Notasyonu

`10.0.2.0/24` yazıldığında `10.0.2.0` — `10.0.2.255` arası tüm IP'ler taranır. `/24` notasyonu, son oktetin 0-255 değerlerini kapsar.

## Doğrulama

Windows makinede `ipconfig` komutu ile bulunan IP'nin Netdiscover sonuçlarında görünüp görünmediği kontrol edilebilir.

## İlgili Sayfalar

- [[ag-tarama]]
- [[arp]]
- [[nmap]]
- [[mac-adresi]]
- [[ip-adresi]]
