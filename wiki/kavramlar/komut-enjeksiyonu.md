---
baslik: "Komut Enjeksiyonu (Command Execution)"
etiketler: [kavram, rce, komut-enjeksiyonu, web-hacking, reverse-shell]
kategori: kavram
olusturulma: 2026-04-08
guncelleme: 2026-04-08
kaynak_sayisi: 1
ilgili_kaynaklar: [168 Kod Uygulama Açığı.txt]
---

# Komut Enjeksiyonu (Command Execution / RCE)

**Komut Enjeksiyonu (Command Execution)**, bir web sitesindeki kullanıcı etkileşimli formların veya değer giriş noktalarının (Arama çubuğu, IP Ping aracı, Ad-Soyad kutusu vb.) yanlış programlanması sonucu; saldırganın sisteme doğrudan kendi belirlediği terminal komutlarını sokabilme zafiyetidir. Zafiyet Remote Code Execution (RCE) ile de adlandırılır.

## Sömürülme Mantığı

Örneğin internette bize IP girdiğimizde ping atacak ücretsiz bir Ping Aracı sayfası var:
Web sitesinin arkasındaki PHP mantığı şudur: `Shell_Exec( "ping " + Kullanici_Girdisi )`

Saldırgan forma IP yazmak yerine noktalı virgül (veya `&&` işareti) kullanarak komutları ayırır.
Bunu girer: `10.0.2.15; ls -la`

Yazılım, bu filtreleri ayıklamadığı için arkada bunu harmanlar: `ping 10.0.2.15; ls -la`
- İlk önce 10.0.2.15'i pingler.
- Sonra ikinci komuta geçtiğini sanıp (`;` yüzünden) sunucunun içine terminalden `ls -la` sorar.
Böylelikle saldırgan sunucudaki dizin listesini ekrana bastırmış olur. Kötü niyetli kullanımda `ls` yerine [[reverse-shell]] denklemi yazılarak sistemin kontrolü bütünüyle çalınır.

## İlgili Sayfalar
- Çoğu komut enjeksiyonu nihai olarak [[reverse-shell]] çağırmak için sömürülür.
