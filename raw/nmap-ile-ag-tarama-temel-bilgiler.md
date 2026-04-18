# Nmap ile Ağ Tarama — Temel Bilgiler

Nmap (Network Mapper), ağ keşfi ve güvenlik denetimi için kullanılan açık kaynaklı bir araçtır. Gordon Lyon (Fyodor) tarafından 1997 yılında geliştirilmiştir ve günümüzde en yaygın kullanılan ağ tarama araçlarından biridir.

## Ne İşe Yarar?

Nmap, bir ağdaki cihazları tespit etmek, açık portları bulmak, çalışan servisleri belirlemek ve işletim sistemi tespiti yapmak için kullanılır. Penetrasyon testinin keşif (reconnaissance) aşamasında vazgeçilmez bir araçtır.

## Temel Tarama Türleri

### TCP SYN Tarama (-sS)
En popüler tarama türüdür. "Yarı açık" (half-open) tarama olarak da bilinir çünkü TCP bağlantısını tamamlamaz. Hızlıdır ve loglanma olasılığı düşüktür.

### TCP Connect Tarama (-sT)
Tam TCP el sıkışması (three-way handshake) yapar. Root/admin yetkisi gerektirmez ancak daha yavaştır ve loglara düşer.

### UDP Tarama (-sU)
UDP portlarını tarar. TCP'den daha yavaştır çünkü UDP bağlantısız (connectionless) bir protokoldür.

### Ping Tarama (-sn)
Port taraması yapmadan sadece hangi hostların aktif olduğunu tespit eder.

## Yaygın Kullanım Örnekleri

```bash
# Tek bir hedefi tara
nmap 192.168.1.1

# Bir ağı tara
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

Nmap'in en güçlü özelliklerinden biri NSE'dir. Lua dilinde yazılmış scriptler ile zafiyet tespiti, brute-force saldırıları, servis keşfi ve daha birçok otomatik test yapılabilir.

```bash
# Varsayılan scriptleri çalıştır
nmap -sC 192.168.1.1

# Belirli bir scripti çalıştır
nmap --script=http-title 192.168.1.1

# Zafiyet scriptlerini çalıştır
nmap --script=vuln 192.168.1.1
```

## Port Durumları

Nmap altı farklı port durumu tanımlar:

1. **open** — Port açık ve bir servis dinliyor
2. **closed** — Port erişilebilir ancak bir servis dinlemiyor
3. **filtered** — Bir güvenlik duvarı (firewall) paketi engelliyor
4. **unfiltered** — Port erişilebilir ancak açık mı kapalı mı belirlenemiyor
5. **open|filtered** — Açık mı filtrelenmiş mi belirlenemiyor
6. **closed|filtered** — Kapalı mı filtrelenmiş mi belirlenemiyor

## Etik ve Yasal Uyarı

Nmap'i yalnızca izinli olduğunuz sistemlerde kullanın. İzinsiz ağ taraması birçok ülkede yasadışıdır. Penetrasyon testlerinde her zaman yazılı izin (ROE — Rules of Engagement) alınmalıdır.

Kaynak: Nmap resmi belgeleri (nmap.org), CEH eğitim materyalleri
