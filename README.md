# EX30 0-100

Volvo EX30 (Android Automotive OS) için hızlanma kronometresi. Araç dururken
**Hazır**'a basılır, araç hareket ettiği anda kronometre kendiliğinden başlar ve
**50 · 70 · 100 · 120 · 140 km/h** baremlerindeki süreler ölçülür. Manşetteki
sonuç 0-100 km/h'dir; ölçüm 140 km/h'ye kadar sürer.

Geliştirme rehberi ve araçtan doğrulanmış parametre listesi için üst klasördeki
`prompt.md` dosyasına bakın.

## Nasıl ölçer

| Aşama | Davranış |
|---|---|
| **Hazır** | Araç duruyorsa doğrudan kuruma (ARMED) geçer; hareket halindeyse önce "Aracı tam durdurun" der. |
| **Kalkış** | Hız 0.8 km/h'yi aştığı anda ölçüm başlar. Kalkış anı iki örnek arasına düştüğü için önce v=0'a doğrusal geri interpolasyon yapılır, sonra bir sonraki örnekten hesaplanan ivmeyle rafine edilir. |
| **Baremler** | Her barem, hızın o değeri geçtiği an örnekler arası doğrusal interpolasyonla bulunur — sonuç örnekleme aralığına yuvarlanmaz. |
| **Bitiş** | 140 km/h'de biter. Araç 1.5 sn'den uzun durursa veya 60 sn dolarsa ölçüm kapanır; 100 km/h yakalanmışsa sonuç yine geçerli sayılır. |
| **Sıfırla** | Süren ölçümü iptal eder. Ölçüm yokken basılırsa geçmişi temizler. |

Zaman ekseni olarak `CarPropertyValue.getTimestamp()` (VHAL'in ölçüm anı)
kullanılır; callback'in uygulamaya ulaşma gecikmesi sonuca karışmaz.

## Referans hız: ham mı, gösterge mi

Üst çubuktaki üçüncü düğme (**Ham hız** / **Gösterge hızı**) ölçümün hangi kanala dayanacağını belirler. Düğmenin başlığı o an **aktif olan** referansı gösterir; seçim `SharedPreferences`'a yazılır, uygulama kapansa da korunur.

| Referans | Property | Ne demek |
|---|---|---|
| **Ham hız** (varsayılan) | `PERF_VEHICLE_SPEED` | Aracın gerçek hızı. Doğru 0-100 süresi için bu. |
| Gösterge hızı | `PERF_VEHICLE_SPEED_DISPLAY` | Kadranda yazan değer. Mevzuat gereği gerçek hızın altını göstermez, yani genelde yüksek okur → ondan ölçülen süre daha kısa çıkar. |

- İki kanal da sürekli dinlenir; hangisinin ölçüme gireceğine `SpeedHub` karar verir. Seçilmeyen kanalın anlık değeri hız satırının sağında gösterilir, böylece iki değer arasındaki fark araçta canlı görülür.
- Seçilen kanal 2 saniye boyunca hiç örnek üretmezse (araç o property'yi sunmuyorsa) diğerine düşülür ve durum satırında uyarı çıkar.
- Referans değişince süren ölçüm sıfırlanır — zaman ekseni ve kanal değiştiği için yarım ölçüm geçersizdir.
- **Geçmiş referans bazında tutulur.** Ham ile gösterge süreleri kıyaslanamaz; ekranda yalnızca aktif referansla yapılan ölçümler listelenir (her kanaldan son 5 kayıt).

## Hız kaynakları (öncelik sırasıyla)

| # | Kaynak | Nasıl |
|---|---|---|
| 1 | **VHAL** | `android.car.CarPropertyManager` → `PERF_VEHICLE_SPEED`, yansımayla, CONTINUOUS dinleyici. Aracın kabul ettiği en yüksek örnekleme hızından başlanır (100→50→20→10→5→1 Hz). `registerCallback` hiç çalışmazsa 25 ms'lik doğrudan okumaya düşer. |
| 2 | **Host** | Car App Library `CarInfo.addSpeedListener`. VHAL 3 sn sessiz kalırsa açılır. |
| 3 | **GPS** | `LocationManager` GPS_PROVIDER hız bileşeni. 6 sn içinde araç hızı gelmezse açılır; ekranda "düşük hassasiyet" olarak işaretlenir. |

Aktif kaynak ve ölçülen örnekleme hızı (`5 Hz · ±100 ms` gibi) ekranda yazar —
sonucun hangi çözünürlükle elde edildiği görünür olsun diye.

## Düğmeler nerede

Host, Surface'e çizilen alanlara dokunma olaylarını uygulamaya **iletmiyor**
(emülatörde `onClick`/`onScroll`/`onFling` hiç gelmedi; aynısı referans
uygulamada da geçerli). Bu yüzden **Hazır** ve **Sıfırla** host'un kendi kontrol
çubuklarında duruyor:

- **Üst ActionStrip** — başlıklı düğmeler, ~10 sn sonra gizlenir, ekrana
  dokununca geri gelir (prompt.md §5.2).
- **Harita kontrol çubuğu (MapActionStrip)** — sağ kenardaki ikon düğmeler.

## Derleme

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat :automotive:assembleDebug     # emülatör testi (§7.2: release'te host doğrulaması katı)
.\gradlew.bat :automotive:bundleRelease     # Play'e yüklenecek AAB
```

## Emülatörde test

Emülatör (user build) VHAL hızı enjeksiyonuna izin vermiyor
(`inject-vhal-event ... requires non-user build`) ve host, `adb shell input tap`
ile gelen dokunuşlarda düğme isabeti üretmiyor. Bu yüzden **yalnızca debug
derlemesinde** bir yayın (broadcast) kancası var:

```bash
PKG=com.oguzhanyucel.ex30launch
# Sahte bir 5.3 sn'lik hızlanma eğrisi besler (ARMED → RUNNING → FINISHED)
adb shell am broadcast --user 10 -p $PKG -a $PKG.DEBUG --es cmd sim --ef target 5.3
adb shell am broadcast --user 10 -p $PKG -a $PKG.DEBUG --es cmd arm
adb shell am broadcast --user 10 -p $PKG -a $PKG.DEBUG --es cmd reset
# Ham hız <-> Gösterge hızı arasında geçiş (düğme emülatörde tıklanamıyor)
adb shell am broadcast --user 10 -p $PKG -a $PKG.DEBUG --es cmd ref
```

Doğrulama: hedef 5.300 s verilen simülasyonda uygulama **5.3004 s** ölçtü
(0.4 ms sapma). Kancalar `BuildConfig.DEBUG` ile korunuyor, release APK/AAB'de
hiç kurulmuyor.

Kurulum ve çalıştırma (AAOS'ta sürücü profili **user 10**):

```bash
adb install -r -t automotive/build/outputs/apk/debug/automotive-debug.apk
adb shell pm grant --user 10 com.oguzhanyucel.ex30launch android.car.permission.CAR_SPEED
adb shell pm grant --user 10 com.oguzhanyucel.ex30launch android.permission.ACCESS_FINE_LOCATION
adb shell am start --user 10 -n "com.oguzhanyucel.ex30launch/androidx.car.app.activity.CarAppActivity"
```

## Dosyalar

| Dosya | İş |
|---|---|
| `SprintTimer.kt` | Durum makinesi, kalkış anı kestirimi, barem interpolasyonu, geçmiş |
| `SpeedHub.kt` | Üç kaynağın önceliklendirilmesi, ham/gösterge kanal seçimi, örnekleme aralığı ölçümü |
| `CarPropertySpeedSource.kt` | `android.car` yansıma sondası (VHAL dinleyicisi + yedek okuma) |
| `FallbackSpeedSources.kt` | Car App Library ve GPS yedekleri |
| `SprintRenderer.kt` | Surface çizimi (dikey/yatay ölçekleme, görünür alan yönetimi) |
| `SprintScreen.kt` | İzin akışı, NavigationTemplate, ActionStrip + MapActionStrip |
| `SprintDebugHooks.kt` | Yalnızca debug: simülasyon/arm/reset yayın kancaları |

## Yayın

Dağıtım yöntemi Play Console → Dahili Test (prompt.md §0). Mağaza alanları
`PLAY-CONSOLE.md` dosyasında, gizlilik politikası `privacy/index.html` içinde,
görseller `play-assets/` altında.
