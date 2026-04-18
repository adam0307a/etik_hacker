---
baslik: "VirtualBox"
etiketler: [arac, sanallastirma, virtualbox, oracle]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [7_Kalı_Linux_İndirmek.md, 9_Kalı_Linux_Yüklemek.md]
---

# VirtualBox

**VirtualBox**, Oracle tarafından geliştirilen ücretsiz ve açık kaynaklı bir [[sanal-makine|sanallaştırma]] yazılımıdır. Etik hacking eğitimlerinde [[kali-linux|Kali Linux]] gibi işletim sistemlerini güvenli bir ortamda çalıştırmak için kullanılır.

## Genel Bilgiler

| Özellik | Değer |
|---------|-------|
| **Geliştirici** | Oracle |
| **Lisans** | Ücretsiz, açık kaynak |
| **Platformlar** | Windows, macOS, Linux |
| **Alternatif** | VMware (ücretli) |

## Neden VirtualBox?

- **Ücretsiz:** VMware'in aksine hiçbir ücret gerektirmez
- **Güvenli ortam:** Sanal makinede yapılan hatalar ana sistemi etkilemez
- **Kolay geri dönüş:** Makine bozulursa silinip yeniden kurulabilir
- **Snapshot desteği:** Herhangi bir anda anlık görüntü alınabilir

## Kali Linux Kurulumu

1. kali.org → Virtual Machines → VirtualBox 64-bit seçeneğinden OVA veya 7Z dosyasını indir
2. **OVA dosyası:** Çift tıkla → Import → Otomatik eklenir
3. **7Z dosyası:** Zipten çıkar → `.vbox` dosyasına çift tıkla → Otomatik eklenir
4. Ayarları yapılandır (RAM, CPU, Network)
5. Başlat

## Önemli Ayarlar

| Ayar | Önerilen Değer |
|------|---------------|
| **RAM** | 1024–2048 MB |
| **CPU** | 1–2 işlemci |
| **Network** | NAT Network |
| **Promiscuous Mode** | Allow All |
| **Video Memory** | Yeşil aralıkta kalması yeterli |

> **Not:** Ayırdığınız RAM ve CPU, sanal makine kapatıldığında ana sisteme geri döner.

## Sorun Giderme

- **64-bit seçeneği görünmüyor:** BIOS'tan sanallaştırmayı (Virtualization/VT-x) etkinleştirmek gerekir
- **Makine açılmıyor:** "Gözetimsiz Başlat" (Headless Start) denenebilir
- **Disk bulunamıyor:** Storage ayarlarından VDI dosyasını manuel ekleyin

## İlgili Sayfalar

- [[kali-linux]] — VirtualBox üzerinde çalıştırılan ana işletim sistemi
- [[sanal-makine]] — VirtualBox'ın sağladığı sanallaştırma kavramı
- [[linux]] — Çalıştırılan işletim sistemi ailesi
