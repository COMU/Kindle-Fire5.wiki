Root işlemine başlamadan önce bu linkten "[root_fire_5thGen_2015.zip](https://www.androidfilehost.com/?fid=24052804347852013)" dosyasını indirmeli ve sıkıştırılmış halinden çıkartmalıyız.

![kinde_fire_tree](https://github.com/COMU/Kindle-Fire6/blob/master/png-wiki/kindle_fire_tree.png)

Tabletten Settings>Devices Options diyip, Serial Number kısmına birkaç kez tıklayarak "Developer Options" kısmını görünür hale getirmeliyiz.

Developer Options da "Enable ADB" seçeneğinin aktif olduğundan emin olmalıyız. 

![adb](https://github.com/COMU/Kindle-Fire6/blob/master/png-wiki/adb.png)

Gerekli paketler:

    $sudo apt-get install android-tools-adb android-tools-fastboot

Tableti bilgisayara bağladıktan sonra
    "$adb devices"
komutunu verdiğimizde aygıt görünüyor olmalı.

![devices](https://github.com/COMU/Kindle-Fire6/blob/master/png-wiki/devices.png)

İndirdiğimiz dosyada bize gereken sadece sh betiği olan fire_root.sh dosyası.

    "$sh fire_root.sh"
dediğimizde hızlıca rootlama işlemi başlıyor. Tablet yeniden başladığında "SuperSU" görünüyor olmalı.

![superSU](https://github.com/COMU/Kindle-Fire6/blob/master/png-wiki/superSU.png)

Google Play uygulamasını eklerken:

[Buradan](https://drive.google.com/file/d/0B__N7bqwXMQpOXhTRTlYUnlzdjg/view?usp=sharing) uygulama dosyasını indirmeliyiz ve sıkıştırılmış halinden çıkartmalıyız.

    "$cd Amazon-Fire-5th-Gen-Install-Play-Store"
diyerek dizin içine girip aşağıdaki komutları vermeliyiz:

    $adb install com.google.android.gms-6.6.03_\\(1681564-036\\)-6603036-minAPI9.apk

    $adb install GoogleLoginService.apk

    $adb install GoogleServicesFramework.apk

    $adb shell pm grant com.google.android.gms android.permission.INTERACT_ACROSS_USERS

    $adb install com.android.vending-5.9.12-80391200-minAPI9.apk

    $adb shell pm hide com.amazon.kindle.kso

    $adb kill-server

Bu işlemler sonunda Google Play tablette kullanılabiliyor olmalı.

![play-store](https://github.com/COMU/Kindle-Fire6/blob/master/png-wiki/play-store.png)
