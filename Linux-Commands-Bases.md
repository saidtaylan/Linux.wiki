Zaten halihazırda bir Linux kullanıyorsanız veya Linux'a yeni geçmiş iseniz burada yazan komutların bir kısmını veya çoğunu biliyorsunuzdur. Ancak Linux ile ilk kez tanışanlar için gerekli olduğunu düşündüm. 

Birçok kişi Linux temel komutlarını farklı önem sırası içinde veriyor ve ben de böyle yapacağım. Bu komutları bilenler, bu sıraya şaşırabilir ama bana en uygun bu şekil geldi.

Başlamaadan önce birkaç terimi açıklamakta fayda var.
    1- Dizin: "İşletim sistemlerinde klasör yapıları" şeklinde bir tanım yapılabilir.Aralarında mantıksal birer ilişki bulunan dosyaların aynı yapıda toplanmasına klasör(dizin) denebilir. Bu klasörler arasında geçiş yapılabilir.
Öyleyse başlayalım.Komutarımız sırasıyla şöyle:
    
    - cd(change directory): dizin değiştirir. 
      Örneğin; bir klasör ileri veya bir klasör geri gidebilirsiniz.
    - ".." ifadesi bir önceki dizine gitmemizi sağlar. Genelde "cd" komutu ile kullanılır.
    - "." ifadesi içinde bulunduğumuz dizini ifade eder. Genelde "cd" komutu ile birlikte kullanılır.
    - "sudo" ifadesi ingilizce olarak "Super User" kalıbından gelir. Sistemde yetki gerekiren işlemler için bu komuta ihtiyaç duyarsınız. 
    İleriki safhalarda yetkinin ne anlama geldiğini göreceğiz. Dediğim gibi; şuan sadece bilgisayarınızı kullanabilecek kadar temel gidiyoruz.
    - "apt" ifadesi ingilizce "Advanced Package Tool" kalıbından gelmektedir. Genel olarak uygulama ve paket yükleme, silme, güncelleme işlemlerini halleder. "apt" komutundan sonra "install/remove/purge/upgrade/update" ifadeleri kullanılır ki bunlar paketle ilgili hangi işlemi yapacağımızı bildirir.
    Bu komut "Ubuntu" da bu isimle kullanılsa da RedHat dağıtımlarında "dnf" oalrak ve başka dağıtımlarda başka isimlerle geçmektedir. Ama hepsi aynı işlevi görür.
      
    