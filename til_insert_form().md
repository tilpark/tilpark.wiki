##Açıklama
"*til_forms*" tablosuna veri ekler.

##Kullanımı
`til_insert_form($args);`

##Parametreler
**$args** (array) (gerekli)

'*til_forms*' tablosundaki sütun isimlerini referans alarak dizin halinde değer gönderebilirsiniz.

##Örnekler
    `$args['account_name'] = 'Mustafa Tanrıverdi';`
    `$args['account_gsm'] = '5321234567';`
    `if($insert_id = til_insert_form($args)) {`
    	`echo 'basarili';`
    `} else {`
    	`echo 'basarisiz';`
    `}`
