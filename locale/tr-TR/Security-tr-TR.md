# Güvenlik

## Şifreleme

ASF şu anda `ECryptoMethod` tanımı olarak aşağıdaki şifreleme yöntemlerini desteklemektedir:

| Değer | Ad                          |
| ----- | --------------------------- |
| 0     | PlainText                   |
| 1     | AES                         |
| 2     | ProtectedDataForCurrentUser |
| 3     | EnvironmentVariable         |
| 4     | Dosya                       |

Bunların ayrıntılı açıklaması ve karşılaştırması aşağıda yer almaktadır.

### Kurulum

Örneğin `SteamPassword` kullanımı için şifrelenmiş bir parola oluşturmak üzere, seçtiğiniz uygun şifreleme yöntemi ve orijinal düz metin parolanızla birlikte `encrypt` **[komutunu](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** çalıştırmalısınız. Ardından elde ettiğiniz şifrelenmiş metni bot yapılandırmasındaki `SteamPassword` özelliğine girin ve son olarak `PasswordFormat` değerini seçtiğiniz şifreleme yöntemiyle eşleşecek şekilde değiştirin. Bazı biçimler `encrypt` komutunu gerektirmez; örneğin `EnvironmentVariable` veya `File` için yalnızca ilgili yolu belirtmeniz yeterlidir.

---

### `PlainText`

Bu, `ECryptoMethod` değeri `0` olarak tanımlanan, parolayı saklamanın en basit ve en güvensiz yoludur. ASF, bu dizgenin düz metin (parolanın doğrudan kendisi) olmasını bekler. Kullanımı en kolay yöntemdir ve tüm kurulumlarla %100 uyumludur; bu nedenle gizli bilgileri saklamanın varsayılan yoludur, ancak güvenli depolama açısından tamamen korumasızdır.

---

### `AES`

Günümüz standartlarına göre güvenli kabul edilen **[AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)** parola saklama yöntemi, `ECryptoMethod` değeri `1` olarak tanımlanmıştır. ASF, dizgenin dönüştürüldüğünde AES ile şifrelenmiş bir bayt dizisi veren **[Base64 ile kodlanmış](https://en.wikipedia.org/wiki/Base64)** bir karakter dizisi olmasını ve ardından bu dizinin, ekteki **[başlatma vektörü (IV)](https://en.wikipedia.org/wiki/Initialization_vector)** ile ASF şifreleme anahtarı kullanılarak çözülmesini bekler.

Yukarıdaki yöntem, saldırgan parolaların hem şifrelenmesinde hem de çözülmesinde kullanılan ASF şifreleme anahtarını bilmediği sürece güvenliği garanti eder. ASF, anahtarı `--cryptkey` **[komut satırı bağımsız değişkeni](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Command-Line-Arguments)** aracılığıyla belirlemenize olanak tanır; en üst düzey güvenlik için bunu kullanmalısınız. Bunu atlamayı seçerseniz ASF, uygulamaya sabit kodlanmış ve **herkesçe bilinen** kendi anahtarını kullanır; bu da herkesin ASF şifrelemesini geri döndürerek şifresi çözülmüş parolayı elde edebileceği anlamına gelir. Bu işlem yine de biraz çaba gerektirir ve o kadar da kolay değildir ancak mümkündür; bu nedenle `AES` şifrelemesini neredeyse her zaman gizli tuttuğunuz kendi `--cryptkey` anahtarınızla kullanmalısınız. ASF'de kullanılan AES yöntemi tatmin edici bir güvenlik sunar ve `PlainText` basitliği ile `ProtectedDataForCurrentUser` karmaşıklığı arasında bir denge sağlar; ancak özel bir `--cryptkey` ile kullanılması şiddetle tavsiye edilir.

Düzgün kullanıldığında (uzun ve özel bir `--cryptkey` ile) güvenli depolama için çok yüksek güvenlik sağlar.

---

### `ProtectedDataForCurrentUser`

Günümüz standartlarına göre güvenli kabul edilen **[DPAPI](https://en.wikipedia.org/wiki/Data_Protection_API)** parola saklama yöntemi, `ECryptoMethod` değeri `2` olarak tanımlanmıştır. Bu yöntemin en büyük avantajı aynı zamanda en büyük dezavantajıdır: Bir şifreleme anahtarı kullanmak yerine (`AES` yönteminde olduğu gibi), veriler o anda oturum açmış olan kullanıcının oturum açma kimlik bilgileri kullanılarak şifrelenir; bu da verilerin **yalnızca** şifrelendiği makinede ve buna ek olarak **yalnızca** şifrelemeyi gerçekleştiren kullanıcı tarafından çözülebileceği anlamına gelir.

Bu sayede, bu yöntemle şifrelenmiş `SteamPassword` içeren `Bot.json` dosyanızın tamamını bir başkasına gönderseniz bile, bilgisayarınıza doğrudan erişimleri olmadan parolanın şifresini çözemezler. Bu mükemmel bir güvenlik önlemidir ancak aynı zamanda uyumluluğu en düşük seçenek olma dezavantajına sahiptir; çünkü bu yöntemle şifrelenen parola, başka herhangi bir kullanıcıyla ve makineyle uyumsuz olacaktır; buna işletim sisteminizi yeniden yüklemeniz durumunda **kendi makineniz** de dâhildir. Yapılandırmalarınıza kendi makinenizden başka bir makineden erişmeniz gerekmiyorsa ve makineler arası uyumluluğa ihtiyaç duymuyorsanız önerilen yöntem budur.

**Lütfen bu seçeneğin şu an için yalnızca Windows işletim sistemi çalıştıran makinelerde kullanılabildiğini unutmayın.**

---

### `EnvironmentVariable`

`ECryptoMethod` değeri `3` olarak tanımlanan, bellek tabanlı depolama. ASF, parolayı ilgili parola alanında (örneğin `SteamPassword`) belirtilen ada sahip ortam değişkeninden okuyacaktır. Örneğin `SteamPassword` değerini `ASF_PASSWORD_MYACCOUNT` ve `PasswordFormat` değerini `3` olarak ayarlamak, ASF'nin `${ASF_PASSWORD_MYACCOUNT}` ortam değişkenini çözümlemesine ve bu değişkene atanan değeri hesap parolası olarak kullanmasına yol açar.

ASF sürecinin ortam değişkenlerine yetkisiz kullanıcılar tarafından erişilemediğinden emin olmayı unutmayın; aksi takdirde bu yöntemi kullanmanın tüm amacı boşa çıkacaktır.

---

### `Dosya`

`ECryptoMethod` değeri `4` olarak tanımlanan, dosya tabanlı depolama (isteğe bağlı olarak ASF yapılandırma dizini dışında). ASF, parolayı ilgili parola alanında (örneğin `SteamPassword`) belirtilen dosya yolundan okuyacaktır. Belirtilen yol mutlak olabileceği gibi, ASF'nin "ana" konumuna göre göreli de olabilir (`--path` **[komut satırı bağımsız değişkeni](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Command-line-arguments#arguments)** dikkate alınarak, içinde `config` dizini bulunan klasör). Bu yöntem, örneğin kullanım için bu tür dosyalar oluşturan **[Docker secrets](https://docs.docker.com/engine/swarm/secrets)** ile kullanılabilir; ancak uygun dosyayı kendiniz oluşturursanız Docker dışında da kullanılabilir. Örneğin `SteamPassword` değerini `/etc/secrets/MyAccount.pass` ve `PasswordFormat` değerini `4` olarak ayarlamak, ASF'nin `/etc/secrets/MyAccount.pass` dosyasını okumasına ve bu dosyada yazılı olan veriyi hesap parolası olarak kullanmasına yol açar.

Parolayı içeren dosyanın yetkisiz kullanıcılar tarafından okunamayacağından emin olmayı unutmayın; aksi takdirde bu yöntemi kullanmanın tüm amacı boşa çıkacaktır.

---

## Şifreleme önerileri

Uyumluluk sizin için bir sorun değilse ve `ProtectedDataForCurrentUser` yönteminin çalışma şekli size uygunsa, en iyi güvenliği ve kullanım kolaylığını sunduğu için ASF'de parola saklamak adına **önerilen** seçenektir. `AES` yöntemi, yapılandırmalarını diledikleri herhangi bir makinede kullanmak isteyenler için iyi bir seçimdir; `PlainText` ise herkesin JSON yapılandırma dosyasına bakıp parolayı görmesini önemsemiyorsanız parolayı saklamanın en basit yoludur.

Saldırganın bilgisayarınıza fiziksel veya doğrudan erişimi varsa, tüm şifreleme yöntemlerinin **güvensiz** kabul edildiğini lütfen unutmayın. ASF'nin şifrelenmiş parolaları çözebilmesi gerekir ve makinenizde çalışan bu program bunu yapabiliyorsa, aynı makinede çalışan başka herhangi bir program da bunu yapabilecektir. `ProtectedDataForCurrentUser` en güvenli varyanttır çünkü **aynı bilgisayarı kullanan başka bir kullanıcı bile şifreyi çözemez**; ancak birisi ASF yapılandırma dosyasının yanı sıra oturum açma kimlik bilgilerinizi ve makine bilgilerinizi çalmayı başarırsa verileri çözmek yine de mümkündür.

Gelişmiş kurulumlar için `EnvironmentVariable` ve `File` seçeneklerinden yararlanabilirsiniz. Kullanım alanları sınırlıdır; parolayı özel bir çözüm aracılığıyla alıp yalnızca bellekte saklamayı tercih ediyorsanız `EnvironmentVariable` iyi bir fikirdir; `File` ise örneğin **[Docker secrets](https://docs.docker.com/engine/swarm/secrets)** ile kullanım için uygundur. Ancak her ikisi de şifrelenmemiştir; bu nedenle temelde riski ASF yapılandırma dosyasından bu ikisinden tercih ettiğiniz seçeneğe taşımış olursunuz.

Yukarıda belirtilen şifreleme yöntemlerine ek olarak, örneğin `SteamPassword` için boş bir dize veya `null` değeri kullanarak parolayı hiç belirtmemek de mümkündür. ASF gerektiğinde sizden parolanızı isteyecek ve hiçbir yere kaydetmeyip siz programı kapatana kadar yalnızca o anda çalışan sürecin belleğinde tutacaktır. Parolalarla çalışmanın en güvenli yöntemi olsa da (hiçbir yere kaydedilmezler), her ASF çalıştırıldığında (gerektiğinde) parolanızı manuel olarak girmeniz gerekeceğinden en zahmetli yöntemdir. Bu sizin için sorun teşkil etmiyorsa güvenlik açısından en iyi seçeneğinizdir; çünkü var olmayan bir şeyi sızdıramazsınız.

---

## Şifre Çözme

Şifre çözme yöntemleri yalnızca süreç içinde verilere erişmek amacıyla dahili olarak kullanıldığından, ASF önceden şifrelenmiş parolaların şifresini çözmek için herhangi bir yöntem sunmaz. Örneğin `ProtectedDataForCurrentUser` kullanırken ASF'yi başka bir makineye taşımak amacıyla şifreleme işlemini geri almak istiyorsanız, yeni ortamda bu prosedürü baştan tekrarlamanız yeterlidir.

---

## Karma (Hashing)

ASF şu anda `EHashingMethod` tanımı olarak aşağıdaki karma yöntemlerini desteklemektedir:

| Değer | Ad        |
| ----- | --------- |
| 0     | PlainText |
| 1     | SCrypt    |
| 2     | Pbkdf2    |

Bunların ayrıntılı açıklaması ve karşılaştırması aşağıda yer almaktadır.

### Kurulum

Örneğin `IPCPassword` kullanımı için bir karma oluşturmak üzere, seçtiğiniz uygun karma yöntemi ve orijinal düz metin parolanızla birlikte `hash` **[komutunu](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** çalıştırmalısınız. Ardından elde ettiğiniz karmalanmış dizgeyi ASF yapılandırmasındaki `IPCPassword` özelliğine girin ve son olarak `IPCPasswordFormat` değerini seçtiğiniz karma yöntemiyle eşleşecek şekilde değiştirin.

---

### `PlainText`

Bu, `EHashingMethod` değeri `0` olarak tanımlanan, bir parolayı karmalamanın en basit ve en güvensiz yoludur. ASF, doğrudan orijinal girdiyle eşleşen bir karma üretecektir. Kullanımı en kolay yöntemdir ve tüm kurulumlarla %100 uyumludur; bu nedenle gizli bilgileri saklamanın varsayılan yoludur, ancak güvenli depolama açısından tamamen korumasızdır.

---

### `SCrypt`

Günümüz standartlarına göre güvenli kabul edilen **[SCrypt](https://en.wikipedia.org/wiki/Scrypt)** parola karma yöntemi, `EHashingMethod` değeri `1` olarak tanımlanmıştır. ASF; bayt dizisini üretmek için `8` blok, `8192` yineleme, `32` karma uzunluğu ve tuz (salt) olarak şifreleme anahtarını kullanan `SCrypt` uygulamasından yararlanacaktır. Elde edilen baytlar daha sonra bir **[Base64](https://en.wikipedia.org/wiki/Base64)** dizgisi olarak kodlanacaktır.

ASF, bu yöntem için tuzu (salt) `--cryptkey` **[komut satırı bağımsız değişkeni](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Command-Line-Arguments)** aracılığıyla belirlemenize izin verir; en üst düzey güvenlik için bunu kullanmalısınız. Bunu atlamayı seçerseniz ASF, uygulamaya sabit kodlanmış ve **herkesçe bilinen** kendi anahtarını kullanır; bu da karma işleminin daha az güvenli olacağı anlamına gelir.

Düzgün kullanıldığında (özel tuz, uzun parola) güvenli depolama için çok yüksek güvenlik sağlar.

---

### `Pbkdf2`

Günümüz standartlarına göre zayıf kabul edilen **[Pbkdf2](https://en.wikipedia.org/wiki/PBKDF2)** parola karma yöntemi, `EHashingMethod` değeri `2` olarak tanımlanmıştır. ASF; HMAC algoritması olarak `SHA-256` ile birlikte `10000` yineleme, `32` karma uzunluğu ve tuz olarak şifreleme anahtarını kullanan `Pbkdf2` uygulamasından yararlanacaktır. Elde edilen baytlar daha sonra bir **[Base64](https://en.wikipedia.org/wiki/Base64)** dizgisi olarak kodlanacaktır.

ASF, bu yöntem için tuzu (salt) `--cryptkey` **[komut satırı bağımsız değişkeni](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Command-Line-Arguments)** aracılığıyla belirlemenize izin verir; en üst düzey güvenlik için bunu kullanmalısınız. Bunu atlamayı seçerseniz ASF, uygulamaya sabit kodlanmış ve **herkesçe bilinen** kendi anahtarını kullanır; bu da karma işleminin daha az güvenli olacağı anlamına gelir.

---

## Karma (Hashing) önerileri

`IPCPassword` gibi bazı gizli bilgileri saklamak için bir karma yöntemi kullanmak isterseniz, kaba kuvvet (brute-force) girişimlerine karşı oldukça güçlü bir koruma sağladığından, özel tuz (salt) ile `SCrypt` kullanmanızı öneririz.

`Pbkdf2` yalnızca uyumluluk nedenleriyle sunulmaktadır; bunun başlıca sebebi, Steam platformundaki diğer senaryolar (ör. Aile Görünümü PIN'leri) için çalışan (ve ihtiyaç duyulan) bir uygulamasına zaten sahip olmamızdır. Hâlâ güvenli kabul edilmekle birlikte, alternatiflerine (ör. `SCrypt`) kıyasla zayıftır.