## Blynk.cloud Kullanarak IoT Tabanlı Aydınlatma Kontrolü

**Rasberry Pi Pico W Genel Bakış ve Özellikleri**

Raspberry Pi Pico W, Raspberry Pi RP2040 mikrodenetleyici çipine dayalı bir mikrodenetleyici kartıdır. 
* Kart üzerinde 2MB flash belleğe sahip RP2040 mikrodenetleyici vardır.
* Yerleşik tek bantlı 2,4 GHz kablosuz arabirimlere (802.11n, Bluetooth 5.2) sahiptir.
* Bluetooth LE Central ve Peripheral ve Klasik Bluetooth desteği vardır.
* Güç ve veri mikro USB B bağlantı noktası ile kart üzerine aktarılır. Kod atımı gerçekleştirildikten sonra kartın güç bağlantısı da aynı noktadan olduğu için mikro USB bağlantısı kesilmemelidir.
* Bu projede ihtiyaç duyulmamıştır ancak çeşitli dijital çevresel birime sahiptir. Bunlar:
  2 × UART, 2 × I2C, 2 × SPI, 16 × PWM channels
  1 × timer with 4 alarms, 1 × real time clock
* Raspberry Pi Pico W'nin I/O voltajı sabit 3.3V'dur.
* C/C++ veya MicroPython kullanılarak programlanabilir.

Aşağıda Rasberry Pi Pico W'nin ön/arka görseli ve pin açıklamalarının olduğu görsel yer almaktadır. 

![Rasberry Pi](https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/bd3fd160-dcbd-4562-936d-70709b32a7f0)

![Rasberry2](https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/cbdd3856-0a8f-4090-a29e-1ef942986bfa)


**Proje Öncesi Gerekli Malzemeler**
 * Raspberry Pi Pico W
 * LED'ler (aydınlatmayı kontrol etmek için)
 * Breadboard
 * Jumper kabloları
 * İnternet erişimi olan bir bilgisayar

**Proje Adımları**

1. Rasberry Pi Pico, C++ veya MicroPhyton ile programlanabilmektedir. Bu projede MicroPhyton ile programlanacaktır. Bunun için ThonnyIde indirilir. Açıklamadaki linkten ulaşabilirsiniz. (https://thonny.org/)
2. Rasberry Pi Pico'yu programlamak için bir firmware dosyası (UF2) gereklidir. Rasberry Pi üreticisinin paylaştığı son sürümü açıklamadaki linkten indirebilirsiniz. (https://micropython.org/download/rp2-pico-w/)
3. UF2 uzantılı dosya bilgisayara indirildikten sonra Micro USB B kablo aracılığıyla Rasberry Pi Pico W bilgisayara bağlanır. Raspberry Pi Pico W'nizdeki BOOTSEL düğmesine bir kez basılır. Raspberry Pi Pico bilgisayarda harici bir sürücü olarak görülür. Yani bilgisayarınızda 'bilgisayar' ksımında 'cihazlar ve sürücüler' kısmında görünmelidir. Ardından indirdiğiniz üretici yazılım dosyasını dosya yöneticisine sürükleyip bırakın. Raspberry Pi Pico'nuzun bağlantısını kesin. 
4.Bağlantıların Yapılması: LED'leri breadboard üzerine bağlayın. LED'in anodu (uzun bacak) pico'nun GPIO pinine, katodu (kısa bacak) ise toprak hattına bağlanmalıdır. Birden fazla LED kullanacaksanız, her bir LED'in ayrı bir GPIO piniyle bağlantısını yapmalısınız.
5.Blink.cloud'a Kaydolun: Blynk.cloud'un web sitesine gidin (https://blynk.cloud/dashboard/login) ve bir hesap oluşturun. Hesabınızı doğrulayın ve oturum açın. 
6.Blink.cloud'da yeni bir proje oluşturun: Blynk.cloud kontrol paneline gidin ve yeni bir proje oluşturun. Projeye bir ad verin ve proje anahtarını (Project Key) kaydedin. Bu anahtarı, Raspberry Pi Pico W'nin kodunda kullanacağız.
7.Kodu Yazın: Bir Python dosyası oluşturun ve code kımında yer alan kodu Raspberry Pi Pico W'ye yazın:



