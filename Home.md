Welcome to the sumeyra-gelmez wiki!
STACKS(yığın)
*Çeşitli kapsayıcı soyut veri türlerini uygulamak için python listesini ve bağlantılı liste yapılarını kullanıldı.Bu bölümde,doğrusal bir koleksiyon depolayan kısıtlı erişime sahip bir kap türü olan yığını tanıtıyoruz.Yığınlar bilgisayar biliminde çok yaygındır ve birçok alanda kullanılır.Yığınlar günlük hayatımızda da meydana gelir.Bir yeekhanedeki bir yığın tepsiyi düşünün.Üstte bir tepsi çıkarıldığında diğerleri yukarı kayar.Tepsliler istifin üzerine yerleştirilirse diğerleri aşağı itilir.
*Verileri ,eklenen son öğe kaldırılan ilk öğe olarak olacak şekilkde depolamak için bir yığın kullanılır.Son giren ilk çıkar (lifo)tipi bir protokolü uygulamak için kullanılır.Yığın yeni öğelerin eklendiği veya mevcut öğelerin gennelikle yığının tepesi olarak adlandırılan aynı uçtan kaldırıldığı doğrusal bir veri yapısıdır karşı uç taban olarak bilinir.
*Stack:Yığın,erişime sahip doğrusal bir öğe koleksiyonunu depolayan bir veri yapısıdır.Öğe ekleme ve çıkarma yığının tepesi olarak bilinen bir açla sınırlıdır.Boş yığın, hiç öğe içermeyen yığındır.
stack:yeni bir boş yığın oluşturur.
isEmpty:Yığının boş olup olmadığını gösteren bir boole döndürür.
lebgth:Yığındaki öğe sayısını döndürür.
pop():Yığın boş değilse yığının en üstündeki öğeyi kaldırır ve döndürür.
*Öğeler boş yığından çıkarılmaz .Yığındaki bir sonraki öğe yeni üst öğe olur.
peek:Boş olmayan bir yığının üstündeki öğeye,onu kaldırmadan döndürür.Boş bir yığında yapılamayn gözetleme,yığın içeriğini değiştirmez.
push(item):Veriilen öğeyi yığının en üstüne ekler.
*Yığın adt'nin basit bir kullanımı göstermek için onu bir tamsayı değerleri listesini tersine çevirme problemine uyguluyoruz.Değerler,koleksiyonun sonunu gösteren negatif bir değer girilene kadar kullanıcıda çıkaracaktır.Değerler daha sonra girdikleri sırayla yazdırılacaktır.Bu problem için basit bir liste kullanabiliriz,ancak değerler yığına iletebilidiğinde yığın idealdir.Girildikçe ve ardından ters sırayla yazdırmak için birer birer açılır.


