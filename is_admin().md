# is_admin()
Bu fonksiyon ile bir kullanıcının admin olup olmadığını kontrol edebilirsin. Fonksiyon bir tane parametre alır ve parametre yazmaz isek aktif olan kullanıcının parametresini alır. Fonksiyon sadece "süperadmin" ve "admin" yetkisine sahip kullanıcıları kontrol eder.

<pre>
if(is_admin())
{
     echo 'evet, bu admin.';
}
else
{
     echo 'hayır, bu admin değil.';
}
</pre>

Yukarıdaki örnekte aktif olan kullanıcın admin olup olmadığını kontrol ediyorduk. Şimdiki örneğimizde bir ID numarası belirteceğiz ve ID numarasına bağlı kullanıcının admin olup olmadığını kontrol edeceğiz.

<pre>
if(is_admin(29))
{
     echo $user_id.' ID numaralı kullanıcın yetki seviyesi: admin.';
}
</pre>

***

> _bu fonksiyon [user_helper.php](https://github.com/TilPark/tilpark/blob/master/application/helpers/user_helper.php) sayfasında._