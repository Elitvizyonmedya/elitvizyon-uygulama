# Elitvizyonmedya Uygulaması — İçerik ve Sürüm Deposu

Bu depo, **Elitvizyonmedya** Android uygulamasının uzaktan yönetilen içeriğini ve sürüm bilgisini tutar.
Uygulama bu dosyaları yalnızca **okur**; kullanıcılar değiştiremez. Değişiklik yalnızca bu depoya yetkili hesap (Elitvizyonmedya) ile yapılabilir.
Gizli bilgi (şifre, anahtar dosyası/keystore) bu depoya **asla** konmaz.

## İçerik değiştirmek (yeni APK gerekmez)
1. `config.json` dosyasını GitHub'da düzenleyin (kalem simgesi) → **Commit changes**.
2. Uygulama bir sonraki açılışta (veya arka plandan dönüşte, ~15 dk sonra) yeni içeriği alır.
3. `configVersion` değerini her değişiklikte 1 artırmanız önerilir.

`config.json` içinde neler var:
- `duyuru`: Ana sayfanın üstündeki duyuru bandı. `metin` boşsa gösterilmez. `link` + `linkModu` (`inApp`/`external`).
- `slayt`: Ana sayfa slaytının sırası. `tip`: `afis` | `reklam` | `haber` (haber = güncel ekonomi manşeti yuvası). `ref` ile `afisler`/`reklamlar` listesinden bir öğeyi seçer; isterseniz `baslik`, `gorsel`, `link`, `linkModu` ile öğeyi tek tek ezebilirsiniz. İki reklam yan yana gelmez.
- `afisler`: Program afişleri (Programlarımız sayfasında da görünür). `link` + `linkModu` (`external` = YouTube/ tarayıcı).
- `yanReklamSol` / `yanReklamSag`: Web sitesinin masaüstü yan reklamları (`gorsel`, `link`, `baslik`). `gorsel` boşsa sitede 'Reklam alanı' yer tutucusu görünür. Uygulama bu anahtarları kullanmaz.
- `reklamlar`: Reklam görselleri, başlık ve bağlantı. `linkModu`: `inApp` (uygulama içinde aç), `external`, `none` (tam ekran görsel).
- `iletisim`, `sosyal`, `uygulama`: Telefon, WhatsApp, e-posta, web, adres, sosyal medya, "Biz Kimiz" metni.
- `haberKategorileri` / `haberKaynaklari`: RSS adresleri. (Sekme yapısı değişiklikleri **bir sonraki açılışta** devreye girer.)
- `produksiyon`: Prodüksiyon menüsündeki kutular (`kategori` bir kategori `id`'si; `programlar: true` = Programlarımız).
- `ozellikler`: Prodüksiyon sekmesini aç/kapat, Uygulamalar menüsündeki modüller, `superLig` (Süper Lig puan durumu ve fikstür) ve `superLigKaynaklar` (puan/fikstür adresleri). Anahtarlar yoksa uygulama varsayılan kaynaklarla çalışır. `borsaBandi` (üstteki kayan borsa şeridi, varsayılan açık) ve `borsaBandiSemboller` (ör. XU100, XU030, USD, GRA, BTC). Şerit kapatılır veya sembol listesi uygulama yeniden derlenmeden değişir.

Görseller `images/` klasöründedir. Yeni görseli buraya yükleyip `gorsel` alanına şu biçimde yazın:
`https://raw.githubusercontent.com/Elitvizyonmedya/elitvizyon-uygulama/main/images/DOSYA.webp`
(Öneri: WebP, afişler 9:16, genişlik ~600–1200 px.)

Hatalı bir alan uygulamayı bozmaz: o alan için yerleşik varsayılan değer kullanılır. JSON'un geçerli olduğundan emin olun.

## Yeni sürüm yayınlamak (kod değişikliği)
1. Uygulamayı derleyip imzalı APK üretin (aynı imza anahtarıyla).
2. GitHub'da **Releases → Draft a new release** ile `vX.Y.Z` etiketiyle yayın oluşturup APK'yı **`elitvizyonmedya.apk`** adıyla ekleyin.
3. `version.json` dosyasını güncelleyin: `latestVersionName`, `latestVersionCode`, `changelog` (Türkçe), `sha256` (APK'nın SHA-256'sı), gerekirse `force: true`.
4. Kullanıcılar uygulamayı açınca "Yeni sürüm var" penceresini görür ve uygulama içinden güncelleyebilir.

APK adresi sabittir: `https://github.com/Elitvizyonmedya/elitvizyon-uygulama/releases/latest/download/elitvizyonmedya.apk`
