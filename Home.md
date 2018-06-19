## Giriş

### NVIDIA GPU
Ekran kartlarını (GPU) Linux işletim sisteminde kullanmak için sürücü (driver) yükleme işleminin yapılması gerekmektedir. Çünkü Linux kurulu bilgisayarlarda GPU'nun özelliklerini kullanabilmemiz için gerekli yazılım mevcut değildir. Bunun yerine açık kaynak yazılım olan Nouveau yazılımı mevcuttur. GPU sürücüsünü yükleyebilmek için birkaç farklı yöntem vardır. Bunlardan birisi `apt-get` ile repository'den direkt çekilip kurulabilir. Bu yöntem kolay olduğu için başlangıç seviyesinde olanlar için önerilir. Ancak, repository'den yükleme işleminin bazı dezavantajları vardır. Bunlar;

* Ubuntu reposunda bulunan sürücü genellikle en son sürüm değildir.
* Linux çekirdeği (kernel) güncellendiğinde, sürücünün tekrar yüklenmesi gerekmektedir.

İstenilen sürümü yükleyebilmek için sürücünün `.run` dosyasının indirilip kurulması gerekmektedir. Yükleme işlemini sıralı bir şekilde uygulamalı olarak gerçekleştireceğiz. Kurulum hakkında detaylı bilgiyi [NVIDIA GPU Surucusu Yukleme](https://github.com/earcz/NVIDIA-GPU-Surucusu-ve-CUDA-Yukleme/wiki/NVIDIA-GPU-Surucusu-Yukleme) başlığı altında bulabilirsiniz.

### CUDA
CUDA'yı bilgisayarınıza kurabilmek için NVIDIA'nın ekran kartlarından birine sahip olmanız gerekmektedir. CUDA kurulumundan sonra, cuDNN aktifleştirme işlemini uygulayacağız. Kurulum hakkında detaylı bilgiyi [CUDA Yukleme](https://github.com/earcz/NVIDIA-GPU-Surucusu-ve-CUDA-Yukleme/wiki/CUDA-Yukleme) başlığı altında bulabilirsiniz.

Uyarılar: 

* Eğer hem GPU sürücüsünü hem de CUDA'yı yükleyecekseniz, NVIDIA GPU Surucusu Yukleme sayfasından başlamanızı öneririm.
* Bir programın son versiyonunu yüklemek her zaman iyi bir seçim değildir. Bu programları hangi amaç için kullanacaksanız; kütüphanelerin ve cuda gibi programların uyumlu sürümlerinin hangisi olduğunu öğrenip, uygun olanı yüklemeniz gerekir. Örnek: NVIDIA-DIGITS 6, CUDA 9.1 ile çalışmıyor (bu yazının yazıldığı tarihe göre). Bu yüzden dolayı, CUDA 9.0 veya 8.0'ı yüklemelisiniz. Bu rehberdeki yüklemeler, yazının yazılmış olduğu tarihe göre en son sürümler kullanılarak oluşturulmuştur. 