> _Kriptografi bir anonim ve güvenilmeyen aktörlerin olduğu bir ağda token'ların güvenli yönetimi için önemli bir araçtır. Bu teknoloji ağdaki tüm aktörlerin işlemlerinde mahremiyetlerini korumasına ve şeffaflık sağlanmasına izin verir. Kriptografi güvenilir bir şekilde tüm ağ aktörlerinin kimliklendirilmesi için kullanılırken, bir blokzincir ağında ki anlaşılmış protokolün tamamlayıcı bir parçasıdır._

Kriptografi üçüncü kişilerin var olduğu bir alanda güvenli iletişim kurulmasını hedefleyen uygulamalar ve çalışmalardır. Burada amaç bir bilgi sisteminin dinlenmeye, manipülasyona ve diğer saldırı türlerine karşı dayanıklı olacak şekilde yaratılmasıdır. Kriptografinin tarihi el yazması metinlere inerken, bilgisayar çağında önemli bir şekilde evrilmiştir. Kriptolojinin bir alt dalı olan Kriptografi genel anlamıyla bir bilgi parçasının (plaintext) anlaşılamaz bir metne dönüştüğü şifreleme süreci anlamına gelir. Şifrelenmiş metin bunu çözecek bir şifreleyici olmadığı sürece okunamaz.

Şifreler ilk şifreleme tekniklerindendir. Bu yöntemler şifrelenmiş bir düz metinin yerini alan şifrelerle (düz metin parçaları tek, ikili veya üçlü harf dizileriyle değiştirilir) veya aktarıcı şifrelerle (düz metinlerin yeniden düzenlenerek daha karmaşık hale gelmesi) uygulanır. Şifre çözme ise okunamaz olan şifreli metinin orjinal düz metine geri çevrilmesi sürecidir. Şifre çözücü bu anlamda hem onu yaratan hem de çözen bir algoritmalar grubudur. Bunlar şifreli mesajların yaratılmasını kolaylaştıracak, ancak kodu bilmiyorsanız bunların çevrilmesini çok zorlaştırmak için tasarlanmıştır.

Antik Mısır'da taşa işlenmiş şifreli bir metin tarihi olarak kriptografinin birçok farklı şekilde kullanıldığını göstermiştir. Şifrelemenin diğer türlerine Sasaniler'de, Antik Yunan'da, Roma İmparatorluğu'nda ve Hindistan gibi başka medeniyetlerde de rastlanmıştır. Birinci Dünya Savaşında enigma makinesinin (döner şifreleme makinesi) geliştirilmesi ve İkinci Dünya Savaşı'nda bilgisayarların ortaya çıkmasıyla, kriptografik uygulamalar ve yöntemlerde radikal bir şekilde değişmiştir. Bilgisayar algoritmaları doğru cevabı bulana kadar tüm olası kombinasyonları deniyordu, klasik şifreyiciler ise basitçe "kaba kuvvet saldırılarında" çözülüyordu, bu durum onları gereksiz kıldı. Bilgisayarlar sadece kod kırımı anlamına gelen kriptoanaliz imkanlarını arttırmamış, aynı zamanda şifrelemenin de daha karmaşık kılınmasını sağlamıştır. Günümüz kriptografik algoritmaları zaman ve para açısından kırılması mümkün olmayacak şekilde tasarlanmaktadır. Ancak buna benzer "bilgisayımsal zorluk tahminleri" bilgisayarların devamlı artan işlem güçleri nedeniyle sürekli olarak gözden geçirilmek zorundadır.

Bilgisayarlar yalnızca metinler için değil her türlü dijital bilgi için yeni şifreleme formları sağladı. Kuantum bilgisayarlarının gelişimiyle birçok araştırmacı kriptografik sorunlar ve kuantum fiziği arasında ki ilişki üzerine çalışmaya başladı. Bazı araştırmacılar ve mühendisler tarafından kuantum-sonrası kriptografisi geliştirilmeye başlamış. Kuantum bilgisayımının, yeni algoritmaların tasarlanmasıyla, nasıl etkileri olacağı üzerinde de durulmaktadır. Bilgi çağında kriptografinin kullanılması birçok yasal soruyuda beraberinde getirmektedir. Bazı devletler kriptografi kullanımını sınırlandırıp, yasakalerken, bazı örneklerde bunları bir silah olarak nitelendirilmiştir.  Bazı yargı kararları, devlet yetkililerini, soruşturmalarla alakalı dosyalar için şifreleme anahtarlarının ifşa edilmesine izin verilmesi için yetkilendirmiştir. Buna ek olarak, kriptografi dijital çağda insan hakları tartışmaları içinde ilginç bir faktör sayılabilir. Makine çağında mahremeyetin nasıl garanti edilebileceği tartışması daha geniş bir halk kitlesi tarafından tartışılmaya başlanmış olup, gelecek yıllarda daha baskın bir konu haline gelebilir. Bu noktada önemli olan soru, iletişim mahremiyetinin bir anayasal hak olup olmadığı, öyleyse nasıl olduğu, veya birinin hane dokunulmazlığı hakkının şifrelenmiş iletişim ve veri izlerinide kapsayıp kapsamadığı olacaktır. (Bunlar için bakınız: Bölüm 3 - Mahremiyet Token'ları)

Şifrelenmiş elektronik iletişimin ilk girişimleri gizlilik sağlama ve hükümet kurumlarının iletişim teknolojilerini korumak üzerine odaklanmış olup sonradan genişlemiştir. Geride kalan son on yıllarda, şifreleme teknolojileri e-ticaret, dijital ödemeler, dijital hakların yönetimi, şifre yönetimi, mesaj bütünlüğü kontrolü, kimlik doğrulama, dijital imza, etkileşimli kanıtlar ve güvenli bilgisayım gibi birçok farklı alana uygulanmıştır. Bu açıda blokzincir ağları ve diğer dağıtık defterlerde kriptografi tanımlama, onaylama ve güvenlik amaçlı olarak protokol düzeyinde kullanılmıştır. Kamusal blokzincir ağlarında ve diğer Web3.0 teknolojilerinde blok yapımında kullanılan üç önemli kriptografi türü vardır; (i) hash fonksiyonları, (ii) simetrik kriptografi, ve (iii) asimetrik kriptografi (açık-anahtar kriptografisi).

**<span style="text-decoration:underline;">Hash(Özet) Fonksiyonları</span>** keyfi boyuttaki (mesaj) veriyi belli bir boyuta sahip verilere (hash değeri veya hash) dönüştüren matematiksel bir algoritmadır. Hash'ten orjinal veriyi (mesajı) yeniden yaratmanın tek yolu tüm mümkün ihtimalleri deneyerek geçerli eşleşmeler yaratmaktır. Bu mümkün olsada, oldukça zaman isteyen ve pahalı olan bir iştir bu yüzden buna tek yönlü çalışma adı verilir. Hash fonksiyonları transfer edilen verinin bütünlüğünün ve mahremiyetinin sağlanmasında kullanılabilir. Bunun için seçilmiş uygulamalar dijital imzalar, doğrulama servisler, parmakizi, kopyaların tespiti, dosyaların eşsiz olarak kimliklendirilmesi, veya veri yolsuzluğunu tespit edecek sağlama yöntemlerinin yaratılmasıdır. Bunların dayanıklı olabilmesi için kriptografik hash fonksiyonlarının belli değerlere sahip olacak şekilde dizayn edilmesi gerecek gerekir: (i) bilgisayımı kolay olmalı, (ii) deterministik, yani aynı mesajın aynı hash ile sonuçlanması gerekir, (iii) saf kaba kuvvet ile yapılan hash değerinin zaman alıcı ve pahalı olması gerekir, (iv) orjinal ilave değerinde yapılan küçük değişikliklerin hash'in değerini değiştirmesi gerekir. Bunlara ilaveten (v) aynı hash değerine (çıktı) sahip iki farklı mesajın (girdi) bulunmaması gerekir.

**<span style="text-decoration:underline;">Simetrik Sistemler</span>**: açık anahtar kriptografisinin ortaya çıkmasından evvel, iki tarafta tek bir şifreleme anahtarına dayanmış olup gizli toplantılar, mühürlü zarflar veya güvenilir kuryeler gibi kriptografik olmayan yöntemlerle değişim yapmıştır. Biriyle özel iletişim kurmak istediğiniz zaman, o kişiyle fiziksel olarak görüşüp, gizli bir anahtar üzerine anlaşmanız gerekmiştir. Modern iletişimde, koordinasyona ihtiyaç duyulan ve birçok güvenilmez aktörün bulunduğu bir ağda (İnternet) bu tip yöntemler uygun değildir. Bundan dolayı simetrik şifreleme açık ağlardaki iletişimde kullanılmamaktadır. Ancak bu yöntem asimetrik şifrelemeden daha hızlı ve etkilidir. Çok miktarda verinin şifrelenmesinde, belli ödeme uygulamalarında, ve rastgele sayı geliştirmede kullanılmaktadır.

**<span style="text-decoration:underline;">Asimetrik Sistemler</span>**:, aynı zamanda açık-anahatarlı kriptografi olarakta bilinirler. Koordinasyon problemibi iki anahtar kullanarak çözerler. Bunlar açık ve özel anahtarlardır. Özel anahtar yalnızca sahibince bilinir ve gizli tutulması gerekir, açık anahtar ise herkese verilebilir. Açık anahtar ağda yayımlanabilir bu da ağı kullanan herkesin şifrelenmiş mesajı "anahtar sahibine" göndermesine izin verir. Bu şifrelenmiş mesaj yalnızca alıcının özel anahtarıyla çözülebilir. Göndericiler mesajlarını özel anahtarlarıyla kombine ederek dijitial imza ile oluşturabilirler. Bu noktada herkes var olan açık anahtar yardımıyla imzanın geçerli olup olmadığını doğrulayabilir. Anahtarların nasıl yaratıldığı hangi kriptografik algoritmaların kullanıldığına bağlıdır. Asimetrik sistem örnekleri, Bitcoin'de de kullanılan, RSA (Rivest-Shamir-Adleman) and ECC (Elliptic-Curve Cryptography)'yide içerir. Asimetrik kriptografinin kullanımı, İnternet gibi, güvenilmez ağlarda iletişim güvenliğini ölçülebilir oranda arttıtırır.[^1] Takip eden bölümlerde kriptografinin Bitcoin ve benzer blokzincir ağlarında nasıl kullanıldığına odaklanılacaktır.

Bitcoin Ağı temel olarak ağda dolaşan verinin bütünlüğünü koruyan açık anahtarlı kriptografi temelli dijital imzayla kombine edilmiş hash'ler kullanmaktadır. Buna ek olarak hash'ler anlaşma protokolünü oluşturan "Çalışma Kanıtı" (Proof-of-Work) yaratımında da görev alır. Bitcoin daha belirleyici bir şekilde elliptic-eğri kriptografisi denilen bir açık anahtar kriptografisi kullanır. Lütfen unutmayınız ki alternatif blokzincir ağları ve diğer dağıtık defter sistemleri aşağıda ifade edilen alternatif kriptografik araçlar kullanabilir. Örneğin, bazı blokzincir ağları mahremiyet koruyucu “[Zcash](https://z.cash/)” (sıfır bilgi kanıtları) [^2] ve “[Monero](https://getmonero.org/)” (ring imzalar) [^3] kullanır. Günümüzde Bitcoin topluluğunun kendiside daha fazla mahremiyet korumak adına daha ölçümlenebilir "Mimblewimble" gibi alternatif kriptografik imza şemaları aramaktadır. (Bölüm 3: Mahremiyet Token'larına bakınız.)

***
![Symmetric Cryptography vs. Assymmetric Cryptography](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/06_Symmetric_Assymmetric_Cryptography.png)
***

## Açık Anahtar Kriptografisi

Bitcoin ağı açık anahtar kriptografisini kriptografik anahtar setine (bir açık bir de özel anahtar) sahip kullanıcıların kimlikleri için güvenli dijital referenslar yaratılması için kullanır. Güvenli dijital referanslar kimin kim olduğu ve kimin neye sahip olduğuyla alakalıdır ve P2P işlemlerinin temelidir. İşlemlerle kombine edilmiş olarak, bu anahtarlar birinin token'lara sahip olduğunu kanıtlayan ve onları kontrol etmesini sağlayan cüzdan yazılımına izin veren dijital imzalar yaratabilir. Nasıl bir çek el ile imzalanıyorsa, ve şifreler İnternet bankcılığında kimlik doğrulamada kullanılıyor ise, açık anahtar kriptografisis de Bitcoin işlemlerinin kimliklendirilmesinde ve imzalanmasında kullanılır.

Açık anahtar özel anahtarın matematiksel olarak geliştirilmiş versiyonudur. Açık anahtarın özel anahtardan bilgisayımı oldukça kolayken, tersi ancak saf kaba kuvvetle mümkündür. Anahtarın tahmini mümkündür ancak sınırlıyıcı bir şekilde pahalıdır. Çözülmesi dünyanın en güçlü süperbilgisayarı tarafından dahi trilyonlarca yıl sürebilir, bu da bunu pratik olarak imkansız kılar. Bu da birinin açık anahtarının herkes tarafından bilinmesine rağmen kimsenin şahsi anahtarına erişiemeyeceği anlamına gelir. Açık anahtar ile şifrelenmiş bir mesaj özel anahtar sahipleri adına güvenli bir şekilde dolaşabilir ve sadece bu özel anahtarın sahibi bu mesajı çözebilir. Bu yöntemde yine diğer türlü çalışır. Özel anahtarlı her mesaj var olan açık anahtar tarafından doğrulanabilir.

Açık anahtarın analog bir örneği olarak asma kilit gösterilebilir. Eğer Bob Alice'e bir mesaj göndermek istiyorsa ancak bunun biri tarafından ele geçirilmesinden ve okunmasından korkuyorsa, Alice'e kendi asma kilidini (kilitlenmeden) göndermesini ve bu kilit için anahtarını tutmasını söyler. Bob artık mektubunu bu küçük kutuya koyabilir, Alice'ten kendisine basitçe iterek kapatarak ve onu asma kilitle kilitleyerek göndermesini isteyebilir. Mektup artık izni olmayan kimse tarafından açılmadan dünyanın her yerine yollanabilir. Yalnızca asma kilidin anahtarı olan Alice bu mektubu açabilir. Tabi ki birileri bu kutuyu anahtar kullanmadan, saf kaba kuvvetle kırmaya çalışabilir. Bu mümkün olsa da bunun zorluğu kutunun sağlamlığı ve kilidin kuvvetiyle doğru orantılı olacaktır. Benzer koşutlar modern kriptografi için de uygulanabilir.

## Güvenli Algoritmalar

Açık anahtar kriptografisiyle ilgili önemli sorular bilgisayımsal zorluk tahminlerine yöneliktir. Bu soru, birinin açık anahtardan özel anahtarın üretilmesiyle karşılaştırıldığında nasıl özel ve açık anahtar arasında ki bilgisayımsal çabayı genişletebileceğidir. Sonucu tahmin ederek şifreyi kırmanın ne kadar zor olduğu ve özel anahtarı tahmin etmenin ne kadar ve hangi maliyetle olacağıdır. Özel anahtar bir rakam tarafından temsil edilir, bu da rakam ne kadar büyükse bunun onu bilmeyen biri tarafından (rastgele) rakam tahminleriyle bilinmesinin o kadar zor olacağını ifade eder. Rastgele bir numaranın tahmini birkaç on yıl sürüyorsa, bu numaranın güvenli olduğu kabul edilir. Ancak her kriptografik algoritma kaba kuvvet saldırıları için oldukça zayıftır, bu da birinin özel anahtarının tüm olası kombinasyonlarla çözülmesi anlamına gelir. Bilgisayarlar hızlandıkça ve daha etkili hale geldikçe, daha karmaşık algoritmalar ortaya çıkmalıdır. Bu da daha büyük numaraların veya daha dayanıklı algoritmaların kullanılmasıyla mümkündür.

Ancak emin olabilirsiniz ki rakamları tahmin etmek zordur. Dayanıklı bir özel anahtar en az (i) rastgele oluşturulmuş bir numara olmalıdır. (ii) Çok büyük bir numara olmalıdır. (iii) Anahtarların oluşturulması için güvenli algoritmalar kullanılmalıdır. Gelişegüzellik önemlidir çünkü başka hiç kimsenin veya makinenin aynı anahtarı kullanmasını istemeyiz ve insanlar gelişegüzellik yaratmak konusunda kötüdür. Büyük anahtar boyutları gelişigüzelliğin daha çok dağıtılmasına yardımcı olur ve kaba kuvvetle çözülmesi daha zordur ancak bilgisayımı sürece daha yavaştır. Karmaşıklıkları nedeniyle güvenli algoritmaların bilimsel olarak kanıtlanması ve güvenlik açıkları için stres testine sokulması gerekir. Biri kendi algoritmasını icat etmekten uzak durmalıdır. Bu mesele IOTA ağının, Curl isimli, kendi hash fonksiyonunu uygulamasına karar vermesi üzerine görülmüştür. IOTA, alternatif uzlaşma mekanızması ve kriptografiye sahip olan Bitcoin'in ölçülebilirlik problemine çözüm olduğunu iddia eden, blokzincire çözüm olarak gösterilen alternatif bir dağıtık defterdir. Kendi yaptıkları Curl fonksiyonu sonradan "çarpışmaya dayanıklı" (non-collision resistant) olduğu ortaya çıkmıştır.[^4]<sup> </sup> Bitcoin'in ortaya çıkmasından beri bu ağda kullanılan kriptografik algoritmalar veri kurcalamalarına karşı dayanmıştır.

Kriptografi olmadan bir ağda ki birbirini tanımayan ve güvenmeyen oyuncuların arasında dağıtık fikir birliği olamaz. Bilgisayarlar daha güçlendikçe ve numaraları daha hızlı tahmin ettikçe, kullanılan algoritmaların mevcut güvenliği sağlayabilmesi için zaman kazanması ve teknolojik standartlarını hızlıca geliştirmesi gerekmektedir. Birçok araştırmacı ve geliştirici süper bilgisayarların, özellikle de kuantum bilgisayarlarının, geleneksel şifreleme algoritmalarını çoğunu kaba kuvvetle kırabileceğini düşünüyor. Bu tamamen doğru değildir ve daha çok kriptografik algoritmaya bağlıdır. Kuantum bilgisayarları hash'leri kırmak konusunda önemli derecede daha başarılı değildir. Eliptik eğriler (elliptic curves) ve esas faktörizasyon (prime factorization) konusunda daha güçlüdür. Cevaplar karmaşıktır ve henüz tamamen çözülememiştir. Kuantum-bilgiyasara-dayanıklı kriptografik algoritmalar önemli bir araştırma alanıdır. Bu konuda daha fazla detay için ünite sonundaki kaynaklara bakınız.

## Hash'leme

Hash'leme büyük miktarda verinin tahmin edilmesi zor kısa numaralara dönüştürülme yöntemidir. Biri metin ve resimleri, bit dizisinde değişik uzunlukları temsil eden, belli bir uzunluğa sahip hash formunda bit cümlelere çevirebilir. Bu fonksiyonlar veri birliğini garanti altına alır. Bitcoin ağı SHA-256 gibi Güvenli Hash Algoritmaları (SHA) kullanır. Hash'lerin en önemli avantajı girişi yapılan veride tek bit'lik bir değişim bile olursa, çıktısı da ciddi ölçüde değişir. Bu da büyük metin dosyalarında ufak değişikliklerin kolayca tespit edilmesini sağlar. Aşağıda görebileceğiniz gibi [^5] tek bir sembol değiştiği zaman tamamen farklı bir hash yaratılır. Bu "çığ etkisi" üzerine kuruludur ve veri birliğinin sağlanması için yararlıdır. Hash'in hashlenmesinden de tamamen farklı sonuçlar elde edilir.

* Cümlenin Hash'i “How to buy Bitcoin?”: (Bitcoin nasıl kullanılır?) 156aedcfab1d49f73abddd89faf78d9930e4b523ab804026310c973bfa707d37

* Cümlenin Hash'i “How to buy Bitcoin”: (Bitcoin nasıl kullanılır) 4314d903f04e90e4a5057685243c903fbcfa4f8ec75ec797e1780ed5c891b1bf

* Hash'in Hashlenmesinin ürettiği: 4c9622e1148ff0b855de50e62999d194039eb2faa9e715cc9d9ef604015aa1fe

Çığ etkisi matematiksel fonksiyonun bir davranışının, girdideki ufak bir değişimde dahi büyük bir şekilde hash değerinin değişmesine yol açar. Bu da birinin birkaç yüz sayfalık dosyaya ekleyeceği tek bir kelimenin, veya bir virgülün dahi, dosyanın hash'ini değiştireceği anlamına gelir. Bir belgenin hash değeri, belgenin kriptografik ikizi olarak çalışabilir, bundan dolayı ona "dijital parmak izi" denir. Bunun sonucu olarak, birinin göndericinin özel anahtarıyla tüm dosyayı şifrelemesine gerek yoktur. Çünkü bu oldukça zaman, bant genişliği ve para gerektirir. Bunun yerine belgenin hash değeri bilgisayılabilir.

Bitcoin ağında ki hash'leme bu süreçle gelişir: (i) cüzdan adresinin kodlanması; (ii) cüzdanlar arası işlemlerin kodlanması; (iii) anlaşma mekanizması için cüzdan hesabı dengesinin onaylanması ve doğrulanması, (iv) Proof-of-Work (işlem kanıtı).

## Cüzdanlar ve Dijital İmzalar

Bir blokzincir cüzdanı sizin özel, açık anahtarlarınızı, blokzincir adresinizi içeren ve blokzincir ağlarıyla iletişim kuran bir yazılım parçasıdır. Bu cüzdan yazılımı bilgisayar veya cep telefonunda çalıştırılabilir ([ “Bitcoin Core](https://bitcoin.org/de/download),”[ “Electrum](https://electrum.org/#home)” bunlara verilecek örneklerdir) veya bu iş için kullanılan hardware aygıtlar ([ “Trezor](https://trezor.io),”[ “Ledger](https://www.ledger.com)” gibi) olabilir. Cüzdan yazılımı kullanıcının kimlik doğrulama yapmasıan ve token'larını yönetmesine izin verir. Bir cüzdan yazılımıyla token gönderebilir ve size gönderilen token'ların gelip gelmediğini denetleyebilirsiniz. Her Bitcoin token'ı gönderdiğinizde, cüzdanınızı özel anahtarınızla işleminizi imzalamak için kullanmalısınız. Daha sonrasında kişisel token dengeniz, P2P ağı bilgisayarları arasında dağıtılmış olan, tüm defter kopyalarınız ile uygun hale getirilir.

İlk açıldığında, bir Bitcoin cüzdanı özel ve açık anahtardan oluşan bir anahtar ikilisi yaratır. İlk olarak özel anahtar rastgele geliştirilmiş olan 256-bitlik bir tam sayıdır. Açık anahtar daha sonra elliptic-anahtar kriptografisi kullanılarak matematiksel olarak derlenir. İkinci adımda, açık anahtarın yaratımından farklı bir kriptografik fonksiyon kullanılarak ve sağlama toplamları ile önekler gibi metaveriler eklenerek, ve açık anahtar kullanılarak bir blokzincir adresi yaratılır. Adres yaratmak için değişik bir kriptografi fonksyionu türü kullanmak daha fazla güvenlik seviyesi sağlar. Güvenliğin ilk katmanı olan elliptik-anahtar kriptografisi kırılırsa, açık anahtara sahip biri özel anahtarı kırabilir. Bu önemlidir çünkü eğer kuantum bilgisayarları mümkün olursa ellipik-anahtar kriptografisi kırılmaya müsaittir. Adresin yaratılmasında kullanılan ikinci aşama olan hash sırasında ise kuantum bilgisayarın kaba kuvvet saldırılarına karşı zayıflık yoktur. Bu da demek oluyor ki eğer birinin blokzincir adresi varsa ve elliptik anahtar kriptografisini kırdıysa, bu kişinin hala ikinci aşama olan açık anahtar adresinin yaratılmasına dayalı olan güvenlik katmanını geçmesi gerekir. Bu bisikletinizi iki farklı güvenlik mekanizmasına sahip (anahtar veya numaralı kilit) kilitlerle iki kez kitlemeye benzer. Bu da sokakta bisikletinizi kilitlediğinizde size ek güvenlik katmanı sağlar. Bunun sonucu olarak adres açık anahtarın bir dijital parmak izi olarak çalışır ancak kişinin açık anahtarıyla ilgili hiç bir bilgi vermez. (eğer ilk işlemi gerçekleştirmemişse). Blokzincir adreslerinin, birinin size email göndermek istediğinde email adreslerinin ki gibi veya geleneksel finansal işlemlerde banka hesaplarında olduğu gibi, benzer fonksiyonları vardır.

Bitcoin ve benzer blokzincir ağlarında ki dijital imzalar cüzdan yazılımı kullanarak çalışır. Islak imzaya benzer bir şekilde, dijital imzada sizin kim olduğunuzu onaylamak için kullanılır. Düzgün kullanıldığında ıslak imzalardan dahi taklidi çok daha zordur. Dijital imzalar, çoğunlukla finansal işlemlerde, yazılım lisanslarında veya sözleşme yönetim yazılımlarında olmak üzere on yıllardır kullanılmaktadır. Blokzincir ağlarında dijital imzalar doğrulama (token göndericisinin kanıtlanması) ve işlemin bütünlüğünün sağlanması (gönderilen tokenların miktarı) için kullanılır. Özel anahtar token işlemlerinin imzalanması için kullanılır. Açık anahtar ise ağda ki nodların imzayı onaylaması için kullanılır. Bu şekilde bir cüzdan başka birisiyle karıştırılamaz. Buna aynı zamanda "reddedilemezlik" denir. Pratik olarak, bu başka birinin özel anahtarınıza sahip olmadan sizin cüzdanınızı kontrol edemeyeceği anlamına gelir.

***
![Generation of keys and adresses](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/04_GenerationKeysAdresses_alt.png)
***

## Cüzdan Türleri ve Anahtar Yönetimi

Özel anahtarınız her zaman gizli tutulmalı ve bu kişilerin token'larınıza ulaşmasını istemediğiniz sürece kimseyle paylaşılmamalıdır. İki adımlı özel anahtar ve açık anahtar adresinden açık anahtar üretilme sürecinde birinin yalnızca özel anahtara sahip olması gerekir. Bunun dışında her şeyözel anahtar ve ağda kullanılan kriptografik algoritmadan derlenebilir. Eğer cüzdanınıza olan erişiminizi kaybederseniz, tohum ifadesinin desteği [^6] veya özel anahtarını olmadan token'lara erişiminizi kaybedersiniz.  Ağda token'larınız var olmaya devam etsede onlara erişemezsiniz.

Yaygın inanıştan farklı olarak, bir blokzincir cüzdanu herhangi bir token'ı saklamaz. Yalnızca blokzincir adresine bağlı açık ve özel anahtar çiftine sahiptir. Aynı zamanda cüzdanın açık anahtarlarının içinde bulunduğu işlemlerin ve başka verileri de saklar. Bu anlamda cüzdan kelimesi yanıltıcıdır. "Anahtar zinciri" kelimesi daha doğru olabilir. Bu güvenli bir anahtar deposu ve blokzincir ağıyla iletişim kurna aracı olarak isimlendirilebilir. Bir blokzincir cüzdanı bu açıdan ev sahibi anahtarları içeren bir anahtar zincirine benzetilebilir. Eğer evinizin anahtarlarını kaybederseniz, anahtar yine sizindir ancak anahtarınızı bulamadığınız sürece içeriye giremezsiniz. Tabi komşunuza, arkadaşınıza veya bir aile üyesine verdiğiniz yedek bir anahtarınız varsa veya kapınızı açacak bir çilingir bulursanız... Kilidinizin kırılması, özel anahtarınızı kıran bir kaba kuvvet saldırısına benzetilebilir. İki farklı çeşit cüzdan vardır, bunlar takip altında olan ve olmayan cüzdanlardır.

**<span style="text-decoration:underline;">Kullanıcı Kontrollü Cüzdanlar</span>** birinin kendi token’larını kontrol etmesini sağlar. Özel anahtarlar doğrudan kullanıcıların giriş yaptığı cihazlardan giriş yaparak kullanıcıların ve işlemlerinin gözetim ve sorumluluğu konusunda tek yetkilidir. Ancak kullanıcı kontrollü cüzdanlarda anahtarlarını kaybetmeleri durumunda, kişiler aynı zamanda tek başarısızlık noktası da olabilirler.

**<span style="text-decoration:underline;">Ağırlanan Cüzdanlar</span>**, çevrimiçi değişim servisleri tarafından sunulan, gözetim sistemleridir. Burda servis sağlayıcı birinin cüzdanını kendi server’ında yönetebilir. Birçok örnekte, birinin cüzdanıyla ilgili özel anahtarlarda bu aracılar tarafından yönetilir. Cüzdan yazılımı kişinin özel anahtarını üçüncü kişilerin kullanıcı yerine işlemlerini sunabilmesi için taklit eder. Birçok kişi token’larını çevrimiçi değişim platformlarında tutmayı ve bazı önemli yönetim sorumluluklarını güvenilir kurumlara vermeye tercih eder. Günümüz bankalarına benzer bir şekilde bu token değişim servisleri birinin birikiminin gözetmeni olarak çalışır. (Daha fazlası için Bölüm 3 – Token Değişimlerine bakın.)

Özel anahtarınızı kaybetmeniz durumunda daha otonom bir çözüm “sosyal anahtar kurtarımı çözümleridir”. Burada güvendiğiniz birkaç arkadaşınızı, aile üyenizi veya kurumları kimliğinizi doğrulamak ve çoklu imza yöntemiyle anahtarlarınızı geri almanızı sağlayabilirsiniz. Böyle bir kurulumla anahtarınızı kaybetmeniz durumunda beş kişiyle iletişime geçebilirsiniz. Özel anahtarınızı geri alabilmeniz için bu beş kişiden üçünün kendi özel anahtarlarıyla işlemi onaylaması beklenir. Bu şekilde kendinizi bir başarısızlık noktasına koymadan güvendiğiniz kişileri ayarlayabilirsiniz. Ancak eğer bu kişiler birbirini tanıyorsa size karşı hile yapabilir veya yapması için rüşvet verilebilir. İnsanların üçüncü taraflar olmadan cüzdandan cüzdana token gönderebileceği ve alabileceği tam bir P2P token ekonomisinin kurulması için, kişinin token’ları üzerinde egemen olduğu, yüksek seviyede güvenlik ve kullanılabilirliğe sahip daha iyi cüzdan yönetim çözümlerine ihtiyacımız vardır. Anahtar kurtarımı için daha az karmaşık bir çözüm, Google Drive gibi bir bulut servisinde otomatik bir yedekleme kurulmasıdır. Bu geçerli sebeplerden ötürü önerilir olmasa da “[Coinbase](https://www.coinbase.com/)” gibi bazı token değişim platformlarında trend haline gelmiştir.

Bu kitap yazıldığında birçok cüzdan yalnızca tek bir token’ın, bazı örneklerde kısıtlı sayıda token’ın, yönetilmesine izin veriyordu. Bu durum değişik dağıtık defter sistemlerinin genellikle birlikte çalışamamasından kaynaklanır. Birçok token sistemi, defterine türüne göre değişen ve bireysel cüzdan geliştirilmesine ihtiyaç duyulan, değişik teknik özelliklere sahiptir. Birlikte çalışabilen cüzdanların geliştirilmesi oldukça zaman alır ve de pahalıdır. Çoklu-defter uygunluğu cüzdan yazılımını da kabartır. Bir cüzdan tasarımıyla ilgili esas şey cüzdanın (altta yatan dağıtık defter sistemiyle birleşik olarak) ortak imzalı işlemlere izin verip vermediğidir. Ethereum gibi birçok blokzincir ağı yerli çoklu imza işlemlerine izin vermez. Ethereum örneğinde bu sorunu, bazı güvenlik kaygılarına sahip, akıllı kontratla çözmeniz gerekir.   

Halka imzaları, kolektif imzalar ve “Shamir’s Secret Sharing” ”[^7] gibi örnekler blokzincir ağlarının ve desteklenen cüzdan yazılımının ortak imzalı işlemlere izin vermesi için kullanılan alternatif kriptografik algoritmalardır. Ortak imzalar token’larınızın üzerinde ki gözetimi başkasına (bankaya veya değişim sistemine yönetmesi için) devretmek, varlıkların kolektif yönetimi için (aynı varlığın veya DAO (Merkeziyetsiz Otonom Organizasyon gibi kolektif yönetimlerde) veya anahtar kurtarımı için kullanılan özelliklerdir. Bu kitabın bölüm 3 ve 4’ü, cüzdanların rollerinin daha somut olduğu, token yönetimi ve kullanımı konusuna derin bir dalış yapacaktır.

***
![DigitalSignatures BlockchainWallets](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/03_DigitalSignatures_BlockchainWallets.png)
***

## Token Göndermek

Eğer Alice Bob’a Bitcoin token’ları göndermek istiyorsa, kimliğini doğrulayan bir cüzdan yazılımı kullanacaktır. Göndereceği miktarı belirtecek ve Bob’un adresini yazacaktır. Cüzdan yazılımı bu işlemi ağdaki diğer tüm bilgisayarlara yayınlayacaktır. Ağdaki her bilgisayar artık işlemin geçerli olup olmadığını ağın kurallarına göre kontrol edebilir. Bu adımlar şu şekilde yürür:

* Alice kendi özel anahtarını yöneten bir cüzdan yazılımı kullanır. Standart matematiksel işlemler kullanılarak, cüzdan yazılımı her zaman kendisinin açık anahtarını ve özel anahtarıyla da adresini yaratabilir.

* Eğer Alice token’ları Bob’a göndermek isterse, cüzdan yazılımı gerekli tüm detayları ve kendisinin açık anahtarını içeren bir işlem yaratır. Alice Bob’un adresini ve göndereceği token miktarını belirtmelidir. * Alice bunun ardından bu işlem için hash’ten (cüzdan yazılımı tarafından üretilen) bir dijital imza yaratır.

* Ağın geri kalanına adresin ve tabi ki token’ların, kendisine ait olduğunu kanıtlamak için Alice bu hash’i kendi özel anahtarıyla imzalar (bu da otomatik olarak cüzdan yazılımı tarafından yapılır).
* Alice şimdi bu işlemi ağdaki tüm bilgisayarlara duyurmuştur. Hem düz metin işlemini hem de imzalanmış hash’ı (cüzdan yazılımı tarafından otomatik yapılmıştır) göndermiştir.

* Artık ağda işlemi alan herhangi bir bilgisayar bunun geçerliliğini doğrulayabilir. Alice’in açık anahtarıyla imzalanmış hash’in gerçekten ona ait olup olmadığını doğrulamak için matematiksel doğrulama yapılır. Kendisinin okunabilir işlemi üzerinde hash’leme işlemleri yapılabilir ve aynı hash değerini alması sağlanabilir. Aynı zamanda Alice’in açık anahtarını gerçekten hash’in onun tarafından imzalanıp imzalanmadığını doğrulamak için kullanabilirler.

* Tüm bu detayları, ağda ki tüm aktörlerin anlaşmasıyla, onayladıktan sonra bu doğrulanmış işlemler bir blokta saklanır ve hash’lenir. Bu blok, eğer ağda ki diğer bilgisayarlar hash numarasından blokun halen geçerli olduğunu onaylarsa, güncellenmiş defterin bir parçası olur. Bu yeni işlem bloklarının üretimi süreci bir anlaşma mekanizması olan Proof-of-Work mekanizmasına dâhildir. (Proof-of-Work için bir sonra ki bölümü okuyun).

* Tüm ağ nodları defterlerini üretilen bu yeni bloğa göre düzeltir. Yani artık Bob Alice’in gönderdiği kaynağa sahiptir. Bu işlem Bitcoin ağının evrensel durumunun bir parçası haline gelmiştir ve kurcalamaya karşı dayanıklıdır. Defterde ki bilgi değiştirilebilir ancak imkânsız derecede yüksek bir maliyetle. (ne kadara mal olacağını görmek için bir sonra ki bölümü okuyun.)

#### 

### Bölüm Özeti

> Kriptografi üçüncü şahısların varlığında bir güvenli iletişim yöntemi ve çalışmasıdır. Amacı dinlenmeye, manipülasyona ve diğer çeşit saldırılara dayanıklı bilgi sistemleri yaratılmasıdır.

> Blokzincir ağlarında kriptografi işlemlerin şeffaflığına izin verirken, ağda ki tüm aktörlerin mahremini de sağlamaktadır.

> Açık anahtar kriptografisi birinin kimliğini kanıtlaması için kullanılan kriptografik anahtar takımıdır. Bu takım, bizim dijital imzamızı oluşturan işlem birleşimlerinden oluşan, özel ve açık anahtardan oluşur. Bu dijital imza token’lar üzerinde ki sahipliğimizi kanıtlar ve onları “cüzdan” isimli bir yazılımla kontrol etmemizi sağlar.

> Islak imzaya benzer bir şekilde, bir dijital imza sizin söylediğiniz kişi olduğunuzu kanıtlamak için kullanılır. Bitcoin ve diğer blokzincirlerde, dijital imzalar, blokzincirdeki token’larını yöneten belli cüzdan adreslerini belirten matematiksel fonksiyonlardır.

> Bir hash fonksiyonu, bir dizi, metin dosyası, resim dosyası gibi, herhangi bir girdiyi alıp, onu belli bir boyuta sahip bir dizi çıktısına sahip hash denilen bir çıktıya çeviren matematiksel bir algoritmadır. Bu tek yönlü bir fonksiyondur yani giren orijinal veriyi (mesajı) görmek için tüm olası hash ihtimallerinin tutana kadar denenmesi gerekir. Bu mümkün olsa da, oldukça zaman alır ve de pahalıdır.

### Bölüm Kaynakçası ve İleri Okumalar

* Alonso, Kurt M.: “Zero to Monero: First Edition a technical guide to a private digital currency; for beginners, amateurs, and experts”, June 26, 2018 (v1.0.0): https://www.getmonero.org/library/Zero-to-Monero-1-0-0.pdf

* Antonopoulos, Andreas M.: “Mastering Bitcoin: Programming the Open Blockchain”, O’Reilly, 2017

* Becket, B.: “Introduction to Cryptology”, Blackwell Scientific Publications, 1988

* Ben-Sasson, Eli;Chiesa, Alessandro; Garman, Christina; Green, Matthew; Miers, Ian; Tromer, Eran; Virza, Madars: „Zerocash: Decentralized Anonymous Payments from Bitcoin“ May 18, 2014 (extended version): http://zerocash-project.org/media/pdf/zerocash-extended-20140518.pdf

* Ben-Sasson, Eli; Chiesa, Alessandro; Tromer, Eran; Virza, Madars: “Succinct Non-Interactive Zero Knowledge for a von Neumann Architecture”, February 5, 2019 (updated version): https://eprint.iacr.org/2013/879.pdf

* Boyle, David: “The Little Money Book”, Alastair Sawday Publishing, 2003

* Buterin, Vitalik: “Bitcoin Is Not Quantum-Safe, And How We Can Fix It When Needed”: https://bitcoinmagazine.com/articles/bitcoin-is-not-quantum-safe-and-how-we-can-fix-1375242150/

* Buterin, Vitalik: “Privacy on the Blockchain”, January 2016: https://blog.ethereum.org/2016/01/15/privacy-on-the-blockchain/

* Castryck, Wouter: “ELLIPTIC CURVES ARE QUANTUM DEAD, LONG LIVE ELLIPTIC CURVES”, n COSIC Cryptography Blog, 31/05/2017: https://www.esat.kuleuven.be/cosic/elliptic-curves-are-quantum-dead-long-live-elliptic-curves/

* Esslinger, Bernhard: “The CrypTool Script: Cryptography, Mathematics, and More”, 10th edition, distributed with CrypTool version 1.4.30: [https://Web.archive.org/Web/20110722183013/http://www.cryptool.org/download/CrypToolScript-en.pdf](https://web.archive.org/web/20110722183013/http:/www.cryptool.org/download/CrypToolScript-en.pdf)

* Flannery, Sarah; Flannery, David: “In Code: A Mathematical Journey”, Workman Publishing Company, 2001

* Goldreich, Oded: “Foundations of Cryptography” Cambridge University Press, 2001

* Ito, Joi: “Our response to „A Cryptocurrency Without a Blockchain Has Been Built to Outperform Bitcoin“, Dec. 20, 2017: https://www.media.mit.edu/posts/iota-response/

* Katz, Jonathan; Lindell, Yehuda: “Introduction to Modern Cryptography”, Chapman & Hall/CRC, Cryptography and Network Security Series, 2nd Edition, 2014

* Nakamoto, Satoshi: “Bitcoin: A Peer-to-Peer Electronic Cash System”, 2008: https://bitcoin.org/bitcoin.pdf

* Narula, Neha: “Cryptographic vulnerabilities in IOTA”, September 7, 2017[ https://medium.com/@neha/cryptographic-vulnerabilities-in-iota-9a6a9ddc4367](https://medium.com/%2540neha/cryptographic-vulnerabilities-in-iota-9a6a9ddc4367)

* Narula, Neha:“IOTA Vulnerability Report: Cryptanalysis of the Curl Hash Function Enabling Practical Signature Forgery Attacks on the IOTA Cryptocurrency”, 7 September, 2017: https://github.com/mit-dci/tangled-curl/blob/master/vuln-iota.md

* N.N.: “Bitcoin”, Github repository: https://github.com/bitcoin

* N.N.: “Bitcoin Core”, Github repository, https://github.com/bitcoin/bitcoin

* N.N.: “Bitcoin Core Integration”, Staging tree: https://bitcoincore.org/en/download

* N.N.: “Mimblewimble Protocol”, Github Archives: https://github.com/mimblewimble/grin/blob/master/doc/intro.md

* N.N.: Monero Research Lab, Technical Resources: https://ww.getmonero.org/resources/research-lab/

* N.N.: “Post-Quantum Cryptography” Information Technology Laboratory, COMPUTER SECURITY RESOURCE CENTER: https://csrc.nist.gov/projects/post-quantum-cryptography/round-1-submissions

* Prasanna: “Litecoin To Implement Mimblewimble”, Altcoin News, February 8, 2019: https://cryptoticker.io/en/litecoin-implement-mimblewimble/

* Rogaway, Phillip; Bellare, Mihir: “Introduction to Modern Cryptography”, May 11, 2005:[ http://Web.cs.ucdavis.edu/~rogaway/classes/227/spring05/book/main.pdf](http://web.cs.ucdavis.edu/%257Erogaway/classes/227/spring05/book/main.pdf)

* Schär, Fabian; Berentsen, Aleksander: “Bitcoin, Blockchain und Kryptoassets: Eine umfassende 
Einführung”, Books on Demand, 2017

* Schor, Lukas: “On Zero-Knowledge Proofs in Blockchains”, Argon Group, March 2018:[ https://medium.com/@argongroup/on-zero-knowledge-proofs-in-blockchains-14c48cfd1dd1](https://medium.com/%2540argongroup/on-zero-knowledge-proofs-in-blockchains-14c48cfd1dd1)

* Stallings, William: “Cryptography and Network Security: Principles and Practice”, Prentice Hall, 6th ed., 2013

* Stolbikova, Veronika: „Can Elliptic Curve Cryptography be Trusted? A Brief Analysis of the Security of a Popular Cryptosystem“, ISACA Journal Volume 3, 2016 https://www.isaca.org/Journal/archives/2016/volume-3/Pages/can-elliptic-curve-cryptoraphy-be-trusted.aspx

* Tibco, Nelson Petracek: “What zero-knowledge proofs will do for blockchain”, Venturebeat, Dec 16, 2017: https://venturebeat.com/2017/12/16/what-zero-knowledge-proofs-will-do-for-blockchain/

* Wetzel, Tyler: “Understanding the Jargon of the Blockchain and Cryptocurrency World” Medium, Aug 23, 2018: https://medium.com/@twwetzel76/understanding-the-jargon-of-the-blockchain-and-cryptocurrency-world-64b5f431bcd5

* Wikipedia contributors, "Cryptography," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/wiki/Cryptography (accessed Jun 10, 2017).

* Wikipedia contributors, "Digital signature," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/wiki/Digital_signature (accessed Jun 10, 2017).

* Wikipedia contributors, "Cryptographic hash function," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/wiki/Cryptographic_hash_function (accessed Jun 10, 2017).

* Young, Joseph: “Anonymous Cryptocurrencies: Why Edward Snowden Supports Zero-Knowledge Proofs”, January 2018: https://journal.binarydistrict.com/anonymous-cryptocurrencies-why-edward-snowden-supports-zero-knowledge-proofs/

* Bitcoin Core: https://bitcoin.org/de/download

* Electrum: https://electrum.org/

* Ledger: https://www.ledger.com/

* Monero: https://getmonero.org/

* Mimblewimble: https://github.com/mimblewimble/grin/blob/master/doc/intro.md

* Trezor: https://trezor.io/

* Zcash: https://z.cash/


### Dipnotlar

[^1]: Eliptik eğri kriptografisi RSA’ya eş değer bir güvenlik sağlamaktadır. Yer kaplama miktarını ve aktarım gerekliliklerini azaltan daha az bilgi sayıma ve daha ufak anahtar boyutuna ihtiyaç vardır. Bu şekilde depolama miktarını ve işlem gereksinimlerin azalmasına yardımcı olur.

[^2]: Sıfır-bilgi kanıtları kriptografisi bilginin, o bilgiyi doğrulayan kişinin bilgilerini ortaya çıkarmadan, doğrulamasına izin verir.

[^3]: Halka imzalar token sahiplerinin kimliklerini karatmak için kullanılabilir. Farklı kullanıcılar tarafından gönderilen, bölünmüş bir dijital imza grubunu birleştirerek, eşi olmayan bir imzayla işlemin imzalanmasını sağlayabilir.

[^4]: Hash’leme fonksyionları rastgele uzunlukta ki girdiyi alarak rastgele görünün ancak belli bir uzunluğa sahip bir çıktı verir. Birden fazla girdi aynı çıktı da çözümlenirse, böyle bir çarpışmadan ciddi problemler çıkabilir. MIT ve Boston Üniversitesi’nden bir araştırmacı takımı IOTA Curl fonksyionunda tam da bu sorunları bulmuştur. IOTA takımı bu zayıflıkları düzelttiğini söylese de, açık kaynak topluluğunun çokça eleştirisi üzerine, bunların bilerek oluşturulduğunu iddia etmişlerdir.

[^5]: Hash değerlerini buradan hesaplayın: https://www.browserling.com/tools/all-hashes

[^6]: Bir tohum terimi veya “mnemonic tohum”, cüzdan yazılımınız tarafından sağlanan ve yönetilen özel anahtarların hatırlanması kolay kelimelerle bağlanması yöntemidir. “Mnemonics” zor unutulan bir şeyin, hatırlanması kolay rastgele kelimelerle, yeniden üretilmesine yardımcı olan bir haritalandırma tekniğidir.

[^7]: Shamir’in Gizli Paylaşımı gizliliği (anahtarı) parçalara ayıran ve farklı insanlara gizli olarak dağıtan kriptografik bir algoritmadır. Gizli mesajı yeniden yaratmak için tüm parçaların eklenmesi gerekmektedir. “Baraj” kurulumunda, yalnızca belli parça numaralarının varlığı yeniden inşa için yeterlidir.
