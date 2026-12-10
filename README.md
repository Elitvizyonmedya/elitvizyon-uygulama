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
- `slayt`: Ana sayfa slaytının sırası. `tip`: `afis` | `reklam` | `haber` (haber = haber yuvası). Haber yuvasına isteğe bağlı `"kategori"` verilebilir (ör. `gundem`, `spor`, `magazin`, `ekonomi`; `haberKategorileri` içindeki `id`). Kategori verilmezse yuvalar Gündem, Spor, Magazin, Ekonomi sırasıyla karışık doldurulur. Bir kategori yüklenemezse o yuva diğer kategorilerden doldurulur. Her haber kartında kategori etiketi görünür. Eski uygulama sürümleri `kategori` alanını yok sayar. `ref` ile `afisler`/`reklamlar` listesinden bir öğeyi seçer; isterseniz `baslik`, `gorsel`, `link`, `linkModu` ile öğeyi tek tek ezebilirsiniz. İki reklam yan yana gelmez.
- `afisler`: Program afişleri (Programlarımız sayfasında da görünür). `link` + `linkModu` (`external` = YouTube/ tarayıcı).
- `yanReklamSol` / `yanReklamSag`: Web sitesinin masaüstü yan reklamları (`gorsel`, `link`, `baslik`). `gorsel` boşsa sitede 'Reklam alanı' yer tutucusu görünür. Uygulama bu anahtarları kullanmaz.
- `reklamlar`: Reklam görselleri, başlık ve bağlantı. `linkModu`: `inApp` (uygulama içinde aç), `external`, `none` (tam ekran görsel).
- `iletisim`, `sosyal`, `uygulama`: Telefon, WhatsApp, e-posta, web, adres, sosyal medya, "Biz Kimiz" metni.
- `haberKategorileri` / `haberKaynaklari`: RSS adresleri. (Sekme yapısı değişiklikleri **bir sonraki açılışta** devreye girer.)
- `produksiyon`: Prodüksiyon menüsündeki kutular (`kategori` bir kategori `id`'si; `programlar: true` = Programlarımız).
- `ozellikler`: Prodüksiyon sekmesini aç/kapat, Uygulamalar menüsündeki modüller, `superLig` (Süper Lig puan durumu ve fikstür) ve `superLigKaynaklar` (puan/fikstür adresleri). Anahtarlar yoksa uygulama varsayılan kaynaklarla çalışır. `borsaBandi` (üstteki kayan borsa şeridi, varsayılan açık) ve `borsaBandiSemboller` (ör. XU100, XU030, USD, GRA, BTC). Şerit kapatılır veya sembol listesi uygulama yeniden derlenmeden değişir. `haberAra` (haber araması, varsayılan açık), `namazVakitleri` (namaz vakitleri kartı ve Uygulamalar > Namaz, varsayılan açık). `canliTv` (Canlı TV bölümü, varsayılan açık).
- `ozellikler.bildirimler`: Bildirim türlerini uzaktan açıp kapatır (`sonDakika`, `feyman`, `duyuru`, `namazVakti`; varsayılan açık) ve `maxSaatlik` (son dakika için saatteki üst sınır, varsayılan 3).
- `bildirim`: Kullanıcılara tek seferlik manuel bildirim göndermek için. Ayrıntı aşağıda.


- `canliTv` (kök): Canlı TV kanalları listesi. Her öğe: `ad`, `tip` (`youtube` veya `web`), `url`, isteğe bağlı `kanalId` (YouTube kanal kimliği, UC... ile başlar) ve isteğe bağlı `yedekUrl` (gömme çalışmazsa açılacak resmi sayfa, ör. https://www.bloomberght.com/tv). Liste boşsa bölüm gizlenir; anahtar yoksa Bloomberg HT varsayılanı kullanılır. Yalnızca resmi adresler kabul edilir (YouTube, bloomberght.com). Yeni kanal eklemek için yeniden derleme gerekmez.

## Canlı TV
Varsayılan kanal, Bloomberg HT'nin resmi YouTube canlı yayınıdır (`https://www.youtube.com/@BloombergHT/live`). Uygulama güncel yayın kimliğini bu adresten çözümler ve resmi YouTube gömme oynatıcısında, uygulama içinde oynatır. Gömme mümkün değilse resmi sayfa uygulama içi tarayıcıda açılır. Üçüncü taraf yeniden yayın adresleri kullanılmaz.

Başka bir resmi kanal eklemek (ör. Feyman TV canlı):

```json
"canliTv": [
  {"ad": "Bloomberg HT", "tip": "youtube", "url": "https://www.youtube.com/@BloombergHT/live", "kanalId": "UCApLxl6oYQafxvykuoC2uxQ", "yedekUrl": "https://www.bloomberght.com/tv"},
  {"ad": "Feyman TV", "tip": "youtube", "url": "https://www.youtube.com/@FeymanTV/live", "kanalId": "UC-y0kUnL0BfYlkbnYjadvDw"}
]
```

## Manuel bildirim göndermek
Uygulama Firebase kullanmaz; arka planda yaklaşık 15 dakikada bir `config.json`'u kontrol eder. Yeni bir duyuru için `bildirim` nesnesini güncelleyip bu depoya commit/push edin:

```json
"bildirim": {
  "id": "2026-12-08-1",
  "baslik": "Başlık",
  "metin": "Kısa mesaj",
  "link": "https://www.elitvizyonmedya.com",
  "linkModu": "inApp",
  "bitis": "2026-12-09T00:00:00+03:00"
}
```

- Her gönderide **yeni, benzersiz bir `id`** kullanın. Aynı `id` ikinci kez bildirim üretmez.
- `baslik` zorunludur; `metin`, `link` ve `bitis` (ISO 8601, isteğe bağlı son geçerlilik) isteğe bağlıdır.
- `linkModu`: `inApp` (uygulama içi tarayıcı), `external` (dış uygulama) veya `none`.
- Bildirimin telefona ulaşması, GitHub'ın ham dosya önbelleği (~5 dk) artı yoklama aralığı (en fazla ~15 dk) kadar gecikebilir.
- Bildirimleri kapatmak için `id`'yi boş bırakın veya `ozellikler.bildirimler.duyuru` değerini `false` yapın.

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
