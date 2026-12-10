# APTR — Azur Promilia (JP · PC) Türkçe Yama

[![Windows Build](https://github.com/Nitenshi/APTR/actions/workflows/build.yml/badge.svg)](https://github.com/Nitenshi/APTR/actions/workflows/build.yml)
[![Latest Release](https://img.shields.io/github/v/release/Nitenshi/APTR?label=Release)](https://github.com/Nitenshi/APTR/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Azur Promilia Japonya (JP · PC) istemcisi için gömülü Türkçe dil paketi içeren, tek tıkla kurulup geri alınabilen Türkçe yama aracı.

---

## ⚠️ ÇOK ÖNEMLİ UYARI — BAN (YASAKLANMA) RİSKİ

> [!CAUTION]
> **LÜTFEN KULLANMADAN ÖNCE DİKKATLE OKUYUN!**
>
> - **Azur Promilia çevrimiçi (online) ve anti-cheat (ACE) korumalı bir oyundur.**
> - Oyun dosyaları üzerinde değişiklik yapmak (Türkçe yama kurmak dahil) yayıncının Hizmet Şartlarına (ToS) aykırıdır ve **hesabınızın geçici veya kalıcı olarak yasaklanmasına (BAN)** sebep olabilir.
> - Bu proje yalnızca kişisel/eğitim amaçlı paylaşılmıştır; güvenli olduğu, tespit edilmeyeceği veya sorun çıkmayacağı konusunda **hiçbir garanti verilmez**.
> - **Kullanım %100 kendi sorumluluğunuzdadır.** Ban riskini göze almıyorsanız lütfen bu aracı indirmeyin ve kullanmayın; global sürümü bekleyin.

---

## İndirme ve Kurulum (3 Adım)

1. **[Releases](https://github.com/Nitenshi/APTR/releases/latest)** sayfasından güncel **`AzurPromiliaTR.exe`** dosyasını indirin.
2. **Azur Promilia oyununu ve Yostar başlatıcısını (launcher) tamamen kapatın** (arka planda sistem tepsisinde açık kalmadığından emin olun).
3. `AzurPromiliaTR.exe` dosyasını çalıştırın, oyun klasörünün (`...\YostarGames\AZUPRO_JP`) otomatik algılandığını doğrulayın ve **Türkçe Yamayı Kur** butonuna tıklayın.

> [!TIP]
> Menü ve butonlarda daha dar ve taşmayan metinler için kurulum butonunun hemen üstündeki **Kompakt yazı tipi (Barlow)** seçeneğini işaretleyip **Türkçe Yamayı Kur** diyebilirsiniz. İstediğiniz zaman kapatıp tekrar kurarak varsayılan yazı tipine dönebilirsiniz.

---

## Güncel Durum ve Kapsam

| Özellik | Değer |
|---|---|
| Desteklenen İstemci | **v1.0.2** (JP · PC) |
| Desteklenen Kaynak Revizyonu | **`r3421686`** |
| Türkçe Paket (`resources/tr_pack.json.gz`) | **`80.155` Türkçe kayıt** (`76.181` VStringPool + `726` hash tabanlı `vstring_jp` + `3.135` Static UI + `113` Başlangıç/Güncelleyici) |
| Toplam Yamalanan Dize | **`80.513`** |
| Kalan İngilizce Fallback / Japonca Kana | **`0`** / **`0`** |

---

## Özellikler

- **Tek Tıkla Kurulum ve Geri Alma:** Kurulum öncesinde orijinal dosyalar oyun klasöründeki `_ENPatchBackup\` dizinine otomatik yedeklenir. **Orijinal JP'ye Dön** butonu tüm dosyaları birebir orijinal haline geri yükler.
- **Birebir Bayt Boyutu & SHA-256 Doğrulama:** Tüm yamalı paketler oyun dosyalarının beklenen bayt boyutunu korur ve yazma sonrası SHA-256 doğrulamasından geçer.
- **Süreç Kilidi:** Oyun veya Yostar launcher çalışırken yanlışlıkla dosya bozulmasını önlemek için yama işlemini otomatik olarak engeller.
- **Tamamen Çevrimdışı Çalışma:** `AzurPromiliaTR.exe` hiçbir sunucuya bağlanmaz, ağ isteği yapmaz ve otomatik güncelleme kontrolü çalıştırmaz. Tüm kaynaklar [GitHub Actions](https://github.com/Nitenshi/APTR/actions) üzerinden herkese açık olarak derlenir.
- **Optimal LZ4 DP Sıkıştırma:** Sıkışık `Static UI` paketlerinde bütçe aşımını önlemek için dinamik programlama tabanlı optimal LZ4 sıkıştırıcı içerir.

---

## Oyun Güncellendiğinde Ne Yapmalı?

Oyuna yeni bir yama/güncelleme geldiğinde değiştirilen paketler orijinal Japoncaya dönebilir (arayüzde *"Kısmi yama"* veya *"Farklı Sürüm"* uyarısı görünebilir):
1. Önce mevcut `AzurPromiliaTR.exe` ile tekrar **Türkçe Yamayı Kur** yapmayı deneyebilirsiniz (hash eşleştirme motoru değişmeyen dizeleri korur).
2. Yeni eklenen metinler Japonca görünüyorsa veya uyumsuzluk oluştuysa **[Releases](https://github.com/Nitenshi/APTR/releases)** sayfasından yeni sürümü bekleyin.
3. Yama sonrası oyunda sorun yaşarsanız **Orijinal JP'ye Dön** butonunu kullanın veya Yostar launcher üzerinden dosya onarımı yapın.

---

## SHA-256 Doğrulama ve Kaynak Koddan Derleme

İndirdiğiniz `AzurPromiliaTR.exe` dosyasının hash'ini PowerShell'de `Releases` altındaki `SHA256SUMS.txt` ile doğrulayabilirsiniz:

```powershell
Get-FileHash .\AzurPromiliaTR.exe -Algorithm SHA256
```

Kendiniz kaynak koddan derlemek isterseniz (Rust `stable` ve `x86_64-pc-windows-msvc` gerekir):

```powershell
cargo build --release --locked --target x86_64-pc-windows-msvc
```

Çıktı dosyası `target\x86_64-pc-windows-msvc\release\RuzaLangPatcher.exe` konumunda oluşur.

---

## Teşekkür, Yasal Uyarı ve Lisans

- Bu araç, MIT lisanslı açık kaynak **[Ruza-Lang](https://github.com/notnedar/ruza-lang)** projesi temel alınarak Windows PC Türkçe yaması için özelleştirilmiştir. Orijinal telif ve lisans metni [`LICENSE`](LICENSE) dosyasında korunmuştur.
- Bu proje **Manjuu** veya **Yostar** ile bağlantılı değildir; resmi bir yerelleştirme değildir.
- Tüm sorumluluk kullanıcıya aittir (**MIT Lisansı — "OLDUĞU GİBİ" / "AS IS"**, hiçbir garanti verilmez).
