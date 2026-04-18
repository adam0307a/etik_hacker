---
baslik: "Kalıcılık (Persistence)"
etiketler: [kavram, kalicilik, post-exploitation, backdoor, registery]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [152 Bağlantıyı Sürdürülebilir Hale Getirmek.txt]
---

# Kalıcılık (Persistence / Sürdürülebilir Bağlantı)

Siber dünyasında bir makineden alınan ilk uzaktan erişimin (Reverse Shell vb.), makine donanımsal olarak kapatıldığında (veya format atıldığında) saldırgan tarafından yeniden ele geçirilmesine olanak tanıyan arka kapı (Backdoor) kancalarının hedefe sistem düzeyinde entegre edilmesine **Kalıcılık (Persistence)** adı verilir.

Kalıcılık modülleri eksik uygulanırsa, kullanıcı bilgisayarı yeniden başlattığında tüm session silinir. 

## İşleyiş

Hedefe ilk erişim sağlandıktan hemen sonra (Bakınız: [[post-exploitation]]), Metasploit'ten `local_persistence` modülü çağrılır.
- Kurban donanımı çalıştırıldığında (Boot), işletim sistemi daha kullanıcı hesabı giriş ekranına bile gelmeden arka planda Windows Kayıt Defterinde (`Regedit`) tanımlanmış Başlangıç (Startup) Servislerini ateşler.
- Hazırlanan kalıcılık mekanizması, zararlı yazılımımızı maskelenmiş bir servis ismiyle (örn: `win-explorer-update.exe`) bu kayıt defterlerine gömer ve sisteme kendisini "gecikmeli bir şekilde" (Delay 10) her açılışta başlatması yetkisini verir.

Zararsız görünen bu servis her açılışta yeniden hacker'ın Tünelleme URL'sine bağlanmaya çalışacağı için, hacker ömür boyu bu bağlantıyı garantiye almış olur.

## İlgili Sayfalar
- [[meterpreter]] — Bu servis entegrasyonu tamamen meterpreter üzerinden komut edilir.
- [[tunneling]] — Yeniden başlatan makine local ağı terk etse bile internet var oldukça tunneling adresine otomatik başvurur.
