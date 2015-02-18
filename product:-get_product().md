get_product() fonksiyonu isminden anlaşılacağı gibi stok kartlarını çağırmaktadır. get_product() fonksiyonu bir tane parametre alır. Parametresi dizi(array) veya sabit değişken olabilir.

### Örnek
<pre>
$product = get_product($degisken);
print_r($product);
</pre>

* **$degisken;** dizi(array) veya değişken olabilir.

### Dizi(Array) ile kullanmak
<pre>
$args = ('code'=>'stokkodu', 
'status'='1');
$product = get_product($args);
print_r($product);
</pre>
Yukarıdaki kod örneğine baktığımız zaman get_product() fonksiyonu içerinde dizi(array) kullandık. code ve status değerlerine uygun olan stok kartını çağırmış olduk. Dizideki elemanlar veritabanındaki sütun isimlerine bağlı olarak eklenip çıkartılabilir.
Aşağıdaki tablo verilerine göre sorgulama yapabilirsiniz.

_(id, status, type, code, name, description, tax_free_cost_price, cost_price, tax_rate, tax, tax_free_sale_price, sale_price, profit, amount, unit)_

### Sadece ID numarası ile stok kartını çağırmak
<pre>
$product = get_product('63');
print_r($product);
// ID numarası 63 olan stok kartını çağıracaktır
</pre>

Eğer stok kartını bulamaz ise `return false;` dönecektir.