# APK Bileşen Analizi

**Hazırlayan:** Emir Karaman

Bu ödevde Android Studio'da kendi yaptığım boş bir uygulamanın APK dosyasınının içindeki `AndroidManifest.xml` dosyası incelendi.

## Ne yapıldı?

1. Android Studio'da `ApkAnaliz` adında boş bir proje oluşturdum (Empty Views Activity).
2. Projeyi derleyip `app-debug.apk` dosyasını ürettim.
3. APK'yı Android Studio'da açtım (File > Profile or Debug APK).
4. İçindeki `AndroidManifest.xml` dosyasına baktım.

## Manifest'te ne buldum?

|Bileşen|Adı|Ne işe yarıyor?|
|-|-|-|
|Activity|`MainActivity`|Uygulamanın açılış ekranı. İkona basınca bu açılıyor.|
|Provider|`InitializationProvider`|AndroidX kütüphanesi ekledi. Uygulama açılırken bazı hazırlıkları yapıyor.|
|Receiver|`ProfileInstallReceiver`|AndroidX kütüphanesi ekledi. Uygulamanın daha hızlı açılması için profil yüklüyor.|
|Service|Yok|Bu uygulamada arka plan servisi yok.|

## Bileşen şeması

```mermaid
graph TD
  K\[Kullanıcı ikona basar] -->|MAIN + LAUNCHER| A\[MainActivity]
  subgraph UYGULAMA \[com.example.apkanaliz]
    A
    P\[InitializationProvider]
    R\[ProfileInstallReceiver]
  end
  S\[Uygulama başlar] --> P
  P --> E\[EmojiCompat]
  P --> L\[ProcessLifecycle]
  P --> PI\[ProfileInstaller]
  D\[Harici araç - DUMP izni ister] --> R
```

## Bulguları beklenen davranışla karşılaştırma

Boş bir Empty Views Activity projesinde sadece bir açılış ekranı olması bekleniyordu.

|Konu|Beklenen|Bulunan|Sonuç|
|-|-|-|-|
|Activity|1 tane, launcher|`MainActivity`, launcher|Beklendiği gibi|
|Service|Yok|Yok|Beklendiği gibi|
|Provider|Yok|`InitializationProvider` var|Beklenmiyordu, kütüphane ekledi|
|Receiver|Yok|`ProfileInstallReceiver` var|Beklenmiyordu, kütüphane ekledi|
|İzin|Yok|Kendi tanımlı bir izin var|Beklenmiyordu, AndroidX ekledi|
|debuggable|false |true|Debug APK olduğu için normal|

## Sınırlılıklar

* Sadece tek bir APK incelendi ve uygulama boş. Gerçek bir uygulamada çok daha fazla bileşen olur.
* Debug APK incelendi. Release APK'da `debuggable` kapalı olur, kod küçültülür, sonuçlar farklı olabilir.
* Sadece manifest'e bakıldı (statik analiz). Uygulamayı çalıştırıp bileşenlerin gerçekte ne yaptığını görülmedi.
* Manifest'teki bazı değerler sayı olarak görünüyor (örneğin `@ref/0x7f10020c`).

## Çıkarımlar

1. **APK'daki manifest, kendi yazdığım manifest'ten daha dolu.** Provider, Receiver ve izin benim yazdığım şeyler değil. Derleme sırasında kütüphanelerin manifest'leri benimkiyle birleşiyor. Yani bir uygulamanın gerçek bileşenlerini görmek için APK içindeki manifest'e bakmak gerekiyor.
2. **`exported="true"` tek başına tehlikeli demek değil.** `ProfileInstallReceiver` dışarıya açık ama `DUMP` izni istiyor. Bu izne sadece sistem ve geliştirici araçları sahip olduğu için sıradan uygulamalar onu tetikleyemiyor.
3. **Yayına çıkmadan önce ayarlar gözden geçirilmeli.** `debuggable="true"` ve `allowBackup="true"` debug için sorun değil, ama yayınlanan uygulamada kapatılması veya bilinçli seçilmesi gerekir.

## Ekran görüntüsü

!\[Manifest](manifest.png)

## Dosyalar

* `AndroidManifest.xml`: APK'dan çıkarılan manifest.
* `manifest1.png` , `manifest2.png` `manifest3.png` `manifest4.png` = Manifest'in ekran görüntüsü.



* Bileşen Haritası Hazırlanırken Yapay Zekadan Yardım Alınmıştır.
* 

