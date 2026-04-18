---
baslik: "Eğitim: Dış Ağ & Tunneling (Kaynak Özeti)"
etiketler: [kaynak, tunneling, dis-ag, ngrok, no-ip, msfvenom]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: [127 Dış Ağ Giriş.txt, 128 Dış Ağda Çalışma Opsiyonları.txt, 129 Tunneling Service Nedir.txt, 130 Msfvenom.txt, 131 Dinleyiciyi Çalıştırmak.txt, 132 Sahte Oyun Giriş.txt, 133 Dış Ağda Beef Saldırısı.txt, 135 Ubuntu Sunucu Oluşturma.txt, 136 Oyun Websitesi Yapmak.txt, 137 Beef Kurmak.txt, 138 Beef'i Dışarıda Çalıştırmak.txt, 139 Oyuna Javascript Eklemek.txt, 140 No IP Nedir.txt, 141 Telefonu Hack'lemek.txt, 142 Kendimizi Korumak.txt]
---

# Eğitim: Dış Ağ & Tunneling

> **Kaynak dosyalar:** Ders 127–142 (15 dosya)
> **İşlenme tarihi:** 2026-04-08

## Özet

Bu eğitim bloğunda, daha önce sadece yerel ağda (Local Network / NAT arkasında) yapılan saldırıların ([[zararli-yazilim|Backdoor]] iletişimi, [[beef]] tarayıcı sömürüsü) **Tünelleme (Tunneling)** servisleri vasıtasıyla dış ağlarda (Public İnternet) nasıl uygulanabileceği gösterilmiştir. Modem port yönlendirme zahmetlerinden ve statik IP problemlerinden kaçınmak adına, uzak sunucular (DigitalOcean) kurulmuş, [[ngrok]] ve [[no-ip]] gibi servisler üzerinden siber tehdit ağları oluşturulmuştur.

## Temel Çıkarımlar

1. **Dış Ağ Bağlantı Problemi:** Normal şartlarda Kali Linux yerel (10.0.x.x vb.) bir IP'ye sahip olduğu için, dünyanın başka ucundaki bir kurban makineye atılan virüsün geri dönüp dinleyiciyi (Meterpreter) bulması imkansızdır. Bunu çözmenin iki yolu vardır:
   - Modem Port Yönlendirme (Port Forwarding) – (Pratik değildir, gerçek IP açığa çıkar).
   - **Tünel Servisleri ([[tunneling]])** – (Örn: [[ngrok]], Serveo vb. Güvenli ve gizlidir).
2. **Payload (Zararlı) Üretimi:** Veil evresi bypass edildiğinde, dış ağ IP'leri (Ngrok IP'si vb.) verilerek konsol üzerinden hızlıca zararlı (.exe) üretmek için en sık kullanılan araç MSFVenom'dur. ([[msfvenom]])
3. **Uzak Sunucuda İstismar (Cloud Hacking):** Kurbanı inandırmak için (Örn: "Ücretsiz 2048 Oyunu" adı altında) DigitalOcean vb. firmalardan bulut sunucu (Ubuntu) alınarak içerisine HTML oyun dosyaları yüklenir. Oyunu oynayan kurbanın tarayıcısında o sırada [[beef]] JavaScript kancası çalıştırılır.
4. **Dinamik DNS (DDNS / No-IP):** Sınama web sitelerinin IP adresi ile barındırılması her zaman profesyonellikten uzak (inanılmaz) durur. Ücretsiz bir şekilde bu rastgele sayısal IP'yi `free2048game.ddns.net` gibi bir alan adına bağlamak için [[no-ip]] DDNS servisleri kullanılır.
5. **Savunma:** Bütün BeEF JavaScript kancaları (`hook.js`) tarayıcının kaynak kodunda "Sayfa Kaynağını Görüntüle" yöntemiyle en sonda bariz olarak belli olur. Şüpheli sitelerde anında kaynak kodu incelenmelidir.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- [[tunneling]] — Kavram sayfası
- [[msfvenom]] — Varlık sayfası
- [[no-ip]] — Varlık sayfası
- [[beef]] — (Zaten oluşturulmuştu, dış ağ kabiliyeti bu eğitimle anlaşıldı).
- [[ngrok]] — (Zaten oluşturulmuştu, tunneling konseptinin ana aracıydı).
