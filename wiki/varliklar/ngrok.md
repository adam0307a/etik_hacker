---
baslik: "Ngrok"
etiketler: [arac, ngrok, port-yonlendirme, tunelleme, dis-ag]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [105 Ngrok Ayarları.txt, 106 Kamera Konum ve Mikrofon Ele Geçirmek.txt]
---

# Ngrok

**Ngrok**, NAT (Ağ Adresi Çevirisi) ve güvenlik duvarları ardında olan lokal (yerel ağdaki) sunucuları güvenli tüneller açarak tüm dünyaya açık (public) internet ortamına bağlayan bir yönlendirme/tünelleme (tunneling) servisidir. 

Siber güvenlikte, özellikle sızma testleri veya "ters bağlantı" (reverse shell) senaryolarında saldırganın yerel cihazındaki bir servisi kolaylıkla dış ağdaki kurbana eriştirilebilmesi amacıyla kullanılır. 

## Temel Kullanım Alanları (Siber Güvenlikte)

1. **Localhost'u Dış Ağa Açmak:** Bilgisayarda çalışan sahte bir oltalama sitesini ([[stormbreaker]] vb.) internetteki herhangi bir kullanıcıya bir URL olarak kolayca sunmak.
2. **Reverse TCP/HTTP Tünelleme:** Geliştirilen bir [[zararli-yazilim|Backdoor]]'u dış ağlara (internet dışındaki kurbanlara) gönderirken, kurbanın bilgisayarının, `ngrok` köprüsü vasıtasıyla penetrasyon test uzmanının bilgisayarına geri bağlantı atabilmesini sağlamak.

## Kurulum ve İzleme

1. Sitesi (ngrok.com) üzerinden üye olunarak benzersiz bir `Authtoken` (yetkilendirme jetonu) alınır.
2. Binary zip halde indirilip `/usr/local/bin/` veya aktif test dizinine çıkartılır.

```bash
# Tokenın yetkilendirmesi (Sadece bir kez)
./ngrok authtoken YYOUR_AUTH_TOKEN

# 2525 portunda dinlenen bir HTTP servisini internete açma:
./ngrok http 2525

# 4444 portunda dinlenen bir TCP bağlantısını internete açma (Ters bağlantı shell'leri için)
./ngrok tcp 4444
```

Başlatıldığında terminal penceresinde `Forwarding: https://XXXXX.ngrok-free.app -> http://localhost:2525` yazısı belirir. Bu Public URL artık test için dış servislere atılabilir.

## Dezavantajları (Siber Testler İçin)
- Ücretsiz sürümleri geçici (Ephemeral) IP ve alan adları sunar; program yeniden başlatıldığında port ve hostname bilgileri tamamen değişir. (Kalıcı bir truva atı servisi barındırılamaz).
- Browser (web) saldırılarında sayfa başında büyük uyarıcı bilgilendirme popup'ı (Phishing Warning) çıkartabilir.

## İlgili Sayfalar
- [[stormbreaker]] — Ngrok ile internette sıkça koşturulan eğitim aracı.
- [[zararli-yazilim]] — Dış ağa açılan tüneller yardımıyla backdoor'lar erişim sağlar.
