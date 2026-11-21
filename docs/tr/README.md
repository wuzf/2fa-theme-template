# 2FA tema şablonu

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · **[Türkçe](README.md)** · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Bu şablon, [2FA](https://github.com/wuzf/2fa) 2.0.0 ve sonraki sürümlerde tüm ön yüzü kapsayan bir tema v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) geliştirmenizi sağlar. Doğrudan kurulabilir. Gruplu veya düz hesap listesi, arama, sıralama, hizmet filtresi, mevcut ve sonraki kodu kopyalama, geri sayım, HOTP sayacı ve hata yönetimi, hesap menüleri, **Yönet** sayfası, durum iletileri, sürüm ve proje bağlantıları içerir. 15 dili, açık ve koyu görünümü ve klavye kullanımını destekler. Sade tasarımı kolayca değiştirebilirsiniz.

## 1. Gereksinimler

- [Node.js](https://nodejs.org/) 20 veya üzeri
- [git](https://git-scm.com/)

## 2. Kendi deponuzu oluşturun

GitHub’da **Use this template → Create a new repository** seçeneğini kullanın veya şablonu klonlayın.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

`LICENSE` dosyasında `Copyright (c) 2026 2FA Theme Contributors` satırındaki hak sahibinin adını kendi adınızla değiştirin.

## 3. Bağımlılıkları kurun

```sh
npm ci
```

## 4. Geliştirme ortamını açın

```sh
npm run dev
```

<http://127.0.0.1:4201> adresini açın. Bağlantı noktası doluysa `PORT=4300 npm run dev` kullanın. Ortam örnek hesaplar ve sanal saat kullanır. Çağrılar yalnızca günlüğe yazılır, hiçbir şey kopyalanmaz veya kaydedilmez. Ana uygulamanın metinleri yalnızca İngilizcedir. Düzeni ayarladıktan sonra gerçek kurulumda deneyin (10. adım).

Üstteki bağlantılarla koyu görünüme, Çinceye ve sıkışık düzene geçebilirsiniz. Yükleme, boş liste, okuma hatası, kapalı oturum, doğrulanmamış giriş, çevrimdışı bekleyen değişiklikler, gizli hesaplar ve kontrol bekleyen HOTP durumlarını deneyebilirsiniz. Adrese `?state=offline&scheme=dark&lang=zh-CN` de ekleyebilirsiniz.

## 5. Proje yapısı ve ilk değişiklikler

| Yol                     | İşlev                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Buradan başlayın.** Kimlik, ad, sürüm, geliştirici, açıklama, stil dosyaları ve ayarları içeren bildirim dosyası.    |
| `src/theme.js`          | Sayfa yapısı, hesap kartları, durum iletileri ve olaylar. `Customise:` işaretlerini arayın.                            |
| `src/menu.js`           | **Yönet** sayfasındaki gruplar, uygulama işlevleri ve sıraları.                                                        |
| `src/i18n.js`           | 15 dilde tema metinleri, uygulamanın metin anahtarları ve İngilizce yedek metinler.                                    |
| `src/hostAppearance.js` | Uygulama iletişim kutuları, menüler ve bildirimler için renkler, köşeler ve yazı tipleri. `tokens.css` ile eşleştirin. |
| `src/styles/tokens.css` | Açık ve koyu görünüm için renk, yazı tipi ve aralık değişkenleri.                                                      |
| `src/styles/theme.css`  | Düzen ve bileşen stilleri.                                                                                             |
| `dev/`                  | Pakete dahil edilmeyen geliştirme ortamı.                                                                              |
| `scripts/`              | Derleme, geliştirme sunucusu, doğrulama ve test betikleri.                                                             |
| `tests/`                | Testler.                                                                                                               |

1. `theme.config.js` içinde `id`, `name`, `author`, `description` alanlarını değiştirin. `version` için `0.1.0` ile başlayın. Tema serisini belirleyen `id` değerini yayımdan sonra değiştirmeyin.
2. `src/theme.js` içindeki `#/theme/my-2fa-theme/` yolunu `#/theme/<id>/` olarak değiştirin ve `package.json` içindeki `name` alanını güncelleyin.
3. İki dosyada da aynı renkleri kullanın (`src/styles/tokens.css` + `src/hostAppearance.js`). Bir test bunları karşılaştırır.
4. `tpl-` sınıf önekini değiştirecekseniz JS, CSS ve testleri birlikte güncelleyin.

## 6. Doğrulama ve çalışma kuralları

- **Kodları kendiniz hesaplamayın.** Yalnızca anlık görüntüdeki `otp.current` / `otp.next` değerlerini gösterin. Aynı tıklamada araya `await` koymadan `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` sırasını izleyin. Bileti değiştirmeden geri iletin. Önbelleğe almayın, kopyalamayın veya üretmeyin.
- Ekleme, düzenleme, silme, içe ve dışa aktarma, ayarlar, oturum açma ve kapatma için `sdk.host.open()` ile uygulama pencerelerini açın. Doğrudan `/api/` çağrısı yapmayın.
- **HOTP işlemini otomatik tekrarlamayın.** Sonuç belirsizse veya kontrol gerekiyorsa durumu gösterin ve kullanıcının **Sayaç durumunu kontrol et** (`sdk.otp.reconcile()`) seçeneğine basmasını bekleyin.
- Tüm bağımlılıkları pakete ekleyin. CDN veya uzak yazı tipi, görsel, CSS ya da JS yüklemeyin. Yalnızca JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 ve `licenses/` altındaki TXT dosyaları kabul edilir. HTML, SVG ve kaynak haritalarını çıkarın.
- Yayımlanan dosyalar herkese açıktır. Anahtar, erişim belirteci veya kişisel veri eklemeyin.
- Uygulama pencerelerini etkilememek için stilleri `.tpl-theme` ile sınırlayın. `:hover` yalnızca `@media (hover: hover)` içinde olmalı. Aynı seçiciye `@media (hover: none)` içinde `:active` ekleyin. `[hidden] { display: none !important }` kuralını ve görünür `:focus-visible` stilini koruyun.
- Tema metinlerini 15 dilde sağlayın. Uygulama işlevlerinin adlarını `sdk.i18n.t(key)` ile alın.
- v2 ayarlarının her birinde tek bir sabit etiket vardır. `"信息密度 / Density"` örneğindeki gibi Çince ve İngilizceyi birlikte yazın.
- Yalnızca `#/theme/<id>/...` yollarını kullanın. Service Worker kaydetmeyin ve önbellekleri temizlemeyin. Yenileme için `location.reload()` yerine `sdk.lifecycle.requestReload()` kullanın.
- Oturum kapalıysa veya giriş doğrulanmamışsa uygun giriş seçeneğini gösterin. Gerçek durumu örnek verilerle taklit etmeyin.

## 7. Testler

```sh
npm test
```

`npm test`, `tests/` dosyalarını sırayla ayrı süreçlerde çalıştırır. Her süreç 512 MB ve 180 saniyeyle sınırlıdır. `node --test tests/` kullanmayın. DOM karşılaştırması başarısız olursa Node, happy-dom nesne grafiğinin tamamını yazdırıp belleği tüketebilir. Aynı sınırlarla dosya adına göre filtreleyebilirsiniz.

```sh
npm test -- menu-order
```

Tek dosya çalıştırırken de bellek sınırını belirtin.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

DOM öğelerini `assert.ok(a === b)` ile karşılaştırın. `assert.equal(a, b)` kullanmayın. `HOST_ROOT` ayarlanmazsa ana proje gerektiren testler atlanır (9. adım). Biçimi `npm run format:check` ile denetleyin ve `npm run format` ile düzeltin.

## 8. Paket oluşturma

```sh
npm run build
```

Paket, sağlama toplamı ve bildirim dosyası sırasıyla `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json` olarak oluşturulur. Derleme, gerçek baytlardan dosya listesini, boyutları ve SHA-256 değerlerini üretir. Aynı kaynaklar aynı ZIP dosyasını verir. `src/` bütünüyle pakete girer. Yazı tiplerini ve görselleri `assets/` altına, lisanslarını `licenses/` altına koyun. `LICENSE` dosyası `licenses/LICENSE.txt` adıyla eklenir.

## 9. Ana projeyle doğrulama

2FA’yı şablonun yanına klonlayıp bağımlılıklarını kurun.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Paketi uygulamanın gerçek içe aktarma aracıyla doğrulayın ve uygulama betiğiyle test edin.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

Başarılı olduğunda `test:host` tema kimliğini ve içerik özeti olan `packageId` değerini gösterir.

## 10. Kendi kurulumunuzda deneme

Kendi 2FA kurulumunuzda **Görünüm ve temalar → Tema içe aktar** bölümünü açıp `dist/2fa-theme.zip` dosyasını seçin. Kurulumdan sonra örnek verilerle önizleyin (beş dakika geçerli). **Görünümü uygula** düğmesine basıp aşağıdakileri deneyin.

- 320 / 390 / 768 / 1440 genişlikleri, açık ve koyu görünüm, uzun adlar ve birkaç dil.
- Gruplu ve düz liste, tüm sıralamalar, arama ve hizmet filtresi.
- Mevcut ve sonraki kodları kopyalama, HOTP kopyalama ve sayaç kontrolü.
- Hesap menüleri, **Yönet** sayfasındaki her öğe, klavye ve pencere kapandığında odağın geri dönmesi.
- Değişiklikleri kaydetme, çevrimdışı eşitleme uyarısı, oturumu kapatıp yeniden açma.
- Sorun çıkarsa `https://your-domain/?safeMode=1` temayı geçici olarak devre dışı bırakır.

## 11. Yayımlama

- **Kendi kataloğunuz.** Herkese açık bir GitHub deposunda `main` dalının köküne `catalog.json`, `themes/<id>/2fa-theme.zip` yoluna paketi koyun. Resmî katalogdaki `npm run catalog` ile dizini oluşturabilirsiniz. Kullanıcılar **Görünüm ve temalar → Tema katalogları** bölümüne `owner/repository` ekleyerek temayı kurabilir.
- **Resmî topluluk kataloğu.** [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) deposundaki `CONTRIBUTING.md` yönergelerini izleyip `2fa-theme.zip`, `theme.json`, `LICENSE` dosyalarını `themes/<id>/` altına koyarak PR gönderin.

## 12. Temayı güncelleme

`id` değerini koruyun, `theme.config.js` içindeki `version` değerini artırın (SemVer, `0.1.0` → `0.2.0`). Yeniden derleyip içe aktarın veya katalogdaki paketi güncelleyin. Aynı kimlikli paket kurulu sürümün yerini alır. Tercihleri korumak için ayarların `key` değerini ve türünü değiştirmeyin. Yeni `capabilities` eklemek otomatik güncellemeleri durdurur.

## 13. Başvuru belgeleri

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) bağlama arayüzünü, paket biçimini, SDK anlık görüntüsünü ve yöntemlerini, uygulama giriş noktalarını ve yayım öncesi kontrolleri açıklar.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) kurulum, kataloglar, otomatik güncellemeler ve güvenli modu kapsar.

## Lisans

Şablon [MIT](../../LICENSE) lisansıyla sunulur. `LICENSE` dosyasına kendi adınızı yazın. Üçüncü taraf yazı tipleri, görseller ve diğer içeriklerin lisanslarını `licenses/` altına koyun.
