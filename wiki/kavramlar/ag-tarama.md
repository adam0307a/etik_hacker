---
baslik: "Ağ Tarama"
etiketler: [kavram, ag-tarama, kesfif, ag-guvenligi]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [nmap-ile-ag-tarama-temel-bilgiler.md]
---

# Ağ Tarama (Network Scanning)

**Ağ tarama (Network Scanning)**, bir ağdaki aktif cihazları, açık [[port|portları]], çalışan servisleri ve potansiyel [[zafiyet-analizi|zafiyetleri]] tespit etme sürecidir. [[penetrasyon-testi|Penetrasyon testinin]] keşif (Reconnaissance) aşamasının temel bileşenidir.

## Neden Gereklidir?

Ağ tarama, bir hedef sistem veya ağ hakkında bilgi toplamak için kullanılır. Bu bilgi:

- Ağın topolojisini anlamak
- Potansiyel saldırı yüzeyini belirlemek
- Çalışan servisler ve versiyonlarındaki zafiyetleri tespit etmek
- Güvenlik denetimi ve uyumluluk kontrolü yapmak

amacıyla kullanılır.

## Tarama Türleri

### 1. Host Keşfi (Host Discovery)
Ağda hangi cihazların aktif olduğunu belirler. Ping sweep, ARP tarama gibi teknikler kullanılır.

### 2. Port Tarama (Port Scanning)
Hedef cihazdaki açık [[port|portları]] tespit eder. En yaygın araç [[nmap|Nmap]]'tir.

Temel port tarama yöntemleri:
- **TCP SYN Tarama:** Yarı açık tarama, hızlı ve gizli
- **TCP Connect Tarama:** Tam bağlantı kurar, loglara düşer
- **UDP Tarama:** UDP portlarını kontrol eder
- **FIN/Xmas/Null Tarama:** [[firewall|Güvenlik duvarı]] atlatma teknikleri

### 3. Servis ve Versiyon Tespiti (Service Enumeration)
Açık portlarda hangi servislerin çalıştığını ve versiyonlarını belirler. Bu bilgi, bilinen [[zafiyet-analizi|zafiyetleri]] aramak için kritiktir.

### 4. İşletim Sistemi Tespiti (OS Fingerprinting)
TCP/IP yığını davranışlarından hedefin işletim sistemini tahmin eder.

## Yaygın Araçlar

| Araç | Kullanım Alanı |
|------|----------------|
| [[nmap]] | Kapsamlı ağ tarama ve keşif |
| [[masscan]] | Çok hızlı port tarama (büyük ağlar) |
| [[rustscan]] | Nmap'i hızlandıran modern araç |
| [[zmap]] | İnternet çapında tarama |
| [[angry-ip-scanner]] | Basit, GUI tabanlı IP tarayıcı |

## Tarama Aşamaları

Tipik bir ağ tarama süreci şu adımları izler:

1. **Kapsam belirleme:** Hangi IP aralığı ve portlar taranacak?
2. **Host keşfi:** Aktif cihazları tespit et
3. **Port tarama:** Açık portları bul
4. **Servis tespiti:** Portlardaki servisleri ve versiyonları belirle
5. **Zafiyet tespiti:** Bilinen zafiyetleri kontrol et
6. **Raporlama:** Bulguları belgele

## Etik ve Yasal Boyut

İzinsiz ağ taraması birçok yargı alanında yasadışıdır. Etik hackerlar:

- Her zaman yazılı izin (ROE) alır
- Yalnızca belirlenen kapsam dahilinde tarar
- Bulguları sorumlu bir şekilde raporlar

## İlgili Sayfalar

- [[nmap]] — En yaygın ağ tarama aracı
- [[port]] — Ağ taramanın temel hedefi
- [[penetrasyon-testi]] — Ağ taramanın yapıldığı süreç
- [[zafiyet-analizi]] — Tarama sonuçlarının değerlendirilmesi
- [[firewall]] — Ağ taramayı engelleyebilen savunma mekanizması
