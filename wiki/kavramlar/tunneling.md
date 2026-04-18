---
baslik: "Tunneling (Tünelleme Servisleri)"
etiketler: [kavram, tunneling, dis-ag, port-yonlendirme, ngrok]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 3
ilgili_kaynaklar: [128 Dış Ağda Çalışma Opsiyonları.txt, 129 Tunneling Service Nedir.txt, 131 Dinleyiciyi Çalıştırmak.txt]
---

# Tunneling (Tünelleme Servisleri)

Zafiyet analizlerinde ve zararlı yazılım dağıtımında saldırganın kendi makinesinin (Örn: Kali Linux), modem ve güvenlik duvarlarının arkasında kalan "Yerel (Lokal) IP" adresini doğrudan dış ağlara (Public Web) açabilmesini sağlayan sisteme **Tunneling (Tünelleme)** denir.

## Siber Güvenlikteki Avantajları

Eski yöntem olan **Port Forwarding (Modem Port Yönlendirme)** sisteminde saldırgan, kurbana hazırladığı zararlının dinleme portu olarak kendi *Gerçek Statik IP*'sini vermek zorundadır. Tünelleme servisleri bu sorunu iki şekilde çözer:

1. **Bağımsızlık:** Ortamdaki kablosuz ağa veya doğrudan modem donanım ayarlarına erişim ihtiyacı yoktur. Her ağ topolojisinde çalışır.
2. **Kimlik Gizleme (Anonimlik):** Kurban cihaza gönderilen zararlı yazılım (.exe), saldırgana değil; *Tünel sunucusuna* (Örn: `0.tcp.ngrok.io`) bağlanır. Tünel sunucusu da arkada açık tutulan güvenli tünelden bu paketleri saldırganın makinesine `localhost` üzerinden geri paslar.

## Süreç Özeti (Ters Bağlantı / Reverse TCP)

- **Araç başlatılır:** `./ngrok tcp 4242`
- **Dış IP alınır:** Sistem `0.tcp.ngrok.io:11620 -> localhost:4242` adresi çevirisine başlar.
- **Zararlı yaratılır:** İçerisine geri dönüş kimliği olarak LocalHost (*Saldırgan IP'si*) değil, `0.tcp.ngrok.io` ve port `11620` yazılır.
- **Dinleyici Başlatılır:** Metasploit, kendi sistemindeki (`0.0.0.0:4242`) trafiği dinlemeye başlar.

## İlgili Araçlar
- [[ngrok]] — En popüler ücretsiz HTTP/TCP tünelleme aracı.
- **Serveo, LocalTunnel** — Diğer tünel alternatifleri.
