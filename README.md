# Kaplan Alarm

Şınav çekmeden susmayan çalar saat. Android için.

> **English:** An Android alarm clock that won't stop until you do your push-ups. It counts them with the front camera, entirely on-device (the app has no internet permission). The app is in Turkish only.

## Ne yapar?

- Alarm kurarsın: saat, şınav sayısı (en fazla 30) ve günler.
- Saat gelince telefon kilitli olsa bile tam ekran açılır; kaplan bağırır, kükreme çalar.
- Telefonu yere koyarsın, ön kamera açılır. Kaplan yanında seninle birlikte şınav çeker ve her şınavı yüksek sesle sayar.
- Şınavlar bitmeden alarm susmaz. Durursan kaplan da durur ve laf sokar.
- Dizler yerdeyken yapılan şınav sayılmaz. Ayarlardaki "Kolay mod" açılırsa sayılır.
- Gerçekten kalkamayacağın günler için "Daha az tekrar" ve basılı tutulan "Acil durdur" düğmeleri vardır.

## Kurulum

1. [Sürümler (Releases)](../../releases/latest) sayfasından `kaplan-alarm-v1.0.apk` dosyasını telefonuna indir.
2. Dosyayı aç. Android "bilinmeyen kaynaklardan yükleme" izni isterse tarayıcın ya da dosya yöneticin için izin ver.
3. Uygulamayı aç ve ana ekrandaki izin kartından kamera, bildirim ve tam ekran alarm izinlerini ver.
4. Samsung ve benzeri telefonlarda: Ayarlar → Uygulamalar → Kaplan Alarm → Pil → "Kısıtlamasız" seç. Yoksa telefon uygulamayı uyutup alarmı geciktirebilir.
5. Bir alarm kur. Alarm çalınca telefonu yere, önüne koy; omuzların, dirseklerin ve ellerin kamerada görünsün.

Android 8.0 ve üstü gerekir. Uygulama Google Play'de değildir; güncellemeler de bu sayfadan elle kurulur.

## Gizlilik

- Uygulamanın **internet izni yoktur**. Hiçbir veri telefondan dışarı çıkamaz.
- Kamera görüntüsü yalnızca şınavı saymak için, telefonun içinde ve anlık olarak işlenir. **Hiçbir görüntü kaydedilmez, hiçbir yere gönderilmez.**
- Hesap, reklam ve izleme yoktur. Alarmların yalnızca telefonunda saklanır.

## Bilinen sınırlar

- Şınav sayımı önden (ya da hafif çapraz) bakışa göre ayarlıdır; yandan bakışta çalışmaz.
- Sayım tek bir telefonda (Samsung Galaxy S23) denenmiştir. Başka telefonlarda ve farklı ışıkta hatalı sayabilir.
