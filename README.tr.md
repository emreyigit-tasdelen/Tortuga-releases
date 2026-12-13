# Tortuga

[English](README.md) · **Türkçe**

**Ağ cihazlarına bağlanmak, çıktıları okumak ve config denetlemek için tek terminal.**
SSH, Telnet ve seri konsol aynı pencerede; komut çıktıları tablolara dönüşür, riskli ayarlar kendiliğinden işaretlenir.

> Arayüz Türkçe ve İngilizce (Ayarlar → Dil). Windows ve macOS (Apple Silicon).

[**⬇ Son sürümü indir**](https://github.com/emreyigit-tasdelen/Tortuga-releases/releases/latest)  ·  [Sürüm geçmişi](https://github.com/emreyigit-tasdelen/Tortuga-releases/releases)  ·  [Kurulum](#kurulum)  ·  [Güvenlik](#güncellemeler-nasıl-güvenli)

![Yan yana iki SSH oturumu ve kayıtlı oturum ağacı](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/02-terminal.png)

## Neler yapar?

### Çıktıyı analiz eder, config'i denetler

Oturumdaki çıktıyı, yapıştırılan metni ya da bir dosyayı tek tıkla inceler. Cihaz türünü tanır, `show` çıktılarını süzülebilir tablolara çevirir; açık Telnet, varsayılan SNMP community, tersine çevrilebilir parola, hatalı port gibi sorunları satırıyla gösterir. İki config'i karşılaştırabilirsin.

Tablo ve denetim desteği: Cisco IOS / IOS-XE, Aruba AOS-CX, Aruba AOS 8, Juniper Junos. Ruijie RGOS için denetim kuralları ve komut sözlüğü var.

![Denetim bulguları ve show çıktısından oluşan tablolar](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/04-analiz.png)

### Komutları senin yerine tamamlar

Komut çubuğu bağlandığın cihaza göre dil değiştirir: tamamlama, açıklamalı öneriler ve kısaltma açma sunar. Aynı komutu birden çok oturuma gönderebilir, sık kullandığın adımları makro olarak saklayabilirsin.

![Komut çubuğunda açıklamalı tamamlama önerileri](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/03-komut-cubugu.png)

### Bütün bağlantıların tek yerde

SSH (parola, özel anahtar, eski cihazlar için eski algoritmalar), Telnet, seri (USB konsol kablosunda baud hızı otomatik algılanır), Rlogin, SUPDUP, Raw ve Bare SSH. Oturumlarını klasörlere ayır; şifreler işletim sisteminin anahtar zincirinde durur. PuTTY oturumlarını içe aktarabilirsin.

![Protokol seçimi ve klasörlü kayıtlı oturumlar](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/01-baglanti.png)

### Ağı tarar

Bir IP, alt ağ (CIDR) veya IPv6 aralığındaki canlı cihazları yanıt süresi, MAC adresi, olası üretici ve DNS/NetBIOS adıyla bulur. İstersen ardından TCP port taraması yapar (hazır listeler, özel portlar ya da 1–65535). Sonuçları CSV'ye aktar veya cihaza sağ tıklayıp SSH/Telnet oturumu aç.

![Açık portlarıyla IP tarama sonuçları](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/05-ip-tarama.png)

### Veritabanı ve belge açar

SQLite, PostgreSQL, MySQL/MariaDB ve SQL Server için yerleşik SQL düzenleyici: tabloları gez ve düzenle, SQL çalıştır, yapıyı gör. Uzak sunuculara açık bir SSH oturumu üzerinden bağlanabilirsin. Markdown ve metin belgeleri (runbook, notlar) tablo, not kutusu ve Mermaid diyagramlarıyla kendi sekmesinde açılır.

![SQLite tablo görünümü](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/06-sql.png)

![Belge görüntüleyicide Markdown runbook](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/07-belge.png)

### Ve günlük işler için

- Sekmeler ve yatay/dikey bölünmüş ekran; bölmeler alt sekme olarak görünür
- SFTP dosya paneli
- Port yönlendirme (`-L`, `-R`, `-D`) ve jump host; tüneller oturum açıkken eklenebilir
- Seri oturum, kablo yeniden takılınca kendiliğinden bağlanır
- Telnet satır kipi (LINEMODE) ile yerel satır düzenleme
- Durum çubuğunda bağlantı, algılanan cihaz türü, gecikme ve log tek bakışta; ayrıca Tortuga'nın kendi CPU ve bellek kullanımı
- Kenar çubuğunda her açık SSH ve Telnet oturumunun gecikmesi (ms)
- Oturum logu ve geçmiş
- Temalar, kısayollar, düşük bellek modu

<sub>Görüntülerdeki oturumlar örnek veridir, bağlanılan cihaz bir test benzeticisidir.</sub>

## Kurulum

**Windows**

1. [Son sürüm](https://github.com/emreyigit-tasdelen/Tortuga-releases/releases/latest) sayfasından `Tortuga_<sürüm>_x64-setup.exe` dosyasını indir. Toplu dağıtım için `.msi` da var.
2. Dosyayı çalıştır.
3. "Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa **Ek bilgi → Yine de çalıştır** de. Kurulum dosyası henüz kod imzalama sertifikasıyla imzalı olmadığı için bu uyarı görünür.
   - "Yine de çalıştır" düğmesi yoksa: dosyaya sağ tıkla → **Özellikler** → altta **Engellemeyi kaldır** → **Uygula**, sonra yeniden çalıştır.
   - Hâlâ engelleniyorsa Windows 11'de **Akıllı Uygulama Denetimi** açıktır; imzasız uygulamaları tamamen engeller. Ayarlar → Gizlilik ve güvenlik → Windows Güvenliği → Uygulama ve tarayıcı denetimi bölümünden kapatılabilir (bir kez kapatılınca yeniden açılamaz).
   - Doğrulamak için aşağıdaki "Dosyayı doğrulama" bölümündeki SHA-256 değerine bakabilirsin.

**macOS (Apple Silicon)**

1. `Tortuga_<sürüm>_aarch64.dmg` dosyasını [1.1.0 sürümünden](https://github.com/emreyigit-tasdelen/Tortuga-releases/releases/tag/v1.1.0) indir (1.1.1 yalnız Windows için), aç ve **Tortuga**'yı **Uygulamalar** klasörüne sürükle.
2. Uygulama henüz Apple tarafından onaylanmadığı (notarize) için ilk açılış engellenir. **Sistem Ayarları → Gizlilik ve Güvenlik**'i aç, aşağı kaydır ve Tortuga mesajının yanındaki **Yine de Aç**'a tıkla. Bu yalnızca bir kez gerekir.
   - macOS uygulamanın "hasarlı" olduğunu söylerse Terminal'de `xattr -cr /Applications/Tortuga.app` çalıştırıp yeniden aç.

Sonraki sürümler uygulama içinde bildirim olarak gelir ve onayınla kurulur.

| Sistem | Durum |
|---|---|
| Windows 10/11 (64 bit) | Hazır (Windows 7, 8 ve 8.1 desteklenmez) |
| macOS 11+ (Apple Silicon) | Hazır (1.1.0) |
| macOS (Intel), Linux | Henüz yayınlanmadı |

## Dosyayı doğrulama

Her sürümde `SHA256SUMS.txt` vardır. İndirdiğin dosyanın özeti oradakiyle aynı olmalı:

```
certutil -hashfile Tortuga_<sürüm>_x64-setup.exe SHA256
```

## Güncellemeler nasıl güvenli?

- Her güncelleme paketi, geliştiricinin bilgisayarında çevrimdışı saklanan bir anahtarla imzalanır (`.sig` dosyaları). Anahtar GitHub'da ya da herhangi bir sunucuda bulunmaz.
- Tortuga indirdiği paketi kurmadan önce imzayı, uygulamanın içine gömülü açık anahtarla doğrular. İmza tutmazsa, paket başka bir sürüme aitse ya da daha eski bir sürümse kurulmaz.
- Güncelleme her zaman kullanıcının onayıyla kurulur.

## Projeye destek

Tortuga işine yarıyorsa geliştirilmesine destek olabilirsin:

* [GitHub Sponsors](https://github.com/sponsors/emreyigit-tasdelen)
* [Buy Me a Coffee](https://buymeacoffee.com/emreyigit.tasdelen)

---

Bu repo yalnız derlenmiş sürümleri içerir, kaynak kod burada değildir. Kurulu Tortuga güncellemeleri buradan denetler ve indirir.
