---
baslik: "Nmap"
etiketler: [arac, ag-tarama, kesfif, port-tarama, guvenlik-denetimi]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-10
kaynak_sayisi: 8
ilgili_kaynaklar: [nmap-ile-ag-tarama-temel-bilgiler.md, 59 nmap Kullanmak.txt, 82 Nmap Detayları.txt, 83 Script Çalıştırmak.txt, 84 Script Argümanları.txt, 74 nMap Nedir.txt, 75 Tarama Yapmak.txt, 76 nMap Sonuçları.txt]
---

# Nmap

**Nmap (Network Mapper)**, [[ag-tarama|ağ keşfi]] ve güvenlik denetimi için kullanılan açık kaynaklı bir araçtır. [[penetrasyon-testi|Penetrasyon testinin]] keşif (Reconnaissance) aşamasında en yaygın kullanılan araçlardan biridir.

## Genel Bilgiler

| Özellik | Değer |
|---------|-------|
| **Tam adı** | Network Mapper |
| **Geliştirici** | Gordon Lyon (Fyodor) |
| **İlk sürüm** | 1997 |
| **Lisans** | Açık kaynak (GPLv2) |
| **Resmi site** | nmap.org |
| **Dil** | C, C++, Lua (NSE scriptleri) |

## Ne İşe Yarar?

Nmap aşağıdaki görevleri yerine getirir:

- **Host keşfi:** Ağdaki aktif cihazları tespit etme
- **[[port|Port]] tarama:** Açık, kapalı ve filtrelenmiş portları bulma
- **Servis tespiti:** Portlarda çalışan servislerin adını ve versiyonunu belirleme
- **İşletim sistemi tespiti:** Hedefin işletim sistemini tanımlama
- **Zafiyet tarama:** NSE scriptleri ile otomatik [[zafiyet-analizi|zafiyet analizi]]

## Temel Tarama Türleri

### TCP SYN Tarama (`-sS`)
En popüler tarama türüdür. "Yarı açık" (Half-open) tarama olarak da bilinir çünkü [[tcp|TCP]] bağlantısını tamamlamaz. Hızlıdır ve loglanma olasılığı düşüktür.

### TCP Connect Tarama (`-sT`)
Tam TCP üçlü el sıkışması (Three-way Handshake) yapar. Root/admin yetkisi gerektirmez ancak daha yavaştır ve loglara düşer.

### UDP Tarama (`-sU`)
[[udp|UDP]] portlarını tarar. TCP'den daha yavaştır çünkü UDP bağlantısız (Connectionless) bir protokoldür.

### Ping Tarama (`-sn`)
[[port|Port]] taraması yapmadan sadece hangi hostların aktif olduğunu tespit eder.

## Yaygın Kullanım Örnekleri

```bash
# Tek bir hedefi tara
nmap 192.168.1.1

# Bir ağı tara (CIDR notasyonu)
nmap 192.168.1.0/24

# Belirli portları tara
nmap -p 80,443,8080 192.168.1.1

# Tüm portları tara
nmap -p- 192.168.1.1

# Servis ve versiyon tespiti
nmap -sV 192.168.1.1

# İşletim sistemi tespiti
nmap -O 192.168.1.1

# Agresif tarama (OS + versiyon + script + traceroute)
nmap -A 192.168.1.1
```

## NSE (Nmap Scripting Engine)

Nmap'in en güçlü özelliklerinden biri **NSE**'dir. [[lua|Lua]] dilinde yazılmış scriptler ile [[zafiyet-analizi|zafiyet tespiti]], [[brute-force|brute-force saldırıları]], servis keşfi ve daha birçok otomatik test yapılabilir.

```bash
# Varsayılan scriptleri çalıştır
nmap -sC 192.168.1.1

# Belirli bir scripti çalıştır
nmap --script=http-title 192.168.1.1

# Zafiyet scriptlerini çalıştır
nmap --script=vuln 192.168.1.1
```

Daha fazla bilgi: [[nse]]

## Zamanlama Parametreleri (Timing Templates)

| Parametre | Ad | Kullanım |
|-----------|-----|----------|
| `-T0` | Paranoid | IDS'ten kaçınma, çok yavaş |
| `-T1` | Sneaky | IDS'ten kaçınma |
| `-T2` | Polite | Bant genişliğini düşük tutma |
| `-T3` | Normal | Varsayılan |
| `-T4` | Aggressive | Hızlı sonuç (lokal ağ için ideal) |
| `-T5` | Insane | En hızlı (paket kaybı riski) |

> **Kural:** Ağ dışı taramalarda T3-T4, ağ içi (lab) taramalarda T4-T5 tercih edilir.

## Port Durumları

Nmap altı farklı [[port|port]] durumu tanımlar:

| Durum | Açıklama |
|-------|----------|
| **open** | Port açık ve bir servis dinliyor |
| **closed** | Port erişilebilir ancak bir servis dinlemiyor |
| **filtered** | Bir [[firewall|güvenlik duvarı]] paketi engelliyor |
| **unfiltered** | Port erişilebilir ancak açık mı kapalı mı belirlenemiyor |
| **open\|filtered** | Açık mı filtrelenmiş mi belirlenemiyor |
| **closed\|filtered** | Kapalı mı filtrelenmiş mi belirlenemiyor |

## Etik ve Yasal Uyarı

Nmap'i yalnızca izinli olduğunuz sistemlerde kullanın. İzinsiz [[ag-tarama|ağ taraması]] birçok ülkede yasadışıdır. [[penetrasyon-testi|Penetrasyon testlerinde]] her zaman yazılı izin (ROE — Rules of Engagement) alınmalıdır.

## İlgili Sayfalar

- [[ag-tarama]] — Nmap'in temel kullanım alanı
- [[port]] — Nmap'in taradığı temel birim
- [[nse]] — Nmap Scripting Engine detaylı sayfası
- [[penetrasyon-testi]] — Nmap'in kullanıldığı süreç
- [[zafiyet-analizi]] — NSE scriptleri ile otomatik zafiyet tespiti
- [[firewall]] — Port filtreleme yapan savunma mekanizması
- [[metasploitable]] — Nmap ile taranarak hacklenen lab makinesi
- [[ctf]] — CTF çözmede nmap'in rolü
