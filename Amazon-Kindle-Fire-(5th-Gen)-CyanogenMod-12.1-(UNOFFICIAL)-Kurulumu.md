**FIRE OS 5.1.1'den önceki versiyonlar için geçerli**

Aşağıdakileri uygulamadan önce geliştirici seçeneklerinden usb debugging'in (enable adb) aktif olduğundan emin olmak gerek.

Kuruluma başlamadan önce şu dosyaları indirmiş olmamız gerekiyor:

[TWRP for KindleFire](https://www.androidfilehost.com/?fid=24269982087018181)

[CyanogenMod 12.1 (UNOFFICIAL)](https://www.androidfilehost.com/?fid=24269982087019756)

[SuperSU](https://download.chainfire.eu/743/SuperSU/BETA-SuperSU-v2.52.zip)

[Open Gapps](http://opengapps.org/) (Arm -> 5.1 -> Pico indirilmeli)


![ls](https://github.com/COMU/Kindle-Fire5/blob/master/png-wiki/ls.png)


Dosyaları indirdikten sonra CM Rom'u , SU'yu ve Gapps'i tabletin dahili belleğine kopyalıyoruz.

Dosyaları kopyaladıktan sonra terminali açıp
 
    $adb devices

komutunu çalıştırmalı ve tabletin erişilebilir olduğundan emin olmalıyız.
![adb-dev](https://github.com/COMU/Kindle-Fire5/blob/master/png-wiki/adb-dev.png)


Eğer tabletin seri numarası ve yanında device yazısını görüyorsak 
    $adb reboot bootloader
komutunu çalıştırıyoruz. 
![bootloader](https://github.com/COMU/Kindle-Fire5/blob/master/png-wiki/bootloader.png)

Tablet yeniden başlatılmalı ve ekranda 'fastboot mode' yazmalı.


Bootloader kilitli olduğundan ve şimdilik kilidini açmanın bir yolu olmadığından
recovery'i tabletten flashlayamıyoruz, bu yuzden

    $fastboot boot TWRP_Fire_2.8.7.0.img 

komutunu çalıştırarak tableti TWRP(Team Win Recovery Project) ile başlatıyoruz.
![fastboot](https://github.com/COMU/Kindle-Fire5/blob/master/png-wiki/fastboot.png)

Bundan sonrasına tablette devam edeceğiz.


![twrp](https://github.com/COMU/Kindle-Fire5/blob/master/png-wiki/twrp.png)

Tablet açıldığında böyle bir ekranla karşılaşmalıyız.

Rom'u kurmadan önce Wipe seçeneği altında olan Advanced Wipe seçeneğinden _Dalvik Cache_ ve _Cache_'i seçip _Swipe to Wipe_ ile cache'leri temizliyor ardından geri düğmesiyle bir üst menüye dönüp _Swipe to Factory Reset_ ile cihazı fabrika ayarlarına döndürüyoruz.

Sonrasında ana menüye dönüp Install seçeneğini seçiyor ve dosyaları tabletin dahili belleğinde kopyaladığımız dizine geçip önce _cm-12.1-***.zip_ ile başlayan rom'u seçiyor ardından Add More Zips ile sırasıyla _BETA-SuperSu-***.zip_ ve _open_gapps-arm-5.1-pico-***.zip_ dosyalarını seçip _Swipe to Confirm Flash_ ile kurulumu başlatıyoruz. 

Kurulum tamamlandıktan sonra Reboot System seçeneğiyle tableti baştan başlatıyoruz.

Tablet açıldığında google apps ile ilgili bir hatayla karşılaşmamak için ilk açılış işlemleri tamamlanana kadar internete bağlanmamalıyız. 
İlk açılış işlemleri tamamlandıktan sonra internete bağlandığınızda google apps ile ilgili hata alıyorsanız usb debugging'i tekrar aktifleştirdikten sonra **adb reboot bootloader** ve **fastboot boot TWRP_Fire_2.8.7.0.img** komutlarını çalıştırıp TWRP'den cache'leri tekrar temizlemek ve sadece rom ve gapps'i yeniden kurmak gerekli.