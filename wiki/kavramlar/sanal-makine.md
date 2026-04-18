---
baslik: "Sanal Makine"
etiketler: [kavram, sanallastirma, sanal-makine, guvenli-ortam]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 2
ilgili_kaynaklar: [7_Kalı_Linux_İndirmek.md, 9_Kalı_Linux_Yüklemek.md]
---

# Sanal Makine (Virtual Machine)

**Sanal makine (Virtual Machine — VM)**, bir bilgisayarın içinde yazılımsal olarak oluşturulan sanal bir bilgisayardır. Ana işletim sistemi üzerinde çalışır ve kendi bağımsız işletim sistemine sahiptir.

## Neden Kullanılır?

Etik hacking ve siber güvenlik eğitimlerinde sanal makineler tercih edilir çünkü:

- **Güvenli ortam:** Yanlış bir komut veya işlem ana sistemi etkilemez
- **Kolay geri dönüş:** Bozulan makine silinip dakikalar içinde yeniden kurulabilir
- **Snapshot:** Herhangi bir anda makinenin anlık görüntüsü alınarak daha sonra o noktaya dönülebilir
- **İzolasyon:** Zararlı yazılım testleri ana sistemden bağımsız yapılabilir
- **Çoklu ortam:** Aynı anda birden fazla işletim sistemi çalıştırılabilir (ör. hem [[kali-linux]] hem [[metasploitable]])

## Sanallaştırma Yazılımları

| Yazılım | Ücretsiz mi? | Notlar |
|---------|-------------|--------|
| [[virtualbox]] | ✅ Evet | En yaygın, Oracle tarafından geliştirilir |
| **VMware Workstation** | ❌ Ücretli | Profesyonel kullanım |
| **VMware Player** | ✅ Kısmen | Sınırlı özellikler |
| **Hyper-V** | ✅ Evet | Windows'a dahil (Pro sürüm) |

## Temel Kavramlar

| Kavram | Açıklama |
|--------|----------|
| **Host** | Ana bilgisayar (gerçek makine) |
| **Guest** | Sanal makine üzerinde çalışan işletim sistemi |
| **OVA dosyası** | Önceden yapılandırılmış sanal makine paketi |
| **VDI dosyası** | VirtualBox disk imajı |
| **ISO dosyası** | İşletim sistemi kurulum diski görüntüsü |
| **Snapshot** | Sanal makinenin belirli bir andaki anlık görüntüsü |
| **NAT Network** | Sanal makinelerin birbirleriyle ve internete bağlanma yöntemi |
| **Bare Metal** | Ana bilgisayara doğrudan kurulum |
| **Dual Boot** | Aynı bilgisayarda iki işletim sistemi |

## Etik Hacking'te Kullanım

Tipik bir etik hacking lab ortamı:

1. **Saldırgan makine:** [[kali-linux]] — araçlar ve saldırı platformu
2. **Hedef makine:** [[metasploitable]] veya DVWA — zafiyetli sistemler
3. **Ağ:** NAT Network ile her iki makine aynı sanal ağda birbirine bağlı

> Bu yapı sayesinde herhangi bir gerçek sisteme zarar vermeden güvenli bir şekilde [[penetrasyon-testi|penetrasyon testi]] pratiği yapılabilir.

## İlgili Sayfalar

- [[virtualbox]] — En yaygın sanallaştırma aracı
- [[kali-linux]] — Sanal makinede çalıştırılan saldırgan işletim sistemi
- [[metasploitable]] — Sanal makinede çalıştırılan zafiyetli hedef sistem
- [[penetrasyon-testi]] — Sanal makine ortamında gerçekleştirilen süreç
