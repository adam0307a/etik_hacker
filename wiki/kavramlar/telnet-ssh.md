---
baslik: "Telnet ve SSH Karşılaştırması"
etiketler: [telnet, ssh, protokol, guvenlik, sifreleme]
kategori: kavram
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 1
ilgili_kaynaklar: [79 Telnet ve SSH.txt]
---

# Telnet ve SSH Karşılaştırması

Her iki protokol de uzaktaki bir bilgisayara/sunucuya bağlanıp komut çalıştırmak için kullanılır. Ancak güvenlik açısından ciddi farkları vardır.

## Karşılaştırma

| Özellik | Telnet | SSH |
|---------|--------|-----|
| **Port** | 23 | 22 |
| **Şifreleme** | ❌ Yok — düz metin | ✅ Var — trafik şifreli |
| **Güvenlik** | Çok güvensiz | Güvenli |
| **Kullanım** | Artık neredeyse kullanılmıyor | Standart uzak bağlantı protokolü |
| **MitM riski** | Yüksek — credential'lar okunabilir | Düşük — trafik şifrelenmiş |

## Wireshark ile Fark Gösterimi

### Telnet Trafiği
[[wireshark]]'ta `Follow TCP Stream` yapıldığında:
- Kullanıcı adı **düz metin** olarak görünür
- Parola **düz metin** olarak görünür
- Ortadaki adam tüm bilgileri okuyabilir

### SSH Trafiği
Wireshark'ta `Follow TCP Stream` yapıldığında:
- Şifreli karakter dizisi (encryption) görülür
- Kullanıcı adı ve parola **okunamaz**
- Ortadaki adam içeriği göremez

## Sızma Testi Perspektifi

Bir sunucuda Telnet açıksa:
- **Kritik risk** olarak raporlanmalıdır
- Hemen SSH'e geçilmesi tavsiye edilir
- Telnet trafiği [[ortadaki-adam-saldirisi]] ile kolayca yakalanabilir

## SSH Kullanımı

```bash
ssh kullanici@<sunucu_ip>
```

Bağlandıktan sonra uzak sunucuda Linux komutları çalıştırılabilir.

## İlgili Sayfalar

- [[port]]
- [[ortadaki-adam-saldirisi]]
- [[wireshark]]
- [[metasploitable]]
- [[sizma-testi-metodolojisi]]
