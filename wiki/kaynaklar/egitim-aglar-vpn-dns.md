---
baslik: "Eğitim: Ağlar, VPN & DNS (Kaynak Özeti)"
etiketler: [kaynak, ag, vpn, dns, dark-web, anonimlik, egitim]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: [25 Ağlar Giriş_480p.mp4.txt, 26_Internet_Ağları_Nasıl_Çalışır.md, 27_VPN_ve_DNS.md, 28 VPN Kullanımı_480p.txt, 29 DNS Değiştirme_480p.txt, 30 Sorun Çözümleri ve Pratik VPN Kullanımları_480p.txt, 31 Dark Web Giriş_480p.txt, 32 Dark Web Nedir_480p.txt, 33 Tor Browser Yüklemek_480p.txt, 34 Dark Web'de Gezinmek_480p.txt]
---

# Eğitim: Ağlar, VPN & DNS

> **Kaynak dosyalar:** Ders 25–34 (10 dosya)
> **İşlenme tarihi:** 2026-04-08

## Özet

Bu ders grubu, ağ temellerini ([[ip-adresi|IP adresleri]], public vs. lokal), [[vpn|VPN]] kullanımını, [[dns|DNS]] değiştirmeyi, [[anonimlik|anonimlik]] kavramını ve [[dark-web|Dark Web]]'e [[tor-browser|Tor Browser]] ile erişimi kapsar.

## Temel Çıkarımlar

1. **İki tür IP adresi vardır:** Public IP (modeme ait, dışarıdan görünen) ve lokal/yerel IP (192.168.x.x, sadece iç ağda).
2. **VPN, public IP adresini gizler** — istekler VPN sunucusu üzerinden yönlendirilir, böylece farklı bir konumdan geliniyormuş gibi görünür.
3. **DNS, domain adlarını IP adreslerine çözümler** — `google.com` → `172.217.169.206`. DNS değiştirmek ek gizlilik sağlar.
4. **OpenVPN + VPNBook** ile [[kali-linux|Kali Linux]]'te ücretsiz VPN kullanılabilir.
5. **DNS değiştirmek için** `/etc/resolv.conf` dosyası düzenlenir (Google: 8.8.8.8 / 8.8.4.4, Cloudflare: 1.1.1.1).
6. **Dark Web**, normal tarayıcılarla erişilemeyen .onion uzantılı sitelerden oluşur — yasa dışı içerikler barındırabilir.
7. **Tor Browser**, dark web'e erişim sağlar ve kullanıcının anonimliğini artırır. Kali'de root kontrolü kaldırılarak çalıştırılır.
8. **Hidden Wiki**, dark web'deki .onion sitelerinin dizini olarak kullanılır.
9. **%100 anonimlik yoktur** — devletler VPN sunucu sahipleriyle iletişime geçebilir.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- [[vpn]] — Kavram sayfası oluşturuldu
- [[dns]] — Kavram sayfası oluşturuldu
- [[dark-web]] — Kavram sayfası oluşturuldu
- [[anonimlik]] — Kavram sayfası oluşturuldu
- [[tor-browser]] — Varlık sayfası oluşturuldu
- [[ip-adresi]] — Kavram sayfası oluşturuldu

## İlgili Sayfalar

- [[vpn]] — Public IP gizleme aracı
- [[dns]] — Domain adı çözümleme sistemi
- [[dark-web]] — Tor ağı üzerinden erişilen gizli web
- [[tor-browser]] — Dark web'e erişim tarayıcısı
- [[kali-linux]] — Uygulamaların yapıldığı işletim sistemi
