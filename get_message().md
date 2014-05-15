# get_message()
Gelen mesajları/görevleri göstermek için kullanılır. Eğer parametre olarak sadece ID yada dizi halinde değişkenler alabilir.
<pre>
// sadece ID numarası 29 olan mesajı döndürme
$message = get_message(29);
// sadece ID numarası 29 olan mesajı döndürme
$message = get_message(array('id'=>29));
</pre>


***

**parametreler**
<pre>
id,status,type,date,sender_user_id,receiver_user_id vb...
</pre>


***

> _Bu fonksiyon [user_helper.php](https://github.com/TilPark/tilpark/blob/master/application/helpers/user_helper.php) sayfasında_