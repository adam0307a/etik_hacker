---
baslik: "Bilgi Toplama (Information Gathering)"
etiketler: [kavram, bilgi-toplama, osint, kesif, reconnaissance]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 5
ilgili_kaynaklar: [159 Websitesi Hacklemek Giriş.txt, 161 Yeniden Maltego.txt, 162 Netcraft.txt, 163 Ters IP Araması.txt, 164 Whois Sorgusu.txt]
---

# Bilgi Toplama (Information Gathering / Reconnaissance)

**Bilgi Toplama (Keşif)**, profesyonel bir sızma testinin (Penetration Test) veya siber saldırının %80'ini kapsayan ilk ve en kritik safhasıdır. Hedef (Kurum, ağ veya birey) hakkında saldırı stratejisini belirlemeye yetecek kadar zafiyet haritası çıkarma işlemidir.

İki türe ayrılır:
1. **Pasif Bilgi Toplama (OSINT vb.):** Hedef sistemle hiçbir ağ teması kurulmaz (Hedef loglarına düşülmez). İnternette zaten iz bırakmış açık kaynak (Whois, Netcraft, Arama Motorları, Shodan) platformları kullanılarak şirket IP'leri vb. tespit edilir. 
2. **Aktif Bilgi Toplama:** Hedefle iletişim kurulur. `NMAP` taraması yapılarak hedefin açık portlarına paketler fırlatılır veya [[dirb]] gibi araçlarla sunucuda dizin taranarak loglara bir miktar iz bırakılır.

## Temel Taktikler ve Sorular
- Hedef nerede barındırılıyor? (Hosting, Cloud)
- Arka planda sunucu olarak ne dönüyor? (Apache, IIS vs. Sürümü nedir?)
- Hangi dille yazılmış? (PHP algılanırsa siteye PHP Reverse shell atılır)
- Aynı Reverse IP üzerinde host edilen "daha zayıf" hedef siteler var mı?

## İlgili Araçlar
- [[maltego]] — Bireyler ve elektronik ağları zihin haritası gibi döken efsanevi OSINT çözümü.
- [[shodan]] — İnternete sadece IP katmanıyla bağlanmış sistemleri endeksleyip bulan yapılar.
