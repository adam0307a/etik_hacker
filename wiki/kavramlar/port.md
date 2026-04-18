---
baslik: "Port"
etiketler: [kavram, ag, port, tcp, udp]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [nmap-ile-ag-tarama-temel-bilgiler.md]
---

# Port

**Port**, bir bilgisayardaki ağ servislerinin iletişim için kullandığı mantıksal erişim noktasıdır. 0 ile 65535 arasında numaralandırılır ve [[tcp|TCP]] veya [[udp|UDP]] protokolleri üzerinden çalışır.

## Port Aralıkları

| Aralık | Adı | Kullanım |
|--------|-----|----------|
| 0–1023 | Well-known Ports | Standart servisler (HTTP, SSH, FTP vb.) |
| 1024–49151 | Registered Ports | Uygulamalar tarafından kayıtlı |
| 49152–65535 | Dynamic/Private Ports | Geçici bağlantılar için kullanılır |

## Yaygın Portlar

| Port | Protokol | Servis |
|------|----------|--------|
| 21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 8080 | TCP | HTTP Proxy |

## Port Durumları

[[nmap|Nmap]] gibi tarama araçları portları şu durumlarla sınıflandırır:

- **open** — Port açık, bir servis aktif olarak dinliyor
- **closed** — Port erişilebilir ama dinleyen servis yok
- **filtered** — [[firewall|Güvenlik duvarı]] trafiği engelliyor, durum belirlenemiyor

## Güvenlik Açısından Önemi

Açık portlar potansiyel saldırı yüzeyi oluşturur. [[penetrasyon-testi|Penetrasyon testinde]]:

- Gereksiz açık portlar kapatılmalı
- Çalışan servislerin güncel ve yamalı olması sağlanmalı
- [[firewall|Güvenlik duvarı]] kuralları ile erişim kısıtlanmalı

## İlgili Sayfalar

- [[ag-tarama]] — Port taramanın yapıldığı süreç
- [[nmap]] — En yaygın port tarama aracı
- [[firewall]] — Port erişimini kontrol eden savunma katmanı
- [[tcp]] — Bağlantı odaklı iletişim protokolü
- [[udp]] — Bağlantısız iletişim protokolü
