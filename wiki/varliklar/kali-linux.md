---
baslik: "Kali Linux"
etiketler: [arac, linux, kali-linux, penetrasyon-testi, offensive-security]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 7
ilgili_kaynaklar: [7_Kalı_Linux_İndirmek.md, 9_Kalı_Linux_Yüklemek.md, 20_Yetki_Farklılıkları.md, 21_Linux_Klasörleri.md, 22_Linux_Paket_Yöneticileri.md, 23_Nano.md, 24_Linux_Son_Komutlar.md]
---

# Kali Linux

**Kali Linux**, [[penetrasyon-testi|penetrasyon testi]] ve siber güvenlik için özelleştirilmiş, Debian tabanlı bir [[linux|Linux]] dağıtımıdır. Offensive Security tarafından geliştirilir ve sürekli güncellenir.

## Genel Bilgiler

| Özellik | Değer |
|---------|-------|
| **Tam adı** | Kali Linux |
| **Geliştirici** | Offensive Security |
| **Temel** | Debian tabanlı |
| **Lisans** | Açık kaynak, ücretsiz |
| **Resmi site** | kali.org |
| **Güncelleme sıklığı** | ~3 ayda bir yeni sürüm |

## Neden Kali Linux?

Kali Linux, siber güvenlik araçlarının önceden yüklenmiş olarak geldiği bir dağıtımdır. Avantajları:

- **Araç zenginliği:** [[nmap]], [[metasploit]], [[burp-suite]], [[wireshark]] gibi yüzlerce araç önceden yüklü gelir
- **Endüstri standardı:** Penetrasyon testçileri ve etik hackerlar tarafından en yaygın kullanılan dağıtım
- **Sürekli güncelleme:** Offensive Security tarafından düzenli olarak güncellenir
- **Topluluk desteği:** Geniş kullanıcı tabanı ve kapsamlı belgelendirme

## Alternatifleri

| Dağıtım | Açıklama |
|----------|----------|
| **Parrot OS** | Kali'ye benzer, güvenlik odaklı Linux dağıtımı |
| **BlackArch** | Arch Linux tabanlı, çok sayıda güvenlik aracı içerir |
| **Ubuntu** | Genel amaçlı, sunucularda yaygın |
| **Debian** | Kali'nin temelini oluşturan kararlı dağıtım |

## Kurulum

Kali Linux genellikle [[virtualbox|VirtualBox]] veya VMware gibi [[sanal-makine|sanal makine]] yazılımları üzerine kurulur. Doğrudan bare metal (ana işletim sistemi) kurulum da mümkündür ancak **yeni başlayanlar için tavsiye edilmez**.

### VirtualBox ile Kurulum Adımları

1. **kali.org** → Virtual Machines → VirtualBox 64-bit OVA dosyasını indir (~3.7 GB)
2. OVA dosyasına çift tıkla → VirtualBox'a otomatik olarak eklenir
3. **Ayarlar:**
   - RAM: 1024–2048 MB (1 GB yeterli, 2 GB ideal)
   - CPU: 1–2 işlemci
   - Network: NAT Network seçilmeli, Promiscuous Mode → "Allow All"
4. **Başlat** tuşuna bas
5. Varsayılan giriş: Kullanıcı `kali`, Parola `kali`

### İlk Ayarlar

- **Klavye dili değiştirme:** Ayarlardan Türkçe klavye eklenebilir
- **Parola değiştirme:** `passwd` komutu ile (Türkçe karakter kullanmayın!)
- **Sistem güncelleme:** `apt update && apt upgrade`

## Kullanıcı Yetkileri

Kali Linux'te iki temel kullanıcı türü vardır:

| Kullanıcı | Yetki | Kullanım |
|-----------|-------|----------|
| **root** | En yetkili — her şeyi yapabilir, sistem dosyalarını silebilir | Araç çalıştırma, servis başlatma |
| **kali** (normal) | Sınırlı — kendi dizini dışına yazamaz, root dizinine giremez | Günlük kullanım |

- `sudo su` ile root'a geçiş yapılabilir
- `sudo <komut>` ile tek bir komutu root yetkisiyle çalıştırılabilir
- `exit` ile root'tan normal kullanıcıya dönülür

## Paket Yönetimi (APT)

Kali Linux, **APT (Advanced Package Tool)** paket yöneticisi kullanır:

```bash
# Paket listesini güncelle
apt update

# Tüm paketleri güncelle
apt upgrade

# Program yükle
apt install <paket-adı>

# Program ara
apt search <anahtar-kelime>
```

> **Not:** `apt` ve `apt-get` aynı paket yöneticisidir, ikisi de kullanılabilir.

## Temel Linux Komutları

| Komut | İşlev |
|-------|--------|
| `ls` | Dizindeki dosyaları listele |
| `ls -la` | Gizli dosyalar dahil detaylı listeleme |
| `cd <dizin>` | Dizin değiştir |
| `pwd` | Mevcut dizini göster |
| `cat <dosya>` | Dosya içeriğini oku |
| `touch <dosya>` | Boş dosya oluştur |
| `cp` | Kopyala |
| `mv` | Taşı/Yeniden adlandır |
| `rm` | Sil (`-rf` ile zorla ve alt klasörlerle) |
| `mkdir` | Klasör oluştur |
| `nano <dosya>` | Metin editörü ile dosya düzenle |
| `ifconfig` | Ağ bilgilerini (IP adresi vb.) göster |
| `passwd` | Parola değiştir |

## Linux Dosya Sistemi

| Dizin | İçerik |
|-------|--------|
| `/bin` | Kullanıcı komutları ve programları (binary) |
| `/sbin` | Sistem komutları (root gerektirir) |
| `/etc` | Konfigürasyon (ayar) dosyaları |
| `/home` | Kullanıcı dizinleri |
| `/root` | Root kullanıcısının dizini |
| `/var` | Değişken dosyalar (loglar, web sunucusu vb.) |
| `/tmp` | Geçici dosyalar |
| `/usr` | Kullanıcı uygulamaları ve paketler |
| `/boot` | Açılış dosyaları |
| `/lib` | Kütüphane dosyaları |
| `/dev` | Donanım dosyaları |
| `/proc` | Çalışan süreç bilgileri |
| `/mnt` | Geçici mount noktaları |
| `/media` | USB, CD-ROM gibi medya cihazları |
| `/srv` | Servis dosyaları |

## İlgili Sayfalar

- [[linux]] — Kali'nin temelini oluşturan işletim sistemi ailesi
- [[virtualbox]] — Kali'nin üzerinde çalıştırıldığı sanallaştırma aracı
- [[sanal-makine]] — Kali'nin çalıştırma ortamı
- [[penetrasyon-testi]] — Kali'nin birincil kullanım alanı
- [[nmap]] — Kali'de önceden yüklü gelen ağ tarama aracı
- [[metasploit]] — Kali'de önceden yüklü gelen exploit framework
