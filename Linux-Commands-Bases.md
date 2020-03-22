Zaten halihazırda bir Linux kullanıyorsanız veya Linux'a yeni geçmiş iseniz burada yazan komutların bir kısmını veya çoğunu biliyorsunuzdur. Ancak Linux ile ilk kez tanışanlar için gerekli olduğunu düşündüm.
Özellikle Youtube'da yeni başlayanlar için "Bilgisayar Kavramları" kanalının Linux videoalrını tavsiye ederim. 
Benim de temel komutlarla ilk tanışmam o kanal vasıtasıyla olmuştu. Ancak en temel komutlara ihtiyacınız olursa bu komutların elinizin altında bulunması bakımından yararlı olduğu kanısındayım.

Birçok kişi Linux temel komutlarını farklı önem sırası içinde veriyor ve ben de böyle yapacağım. Bu komutları bilenler, bu sıraya şaşırabilir ama bana en uygun bu şekil geldi.

Başlamadan önce birkaç terimi açıklamakta fayda var.
    1- Dizin: "İşletim sistemlerinde klasör yapıları" şeklinde bir tanım yapılabilir.Aralarında mantıksal birer ilişki bulunan dosyaların aynı yapıda toplanmasına klasör(dizin) denebilir. Bu klasörler arasında geçiş yapılabilir.
Öyleyse başlayalım.Komutarımız sırasıyla şöyle:
    
    - cd /yeni/dizin: dizin değiştirir. İngilizce "Change Directory" kalıbından gelir.
    Klasörler "/" karakteri ile ayrılır. Bir alt klasör gitmek için örneğin;
    iki satır aşağıda gösterdiğim "." karakterini kullanarak "./alt_dizin" şeklinde bir geçiş yapabilirsiniz.

    - ".." ifadesi bir önceki dizine gitmemizi sağlar. Genelde "cd" komutu ile kullanılır.

    - "." ifadesi içinde bulunduğumuz dizini ifade eder. Genelde "cd" komutu ile birlikte kullanılır.

    - "ls" komutu bulunduğunuz dizin içindeki dosya ve dizileri listeler.

    - "sudo" ifadesi ingilizce olarak "Super User" kalıbından gelir. Sistemde yetki gerekiren işlemler için bu komuta ihtiyaç duyarsınız.
    Bu komutu yazdığınızda yetki gerektiren işlemler için sizden bir süre şifre istemeyecektir
    Ancak bir süre sonra yetki gereken işlemler için "sudo" komutunu, komutlarınızın başına yazmalısınız.
    İleriki safhalarda yetkinin ne anlama geldiğini göreceğiz. Dediğim gibi; şuan sadece bilgisayarınızı kullanabilecek kadar temel gidiyoruz.

    - "apt" ifadesi ingilizce "Advanced Package Tool" kalıbından gelmektedir. Genel olarak uygulama ve paket yükleme, silme, güncelleme işlemlerini halleder.
    "apt" komutundan sonra "install/remove/purge/upgrade/update" ifadeleri kullanılır ki bunlar paketle ilgili hangi işlemi yapacağımızı bildirir.
    Bu komut "Ubuntu" da bu isimle kullanılsa da RedHat dağıtımlarında "dnf" oalrak ve başka dağıtımlarda başka isimlerle geçmektedir. Ama hepsi aynı işlevi görür.

    - "chmod 777 yetki_gereken_dosya": Eğer herhangi bir "Yetki Yetersiz" hatası ile karşılaşırsanız, açmaya çalıştığınız dosyaya yetki verin.
    Dediğim gibi yetkilendirmeyi ileriki safahalarda göreceğiz. Bu komutun "777" ibaresi ile birlikte kullanılması biraz tehlikelidir. 
    Ancak Linux'a yeni başladıysanız bunu kullanmak zorundasınız.

    - "mkdir yeni_klasör": Yeni klasör oluşturmaya yarar. Yetki gerektiren bir işlemdir.İngilizce "Make Directory" kalıbından gelir.

    - "rmdir silinecek_klasör": Klasör silmeye yarar. Yetki gerektiren bir işlemdir İngilizce "Remove Directory" kalıbından gelir.

    - "touch yeni.txt": Klasör hariç dosyalar oluşturmaya yarar. Sadece metin belgesi için değildir. "html,c,py,js..." uzantılı dosyalar da oluşturabilirsiniz.

    - "grep aranacak_text nerede_aranacak": Bu komut ile belli bir karakter topluluğunun bir metin içinde aramasını gerçekleştirebilirsiniz.
    Windows veya başka metin editörlerinden "CTRL+F" komutu ile benzer işlevi görür.Ancak bu komut çok daha maharetlidir. Şuanlık sadece bu kadar bilmeniz yeterli.
    Bu komut için ayrıca bir yazı yazacağım. Çünkü işinize çok yarayacağından eminim.
    
      
    