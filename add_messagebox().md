# add_messagebox()
Bu fonksiyon ile yeni mesaj eklemesi yapabilirsiniz. Fonksiyon birden fazla amaç için kullanılmaktadır. Yeni mesaj açmak, yeni görev atamak veya mesajları ve görevleri cevaplamak için kullanılabilir.

**yeni bir mesaj eklemek için** <br />
Aşağıdaki kod örneği ile yeni bir mesaj eklemesi yapabilirsiniz. Bu fonksiyon doğru çalışacaktır ve sonuç olarak son eklenen mesajın ID numarasını verecektir.
<pre>
$message['sender_user_id'] = get_the_current_user('id'); // gönderen kullanici ID
$message['receiver_user_id'] = '29'; // alici kullanici ID
$message['title'] = 'Mesaj Başlığı';
$message['content'] = 'Mesaj metni buraya yazılacak';
$message_id = add_messagebox($message);
if($message_id > 0)
{
   echo 'mesaj gönderildi';
}
else
{
   echo 'mesaj gönderilemedi';
}
</pre>

**bir mesajı cevaplamak için** <br />
Eğer bir mesaja cevap mesajı yazmak istiyorsanız yek yapmanız gereken =$message['messagebox_id']= değerini göndermektedir. 
<pre>
$message['messagebox_id'] = $message_id;
</pre>



**yeni bir görev göndermek** <br />
Yeni görev ataması yani görev göndermek mesaj gönderme ile birebir aynıdır. Fakat görevin başlama ve bitirme tarihini belirtmemiz gerekiyor. Ayrıca `type` değişkeninin değerine `'task'` ekleyerek mesajın türünü görev olarak bildirmemiz gerekiyor.
<pre>
$message['type'] = 'task'; // mesaj türünün görev olduğunu bildirelim
$message['sender_user_id'] = get_the_current_user('id'); // gönderen kullanici ID
$message['receiver_user_id'] = '29'; // alici kullanici ID
$message['title'] = 'Görev Başlığı';
$message['content'] = 'Görev metni buraya yazılacak';
$message['date_start'] = date('Y-m-d H:i:s'); // görev başlama tarihi
$message['date_end'] = date('Y-m-d H:i:s'); // görev bitirme tarihi
$message['importance'] = '1'; // önemlilik derecesi [1,2,3]
$message_id = add_messagebox($message);
if($message_id > 0)
{
   echo 'mesaj gönderildi';
}
else
{
   echo 'mesaj gönderilemedi';
}
</pre>

> _bu fonksiyon [user_helper.php](https://github.com/TilPark/tilpark/blob/master/application/helpers/user_helper.php) sayfasında._