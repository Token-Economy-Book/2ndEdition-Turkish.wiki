> Blokzincir ağları ve benzeri dağıtılmış defterler, tüm ağ aktörlerinin tanımlanması için açık anahtarlı şifreleme kullanır. Ancak bu kimlik sistemleri bazı olası Web3 uygulamalarınının kullanımına uygun değildir. Dağıtık defterlerin ortaya çıkışıyla birlikte, Merkezsizleşmiş Tanımlayıcılar (DID'ler), Web2'de kullanılan "sunucu merkezli" çözümlerden daha fazla mahremiyet ve kişinin dijital varlıkları ile dijital ayak izi üzerinde daha iyi bir kontrol sağlayan "kullanıcı merkezli" kimlik çözümleri sağlayabilir.

**Sorumluluk Reddi:** Bu bölümün amacı, genel bir bakış sunmak ve Web3 için çok önemli bir yapı taşı olan yeterli dijital kimlik çözümlerinin aciliyetine ve önemine ışık tutmaktır. Bununla birlikte, dijital kimlikler meselesi bu bölümde anlatılan ana hatlarından çok daha karmaşıktır. Bu detaylar bu kitabın kapsamı dışında olacağı için burada ayrıntılı olarak tartışılamaz.

Kimlik yönetimi, kuruluşların, bireylerin ve nesnelerin güvenilir bir şekilde tanımlanabileceği, kimliğinin doğrulanabileceği ve sertifikalandırılabileceği bir süreci ifade etmektedir. Güvenilir kimlik hizmetleri, İnternet üzerinden sağlanan erişim hakları yönetiminin temelidir. Genel olarak birçok sosyo-ekonomik faaliyet için - çevrimdışı veya çevrimiçi – gerekli olan bir ön koşuldur. Kimliklerin kullanım örnekleri devlette (doğum belgeleri, ulusal kimlik kartları, pasaportlar veya sürücü belgeleri), eğitimde (sertifikalar ve lisanslar), sağlık hizmetlerinde (kişisel sağlıkla ilgili veri kayıtları), e-ticarette, bankacılıkta veya finansta (müşteri, B2B ve çalışanların verileri) kullanılabilir. Nesnelerin İnterneti'nde, giderek artan sayıda nesnenin İnternet’e bağlanıyor olması uygun tanımlama sistemlerine (seri numaraları gibi) olan ihtiyacı da arttırır. Bilgisayar bilimi açısından bakıldığında, "kimlik" terimi, kimlik yönetimi süreciyle ilgili olan veri öğeleri seviyesine indirgenebilir: bunlar "tanımlayıcı", "kimlik doğrulama" ve "kimlik bilgileri" olarak ifade edilebilir.

* **Bir kişiyi, kurumu veya nesneyi benzersiz şekilde tanımlamak için tanımlayıcılara ihtiyaç vardır. Bir telefon numarası veya e-posta adresi, doğası gereği benzersizdir ve tanımlayıcı olarak nitelendirilir. Bir kişinin adı mutlak olarak benzersiz değildir ve her zaman tanımlayıcı olarak nitelendirilemez. Öte yandan, bir kişinin ikamet adresi ve telefon numarası doğası gereği benzersiz olmakla birlikte zaman içinde değişebilir. İdeal olarak, bir tanımlayıcının benzersiz ve zaman içinde kalıcı olması gerekir. Sosyal güvenlik numarası, pasaport numarası veya ehliyet numarası, zamanla değişmezse, bir kişi için benzersiz bir tanımlayıcı olabilir. Bu tür tanımlayıcıların zaman içinde kalıcı olup olmayacağı, söz konusu olan ülkeye ve belge numaralarının süresinin dolup dolmadığına bağlıdır. Nesneler ve şirketler için benzersiz tanımlayıcılar da mevcuttur: Seri numarası, bir nesne için benzersiz bir tanımlayıcıdır. Bir şirketin kayıt numarası, kâr amaçlı bir kuruluş için var olan benzersiz bir tanımlayıcıdır. Bu nedenle kamu yetkilileri, şirketlerden vergi toplamak veya onlara sübvansiyon vermek için onları nasıl tanımlayacaklarını bilirler.

* **<span style="text-decoration:underline;">Kimlik doğrulama</span>**, bir kişinin, kurumun veya nesnenin iddia ettikleri kişi olduklarını kanıtlama sürecidir. Kişi, bir nesnenin (kimlik kartı, donanım cüzdanı, yazılım cüzdanı), bilginin (şifre veya PIN) veya kişisel bir mülkün (biyometrik veri, imza) üzerinde ki sahipliğini kanıtlayarak kimliğini doğrulayabilir. Çoğu zaman, bu sistemlerin bir kombinasyonu kullanılır. Bir kişinin, kurumun veya nesnenin kimliğini doğrulamak için en az bir adet güçlü ve güvenilir yöntem bulunmalıdır. Biyometri, insanlar için kimlik doğrulamasını ve kanıtlaması yapmak için kullanılan en güçlü formlardan biridir. Kimlik kartı üzerindeki resimler ve ıslak imza, birer kimlik doğrulama yöntemi olduğundan, kimlik kartı analog bir kimlik doğrulama şeklidir. Parolalar, mevcut İnternet'te ıslak imzanın dijital eşdeğerleridir. Ancak kullanıcı adlarınız, şifreleriniz ve diğer tüm kişisel verileriz bankanız, üniversiteniz veya Facebook, Twitter ve Google gibi çoğunlukla özel kurumlar tarafından kontrol edilmektedir. blokzinciri ağları ve diğer dağıtık defterler, bir kimlik doğrulama yöntemi olarak açık anahtarlı kriptografi kullanarak daha kullanıcı merkezli olan kimlik sistemlerini popüler hale getirmiştir.

* **<span style="text-decoration:underline;">Hak Talepleri ve Kimlik Bilgileri</span>**: Bir kişiyle (kişisel veriler), kurumla (kurumsal veriler) veya nesneyle (nesneyle ilgili veriler) ilgili bilgileri herhangi bir tanımlayıcıya bağlamadan bir kimlik işe yaramaz. Kişisel veriler, örneğin, kişinin kendisi (hak iddiası) veya diğer kişi veya kurumlar (kimlik bilgisi) tarafından ortaya atılan hak iddialarını içerir. Bu tür iddialar, kim olduğum, nerede yaşadığım, nerede doğduğum veya hangi dereceleri başarıyla tamamladığım olabilir ve bunların güvenilir yetkililer tarafından onaylanmasına yönelik olan bilgileri içerebilir. Kişisel veriler, makineler tarafından otomatik olarak doğrulanan ve ayrıca kişisel tanımlayıcıya bağlanan kişisel tarama geçmişleri, sosyal medya etkinlikleri veya coğrafi konumlar gibi ek verileri de içerebilir.

Tarih boyunca, pasaportlar, sürücü ehliyetleri, sosyal güvenlik kartları veya ürünler için verilen seri numaraları gibi kimliklendirme süreçleri, yerel ve ulusal hükümetler ve diğer güvenilir merkezi kurumlar tarafından sağlanmıştır. İnternetin ortaya çıkışı, dijital tanımlama sistemlerine olan ihtiyacı yaratmıştır. Ancak, mevcut İnternet, bir bilgisayar ağındaki işletim nodları dışında olan kişiler, kurumlar veya nesneler için yerel bir kimlik katmanı sağlamaz. “Müşterime faturalarını ödeyeceğine dair güvenebilir miyim?” veya “Mallarımı teslim edeceğine dair bir hizmet sağlayıcıya güvenebilir miyim?” gibi soruları İnternet Protokolü cevaplayamamıştır. Şirketler ve kamu kurumları, ana bilgisayarların zamanından bu yana, İnternet'in ortaya çıkmasından önce kullanılmakta olan ve İnternet'in uygulama katmanında çalışan (genellikle dâhili veritabanlarını ve kullanıcı adı-şifre kombinasyonlarını kullanan) tanımlama sistemleri üzerinden yürüyen geçici çözümler uygulamaya başlamıştır.

## Sunucu Merkezli Kimlikler

İnternet Protokolü, kişilerin, kuruluşların ve nesnelerin kimliklerini yönetmek için yerel bir formata sahip değildir. Dijital kimlik yönetimi süreçleriyle ilgili tüm verileri yönetmek için dâhili veritabanları (özel altyapı) kullanılarak uygulama katmanında geçici çözümler oluşturulmuştur. İnternetin istemci-sunucu temelli yapısı nedeniyle, üniversite Web sitelerinden, çevrimiçi bankacılık sitelerine, sosyal medyadan e-ticaret sitelerine kadar herhangi bir Web tabanlı hizmet, kendi kimlik-yönetim-hizmetini sağlar. Bu da kullanıcı ile ilgili tüm verilerin, servis sağlayıcı tarafından, kendi özel bilgisayar altyapısında yönetildiği anlamına gelir. Kimlik yönetimi süreciyle ilgili tüm öğeler (bir kimlik tanımlayıcı sistem yayınlama, kimlik doğrulama yöntemi sağlama, kimlik bilgilerini sağlama ve kullanıcıyla ilgili verileri yönetme gibi) merkezileştirilir. Bunun sonucu, hem şirketler hem de kullanıcılar için önemli maliyetler ihtiva eden ve takaslar yaratan tescilli (ve genellikle de uyumsuz olan) kimlik yönetimi hizmetlerine sahip bir dizi uyumsuz veri silosudur:

* **<span style="text-decoration:underline;">Şifre Kaosu</span>**: On yıllardır, sunulan İnternet hizmetlerinin sayısı arttıkça şifre yönetimi de kaotik bir görev haline gelmiştir. Kullanıcılar, kaydoldukları her uygulama veya yeni çevrimiçi hizmet için yüzlerce kullanıcı adı ve parolayı yönetmek zorundadır. Kişisel verilerinin parçaları Web'in her yerine dağılmış durumdadır. İnternetin ilk günlerinde, her çevrimiçi hizmet, kullanıcıların, sağladıkları hizmetlere ulaşması için, gerekirse daha fazla veri sağlamak da dâhil olmak üzere, bir kullanıcı adı ve parola ile kaydolmasını gerektiriyordu. Günümüzde kullanıcılar, Google, Facebook veya Twitter gibi şirketler tarafından sağlanan “tek oturum ile açma çözümlerini” kullanabilirler. Ancak bu, açılan o oturum ile kullanılan diğer tüm hizmetlerde kullanılan kimliklerin herhangi bir zamanda o servis sağlayıcısı tarafından tek taraflı olarak görülebilmesi, iptal edilebilmesi ve kademeli kilitleme gibi etkilere yol açabilmesi nedeniyle dezavantajlıdır.

* **<span style="text-decoration:underline;">Kötü Niyetli Aktörlere Karşı Koruma</span>**: Bir e-ticaret sistemi kurulumunda, şirketlerin, potansiyel iş kayıplarını önlemek için asla ödemeyecekleri malları sipariş edebilecek kötü aktörleri belirlemeleri gerekir. Mevcut dijital kimlik sistemlerinin parçalı yapısı nedeniyle, dolandırıcılıktan korunma için kötü aktörlerin belirlenmesi süreci, maliyet açısından oldukça pahalıdır. "İşletmelerin %82'si sahte kullanıcılarla mücadele etmektedir. İnternete bakan herhangi bir kuruluşun kullanıcıların ortalama %10'u sahte kullanıcılardan oluşacaktır. 2015 yılında çalınan ve hassas ve gizli bilgiler içeren her kayıtın perakendeciye olan ortalama maliyeti 65,5 milyar dolardır. Sadece ABD’de tüketicidelerde ki kayıp ise 13,1 milyon Dolar’dır.”[^1]

* **<span style="text-decoration:underline;">Verilerin Korunması ve Saklama Maliyetleri</span>**: Kullanıcılar, verilerinin bütünlüğünün ve mahremiyetlerinin korunması için hizmet sağlayıcılara güvenmek zorundadır. Artan sayıda kişisel veri, giderek artan müşteri verilerini, özel sunucularında yöneten ve çoğunlukla özel olan kurumların gözetimindedir. Bu durum, birçok mahremiyet eylemcisinin "Gözetim Kapitalizmi" olarak adlandırdığı duruma neden olmaktadır.[^2] Kullanıcı adı ve şifre kombinasyonları, genellikle dâhili veya harici veri ihlalleri nedeniyle tehlikeye girmektedir. Bu sorunu çözmek için çok faktörlü kimlik doğrulama yöntemleri gibi geçici çözümler sunulmuştur. Ancak, kimlikle ilgili verilerin hırsızlığa veya kaybolmaya karşı güvenli bir şekilde yönetilmesi halen pahalı ve iyi düzenlenmemiş bir vazife olmaya devam etmektedir. Gittikçe genişleyen bir veri koruma yasası grubunun ortaya çıkması ve olası davalar ile idari para cezaları göz önüne alındığında, kullanıcılar hakkında hassas bilgileri toplamak ve bu verileri kendi sunucularında depolamak şirketler için artan bir iş riski haline gelmiştir.

* **<span style="text-decoration:underline;">Verilerin Taşınabilirliği</span>**: İşletmeden işletmeye olan uygulamalarda, taşınabilirlik, mal ve hizmetlerin tedarik zinciri boyunca, özellikle de mal ve hizmetlerin kaynağını işleme ve belge-işlem maliyetlerini azaltması açısından önemlidir. İşletmeden Tüketiciye olan uygulamalarda ise, Avrupa Birliği Genel Veri Koruma Yönetmeliği'nin 20. Maddesi gibi yeni mevzuatlar, kullanıcılara kişisel verilerini bir şirketten diğerine taşıma hakkı vermekte ve şirketleri bu tür veri taşınabilirliği imkânları sağlamakla yükümlü kılmaktadır. Bununla birlikte, istemciden sunucuya doğru olan kurulumlarda, diğer kurumlarla ortak bu tür bir veri taşınabilirliği sağlamak yüksek operasyonel maliyetlerle birlikte gelir.

* **<span style="text-decoration:underline;">Kontrol ve Egemenlik Eksikliği</span>**: Kullanıcılar, verilerine ne olacağı konusunda doğrudan bir kontrole sahip değildir. Verilerinin kime aktarılıp, aktarılmadığını bilmezler. Bir ülkenin yasal düzenlemelerine bağlı olarak, İnternet tabanlı hizmetlerin kullanıcılarının, bu hizmetlere (ve verilere) erişimi herhangi bir zamanda engellenebilir. Verilerin korunması, kimlik hizmetlerini sağlayan şirketlerin uyguladığı iş etiğine bağlıdır. Ayrıca, şirket ait olduğu ülke de bulunan hukuki kontrole/denetime tabidir.

* **<span style="text-decoration:underline;">İnternet’in Yeniden Merkezileşmesi</span>**: Ağın etkileri, müşterileri ve iş ortaklarını yalnızca tek bir hizmet sağlayıcıyı kullanmaya itme eğilimindedir. Amazon veya eBay örneğini düşünün. Kullanıcılar Amazon veya eBay üzerinde bir kimlik doğrulama sürecinden geçtikten sonra, başkalarından çevrimiçi olarak ürün satın almak yerine alışveriş için Amazon veya Ebay'de kalmaya eğilimlilerdir. Mahallenizde bulunan yerel bir mağazanın İnternet sitesinden alışveriş yapmak, o mağazanın İnternet sitesi üzerinde, yeni ödeme yöntemleri girmeyi de içeren, yeni bir kimlik oluşturmayı gerektiren ayrı bir kimlik (kullanıcı adı ve parola) doğrulama sürecini gerektirecektir.  İnsanlar, bunun gibi zaman alıcı bir doğası olan süreçlerden kaçınmaya çalışır. Öte yandan, Amazon ve eBay'in ne kadar çok kullanıcısı olursa, bu hizmetleri sunmak satıcılar için o kadar çekici hale gelir. Tabi bunun tersi durumlarda geçerli olabilir. Bu tür ağ etkilerinin bir sonucu olarak, bu ağların etrafında bir güç birikimi başlamıştır. Yalnızca kullanıcılarının kimliklerini yönetmekle kalmayan, aynı zamanda kullanıcıyla ilgili diğer tüm verileri de kontrol eden bu İnternet platformlarının varlığı nedeniyle, İnternet, bunların etrafında yeniden merkezileşmektedir. Tüm kullanıcıların “dijital ayak izi” genellikle şirketlerin sunucularında düz metin olarak (şifrelenmemiş olarak) saklanır. Bu veriler, İnternet platformları için daha fazla gelir sağlayan, öneri algoritmaları, reklam algoritmaları ve diğer kullanıcı profili oluşturma biçimleri oluşturmak için hizmet veren veri madenciliği kapsamında kullanılır.

## Dijital Kimlik Yönetimi’nin Tarihi

On yıllar boyunca, birkaç girişim, merkezi kimlik yönetimi sistemine alternatif çözümler bulmaya çalışmıştır. 1999'larda ki “Microsoft Passport” uygulaması, insanların çeşitli İnternet hizmetlerinde kullanabilecekleri bir “federe kimlik çözümü” sağlamak adına bir girişim başlatmıştır. Burada ana fikir, kullanıcılar için mevcut olan şifre kaosunu azaltan bir çevrimiçi kimlik hizmeti sağlamaktı. Ancak bu çözüm, Microsoft'u bu federasyonun merkezine yerleştirdi. 2001 yılında, Sun Microsoft, dijital kimlikler üzerindeki kontrolün birkaç kurum arasında paylaşıldığı, ancak kişisel verilerin hala her bir sitenin yetkisi altında kaldığı daha dağıtık bir çözüm olarak “Özgürlük İttifakı”nı başlatmıştır. 2001 yılında, “Identity Commons”, dijital kimlik üzerindeki tüm çalışmaları merkezsizleştirmek amacıyla birleştirmeye başladı. Bu, nihayetinde 2005 yılında “İnternet Kimlik Atölyesi”nin oluşturulmasına yol açtı. Açık kaynaklı geliştirici topluluğu, bireylerin, kendi kişisel alan adlarını kullanarak kimliklerini kontrol edebilecekleri bir "kullanıcı merkezli model" ile "sunucu merkezli model"e karşı koyabileceği "OpenID" gibi alternatif kavramlar üzerinde çalışmaya başlamıştır. Böyle bir kurulumda, o kişinin izniyle diğer kuruluşlara sağlanabilecek kişisel verilerle, kişi kendi veri deposunu doldurur. Ancak bu tür çözümler çok kullanıcı dostu değildir ve biraz teknik bilgi birikimi gerektirir.

Bu arada, Facebook gibi şirketler "OpenID" fikrini benimsediler. Bun fikir daha iyi bir kullanılabilirlik sağladı. Bu da 2008 yılında çıkan "Facebook Connect"in "OpenID"den daha başarılı olmasının nedenlerinden biridir. Herkes, kendi kimliğini yönetmek yerine, Facebook API'si ile kullanabilen diğer İnternet hizmetlerine kaydolmak için var olan Facebook kimliğini kullanabilir. Bu gelişme, kimlik yönetimi maliyetlerinden tasarruf etmek isteyen daha küçük çaplı İnternet girişimleri ve parola yönetimi konusunda zamandan ve uğraşıdan tasarruf etmek isteyen kullanıcılar için çok faydalı olmuştur. Kısa bir süre sonra Google, Amazon, Apple ve Twitter, bugünkü çevrimiçi kimlik pazarının çoğunluğunu kontrol etmekte olan, benzer “sunucu merkezli” kimlik çözümleri sunmaya başlamıştır. Bu çözümler aynı zamanda, kullanıcılarının, kişisel tarayıcı geçmişini, sosyal medya davranışlarını ve coğrafi konumlarını da içermektedir.

Bu arada, kökleri Oldukça İyi Bir Mahremiyet (PGP) hareketine dayanan Web-of-Trust girişimi gibi, daha "kullanıcı merkezli" kimlik çözümleri fikrine dayanan ve giderek artan sayıda girişim üzerinde de çalışılmaya devam edildi. Bu tip girişimler herkesin, kimlik doğrulayıcısı olabileceği, asimetrik kriptografinin kullanımını önerdiler. Ne yazık ki, her iki girişim de tanımlayıcı olarak e-posta adreslerine odaklanmıştır. Bu durum, bu e-posta adreslerinin dayandığı alan adlarını yayınlamak için bu sistemlerin hala ICANN[^3] gibi kurumlara bağlı olduğu anlamına geliyordu. Çeşitli nedenlerle, PGP hiçbir zaman geniş çapta benimsenmemiştir.

Yıllar sonra, özellikle de yeni blokzinciri ağları ortaya çıktıkça, Christopher Allen gibi kişiler ve Rebooting-the-Web-of-Trust gibi girişimler, kimlikleri bir e-posta adresi ile birbirine bağlamadan, yani sözde anonim bir kimlik için açık anahtarlı şifrelemenin kullanılması mümkün hale geldikçe, gelişmekte olan bu girişimlerden yararlanmıştır. blokzinciri ağlarının ve diğer dağıtık defterlerin ortaya çıkması, doğal olarak daha önceki merkezsizleşme çabalarının devamını sağlamıştır. Christopher Allen ve diğer kişiler, kimlik yönetimi tartışmalarını siyasi bir düzeye taşıdılar. Bir dizi yol gösterici ilkeyi karşılaması gereken bir tür kullanıcı merkezli kimlik yönetimi sistemi olan "Kendi Kendine Egemen Kimlik" kavramını önerdiler:

* **<span style="text-decoration:underline;">Erişim ve Kontrol</span>**: Kullanıcıların kişisel verileri üzerinde nihai otorite olduğu ve verilerinin anonimlik düzeyi üzerinde de kontrol sahibi olduğu bir doğrudan kontrol ilkesi.

* **<span style="text-decoration:underline;">Şeffaflık ve Birlikte Çalışabilirlik</span>**: Kimlikle ilgili verileri yöneten algoritmalar şeffaf, açık kaynaklı ve belirli herhangi bir altyapıdan bağımsız olmalıdır. Kimlikle ilgili veriler uzun ömürlü ve tercihen sonsuza kadar veya en azından kullanıcının istediği süre boyunca geçerli olmalıdır.

* **<span style="text-decoration:underline;">Taşınabilirlik</span>**: Kimlikle ilgili veriler diğer hizmetlere taşınabilir olmalıdır, aksi takdirde sansüre veya kontrole tabi olurlar. Taşınabilir kimlikler, kullanıcıların kullandıkları hizmetlerden bağımsız olarak, kimliklerinin kontrolünü ellerinde tutmasını sağlar.

* **<span style="text-decoration:underline;">Rıza ve Minimizasyon</span>**: Kullanıcılar, her zaman için, üçüncü tarafların kişisel verilerine erişimini rıza vermelidir. Ayrıca, kişisel veriler ifşa edildiğinde, bu ifşanın yalnızca işlemin gerçekleşmesi için gereken minimum miktarda veriyi içermesi sağlanmalıdır.

Allen, manifesto sunda, mahremiyet hakkı ile tüm insan ağının güvenliği için belirli ve yalnızca gereken bilgileri ifşa etme ihtiyacı arasındaki hassas dengeyi özetlemiştir. Bu ilkelerin hem yararlı hem de kötü amaçlar için kullanılabilen iki ucu keskin bir kılıç olabileceği konusunda uyarılarda bulunmuştur. Bir kimlik sisteminin aynı anda şeffaflığı ve adaleti sağlarken, bir grubun ortak çıkarlarını desteklediği kadar, bir bireyin korunmasını da garanti ederek dengelemesi gerektiği sonucuna varmıştır. Ancak bu tür tartışmalar yeni değildir. Yüzyıllardır, siyaset bilimi alanında olduğu gibi, söz konusu ulus devletin siyasi rejimine ve yasalarına bağlı olarak değişen derecelerde çözümlenmiş olan, bir tartışmanın da konusu olmuştur. Bireysel mahremiyet ile kamu yararı arasındaki denge, birçok demokratik ülkede anayasa hukuku için bir tartışma konusu olmuştur ve halen de öyle olmaya devam etmektedir. “Yazışmaların mahremiyeti” veya “evin kutsallığı” ilkeleri etrafında şekillenmiş olan düzenlemelere tabidir. (Daha Fazlası için: Bölüm 3 – Mahremiyet Token’ları).

Yukarıda bahsettiğimiz ilkeler, yıllardır, birçok kullanıcı merkezli kimlik insiyatifine ve grubu tarafından benimsenmiştir. Bunlara örnek olarak “Social Linked Data”, “Rebooting the Web of Trust”, “WebIDs” ve dahe yeni bir girişim olarak “Merkezsizleşmiş Kimliklendiricilier için W3C Çalışma Grubu (DID’ler) gösterilebilir. Tüm bu girişimlerin amacı, kimlik bilgisi verirken ve birkaç aktör tarafından işaretlenen bu iddiaları doğrularken, açık uluslararası bir standart sağlamaktır. Bu durum sunucu-merkezli çözümlerin karşılaşacağı birçok sorunu ortadan kaldıracaktır.

***
![History of Identities](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/30_HistoryOfIdentities.png) 
***

## DID’leri Kullanan Kullanıcı Merkezli Kimlikler

Şu anda blokzinciri ağları, yalnızca Web üzerinden, birçok sosyo-ekonomik etkileşim için henüz yeterli olmayan minimum seviyede bir dizi kimlik özelliği sunmaktadır. Bununla birlikte, doğru bir şekilde kurulursa, bir defter, kullanıcı merkezli ve mahremiyeti koruyan bir kimlik yönetim sistemi için gerekli kritik bileşenleri sunabilir. Bu da konuyla ilgili herkes için daha az sorun ve daha düşük bir maliyet sağlar. Dağıtık defterlerle birlikte Merkezsizleşmiş Tanımlayıcılar (DID'ler), daha karmaşık bir kimlik yönetimi sistemine izin vermektedir.

Merkezsizleşmiş Kimliklendirici (DID), bu kimliklendiricileri yöneten merkezi kurumlara ihtiyaç duymadan kişinin dijital kimliği üzerinde kişisel bir kontrol sağlayan ve bir kişi, şirket veya nesne için genel ve sözde anonimlik sunan benzersiz bir dijital kimliklendiricidir. DID'lerin merkezi kayıtların bağımsızlığını garanti altına alması için belirli özelliklere sahip olması gerekir. Kalıcı olmaları gerekir, böylece verileri kontrolü altında tutan kişiler tarafından başka varlıklara yeniden atanamazlar. Çözülebilir olmaları gerekir, böylece herkes DID tarafından tanımlanan özneyle nasıl etkileşime gireceğini anlar. Aynı zamanda kriptografik olarak doğrulanabilir olmalıdır.

Dağıtık defterlerin doğasında bulunan açık anahtar altyapısı, ilgili tüm aktörlerin DID'lerinin, kamusal olarak doğrulanabilir bir şekilde kaydedilmesine olanak tanır. Herhangi bir kullanıcı, bir çift özel ve genel anahtar oluşturan yeni bir blokzinciri cüzdanını etkinleştirirken bir DID oluşturabilir ve kaydedebilir. Herhangi bir DID, bir kimlik sahibi için ad, adres, e-posta, yaş, mevcut diplomalar veya sürücü belgesi gibi diğer sertifikalar da bulunan belirli özellikleri (kendileri hakkında ortaya attıkları iddiaları) doğrulayarak, bunları diğer kişi ve kurumlar tarafından verilen kimlik bilgileriyle ilişkilendirilebilir.

Cüzdan, kişinin nakit parasının yanı sıra ehliyet, banka kartı, spor salonu üyeliği, ulusal kimlik, sosyal güvenlik veya sadakat kartları gibi kimlik kartları içinde bir saklama alanı görevi gören, fiziksel cüzdanın dijital eşdeğeridir. Bir Web3 cüzdanı, başkalarının sizin hakkınızda yayınladığı tüm kriptografik olarak güvenli dijital kimlik bilgilerinizi, sürücü belgenizin dijital versiyonunu temsil eden token’laştırılmış kimlik bilgilerinizi, banka kartınızı, spor salonu üyeliğinizi, ulusal kimlik, sosyal güvenlik ve sadakat kartları vb. diğer kimliklerinizi yönetmek için kullanılabilir. Nasıl kimlik kartınızı çıkartmak için cüzdanınızı açıyorsanız, dijital kimlik bilgilerinizi, üçüncü şahıslara (bir şifre kullanarak) göstermek için de Web3 cüzdanınızı etkinleştirmeniz gerekir. Hiç kimse, sizin izniniz olmadan, Web3 cüzdanınızın içeriğini göremez. Cüzdanın içeriği, siz bir şeyi ortaya çıkarmayı seçene kadar gizli kalır. Böyle bir kurulumdaki oyuncular:

* **<span style="text-decoration:underline;">Kimlik Düzenleyiciler:</span>** Bunlar yerel yönetimler, üniversiteler ve diğer kamu ve özel kuruluşlar gibi güvenilir kurumlar ve hatta bazı durumlarda özel kişilerdir. Bu kimlik düzenleyiciler, bir kimlik sahibi için (isim, yaş ve doğum tarihi gibi) kimlik bilgilerini sağlayabilir ve kişisel verilerinin geçerliliğini onaylayabilir.

* **<span style="text-decoration:underline;">Kimlik Sahipleri:</span>** Yukarıda bahsedilen üçüncü şahıslar tarafından verilen kimlik bilgilerini Web3-cüzdanlarında yönetebilir ve bunları herhangi bir zamanda başka bir üçüncü şahsa kimlikleriyle ilgili beyanları kanıtlamak için kullanabilir.

* **<span style="text-decoration:underline;">Kimlik Doğrulayıcılar:</span>** Kimlikle ilgili belirli özelliklerin doğrulanması için hizmet sağlayan üçüncü taraflardır. Örneğin, alkol satın alma veya film izleme konusunda bir yaş sınırı varsa, kimlik doğrulayıcı (dükkân veya sinema salonu) bu kimlik belgesini veren ve onaylayan hükümetin imzasının geçerliliğini doğrulayabilir.

***
![User-Centric Identities](https://github.com/sherminvo/TokenEconomyBook/blob/main/imgs/29_UserCentricIdentities.png) 
***

Kimlik bilgileri, ortak anahtar şifrelemesi kullanılarak yayıncıları tarafından imzalanır. Bir yayıncı tarafından imzalandıktan sonra, kimlik bilgileri kimlik sahibi tarafından yalnızca cüzdanlarını kullanarak hak talebinde bulunmak için yönetilebilir. Kimlik sahipleri, dış dünya ile paylaşmak istedikleri verileri açıklamak için cüzdanlarını kullanırlar. Yalnızca verilerini kiminle paylaşmak istediklerine değil, aynı zamanda bu verileri ne zaman paylaşacaklarına da karar verip bunu kontrol edebilirler. Bunu yapmak için, ağa, seçilen verileri yetkili kurumlarla paylaşmaya rıza gösterdiklerini dair onay göndermeleri gerekir.
Hem kimlik verenlerin hem de kimlik sahiplerinin DID'lerinin, bir kamu defterine kaydedilmesi gerekir. Böyle bir kurulumda, verilerin ve verilen onayların gerçekliğini doğrulamak için dağıtık defterler kullanılabilir. Doğrulama amacıyla yalnızca dolaylı "işaretçiler" kaydedilir. Dağıtık defterler, kimlikle ilgili verilerin doğrulanmasını kolaylaştırmak için kamuya açık bir altyapı olarak kullanılabilir. Bir blokzinciri ağındaki herkes, artık bir kimlik sahibi tarafından öne sunulan bir iddianın geçerli olup olmadığını ve iddianın geçerliliğini hangi kurumların onayladığını, verilerin kendisini açıklamak zorunda kalmadan doğrulayabilir.

Örneğin, bir özel anahtarı bir DID ile eşleştirmek, kimlik sahibinin, bu doğrulanmış tanımlayıcıyı temsil eden bir QR kodu oluşturmasına olanak tanır. QR kodunu tarayan bir hizmet sağlayıcı artık verileri bir blokzinciri ağı veya benzeri dağıtık defter aracılığıyla çalıştırabilir. Bu şekilde verilecek bir tasdikle, o kişinin, o DID ile ilişkisi olup olmadığını doğrulayabilir. Ortak anahtar, bir kimlik bilgisi veren makam ile ilişkili olan imzanın gerçekliğini doğrulamak için kullanılır. Eğer onay ve DID eşleşirse, bu kişiye erişim verilir ve bir kişi alkol satın almaya, araba kiralamaya vs. hak kazanabilir. Bu tür onaylara ek olarak, diğer veriler de bir DID ile ilişkilendirilebilir. Bu veriler, cüzdan yazılımı aracılığıyla, kimlik sahibi tarafından doğrudan kontrol edilebilir. Bu tür "onaylanmamış" verilere örnek olarak, kişisel tarama geçmişleri veya sosyal medya gönderileri gösterilebilir. Artık böyle bir kurulumda, Google veya Facebook gibi üçüncü taraf dijital kimlik sağlayıcılarına güvenilmeyecektir. "Brave Browser", bir Web3 cüzdanının, dijital ayak iziniz üzerinde doğrudan bir kontrole nasıl izin verilebileceğine dair pratik bir örnektir. (Daha Fazlası için: Bölüm 4 – Basic Attention Token (Temel İlgi Token’ı) ).

İptal kayıtları, kimlikle ilgili belirli veriler zaman içinde değişebileceğinden, kimlik verenlere bir kimlik iddiasını iptal etme imkânı sağlar. Adres, medeni durum ve çocuk sayısı gibi kişisel veriler zamanla değişebilir ve bu nedenle güncellenmeleri gerekir.

(i) Bir kimlik bilgisini yayınlama, (ii) bir hak talebinde bulunma ve (iii) bu iddiaları kimlik bilgilerine göre doğrulama sürecini birbirinden ayırmak, kullanıcı merkezli bir kurulum için çok önemlidir. Veriye dayalı bir ekonomide, kişinin kendi dijital ayak izi üzerinde özerklik ve mahremiyet seviyesini garanti altına alan, bir kontrol ve denge sistemi olarak görülebilir. Bu bugünkü İnternet'in kurulum tarzına fazlasıyla aykırıdır.

KERI (Key Event Receipt Infrastructure), merkezsizleşmiş kimlik yönetimi sistemlerinin belirli işlevlerini zincir dışı farklı bir katmana taşımaya ve dağıtık defterin rolünü en aza indirmeye izin veren yeni bir teknoloji - bir tür uzlaşı ağıdır. Burada amaç, farklı blokzinciri ağları ve diğer dağıtık defterler arasında daha uyumlu, basit, ölçeklenebilir ve modüler bir kimlik yönetimi sistemi sağlamaktır. Şu anda kullanıcı merkezli kimlik alanında olan birçok oyuncu tarafından benimsenmektedir. Kullanıcı merkezli kimlikler için bir katalizör görevi görme konusunda çok büyük bir potansiyele sahiptir.

## Konuya Yönelik Bir Bakış

Dağıtık defterlere ve DID'lere dayalı kullanıcı merkezli kimlik çözümleri, kimlik endüstrisini ortadan kaldırabilir. Maliyetleri düşürürken, sağladığı anında denetim ve gerçek zamanlı doğrudan veri erişimi ile operasyonel verimliliği artırabilirler. Eğer doğru bir şekilde kurulurlarsa, daha yüksek veri güvenliği ve kimlik sahtekârlarına karşı koruma sağlarlar. Daha verimli bir yasal uyumluluk süreci sağlayarak, veri sahiplerine daha fazla kontrol imkânı sağlarlar. Kullanıcı merkezli kimlik çözümleri, bireylere ve kurumlara yeni hizmetler için kendilerini yeniden doğrulama imkânı verir. Bu da kimlik bilgilerini kolayca yeniden kullanılabilir kılarak, bir veri taşınabilirliği imkânı sağlar. Bu şirketler için, müşteri girişlerinde ve çıkışlarında olan maliyetleri, zaman kaybını ve aynı zamanda tam bir Müsterini Tanı uyumlu müşteri kimliklendirme süreciyle ilişkili olan fırsat maliyetlerini azaltabilir.

Kullanıcı merkezli kimlik çözümleri, kişisel verilerin depolanması için, kişisel veri depolarını veya dağıtık dosya depolama ağlarını kullanabilir. Kimlik bilgileri, doğrudan kullanıcının cihazında, özel bir kimlik deposunda veya "TrustGraph" ve "3Box" gibi kimlik merkezlerinde güvenli bir şekilde saklanabilir. Mahremiyete daha az duyarlı verilerde, veri fazlalıklarını azaltmak ve kimlik yönetimi sürecini ortadan kaldırmak için, veriler, "InterPlanetary File System (Gezegenler Arası Dosya Sistemi)" (IPFS) veya "OrbitDB" gibi dağıtık dosya depolama ağları tarafından toplu olarak da yönetilebilir. Her iki kurulumda da veriler kullanıcının etrafında tasarlanır. Bu nedenle, aynı bilgi setini farklı amaçlar için kullanabilen birden fazla hizmet sağlayıcı arasında daha büyük bir birlikte çalışabilirlik ortaya çıkar. Kullanıcı verileri tek bir platformda kilitlenmez.

Hâlihazırda, sıfır bilgi kanıtlı kriptografinin bazı biçimleri kullanıcı merkezli kimlik çözümlerinde kullanılıyor olsa da, mahremiyeti koruyan daha güçlü şifreleme araçları geliştirmek için daha fazla alan mevcuttur. Hâlihazırda, “Zcash” tarafından uygulanan “Zero-Knowledge Proofs (Sıfır Bilgi Kanıtları)” veya “Monero” tarafından uygulanan “Ring Signatures” gibi, bir dizi Web3 ağı, dağıtık defterlere mahremiyeti daha fazla koruyan kriptografik mekanizmalar veya “Güvenli-Çok Taraflı-Bilgi Sayımsal Hesaplama” kullanılarak şifrelenmiş bilgiler üzerinde hesaplama yapma yeteneği eklemek için çalışmaktadır. (Daha Fazlası için: Bölüm 3 – Mahremiyet Token’ları). Bu açıdan KERI de oyunun kurallarını değiştirebilir.

Gelecekte olabilecek en ilginç kullanım örneklerinden biri nesnelerin dijital olarak tanımlanması olacaktır. Şu anda çoğu Nesnelerin İnterneti (IoT) cihazının güvenli dijital kimliği ve bunlara yönelik bir erişim yönetimi yeteneği yoktur. DID ile çalışan bir seri numarası, Web3'teki herhangi bir nesneyi adreslenebilir bir hale getirebilir. Nesneleri, DID destekli bir seri numarasıyla gelen ve dağıtık bir defter ağıyla iletişim kuran mini bilgisayarlarla (kripto hızlandırıcılar) etiketlemeye başlarsak, tedarik zincirindeki herhangi bir nesne, kriptografik kanıtları kullanarak ağdaki diğer nesnelere kimlik bilgileri üzerinde ki sahipliğini ve bunların doğruluğunu kanıtlayabilir. Kendi benzersiz Web3 kimliğine ve cüzdanına sahip nesneler, özerk ve güvenilir ekonomik varlıklar haline gelebilir. Nesneler ve DID arasındaki böyle bir "siber-fiziksel bağlantı" durumu, üreticiler ve tüketiciler arasında ürün ve hizmetlerin kaynağına ilişkin, etkin ürün takibine ve veri paylaşımına olanak tanır.

Seçilmiş Web3 temelli kimlik çözümlerine: “3Box,”“[Ageify](https://age-ify.com/),” “[Civic](https://www.civic.com/),” “[Edge](https://edge.app/),” “[Hu-manity.co](http://hu-manity.co/),”  “[Jolocom](https://jolocom.io/),”  “[Keyp](https://keyp.io/),” “[Madana](https://www.madana.io/),” “[Metadium](https://www.metadium.com/),” “[NewBanking Identity](https://newbanking.com/),”“[ObjectTech](https://www.objecttechgroup.com/),” “[THEKEY](https://www.thekey.vip/#/homePage),” “[Trusti,”](https://trusti.com/) “[PeerMountain](https://www.peermountain.com/),” “[REMME](https://remme.io/),” “[Riddle & Code](https://www.riddleandcode.com/ ),” “[Spherity](https://spherity.com/),” “[uPort](https://www.uport.me/),”“[UniquID](https://uniquid.com/),” “[ValidatedID](https://www.validatedid.com/),” ve “[WoTT](https://www.wott.io/)” eklenebilir.

### Bölüm Özeti

> Tarih boyunca, pasaportlar, sürücü ehliyetleri, sosyal güvenlik kartları veya ürünler için verilen seri numaraları gibi kimliklendirme süreçleri, yerel ve ulusal hükümetler ve diğer güvenilir merkezi kurumlar tarafından sağlanmıştır. İnternetin ortaya çıkışı, dijital tanımlama sistemlerine olan ihtiyacı yaratmıştır.
  
> Bilgisayar bilimi açısından bakıldığında, "kimlik" terimi, kimlik yönetimi süreciyle ilgili olan veri öğeleri seviyesine indirgenebilir: bunlar "tanımlayıcı", "kimlik doğrulama" ve "kimlik bilgileri" olarak ifade edilebilir. 

> Bir kişiyi, kurumu veya nesneyi benzersiz şekilde tanımlamak için kimliklendiricilere ihtiyaç vardır. Bir kimliklendiricinin benzersiz ve zaman içinde yok olmaması yani kalıcı olması gerekir.
  
> Kimlik doğrulama, bir kişinin, kurumun veya nesnenin iddia ettikleri kişi olduklarını kanıtlama sürecidir. Kişi, bir nesnenin (kimlik kartı, donanım cüzdanı, yazılım cüzdanı), bilginin (şifre veya PIN) veya kişisel bir mülkün (biyometrik veri, imza) üzerinde ki sahipliğini kanıtlayarak kimliğini doğrulayabilir. Çoğu zaman, bu sistemlerin bir kombinasyonu kullanılır.
 
> Bir kişi (kişisel veriler), kurum (kurumsal veriler) veya nesne (nesne ile ilgili veriler) ile ilgili verileri kimliklendiriciye bağlamadan herhangi bir kimlik işe yaramaz.
  
> Mevcut İnternet, insanları değil, makineleri birbirine bağlamak üzerine inşa edilmiştir. İnternet, bir bilgisayar ağındaki işletim nodları dışındaki kişiler, kurumlar veya nesneler için yerel bir kimlik katmanı sağlamaz. Dijital kimlik yönetimi süreçleriyle ilgili tüm verileri yönetmek için dâhili veritabanları (özel altyapı) kullanılarak uygulama katmanında geçici çözümler oluşturulmuştur. Kullanıcılarla ilgili tüm veriler, hizmet sağlayıcı tarafından, kendi özel sunucu altyapısında yönetilir ve kimlik yönetimi süreci ile ilgili tüm unsurlar merkezileştirilmiştir.
  
> Bu veri siloları ve tescilli kimlik çözümleri, hem şirketler hem de kullanıcılar için bir (i) şifre kaosu, (ii) kötü niyetli aktörlere karşı koruma, (iii) veri koruma ve gözetim maliyetleri, (iv) veri taşınabilirliği, (v) veriler üzerinde kontrol ve egemenlik eksikliği ve (vi) İnternetin yeniden merkezileştirilmesi gibi önemli maliyetler ve sorunlar yaratmıştır.
  
> Blokzinciri ağları ve benzer dağıtık defterler, tüm ağ aktörlerinin tanımlanması için açık anahtarlı kriptografi kullanır. Ancak bunlar gelişmekte olan bir token’laştırılmış ekonomi için yetersizdir. Ancak, DID'lerle birlikte, Web3'e daha uygun olan, daha "kullanıcı merkezli" kimlik çözümleri için gereken kritik bileşenler sunulabilir bir hale gelmiştir. Bunlar Web2'de kullanılan "sunucu merkezli" çözümlerden daha fazla mahremiyet ve kontrol sağlayabilirler.
  
> Kullanıcı merkezli kimlik süreci üç aktör gerektirir: (i) kimlik verenler, (ii) kimlik sahipleri ve (iii) kimlik doğrulayıcılar. Eğer doğru bir şekilde kurulursa, bir blokzinciri ağındaki herkes, bir veri parçasının (kimlik bilgisinin) geçerli olup olmadığını ve hangi kurumların, verinin kendisini ifşa etmeden, bu verilerin geçerliliğini doğruladığını doğrulayabilir.
  
> Veriler, hiçbir zaman, düz metinler olarak halka açık bir defterde saklanmamalıdır. Ancak mahremiyeti koruyan bir kimlik yönetim sistemi, bir kişinin kişisel kimliğiyle ilgili verileri, gerçek verileri ifşa etmeden, yalnızca belirli gereksinimleri karşıladığını kanıtlayacak şekilde paylaşılmasına izin vermek için dağıtık defterleri kullanabilir. Böyle bir kurulumda, verilerin ve verilen onayların gerçekliğini doğrulamak için dağıtık defterler kullanılabilir. Doğrulama amacıyla yalnızca dolaylı "işaretçiler" kaydedilir.
  
> Bir kullanıcı, bir çift özel ve genel anahtar oluşturan, bir blokzinciri cüzdanını etkinleştirirken, aynı anda bir DID oluşturabilir ve kaydedebilir. Açık anahtarlı şifreleme, kimlik doğrulama ve şifreleme için kullanılır. Yalnızca özel anahtar kişinin kimliğinin doğruluğunu kanıtlayabilir. Özel anahtar, cüzdanı açan kişisel kilidiniz olarak işlev görür.
  
> Kimlik bilgileri, ortak anahtar şifrelemesi kullanılarak yayıncıları tarafından imzalanır. Bir yayıncı tarafından imzalandıktan sonra, kimlik bilgileri, kimlik sahibi tarafından cüzdanlarını kullanarak hak talebinde bulunmak için yönetilebilir. Herhangi bir DID, bir kimlik sahibi için ad, adres, e-posta, yaş, mevcut diplomalar veya sürücü belgesi gibi diğer sertifikalar da bulunan belirli özellikleri (doğrulanabilir kimlik bilgileri) doğrulayarak, bunları diğer kişi ve kurumlar tarafından verilen kimlik bilgileriyle ilişkilendirilebilir. 

> "Kimliklendirici", "kimlik doğrulama" ve "veri"nin ayrılması, kullanıcı merkezli bir kurulum için çok önemlidir. Veriye dayalı bir ekonomide, kişinin kendi dijital ayak izi üzerinde özerklik ve mahremiyet seviyesini garanti altına alan, bir kontrol ve denge sistemi olarak görülebilir. Bu bugünkü İnternet'in kurulum tarzına fazlasıyla aykırıdır. Kimlik yönetimi sürecindeki rolleri bölerken, benzersiz bir dürüstlük kaynağı olarak topluca tutulan bir defter gibi bir kamu altyapısını kullanmak, kullanıcı merkezli kimlik yönetimi sistemlerini "merkezsizleşmiş" bir hale getirir. 

> Cüzdan, dijital kimliklerinizi kontrol etmenizi sağlayan kişisel bir depo görevi görür. Cüzdan, fiziksel cüzdanın dijital bir eşdeğeridir ve genellikle, paralara ek olarak, ehliyetiniz, banka kartınız, spor salonu üyeliğiniz, ulusal kimliğiniz, sosyal güvenlik kartınız veya sadakat kartlarınız gibi tüm kimlik kartlarınız için bir depo görevi görür. Cüzdanınız, başlangıçta boş olsa da, zamanla, ehliyetinizin dijital halini, banka kartınızı, spor salonu üyeliğinizi, ulusal kimliğinizi, sosyal güvenlik kartınızı, sadakat kartlarınızı ve vs. şeyleri temsil eden kimlik bilgileriyle doldurulabilir.
  
> Nasıl kimlik kartınızı çıkartmak için cüzdanınızı açıyorsanız, dijital kimlik bilgilerinizi, üçüncü şahıslara (bir şifre kullanarak) göstermek için de Web3 cüzdanınızı etkinleştirmeniz gerekir. Hiç kimse, sizin izniniz olmadan, Web3 cüzdanınızın içeriğini göremez. Bu kimlik bilgilerini kimlerle paylaşacağınızı siz kendiniz seçersiniz. Cüzdanın içeriği, siz bir şeyi ortaya çıkarmayı isteyene kadar gizli kalır. Bir dijital cüzdan, özel bir donanım aygıtı ile veya cep telefonunuzda veya dizüstü bilgisayarınızda bir uygulama olarak taşınabilir durumdadır.
 
### Bölüm Kaynakçası ve İleri Okumalar

_* Allan, Christoper: “The Path to Self-Sovereign Identity,” March 1 2017, [https://github.com/ChristopherA/self-sovereign-identity/blob/master/ThePathToSelf-SovereignIdentity.md](https://github.com/ChristopherA/self-sovereign-identity/blob/master/ThePathToSelf-SovereignIdentity.md)_

_* Ellison,[ ](http://irl.cs.ucla.edu/index.html)Carl: “Establishing Identity without Certification Authority,” 1996, [https://irl.cs.ucla.edu/index.html](https://irl.cs.ucla.edu/index.html) _

_* Feisthammel, Patrick: “[Pretty good Privacy, PGP](https://www.rubin.ch/pgp/weboftrust.en.html), Web of Trust,” Oct 7 2004, [https://www.rubin.ch/pgp/weboftrust.en.html](https://www.rubin.ch/pgp/weboftrust.en.html)_

_* Jordan, Ken; Hauser, Jan; Foster, Steven: “The Augmented Social Network,” White paper, 2000, [https://firstmonday.org/ojs/index.php/fm/article/view/1068/988](https://firstmonday.org/ojs/index.php/fm/article/view/1068/988) _

_* Kameron, Kim: “The Laws of Identity,” March 2007, [https://docs.microsoft.com/en-us/previous-versions/dotnet/articles/ms996456(v=msdn.10)?redirectedfrom=MSDN](https://docs.microsoft.com/en-us/previous-versions/dotnet/articles/ms996456(v=msdn.10)?redirectedfrom=MSDN)_


_* Kütt, Andres: "MyData Webinar #5: Identity in the Digital Era," Mydata Global, Youtube Video, retrieved from: [https://www.youtube.com/watch?v=XjzJeys7PvM&fbclid=IwAR0qMDGYuZVk0c6aDHOX46AdFQMGdsI24SSZ6-lMfj7XZY-TrbkbT5LFlqk](https://www.youtube.com/watch?v=XjzJeys7PvM&fbclid=IwAR0qMDGYuZVk0c6aDHOX46AdFQMGdsI24SSZ6-lMfj7XZY-TrbkbT5LFlqk)_

_* Many authors: “[Rebooting the Web of Trust](http://www.weboftrust.info/papers.html),” Papers and Specs, [http://www.weboftrust.info/papers.html](http://www.weboftrust.info/papers.html)_

_* Many authors: “Charta for Digital Human Rights,” Version: 01.12.2016 Unofficial English translation of the German original text, published by ZEIT-Stiftung Ebelin und Gerd Bucerius [https://digitalcharta.eu/wp-content/uploads/2016/12/Digital-Charta-EN.pdf](https://digitalcharta.eu/wp-content/uploads/2016/12/Digital-Charta-EN.pdf)_

_* Many authors: “Self-sovereign Identity A position paper on blockchain enabled identity and the road ahead,”  October 23 2018, Identity Working Group of the German Blockchain Association, [https://www.bundesblock.de/wp-content/uploads/2019/01/ssi-paper.pdf](https://www.bundesblock.de/wp-content/uploads/2019/01/ssi-paper.pdf)_

_* Many authors: “The Respect Trust Framework, “ Version 2.1,  Feb 2016,  [https://oixnet.org/wp-content/uploads/2016/02/respect-trust-framework-v2-1.pdf](https://oixnet.org/wp-content/uploads/2016/02/respect-trust-framework-v2-1.pdf)_

_* Marlinspike, Moxie: “Sovereign Source Authority,” Moxytongue, Feb 2012, [https://www.moxytongue.com/2012/02/what-is-sovereign-source-authority.html](https://www.moxytongue.com/2012/02/what-is-sovereign-source-authority.html)_

_* Miller, Ron: "[The Promise of managing identities on the blockchain](https://techcrunch.com/2017/09/10/the-promise-of-managing-identity-on-the-blockchain/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_recent_activity_details_all%3BknkLT7NkR5Cex9bx3zogKg%3D%3D),” Sep 10, 2017, [https://techcrunch.com/2017/09/10/the-promise-of-managing-identity-on-the-blockchain/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_recent_activity_details_all%3BknkLT7NkR5Cex9bx3zogKg%3D%3D&guccounter=1](https://techcrunch.com/2017/09/10/the-promise-of-managing-identity-on-the-blockchain/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_recent_activity_details_all%3BknkLT7NkR5Cex9bx3zogKg%3D%3D&guccounter=1)_

_* Mire, Sam: “Blockchain Research Technologies Blockchain For Identity Management: 7 Possible Use Cases” Dec 5 2018, [https://www.disruptordaily.com/blockchain-use-cases-identity-management/](https://www.disruptordaily.com/blockchain-use-cases-identity-management/)_

_* N.N.: “Enterprise Ethereum Blockchain in Digital Identity,” Consensys website, [https://consensys.net/blockchain-use-cases/digital-identity/#usecases](https://consensys.net/blockchain-use-cases/digital-identity/#usecases)_

_* N.N.: “Identity Management with Blockchain: The Definitive Guide (2020 Update),”  TYKN website: [https://tykn.tech/identity-management-blockchain/](https://tykn.tech/identity-management-blockchain/)_

_* Preukschat, Alex; Reed , Drummond: "Self-Sovereign Identity Decentralized Digital Identity and Verifiable Credentials" MEAP began December 2019  Publication in January 2021 (estimated) ISBN 9781617296598  300 pages (estimated), electronically retrieved from:[https://www.manning.com/books/self-sovereign-identity](https://www.manning.com/books/self-sovereign-identity)_

_* Reed, Drummond; Tobin, Andrew: “[Sovereign White Paper](https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf),” Sept 29 2016, [https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf](https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf)_

_* Reed, Drummond; Sabadello, Markus: "Chapter 8 Decentralized identifiers" in Self Sovereign Identity, retrieved from on October 27, 2020: in [https://livebook.manning.com/book/self-sovereign-identity/chapter-8](https://livebook.manning.com/book/self-sovereign-identity/chapter-8)_
_* Ruff, Timothy: "When Explaining SSI, Start with the Wallet," Apr 21 2020, [https://medium.com/@rufftimo/when-explaining-ssi-start-with-the-wallet-bee5d2af6696](https://medium.com/@rufftimo/when-explaining-ssi-start-with-the-wallet-bee5d2af6696)_

_* Sabadello, Markus: “Human Rights in the Information Society,” 2011, [https://danubetech.com/download/Human-Rights-in-the-Information-Society.pdf](https://danubetech.com/download/Human-Rights-in-the-Information-Society.pdf)_

_* Shea, Michael;Smith, Samuel M.; Stöcker,Carsten, Caballero, Juan; Condon, Matt G.: “Decentralized Identity as a Meta-platform: How Cooperation Beats Aggregation a white paper from Rebooting the Web of Trust IX, [https://nbviewer.jupyter.org/github/WebOfTrustInfo/rwot9-prague/blob/master/final-documents/CooperationBeatsAggregation.pdf](https://github.com/SmithSamuelM/rwot9-prague.githttps://nbviewer.jupyter.org/github/WebOfTrustInfo/rwot9-prague/blob/master/final-documents/CooperationBeatsAggregation.pdf)_

_* Spike, Marlin: “Self Sovereign Identity, how the term has evolved,” Feb 2016, [https://www.moxytongue.com/2016/02/self-sovereign-identity.html](https://www.moxytongue.com/2016/02/self-sovereign-identity.html)_

_* Smith, Samuel M.: "Key Event Receipt Infrastructure (KERI)", Cornell University, retrieved from: [https://arxiv.org/abs/1907.02143](https://arxiv.org/abs/1907.02143)_

_* Smolenski, Natalie: ”The EU General Data Protection Regulation and the Blockchain,” Aug 2 2017, [https://medium.com/learning-machine-blog/the-eu-general-data-protection-regulation-and-the-blockchain-1f1d20d24951](https://medium.com/learning-machine-blog/the-eu-general-data-protection-regulation-and-the-blockchain-1f1d20d24951)_

_* Stöcker, Carsten: “The Economic Value of Decentralized Identity — Part 2 Reimagining the economics of trust and reputation,” Mar 11 2020, [https://medium.com/spherity/the-economic-value-of-decentralized-identity-part-2-733aa977eaf8](https://medium.com/spherity/the-economic-value-of-decentralized-identity-part-2-733aa977eaf8)_

_* Stöcker, Carsten: “Spherity’s Identity Tech Predictions for the decade of the 2020’s — Part 1,” Jan 16 2020 [https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-1-410bc9b48be4](https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-1-410bc9b48be4)_

_* Stöcker, Carsten: “Spherity’s Identity Tech Predictions for the decade of the 2020’s — Part 2,” Feb 13 2020 [https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-2-6e480d2a57ea](https://medium.com/spherity/spheritys-identity-tech-predictions-for-the-decade-of-the-2020-s-part-2-6e480d2a57ea)_

_* Stöcker, Carsten: “SSI201: Upgrading products with intelligent serial numbers and DIDs How smart can an object’s identifier be? How can it enable cradle-to-grave traceability and other innovative capabilities?” Nov 26, 2019 ·, [https://medium.com/spherity/ssi201-upgrading-products-with-intelligent-serial-numbers-and-dids-78da623b91dd](https://medium.com/spherity/ssi201-upgrading-products-with-intelligent-serial-numbers-and-dids-78da623b91dd)_

_* Stöcker, Karsten: "KERI: A more Performant Ledger for Trusted Identities Securing the control of decentralized identifiers at the root with ambient verifiability", Medium, Sperity Blog, July 2 2020, [https://medium.com/@cstoecker](https://medium.com/@cstoecker)_

_* Voshmgir, Shermin: “Identity as a Bottleneck for Blockchain,” Oct 17, 2017, [https://stories.jolocom.com/identity-blockchain-the-road-to-self-sovereign-identity-f9f4439c52cb](https://stories.jolocom.com/identity-blockchain-the-road-to-self-sovereign-identity-f9f4439c52cb)_

_* Voshmgir, Shermin: “Self Sovereign — Identity vs Data?” Feb 27 2018, [https://stories.jolocom.com/self-sovereign-identity-vs-data-5abe5947a62](https://stories.jolocom.com/self-sovereign-identity-vs-data-5abe5947a62)_

_* Wikipedia contributors: "Pretty Good Privacy," Wikipedia, The Free Encyclopedia, https://en.wikipedia.org/w/index.php?title=Pretty_Good_Privacy&oldid=959437666 (accessed May 31, 2020)._

_* Zuboff, Shoshana: “ The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power.” New York: PublicAffairs, 2019._

_* Ageif: [https://age-ify.com/](https://age-ify.com/)_

_* Civic: [https://www.civic.com/wallet/](https://www.civic.com/wallet/)_

_* Edge: https://edge.app/_

_* General Data Protection Regulation (GDPR): [https://gdpr-info.eu/](https://gdpr-info.eu/)_

_* Hu-manity.co: [https://hu-manity.co/](https://hu-manity.co/)_

_* Jolocom: [https://jolocom.io/](https://jolocom.io/)_

_* Keyp: [https://keyp.io/](https://keyp.io/)_

_* List of Blockchain & Identity Solutions: [https://github.com/peacekeeper/blockchain-identity](https://github.com/peacekeeper/blockchain-identity)_

_* Madana: [https://www.madana.io/](https://www.madana.io/)_

_* Metadium: [https://www.metadium.com/](https://www.metadium.com/)_

_* NewBanking Identity: [https://newbanking.com/#/](https://newbanking.com/#/)_

_* ObjectTech: [https://www.objectivetgg.com/](https://www.objectivetgg.com/)_

_* THEKEY: [https://www.thekey.vip/#/homePage](https://www.thekey.vip/#/homePage)_

_* Trusti: [https://trusti.com/](https://trusti.com/)_

_* PeerMountain: [https://www.peermountain.com/](https://www.peermountain.com/)_

_* PGP WOT: [https://www.linux.com/training-tutorials/pgp-web-trust-core-concepts-behind-trusted-communication/](https://www.linux.com/training-tutorials/pgp-web-trust-core-concepts-behind-trusted-communication/)_

_* Rebooting the Web of Trust:[http://www.weboftrust.info/papers.html](http://www.weboftrust.info/papers.html)_

_* REMME: [https://remme.io/](https://remme.io/)_

_* Riddle & Code: [https://www.riddleandcode.com/](https://www.riddleandcode.com/)_

_* Spherity: [https://spherity.com/](https://spherity.com/)_

_* SPKI/SDSI project: [http://world.std.com/~cme/html/spki.html](http://world.std.com/~cme/html/spki.html)_

_* SoLid (Social Linked Data: [https://github.com/solid/solid-spec](https://github.com/solid/solid-spec)_

_* uPort: [https://www.uport.me/](https://www.uport.me/)_

_* UniquID: [https://uniquid.com/](https://uniquid.com/)_

_* ValidatedID: [https://www.validatedid.com](https://www.validatedid.com/)_

_* WebIDs: [https://www.w3.org/2005/Incubator/webid/spec/tls/](https://www.w3.org/2005/Incubator/webid/spec/tls/)_

_* WoTT: [https://wott.io/](https://wott.io/)_

_* W3C working group on verifiable claims: [https://www.w3.org/2017/vc/WG/](https://www.w3.org/2017/vc/WG/)_

_* W3C Verifiable Claims Task Force FAQ: [https://w3c.github.io/webpayments-ig/VCTF/charter/faq.html](https://w3c.github.io/webpayments-ig/VCTF/charter/faq.html)_

_* W3C initiative of Decentralized Identifiers (DIDs): [https://w3c.github.io/did-core](https://w3c.github.io/did-core/)_

### Dipnotlar

[^1]:
[https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf](https://sovrin.org/wp-content/uploads/2017/07/The-Inevitable-Rise-of-Self-Sovereign-Identity.pdf)

[^2]: Zuboff, Shoshana’nın “ The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power.” New York: PublicAffairs, 2019 kitabında olduğu gibi. Zuboff, kişisel bilgilerin metalaştırılmasının ne demek olduğunu açıklar. Pek çok şirket ve kurumun, kişisel verilerinizi, rıza mekanizmaları olmadan topladığını ve aktifleştirdiğini eleştirerek, veri toplama eğilimini nasıl olduğunu anlatmıştır. “Endüstriyel kapitalizm” ile “gözetim kapitalizmi”ni karşılaştırmış ve “sanayi kapitalizmini” doğanın sömürülmesi, “gözetim kapitalizmi”ni ise insan doğasının sömürülmesi olarak açıklamıştır.

[^3]: ICANN (Internet Corporation for Assigned Names and Numbers /İnternet Tahsisli İsimler ve Numaralar Kurumu), İnternet’in alan adları ve sayısal alanlarıyla ilgili çeşitli veritabanlarının bakımını ve prosedürlerini koordine ederek, ağın istikrarlı ve güvenli bir şekilde çalışmasını sağlayan kar amacı gütmeyen bir kuruluştur. Amerika Birleşik Devletleri merkezlidir ve çok ortaklı bir gruptur.
