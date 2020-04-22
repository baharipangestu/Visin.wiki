
Ada 3 framework yaitu Codeigniter Uikit dan Google Charts
Mengistall Codeigniter dengan cara pPilihlah Codeigniter 3.1.11 kemudian didownload. Setelah didownload extract file kemudian pindahkan ke xampp/htdocs lalu mengganti nama menjadi visin-gcharts
![4](https://user-images.githubusercontent.com/43957773/79943522-4ae80500-8493-11ea-9b2d-5be7a97c5847.png)

Mengistall Uikit setelah terinstall kemuadian di extract lalu membuat folder vendor pada proyek Codeigniter, didalam file Uikit terdapat folder CSS dan JS, kedua folder tersebuat yang akan dipindahkan ke dalam folder vendor.

![5](https://user-images.githubusercontent.com/43957773/79943528-4cb1c880-8493-11ea-9d2f-47bd1b8968b2.png)
![6](https://user-images.githubusercontent.com/43957773/79943529-4de2f580-8493-11ea-983f-eda5da947141.png)

Setelah itu buka file application/config/autoload.php. pada kode $autoload[‘helper’]=array() diganti menjadi $autoload[‘helper’]=array(url). Setalh itu buatlah file pada application-views dengan nama visin.php seperti dibawah ini
 
![7](https://user-images.githubusercontent.com/43957773/79943534-4f142280-8493-11ea-8e00-348a7a6b06b2.png)

Setelah itu buatlah file pada application/controller dengan nama Visin.php dan isi kode seperti gambar dibawah
![8](https://user-images.githubusercontent.com/43957773/79943537-50454f80-8493-11ea-817c-998ca41977b8.png)

Lalu update file pada application-config-router.php, pada kode $route[‘default_controller’] = ‘welcome’;
Pada bagian welcome di ganti menjadi ‘visin’

Mengistall google charts
Pada file application-view-visin.php di update seperti gambar yang ada di tutorial. Lalu mengakses dengan cara localhost/visin-gcharts setelah itu akan muncul tampilan ![9](https://user-images.githubusercontent.com/43957773/79943540-54716d00-8493-11ea-8699-e94880db7c6b.png)

Menyiapkan data dalam bentuk file JSON
Mengambil file JSON pada github  lalu download file tersebut dalam bentuk zib kemudian di extract setelah itu membuat file baru dalam visin-gcharts dengan nama assets dan file JSON dipindah ke dalam file assets yang telah dibuat.
![10](https://user-images.githubusercontent.com/43957773/79943544-563b3080-8493-11ea-9412-0887bc345b0d.png)

Setelah itu mengupdate file Visin.php yang berada dalam controller seperti dibawah ini
 gambar
Setelah itu buka browser dan akan muncul tampilan seperti dibawah 
 gambar
Lalu mengkonversikan data JSON menjadi Array PHP. Mengupdate Visin.php seperti gambar dibawah
 gambar
Menentukan layout visualisasi, mengupdate file visin.php seperti gambar dibawah
 gambar
Memvisualkan dengan google charts. Pada file controller/Visin.php seperti gambar dibawah
 gambar
selanjutnya pada file view-visin.php seperti digambar
 gambbra
ketika dijalankan di browser akan muncul gambar seperti dibawah 
 gambar
-	Penjualan berdasarkan sales, mengupdate file Visin.php pada controller seperti gambar dibawah
 gambar
Kemudian file visin.php yang berada pada view seperti dibawah
 gambar
Lalu hasilnya seperti digambar
 gambar
Data penjualan berdasarkan produk. Mengupdate file Visin.php yang berada pada controller seperti gambar dibawah
 gambar
Lalu file visin.php yang ada di views
 gamba
Hasilnya seperti gambar dibawah
 gambar
-	Data penjualan berdasarkan bulan ditahun tertentu, mengupdate file Visin.php pada controller
 gamvar
Dan update file visin.php pada views
 gamabr
Hasilnya seperti gambar dibawah
gamab
  
Hasil akhir
 gambar
 


