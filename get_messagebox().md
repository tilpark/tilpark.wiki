# get_messagebox()

Bu fonksiyon gelen ve giden mesajları/görevleri gösterir. Fonksiyon bir çok amaç için kullanılmaktadır. Gelen kutusundaki okunmamış mesajları göstermek için aşağıdaki örnek kodu kullanabilirsiniz.

### Gelen/Giden Mesajları Listelemek
**gelen mesajları listelemek**
<pre>
$inboxs = get_messagebox(array('type'=>'message', 'order_by'=>'date_update DESC'));
print_r($inboxs);
</pre>

**giden mesajları listelemek**
<pre>
$outboxs = get_messagebox(array('outbox'=>'outbox','type'=>'message', 'order_by'=>'date DESC'));
print_r($outboxs);
</pre>

### Gelen/Giden Görevleri Listelemek
Görevleri listelemek için **type** değeşkeninin değerini 'task' olarak değiştirmemiz gerekiyor.

**gelen görevleri listelemek**
<pre>
$inboxs = get_messagebox(array('type'=>'task', 'order_by'=>'date_update DESC'));
print_r($inboxs);
</pre>

**giden görevleri listelemek**
<pre>
$outboxs = get_messagebox(array('outbox'=>'outbox','type'=>'task', 'order_by'=>'date DESC'));
print_r($outboxs);
</pre>

> bu fonksiyon [user_helper.php](https://github.com/TilPark/tilpark/blob/master/application/helpers/user_helper.php) sayfasında. Fonksiyonu inceleyebilir ve detaylarını görebilirsiniz.