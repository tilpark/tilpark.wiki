## Açıklama
[til_add_alert()](http://tilpark.org/codex/til_add_alert)

til()->alert dizine mesaj ekler. Genelde sistemde oluşan başarılı, başarısız, veri eklenti, güncellendi gibi hata mesajlarını göstermek için kullanılır. Bu fonksiyon veritabanı ile birlikte çalışmaz, sadece aktif olan betik ile birlikte çalışır.

## Kullanımı
til_add_alert($args);

## Parametreler
**$args** (array) (gerekli) 
* **$args['message']** mesaj metni 
* **$args['class']** 'success', 'danger', 'warning', 'priamry', 'info' ayrıntılı bilgi için bootstrap alert elementlerine bakabilirsiniz.
* **$args['group']** hata mesajlarini gruplayabilirsiniz. Bu mesaj gösterimlerden çok işinize yarayabilir.

## Örnekler
    $args['message'] = 'Hesap kartı eklendi.';
    $args['class'] = 'success';
    $args['group'] = 'til_add_form';
    til_add_alert( $args );
	
	// ekrana basma
	til_print_alert('til_add_form'); // sadece til_add_form grubundaki mesajları
