---
baslik: "Eğitim: Linux & Kali Linux Kurulumu (Kaynak Özeti)"
etiketler: [kaynak, linux, kali-linux, kurulum, egitim]
kategori: kaynak
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 0
ilgili_kaynaklar: [7_Kalı_Linux_İndirmek.md, 9_Kalı_Linux_Yüklemek.md, 20_Yetki_Farklılıkları.md, 21_Linux_Klasörleri.md, 22_Linux_Paket_Yöneticileri.md, 23_Nano.md, 24_Linux_Son_Komutlar.md]
---

# Eğitim: Linux & Kali Linux Kurulumu

> **Kaynak dosyalar:** `raw/7_Kalı_Linux_İndirmek.md`, `raw/9_Kalı_Linux_Yüklemek.md`, `raw/20_Yetki_Farklılıkları.md`, `raw/21_Linux_Klasörleri.md`, `raw/22_Linux_Paket_Yöneticileri.md`, `raw/23_Nano.md`, `raw/24_Linux_Son_Komutlar.md`
> **İşlenme tarihi:** 2026-04-08
> **Ders numaraları:** 7, 9, 20–24

## Özet

Bu ders grubu, [[kali-linux|Kali Linux]]'ün [[virtualbox|VirtualBox]] üzerine kurulumunu ve [[linux|Linux]] işletim sisteminin temel kullanımını kapsar. İndirme, kurulum, ayarlar, kullanıcı yetkileri, dosya sistemi yapısı, paket yönetimi ve metin editörü kullanımı adım adım anlatılır.

## Temel Çıkarımlar

1. **Kali Linux, etik hacking için özelleştirilmiş bir Linux dağıtımıdır** — Debian tabanlıdır ve Offensive Security tarafından geliştirilir.
2. **VirtualBox ile sanal makine olarak kurulması tavsiye edilir** — yanlış yapılan işlemler kolayca geri alınabilir, ana sistem etkilenmez.
3. **İki kullanıcı türü vardır:** `root` (en yetkili, her şeyi yapabilir) ve normal kullanıcı (ör. `kali` — sınırlı yetkilere sahip).
4. **`sudo` komutu** ile normal kullanıcı geçici olarak root yetkileriyle komut çalıştırabilir.
5. **Linux dosya sistemi** Windows'tan farklıdır: `/bin`, `/etc`, `/home`, `/var`, `/tmp` gibi özel amaçlı dizinler bulunur.
6. **APT paket yöneticisi** ile programlar kolayca kurulur: `apt update`, `apt install <paket>`.
7. **Nano**, terminalde dosya düzenlemek için kullanılan basit bir metin editörüdür.
8. **Temel Linux komutları:** `ls`, `cd`, `pwd`, `cat`, `touch`, `cp`, `mv`, `rm`, `ifconfig`, `passwd`.

## Kaynaktan Oluşturulan/Güncellenen Sayfalar

- [[kali-linux]] — Varlık sayfası oluşturuldu
- [[linux]] — Kavram sayfası oluşturuldu
- [[virtualbox]] — Varlık sayfası oluşturuldu
- [[sanal-makine]] — Kavram sayfası oluşturuldu

## İlgili Sayfalar

- [[kali-linux]] — Bu derslerin ana konusu
- [[linux]] — Öğrenilen temel işletim sistemi
- [[virtualbox]] — Kullanılan sanallaştırma aracı
- [[sanal-makine]] — Eğitim ortamı kavramı
