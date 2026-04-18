---
baslik: "Linux"
etiketler: [kavram, isletim-sistemi, linux, acik-kaynak]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 7
ilgili_kaynaklar: [7_Kalı_Linux_İndirmek.md, 9_Kalı_Linux_Yüklemek.md, 20_Yetki_Farklılıkları.md, 21_Linux_Klasörleri.md, 22_Linux_Paket_Yöneticileri.md, 23_Nano.md, 24_Linux_Son_Komutlar.md]
---

# Linux

**Linux**, açık kaynaklı, ücretsiz ve topluluk tarafından geliştirilen bir işletim sistemi ailesidir. İnternetin büyük çoğunluğu Linux sunucuları üzerinde çalışır. Siber güvenlik ve [[penetrasyon-testi|penetrasyon testi]] alanında Linux bilgisi temel bir gerekliliktir.

## Neden Linux Öğrenmeliyiz?

- **Sunucuların çoğu Linux kullanır** — web sunucuları, bulut altyapıları
- **Siber güvenlik araçlarının çoğu Linux için geliştirilmiştir**
- **Ücretsiz ve açık kaynaklı** — herkes indirebilir, kullanabilir ve kendi dağıtımını oluşturabilir
- **Terminal odaklı çalışma** — sunucularda GUI (grafik arayüz) olmaz, her şey terminalden yapılır

## Popüler Dağıtımlar (Distributions)

| Dağıtım | Kullanım Alanı |
|----------|----------------|
| [[kali-linux]] | Penetrasyon testi ve siber güvenlik |
| **Ubuntu** | Sunucular, masaüstü kullanımı |
| **Debian** | Kararlı sunucu sistemleri, Kali'nin temeli |
| **Parrot OS** | Siber güvenlik (Kali alternatifi) |
| **BlackArch** | Arch tabanlı güvenlik dağıtımı |
| **Linux Mint** | Masaüstü kullanımı, başlangıç dostu |

## Kullanıcı ve Yetki Sistemi

Linux'te kullanıcı yetkileri çok önemlidir:

- **root** — Süper kullanıcı, sınırsız yetki. Yanlış kullanım sistemi çökertebilir.
- **Normal kullanıcı** — Kendi dizini içinde çalışır, sistem dosyalarına yazamaz.
- **sudo** — Normal kullanıcıya geçici root yetkisi verir.

```bash
# Root'a geçiş
sudo su

# Tek komut için root yetkisi
sudo <komut>

# Root'tan çıkış
exit
```

## Dosya Sistemi Yapısı

Linux'te her şey kök dizini `/` altında organize edilir. Windows'taki `C:\` yapısından farklı olarak tek bir ağaç yapısı vardır. Detaylar için bkz. [[kali-linux#Linux Dosya Sistemi]].

## Paket Yöneticileri

Farklı dağıtımlarda farklı paket yöneticileri kullanılır:

| Paket Yöneticisi | Dağıtımlar |
|-------------------|-----------|
| **APT** | Debian, Ubuntu, [[kali-linux]] |
| **YUM / DNF** | CentOS, Fedora, RHEL |
| **Pacman** | Arch Linux, BlackArch |

## Temel Araçlar

- **Nano** — Terminal tabanlı basit metin editörü (`nano dosya.txt`)
- **Vim** — İleri seviye metin editörü (daha zor ama güçlü)
- **cat** — Dosya içeriğini okuma
- **ifconfig** — Ağ yapılandırma bilgilerini görme

## İlgili Sayfalar

- [[kali-linux]] — Siber güvenlik için kullanılan Linux dağıtımı
- [[sanal-makine]] — Linux'ün güvenli bir ortamda çalıştırılması
- [[virtualbox]] — Linux için sanallaştırma aracı
- [[penetrasyon-testi]] — Linux bilgisi gerektiren alan
