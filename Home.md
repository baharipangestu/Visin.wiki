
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
 ![11](https://user-images.githubusercontent.com/43957773/79943781-05780780-8494-11ea-819e-884a38c3cd3b.png)

Setelah itu buka browser dan akan muncul tampilan seperti dibawah 
![12](https://user-images.githubusercontent.com/43957773/79943784-06109e00-8494-11ea-92e3-4066951b62d9.png)

Lalu mengkonversikan data JSON menjadi Array PHP. Mengupdate Visin.php seperti gambar dibawah
![13](https://user-images.githubusercontent.com/43957773/79943802-11fc6000-8494-11ea-9887-b0d9908c00f1.png)

Menentukan layout visualisasi, mengupdate file visin.php seperti gambar dibawah
![14](https://user-images.githubusercontent.com/43957773/79943807-16287d80-8494-11ea-81d2-7e09c2141bdb.png)

Memvisualkan dengan google charts. Pada file controller/Visin.php seperti gambar dibawah
 ![15](https://user-images.githubusercontent.com/43957773/79943812-17f24100-8494-11ea-9408-f81d847825d5.png)

selanjutnya pada file view-visin.php seperti digambar
![16](https://user-images.githubusercontent.com/43957773/79943815-19236e00-8494-11ea-85f5-52b2ce5da07e.png)

ketika dijalankan di browser akan muncul gambar seperti dibawah 
![17](https://user-images.githubusercontent.com/43957773/79943819-1de82200-8494-11ea-8a0b-7455ec51badc.png)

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
 


