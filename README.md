# GiBBot
Etkileşimli Masaüstü Akıllı Bitki ve Mikro-İklimlendirme Asistanı
# GiBBot: Otonom Akıllı Saksı ve Mikro-İklimlendirme Asistanı

GiBBot, hassas iklim koşullarına ihtiyaç duyan ev ve ofis bitkileri için tasarlanmış IoT tabanlı, otonom bir akıllı saksı ve masaüstü asistanıdır. Geleneksel sulama sistemlerinden farklı olarak, DS3231 RTC dâhili çipi üzerinden ortam sıcaklığını okuyarak termal stres anında (28°C üzeri) röle kontrollü DC Fan ile bitkiye havalandırma (mikro-iklimlendirme) sağlar.

##  Kullanılan Teknolojiler ve Donanım
* **Mikrodenetleyici:** Arduino Uno R3
* **Sensörler:** Analog Toprak Nem Sensörü, DS3231 RTC (Saat ve Dahili Sıcaklık)
* **Aktüatörler:** 5V Röle Modülü, DC Fan, Piezo Buzzer, 16x2 I2C LCD Ekran
* **Mimari:** `millis()` tabanlı eşzamanlı (non-blocking) döngü ve donanımsal kesme (Hardware Interrupt).

##  Neden GiBBot? (Optimizasyonlar)
* **Sensör Optimizasyonu:** DHT11 gibi harici bir ısı sensörü kullanmak yerine, zaman takibi yapan DS3231 modülünün içindeki yüksek hassasiyetli ısı sensörü kullanılmış, böylece pin ve donanım tasarrufu sağlanmıştır.
* **Akıcı Çalışma:** Algoritmada `delay()` fonksiyonu hiç kullanılmamış, `millis()` ile çoklu görev (multitasking) yapısı kurulmuştur.
* **Kullanıcı Dostu (Interrupt):** Sınıf/ofis gibi sessiz ortamlarda alarmı anında kesmek için koda 3. pin üzerinden bir Hardware Interrupt (Susturma Butonu) entegre edilmiştir.

##  Kurulum
1. Devre şemasını repoda bulunan görseldeki gibi kurun.
2. `LiquidCrystal_I2C` ve `RTClib` kütüphanelerini Arduino IDE'ye yükleyin.
3. Kodu Arduino'ya yükleyin ve gücü harici bir adaptör/powerbank üzerinden sağlayın.
