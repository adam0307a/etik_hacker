---
baslik: "IP Adresi"
etiketler: [kavram, ip, ag, adres, protokol]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [26_Internet_Ağları_Nasıl_Çalışır.md, 27_VPN_ve_DNS.md]
---

# IP Adresi (Internet Protocol Address)

**IP adresi**, ağa bağlı her cihaza atanan benzersiz sayısal kimlik numarasıdır. İnternet üzerindeki tüm iletişim IP adresleri üzerinden gerçekleşir.

## IP Adresi Türleri

### Public (Kamuya Açık) IP
- Modeme atanan, internet üzerinden görünen adres
- Örnek: `85.103.42.15`
- `what is my IP` aratılarak öğrenilebilir
- Konumunuzu ve kimliğinizi tespit etmek için kullanılabilir
- [[vpn|VPN]] ile gizlenebilir

### Lokal (Yerel) IP
- Modem tarafından iç ağdaki cihazlara atanır
- Genelde `192.168.x.x` veya `10.0.x.x` ile başlar
- Dışarıdan erişilemez, paylaşmakta sakınca yoktur
- [[kali-linux|Kali Linux]]'te [[virtualbox|VirtualBox]] NAT Network kullanıldığında `10.x.x.x` olabilir

```bash
# Lokal IP öğrenme
ifconfig    # Linux / macOS
ipconfig    # Windows
```

### IPv4 ve IPv6

| Özellik | IPv4 | IPv6 |
|---------|------|------|
| **Format** | 4 oktet, noktayla ayrılmış (192.168.1.1) | 8 grup, iki nokta üst üste ile ayrılmış |
| **Adres uzunluğu** | 32 bit (~4.3 milyar adres) | 128 bit (neredeyse sınırsız) |
| **Örnek** | `85.103.42.15` | `2001:0db8:85a3::8a2e:0370:7334` |

## Ağ İletişim Akışı

1. Cihaz (telefon, laptop) → yerel IP ile modeme istek gönderir
2. Modem → public IP ile internete çıkar
3. Hedef sunucu → modeme yanıt gönderir
4. Modem → hangi cihazdan geldiğini bilerek (MAC adresi/yerel IP ile) cevabı doğru cihaza yönlendirir

## Güvenlik Açısından Önemi

- **Public IP paylaşmayın** — [[deauth-saldirisi|DoS saldırılarına]] hedef olabilirsiniz
- **IP gizleme:** [[vpn]] veya [[tor-browser]] kullanılır
- **[[penetrasyon-testi|Penetrasyon testinde]]** hedefin IP adresi ilk toplanan bilgilerden biridir

## İlgili Sayfalar

- [[vpn]] — Public IP'yi gizleme aracı
- [[dns]] — Domain adlarını IP adreslerine çevirir
- [[anonimlik]] — IP gizlemenin sağladığı gizlilik
- [[ag-tarama]] — IP adresleri üzerinden hedef keşfi
- [[nmap]] — IP tarama aracı
