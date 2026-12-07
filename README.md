# Zikirmatik

Videodaki tasbih/zikirmatik deneyiminin **Android** ve **tarayıcı** sürümü. Hazır APK: **`Zikirmatik.apk`** (v1.1, imzalı release; doğrudan telefona kurulabilir).

## Ekran görüntüleri

| Başlangıç (altın) | Kuka / kehribar | Yeşil tema | Mavi tema | 100. zikir |
|---|---|---|---|---|
| ![Başlangıç](docs/shot-0.png) | ![Boncuklar](docs/shot-1.png) | ![Yeşil](docs/shot-2.png) | ![Mavi](docs/shot-3.png) | ![100. zikir](docs/shot-4.png) |

| Sol menü | Güncelleme | Hakkında |
|---|---|---|
| ![Menü](docs/menu.png) | ![Güncelleme](docs/update.png) | ![Hakkında](docs/about.png) |

## Özellikler
- 33 SubhanAllah → 33 Alhamdulillah → 33 Allahu Akbar, video sırası ve renk temalarıyla (altın / yeşil / mavi).
- 9 boncuk malzemesi: Lapis Lazuli, Kuka Wood, Amber, Jade, Pearl, Oltu Stone, Silver, Gold, Crystal.
- 99'dan sonra **THE 100TH Light**: altın ışınlar, hadis metni ve "His sins are forgiven" ekranı.
- Altın tepsideki günah boncukları azalır, taşıyıcının yükü hafifler; 100'de yürüyüp gülümser.
- Her dokunuşta boncuk ışığı, parçacıklar, kısa tık sesi ve titreşim; 100. boncukta özel çan sesi.
- Sağ üstte **AUTO** (videodaki gibi otomatik sayma) ve **RESET** düğmeleri.
- Sayaç SharedPreferences ile kaydedilir; uygulama yeniden açıldığında kaldığı yerden devam eder.
- 100'e ulaşınca ekrana dokunmak yeni tur başlatır.

## Sol menü (☰)
Sol üstteki üç çizgi menüyü açar:

- **Güncelleme** — GitHub'daki `Zikirmatik.apk` dosyasının özeti (git blob SHA-1), kurulu APK'nın özetiyle karşılaştırılır. Yeni sürüm varsa **APK'yı indir** → **Kur** adımlarıyla uygulama kendini günceller; elle indirme gerekmez. Ağ yoksa "Kontrol başarısız" gösterilir.
- **Hakkında** — sürüm, GitHub ve Telegram bağlantıları.

Güncelleme kontrolü `api.github.com/repos/balyiyen/zikirmatik-app/contents/Zikirmatik.apk` adresini kullanır (token yok, saatte 60 istek sınırı; normal kullanımda yeterli). İlk kurulumda Android "Bilinmeyen kaynaklardan yükleme" iznini bir kez sorar.

## Kurulum
`Zikirmatik.apk` dosyasını telefona kopyalayıp açın; "Bilinmeyen kaynaklardan yükleme" izni gerekebilir.

📌 Daha önceki **v1.0** kuruluysa o sürümde güncelleme kontrolü yok; bir kez bu APK'yı elle kurun, sonraki sürümler uygulama içinden gelir.

## PC'de çalıştırma
`Zikirmatik-PC.bat` dosyasına çift tıklayın; uygulamanın aynı arayüzü tarayıcıda açılır. Ekrana tıklayarak sayacı artırabilir, AUTO/RESET düğmelerini kullanabilirsiniz.

- Sağ üstteki dil düğmesiyle **🇹🇷 Türkçe / 🇬🇧 English** arasında geçiş yapılır (tercih tarayıcıda saklanır).
- Sol üstteki **☰** menü PC sürümünde de var; **Güncelleme** GitHub'daki APK'ya göre yeni sürüm olup olmadığını söyler.
- `Zikirmatik-PC.html#count=0`, `#count=31`, `#count=100` adresleriyle belirli durumları doğrudan görebilirsiniz.

## Yeniden derleme
Android Studio ya da komut satırı:

```powershell
.\gradlew assembleRelease
```

Çıktı: `app\build\outputs\apk\release\app-release.apk`

Gereksinimler: JDK 17+ (Android Studio JBR), Android SDK Platform 36, Gradle 9.4.1 (wrapper ile indirilir). `local.properties` dosyası bu makineye göre ayarlıdır; başka bir makinede `sdk.dir=...` satırını düzenleyin.

## Lisans
Arapça yazı tipi Amiri (SIL Open Font License), lisans metni `app/src/main/assets/fonts/OFL.txt` içindedir.

---

Bu proje **vibecoding** ile yapıldı: tasarım, çizim ve kod büyük ölçüde yapay zekâ ile birlikte, video kareleri referans alınarak hazırlandı.
