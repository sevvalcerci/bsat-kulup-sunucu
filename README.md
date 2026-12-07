# Bilişim Sistemleri Altyapı ve Teknolojileri - Dönem Ödevi

**Ad Soyad:** Şevval Çerci
**Port:** 8047

## Adımlarda Neler Yaptım?

* **Adım 0:** GitHub'da depo açtım, SSH anahtarı oluşturup bağladım ve depoyu Ubuntu bilgisayarıma indirdim.
* **Adım 1:** `free`, `df`, `nproc` ve `ip` komutlarıyla bilgisayarımın RAM, disk, işlemci çekirdeği ve IP bilgilerine baktım.
* **Adım 2:** `kulup` adında bir grup açıp kendimi ekledim, `/srv/kulup` klasörünü oluşturup yazma ve okuma izinlerini (`775`) ayarladım.
* **Adım 3:** Nginx web sunucusunu kurdum, varsayılan portu kendi numaramın son 3 hanesi olan `8047` yaptım ve site klasörünü `/srv/kulup` olarak değiştirdim.
* **Adım 4:** Duyuruları HTML sayfasına çeviren `duyuru.sh` betiğindeki satır ve tarih komutlarını tamamladım, çalıştırma izni verip 5 dakikada bir çalışması için cron'a ekledim.
* **Adım 5:** `ss` ile `8047` portunun dinlendiğini gördüm, `curl` ve tarayıcıdan siteye girip sayfanın açıldığını doğruladım.
* **Adım 6:** `journalctl` ve `tail` komutlarıyla sunucunun çalışma ve erişim kayıtlarının son 5 satırını inceledim.
* **Adım 7:** `/srv/kulup` klasörünü `tar` komutuyla tarihli `.tar.gz` dosyası olarak `yedek` klasörüne yedekledim.

## Yapay Zekâ Kullanımı

WSL (Ubuntu) kurulumundaki hataları çözerken, SSH anahtarı eklerken ve her adımdaki komutların ne işe yaradığını öğrenirken yapay zekâdan adım adım yardım aldım.
