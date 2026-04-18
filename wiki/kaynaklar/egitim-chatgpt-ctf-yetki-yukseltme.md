---
baslik: "ChatGPT Destekli CTF Çözme & Yetki Yükseltme"
etiketler: [kaynak, egitim, chatgpt, ctf, yetki-yukseltme, hack-the-box]
kategori: kaynak
olusturulma: 2026-04-10
guncelleme: 2026-04-10
kaynak_sayisi: 4
ilgili_kaynaklar: [91 ChatGPT ve CTF'ler.txt, 92 ChatGPT ile nmap Sonuçları.txt, 93 Makineyi Hack'lemek.txt, 94 Yetki Yükseltme.txt]
---

# ChatGPT Destekli CTF Çözme & Yetki Yükseltme (Ders 91-94)

Bu kaynak grubu, üretken yapay zekâ (ChatGPT) kullanarak [[hack-the-box]] platformunda bir [[ctf]] makinesinin (Cap) nasıl çözüldüğünü adım adım gösterir.

## Kapsanan Konular

### ChatGPT ve CTF'ler (Ders 91)
- Üretken yapay zekâ araçları: ChatGPT, Claude, Gemini
- [[hack-the-box]] hesap oluşturma
- CTF çözme ve öğrenme sürecinde AI'ın yardımcı rolü
- İngilizce prompt yazmanın daha iyi sonuçlar vermesi

### ChatGPT ile Nmap Analizi (Ders 92)
- HTB'ye OpenVPN ile bağlanma
- [[nmap]] çıktısının ChatGPT'ye aktarılması
- 3 açık port tespiti: FTP (21), SSH (22), HTTP (80)
- IDOR (Insecure Direct Object Reference) zafiyetinin keşfi
- pcap dosyası indirme ve analiz

### Makineyi Hack'lemek (Ders 93)
- [[wireshark]] ile pcap dosyası analizi
- FTP trafiğinde düz metin kullanıcı adı/parola yakalama
- Credential reuse: FTP parolasını SSH'de deneme
- SSH ile sisteme giriş ve user flag alma

### Yetki Yükseltme (Ders 94)
- [[yetki-yukseltme]] kavramı ve metodları
- LinPEAS otomatik enumeration script'i
- Python HTTP server ile dosya transferi
- Capabilities zafiyeti: Python 3.8 ile root olma
- Root flag'i bulma ve CTF'i tamamlama

## CTF Çözüm Akışı (Cap Makinesi)

```
1. OpenVPN ile HTB'ye bağlan
2. nmap → 21/22/80 açık
3. HTTP'de IDOR açığı bul (data/0)
4. pcap dosyasını indir
5. Wireshark'ta FTP credential'ları yakala
6. SSH ile nathan olarak giriş yap → user flag
7. LinPEAS ile yetki yükseltme açığı bul
8. Python capabilities ile root ol → root flag
```

## Oluşturulan / Güncellenen Sayfalar

- [[ctf]] — Yeni kavram sayfası
- [[yetki-yukseltme]] — Yeni kavram sayfası
- [[hack-the-box]] — Yeni varlık sayfası

## İlgili Sayfalar

- [[nmap]]
- [[wireshark]]
- [[post-exploitation]]
- [[bilgi-toplama]]
