# Android APK Bileşenleri

**Hazırlayan:** Emir Karaman

Bu ödevde Android Studio'da kendi yaptığım boş bir uygulamanın APK dosyasını açtım ve içindeki `AndroidManifest.xml` dosyasını incelendi.

## Ne yapıldı?

1. Android Studio'da `ApkAnaliz` adında boş bir proje oluşturuldu (Empty Views Activity).
2. Projeyi derleyip `app-debug.apk` dosyasını üretildi.
3. APK'yı Android Studio'da açıldı (File > Profile or Debug APK).
4. İçindeki `AndroidManifest.xml` dosyasına bakıldı.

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

## Kaynak incelemesi (res klasörü)

APK'yı Android Studio'da açıp `res` klasörüne baktım.

* APK boyutu 5,9 MB, indirme boyutu 5 MB.
* `color` klasörü yaklaşık 47,9 KB, `layout` klasörü yaklaşık 46,7 KB.
* `layout` içindeki dosyaların çoğu benim yazdığım dosyalar değil, kütüphanelerden gelen dosyalar. Dosya adlarının başlangıcından anlaşılıyor:

|Önek|Hangi kütüphane|Örnek dosya|
|-|-|-|
|`abc\_`|AppCompat|`abc\_search\_view.xml`|
|`mtrl\_` ve `m3\_`|Material Components|`mtrl\_alert\_dialog.xml`, `m3\_alert\_dialog.xml`|
|`design\_`|Material Design|`design\_bottom\_navigation\_item.xml`|
|`notification\_`|AndroidX Core|`notification\_action.xml`|

* Takvim, saat seçici, uyarı penceresi gibi ekranlar da bu kütüphanelerden geliyor, uygulamada bunları kullanılmıyor.
* Bu kadar dosyanın arasında benim yazdığım tek layout dosyası `activity\_main.xml` (yaklaşık 410 B). `MainActivity` ekranının tasarımı bu dosyada.

## Bulguları beklenen davranışla karşılaştırma

Boş bir Empty Views Activity projesinde sadece bir açılış ekranı olmasını bekliyordum.

|Konu|Beklenen|Bulunan|Sonuç|
|-|-|-|-|
|Activity|1 tane, launcher|`MainActivity`, launcher|Beklendiği gibi|
|Service|Yok|Yok|Beklendiği gibi|
|Provider|Yok|`InitializationProvider` var|Beklenmiyordu, kütüphane ekledi|
|Receiver|Yok|`ProfileInstallReceiver` var|Beklenmiyordu, kütüphane ekledi|
|İzin|Yok|Kendi tanımlı bir izin var|Beklenmiyordu, AndroidX ekledi|
|debuggable|false|true|Debug APK olduğu için normal|
|Kaynaklar (res)|kendi ekranımın dosyaları|Çok sayıda kütüphane layout dosyası|Beklenmiyordu, kütüphaneler ekledi|
|APK boyutu|Çok küçük|5,9 MB|Beklenenden büyük|

## Sınırlılıklar

* Sadece tek bir APK inceledim ve uygulama boş. Gerçek bir uygulamada çok daha fazla bileşen olur.
* Debug APK inceledim. Release APK'da `debuggable` kapalı olur, kod küçültülür, sonuçlar farklı olabilir.
* Sadece manifest'e baktım (statik analiz). Uygulamayı çalıştırıp bileşenlerin gerçekte ne yaptığını görülmedi.
* Kaynaklardan sadece `layout` ve `color` klasörlerine baktım, diğerlerini (örneğin `mipmap`, `drawable`) ayrıntılı incelenmedi.
* Manifest'teki bazı değerler sayı olarak görünüyor (örneğin `@ref/0x7f10020c`).

## Çıkarımlar

1. **APK'daki manifest, kendi yazdığım manifest'ten daha dolu.** Provider, Receiver ve izin benim yazdığım şeyler değil. Derleme sırasında kütüphanelerin manifest'leri benimkiyle birleşiyor. Yani bir uygulamanın gerçek bileşenlerini görmek için APK içindeki manifest'e bakmak gerekiyor.
2. **`exported="true"` tek başına tehlikeli demek değil.** `ProfileInstallReceiver` dışarıya açık ama `DUMP` izni istiyor. Bu izne sadece sistem ve geliştirici araçları sahip olduğu için sıradan uygulamalar onu tetikleyemiyor.
3. **Boş bir uygulama bile kütüphaneler yüzünden büyüyor.** Uygulamam boş olduğu hâlde APK 5,9 MB çıktı, çünkü kütüphanelerin kaynakları (layout, color) APK'ya giriyor. Debug sürümde kullanılmayan kaynaklar silinmediği için boyut büyük kalıyor.
4. **Yayına çıkmadan önce ayarlar gözden geçirilmeli.** `debuggable="true"` ve `allowBackup="true"` debug için sorun değil, ama yayınlanan uygulamada kapatılması veya bilinçli seçilmesi gerekir.

## Ekran görüntüsü

!\[Manifest](manifest.png)

## Dosyalar

* `AndroidManifest.xml`: APK'dan çıkardığım manifest
* `manifest1.png` , `manifest2.png` , `manifest3.png` , `manifest4.png` = Manifest'in Ekran Görüntüsü





* &#x20;Bileşen Haritası Hazırlanırken Yapay Zeka Kullanılmıştır.



