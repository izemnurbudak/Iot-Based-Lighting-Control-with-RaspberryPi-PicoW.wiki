# Blynk.cloud Kullanarak IoT Tabanlı Aydınlatma Kontrolü

## **Rasberry Pi Pico W Genel Bakış ve Özellikleri**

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

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/36915330-3e32-46ae-9e0c-d8cb4be99b3c" alt="alt text" width="500" height="400">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/cbdd3856-0a8f-4090-a29e-1ef942986bfa" alt="alt text" width="500" height="400">


### **Proje Öncesi Gerekli Malzemeler**
 * Raspberry Pi Pico W
 * LED'ler (aydınlatmayı kontrol etmek için)
 * Breadboard
 * Jumper kabloları
 * İnternet erişimi olan bir bilgisayar

### **Proje Adımları**

**1.** Rasberry Pi Pico, C++ veya MicroPhyton ile programlanabilmektedir. Bu projede MicroPhyton ile programlanacaktır. Bunun için ThonnyIde indirilir. Açıklamadaki linkten ulaşabilirsiniz. (https://thonny.org/)  ThonnyIde'yi bilgisayarınıza kurduktan sonra ve Rasberry'yi USB ile bilgisayarınıza bağladığınızda Thonny'nin Rasberry'yi görmesi için **RUN -> Configure interpreter -> interpreter** tıklayarak kullanacağınız donanımı(yani bu projede Rasberry) ve bağlı olduğu port'u seçmelisiniz.

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/7d878d7f-b738-4e8c-8d1a-39a607629fb8" alt="alt text" width="500" height="400">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/b0a96a6c-cd4b-4760-acd8-1be513e5a6aa" alt="alt text" width="500" height="400">

**2.** Rasberry Pi Pico'yu programlamak için bir firmware dosyası (UF2) gereklidir. Rasberry Pi üreticisinin paylaştığı son sürümü açıklamadaki linkten indirebilirsiniz. (https://micropython.org/download/rp2-pico-w/)

**3.** UF2 uzantılı dosya bilgisayara indirildikten sonra Micro USB B kablo aracılığıyla Rasberry Pi Pico W bilgisayara bağlanır. Raspberry Pi Pico W'nizdeki BOOTSEL düğmesine bir kez basılır. Raspberry Pi Pico bilgisayarda harici bir sürücü olarak görülür. Yani bilgisayarınızda 'bilgisayar' ksımında 'cihazlar ve sürücüler' kısmında görünmelidir. Ardından indirdiğiniz üretici yazılım dosyasını dosya yöneticisine sürükleyip bırakın. Raspberry Pi Pico'nuzun bağlantısını kesin. 

**4.** Bağlantıların Yapılması: LED'leri breadboard üzerine bağlayın. LED'in anodu (uzun bacak) pico'nun GPIO pinine, katodu (kısa bacak) ise toprak hattına bağlanmalıdır. Birden fazla LED kullanacaksanız, her bir LED'in ayrı bir GPIO piniyle bağlantısını yapmalısınız.

**5.** Blink.cloud'a Kaydolun: Blynk.cloud'un web sitesine gidin (https://blynk.cloud/dashboard/login) ve bir hesap oluşturun. Hesabınızı doğrulayın ve oturum açın. 

**6.** Blink.cloud'da yeni bir proje oluşturun: Blynk.cloud kontrol paneline gidin ve yeni bir proje oluşturun. Projeye bir ad verin ve proje anahtarını (Project Key) kaydedin. Bu anahtarı, Raspberry Pi Pico W'nin kodunda kullanacağız. Madde 5 ve Madde 6 **Raspberry Pi Pico W'yi Blynk.Cloud İle Entegre Etmenin Faydaları** Başlığı altında detaylı anlatılacaktır.

**7.** Kodu Yazın: Bir Python dosyası oluşturun ve code kımında yer alan kodu Raspberry Pi Pico W'ye yazın:


### **Raspberry Pi Pico W'yi Blynk.Cloud İle Entegre Etmenin Faydaları**
**1.** Blynk.cloud, bulut tabanlı bir IoT platformudur. Raspberry Pi Pico W'yi Blynk.cloud'a entegre ederek, aydınlatma kontrolünü buluttan sağlayabilirsiniz. Bu sayede, internet bağlantısı olan herhangi bir cihazdan aydınlatmayı uzaktan kontrol edebilirsiniz. Bu cihaz bilgisayar veya cep telefonu olabilir.

**2.** Blynk.cloud'un kullanımı oldukça basittir. Kolay bir arayüze sahip olduğu için projelerinizi hızlı bir şekilde yapılandırabilirsiniz. Projenizin anahtarını alarak, Raspberry Pi Pico W'nin Blynk.cloud ile iletişim kurmasını sağlayabilirsiniz.

**3.** Blynk.cloud, farklı projeler için geniş bir entegrasyon ve özelleştirme yelpazesi sunar. Aydınlatma kontrolü dışında, başka IoT cihazları veya sensörleri de entegre edebilir ve karmaşık projeler oluşturabilirsiniz.

**4.** Blynk.cloud, cihazlarınızı uzaktan güncelleme ve izleme imkanı sunar. Bu sayede, Raspberry Pi Pico W'yi güncelleyebilir, cihazın durumunu takip edebilir ve sorunları uzaktan çözebilirsiniz.

**5.** Blynk.cloud üzerinde toplanan verileri saklayabilir ve analiz edebilirsiniz. Aydınlatma kullanımı, enerji tüketimi gibi verileri takip ederek verimliliği artırabilir ve daha iyi kararlar alabilirsiniz.

**6.** Blynk.cloud, farklı platformlar ve hizmetlerle entegre olabilir. Verileri başka platformlara aktarabilir, hava durumu servisleri veya zamanlayıcılar gibi farklı entegrasyonları kullanabilirsiniz.




