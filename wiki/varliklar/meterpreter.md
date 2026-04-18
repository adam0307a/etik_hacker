---
baslik: "Meterpreter"
etiketler: [arac, meterpreter, metasploit, backdoor, payload, shell]
kategori: varlik
olusturulma: 2026-04-08
guncelleme: 2026-04-10
kaynak_sayisi: 8
ilgili_kaynaklar: [148 Meterpreter Kullanımı.txt, 149 İşlem Göçü.txt, 150 Önemli Dosyaları Çalmak.txt, 151 Ekran Görüntüsünü Almak.txt, 152 Bağlantıyı Sürdürülebilir Hale Getirmek.txt, 81 Meterpreter.txt, 85 Session Açmak.txt, 100 Ekran Görüntülerini Ele Geçirmek.txt]
---

# Meterpreter

**Meterpreter (Meta-Interpreter)**, Metasploit Framework mimarisi içerisinde geliştirilmiş, hacklenen kurban bilgisayarda tam donanımlı ve aşırı sessiz şekilde işlem yapılmasını sağlayan, bellek içinden çalışan gelişmiş bir komuta-kontrol arabirimi yetkilendirmesi (Payload / Bağlantı) katmanıdır.

Sıradan bir CMD shell'i (komut satırı) aksine (Örn: *Reverse_tcp shell*), makinenin işletim sistemi özelliklerine kancalar atarak her türlü siber casusluk senaryosunu otomatikleştiren özel kütüphanelere sahiptir. En önemli taktiksel gücü; var olan görevlerin ve program kayıtlarının tamamını diske yazmadan saf RAM üzerinde okutmasıdır, bu nedenle konvansiyonel Antivirüs/Harddisk taramaları tarafından zorlukla fark edilir.

## Kritik Post-Exploitation Özelikleri

Kurban bilgisayar sömürüldüğünde alınan Meterpreter oturumunda (Örn: `meterpreter >`) şu eylemler tek tıkla yürütülür:
- **`migrate <PID>` :** [[islem-gocu]] sağlar, arka planda koşan sessiz ve sistem tarafından korunan bir .exe ye (win-explorer) sızılır.
- **`keyscan_start & keyscan_dump` :** Tüm HTTPS politikalarını çürüterek RAM/Klavye sürücüsünden anlık logları kopyalar.
- **`screenshot & webcam_stream` :** Kameraları donanımsal ledini bile yakmadan açar, ekran görüntüleri kaydeder.
- **`sysinfo & getsystem` :** İşletim sistemini tanır ve yetkilerini kök yetkilerine (`NT AUTHORITY/SYSTEM`) tırmandırmayı dener.
- **`background & sessions -l` :** Hedefteki seansları arka palna alabilir ve çoklu cihaz kontrolü sağlar. (Zombi bilgisayarlar).

## Session Yönetimi

```
sessions -l           # Tüm açık session'ları listele
sessions -i <id>      # Belirli session'a gir
background            # Session'ı arka plana al
```

## İlgili Sayfalar
- [[post-exploitation]] — Meterpreter bu sanatın de-facto silahıdır.
- [[msfvenom]] — Çoğu sömürü yazılımı, hedefe yerleşirken sonunda Meterpreter çağırması için kodlanırlar.
- [[metasploit]] — Meterpreter'in parçası olduğu framework
- [[backdoor]] — Meterpreter session açan arka kapı yazılımları
- [[metasploitable]] — Meterpreter session ile hacklenen lab makinesi
