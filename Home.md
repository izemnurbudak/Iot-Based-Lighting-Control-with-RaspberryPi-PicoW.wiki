# Blynk.cloud Kullanarak IoT Tabanlı Aydınlatma Kontrolü

Bu projede Raspberry Pi Pico W donanımı, MicroPython yazılımı ve Blynk.cloud bulut tabanlı ıot programı kullanılarak uzaktan aydınlatma (led) kontrolü projesi gerçekleştirilecektir.


***


### Proje Şeması

Aşağıda projenin şeması ve sırasıyla izlenen yollar adım adım anlatılmıştır. Bu adımlar takip edilerek sıfırdan proje oluşturulabilmektedir.

Not: Proje detaylarında aşağıda anlatılacağı üzere pin gerilimleri 3V3'dür. Proje denemeleri sırasında harici lede direnç bağlanmadan led bağlanırsa led bozulacaktır. Bu projeyi yaparken benim de denediğim gibi dahili led kod üzerinde ayarlanarak çalışma gerçekleştirilebilir. Bu projede harici led kullanılmıştır.


<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/e3002fd2-254e-4ecb-ab2a-804759b10b57" alt="alt text" width="500" height="400">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/808477e6-e152-439a-b858-68e80e47e4e8" alt="alt text" width="800" height="300">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/193a3104-b02e-4808-a3cf-965db2309e98" alt="alt text" width="200" height="300">



### **Raspberry Pi Pico W Genel Bakış ve Özellikleri**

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

Aşağıda Raspberry Pi Pico W'nin ön/arka görseli ve pin açıklamalarının olduğu görsel yer almaktadır. 

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/36915330-3e32-46ae-9e0c-d8cb4be99b3c" alt="alt text" width="500" height="400">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/cbdd3856-0a8f-4090-a29e-1ef942986bfa" alt="alt text" width="500" height="400">




### **Proje Öncesi Gerekli Malzemeler**
 * Raspberry Pi Pico W
 * LED'ler (aydınlatmayı kontrol etmek için)
 * Breadboard
 * Jumper kabloları
 * İnternet erişimi olan bir bilgisayar




### **Proje Adımları**

**1.** Raspberry Pi Pico'yu programlamak için bir firmware dosyası (UF2) gereklidir. Raspberry Pi üreticisinin paylaştığı son sürümü açıklamadaki linkten indirebilirsiniz. (https://micropython.org/download/rp2-pico-w/)

**2.** UF2 uzantılı dosya bilgisayara indirildikten sonra Micro USB B kablo aracılığıyla Rasberry Pi Pico W bilgisayara bağlanır. Raspberry Pi Pico W'nizdeki BOOTSEL düğmesine bir kez basılır. Raspberry Pi Pico bilgisayarda harici bir sürücü olarak görülür. Yani bilgisayarınızda 'bilgisayar' kısmında 'cihazlar ve sürücüler' kısmında görünmelidir. Ardından indirdiğiniz üretici yazılım dosyasını dosya yöneticisine sürükleyip bırakın. Raspberry Pi Pico'nuzun bağlantısını kesin. 

**3.** Raspberry Pi Pico, C++ veya MicroPhyton ile programlanabilmektedir. Bu projede MicroPhyton ile programlanacaktır. Bunun için ThonnyIde indirilir. Açıklamadaki linkten ulaşabilirsiniz. (https://thonny.org/)  ThonnyIde'yi bilgisayarınıza kurduktan sonra ve Raspberry'yi USB ile bilgisayarınıza bağladığınızda Thonny'nin Rasberry'yi görmesi için **RUN -> Configure interpreter -> interpreter** tıklayarak kullanacağınız donanımı(yani bu projede Raspberry) ve bağlı olduğu port'u seçmelisiniz.


<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/7d878d7f-b738-4e8c-8d1a-39a607629fb8" alt="alt text" width="500" height="400">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/b0a96a6c-cd4b-4760-acd8-1be513e5a6aa" alt="alt text" width="500" height="400">


**4.** Bağlantıların Yapılması: LED'leri breadboard üzerine bağlayın. LED'in anodu (uzun bacak) pico'nun GPIO pinine, katodu (kısa bacak) ise toprak hattına bağlanmalıdır. Birden fazla LED kullanacaksanız, her bir LED'in ayrı bir GPIO piniyle bağlantısını yapmalısınız.

**5.** Blink.cloud'a Kaydolun: Blynk.cloud'un web sitesine gidin (https://blynk.cloud/dashboard/login) ve bir hesap oluşturun. Hesabınızı doğrulayın ve oturum açın. 

**6.** Blink.cloud'da yeni bir proje oluşturun. Madde 5 ve Madde 6 **Blynk.Cloud** Başlığı altında detaylı anlatılacaktır.






  ### **Blynk.Cloud Başlangıç Ayarları**

* Blynk.cloud kontrol paneline gidin ve yeni bir template oluşturun. Bu projedeki template adı _home automationn_'dur. Bağlantı tipi WIFI seçilmelidir. Cihaz tipi ise OTHER seçilmelidir. Aşağıdaki resimlerde gösterilmiştir.

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/00860424-054b-4fda-bd45-62bb4769738d" alt="alt text" width="500" height="400">
<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/15a01aea-8638-4227-adb4-e1a188c69424" alt="alt text" width="500" height="400">



* Yeni cihazı seçin. Cihazınıza isim verin.

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/ddc08bbb-808e-4509-a089-b75dc822cc97" alt="alt text" width="500" height="400">

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/baee1eec-b786-460f-9860-6e460424707a" alt="alt text" width="500" height="400">


* Proje anahtarını (Project Key) kaydedin. Bu anahtarı, Raspberry Pi Pico W'nin kodunda kullanacağız. "SSID" ve "Password" aşağıda blynk.cloud'da nerede yer alır ve code üzerinde nereye yazılır gösterimiştir.

 <img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/d5a15332-c79b-4ba5-9617-f84619bc1a8b" alt="alt text" width="900" height="300">

 <img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/92de8df9-031a-4eeb-ad83-5491db360106" alt="alt text" width="500" height="400">


* Kontrol paneline gidin ve ‘Web Dashboard’ ı seçin. Aydınlatma kontrolü için bir switch seçin ve gösterilen ayarları gerçekleştirin. 

<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/e3e0e2ba-2bf6-4a69-b930-fd3a9b988d5e" alt="alt text" width="500" height="400">
<img src="https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RasberryPi-PicoW/assets/135547532/9a757c25-6c43-4a23-bbae-bbd6d0853351" alt="alt text" width="500" height="400">     

**7.** Kodu Yazın: Bir Python dosyası oluşturun ve code kımında yer alan kodu Raspberry Pi Pico W'ye yazın: Programın yazılması sırasında ilk önce **Save As-> Raspberry Pi Pico W** seçilmelidir. 

![333](https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RaspberryPi-PicoW/assets/135547532/4f23bfe3-7dfd-430b-8044-a41442d07743)


**8.** Program Raspberry'ye atıldığında aşağıdaki gibi Raspberry hafızasında program görünmelidir.

![2222](https://github.com/izemnurbudak/Iot-Based-Lighting-Control-with-RaspberryPi-PicoW/assets/135547532/7e071256-3d29-4ef3-a035-5234f8748a9a)




### **Raspberry Pi Pico W'yi Blynk.Cloud İle Entegre Etmenin Faydaları**

**1.** Blynk.cloud, bulut tabanlı bir IoT platformudur. Raspberry Pi Pico W'yi Blynk.cloud'a entegre ederek, aydınlatma kontrolünü buluttan sağlayabilirsiniz. Bu sayede, internet bağlantısı olan herhangi bir cihazdan aydınlatmayı uzaktan kontrol edebilirsiniz. Bu cihaz bilgisayar veya cep telefonu olabilir.

**2.** Blynk.cloud'un kullanımı oldukça basittir. Kolay bir arayüze sahip olduğu için projelerinizi hızlı bir şekilde yapılandırabilirsiniz. Projenizin anahtarını alarak, Raspberry Pi Pico W'nin Blynk.cloud ile iletişim kurmasını sağlayabilirsiniz.

**3.** Blynk.cloud, farklı projeler için geniş bir entegrasyon ve özelleştirme yelpazesi sunar. Aydınlatma kontrolü dışında, başka IoT cihazları veya sensörleri de entegre edebilir ve karmaşık projeler oluşturabilirsiniz.

**4.** Blynk.cloud, cihazlarınızı uzaktan güncelleme ve izleme imkanı sunar. Bu sayede, Raspberry Pi Pico W'yi güncelleyebilir, cihazın durumunu takip edebilir ve sorunları uzaktan çözebilirsiniz.

**5.** Blynk.cloud üzerinde toplanan verileri saklayabilir ve analiz edebilirsiniz. Aydınlatma kullanımı, enerji tüketimi gibi verileri takip ederek verimliliği artırabilir ve daha iyi kararlar alabilirsiniz.

**6.** Blynk.cloud, farklı platformlar ve hizmetlerle entegre olabilir. Verileri başka platformlara aktarabilir, hava durumu servisleri veya zamanlayıcılar gibi farklı entegrasyonları kullanabilirsiniz.


### **Source Code/Program**

Blynk.cloud ve Raspberry Pi Pico W kullanarak LED'i Kontrol Etme kodu, BlynkLib.py ve main.py olarak iki bölüme ayrılmıştır. LED'in kontrolü, MicroPython için Blynk Kitaplığı gerektirir.

**BlynkLib.py**
Bu kitaplık, Micropython/Python'u destekleyen IoT donanımınız ile Blynk Cloud arasında bağlantı sağlayan bir API sağlar. 

