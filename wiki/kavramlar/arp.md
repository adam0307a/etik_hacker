---
baslik: "ARP Protokolü"
etiketler: [arp, protokol, ag-ici, mitm]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 2
ilgili_kaynaklar: [60 ARP Nedir.txt, 61 ARP Poison.txt]
---

# ARP Protokolü (Address Resolution Protocol)

ARP (Address Resolution Protocol — Adres Çözümleme Protokolü), ağ katmanındaki **IP adreslerini** veri bağlantı katmanındaki **MAC adresleriyle** eşleştirmek için kullanılan temel bir protokoldür.

## Nasıl Çalışır?

1. **ARP İsteği (Who has?):** Bir cihaz, ağdaki belirli bir IP adresinin MAC adresini öğrenmek için broadcast (yayın) paketi gönderir
2. **ARP Yanıtı:** İlgili IP adresine sahip cihaz, kendi MAC adresini içeren bir yanıt döndürür
3. **ARP Tablosu:** Eşleşmeler cihazın yerel ARP tablosunda saklanır (`arp -a` ile görüntülenir)

## Güvenlik Zafiyeti

ARP protokolünün kritik bir güvenlik açığı vardır: **soru sormadan da cevap alabilir.** Bu, saldırganların sahte ARP yanıtları göndererek kendilerini modem veya başka bir cihaz olarak tanıtmasına olanak tanır.

## ARP Spoofing / ARP Poisoning

ARP zehirlemesi (ARP Poisoning), bu zafiyeti kullanarak gerçekleştirilen bir [[ortadaki-adam-saldirisi]] tekniğidir:

- Saldırgan, **modeme** "Ben hedef bilgisayarım" der
- Saldırgan, **hedef bilgisayara** "Ben modemim" der
- Böylece tüm trafik saldırganın üzerinden geçer

### Tespit Yöntemi

Windows'ta `arp -a` komutunu çalıştırarak ARP tablosundaki eşleşmelere bakılır. Eğer **iki farklı IP adresinde aynı MAC adresi** gözüküyorsa, ARP saldırısı altında olunduğu anlaşılır.

### Uygulama

ARP Spoofing saldırısı için üç temel adım gerekir:

1. **IP Forwarding'i etkinleştirmek:** `echo 1 > /proc/sys/net/ipv4/ip_forward`
2. **Hedefe karşı spoofing:** `arpspoof -i eth0 -t <hedef_ip> <modem_ip>`
3. **Modeme karşı spoofing:** `arpspoof -i eth0 -t <modem_ip> <hedef_ip>`

> **Not:** IP forwarding etkin olmazsa hedefin internet bağlantısı kesilir.

## Kullanılan Araçlar

- **arpspoof:** Manuel ARP saldırı aracı (dsniff paketi)
- [[bettercap]]: Otomatik ARP spoofing ve sniffing
- [[wireshark]]: Yakalanan paketleri analiz etme
- **net.discover / netdiscover:** ARP yayını ile ağ keşfi

## İlgili Sayfalar

- [[ortadaki-adam-saldirisi]]
- [[mac-adresi]]
- [[ip-adresi]]
- [[bettercap]]
- [[wireshark]]
- [[ag-tarama]]
- [[port]]
