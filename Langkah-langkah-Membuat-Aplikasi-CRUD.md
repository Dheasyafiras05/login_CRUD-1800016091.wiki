1. Langkah pertama yang dilakukan yaitu membuat halaman untuk tambah data dengan membuat file baru pada View dengan nama add_user_view.php 
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/1#issue-658328241
Dari kode diatas akan menampilkan halaman untuk tambah data sebagai berikut :
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/2#issue-658328995

2. Kemudian menambahkan dungsi add_new pada user.php yang berada di controllers.
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/3#issue-658330104

3. Tambahkan juga fungsi saveUser pada UserModel.php yang berada pada folder Models
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/4#issue-658330999

4. Untuk menambahkan link tambah data dapat dilakukan dengan menambahkan kode pada user_view.php sebagai berikut :
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/5#issue-658331698

5. Maka pada tampilan akan muncul tag untuk menambah data 
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/6#issue-658332606

6. Pada saat melakukan tambah data, data juga akan ter-update pada database yang telah dibuat.
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/7#issue-658333969

7. Langkah selanjutnya setelah membuat fungsi dan tampilan untuk menambah data user, selanjutnya adalah membuat halaman untuk mengedit atau mengupdate data user. Yang pertama adalah dengan menambahkan fungsi untuk edit dan update pada user.php yang berada pada folder controllers. 
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/8#issue-658335425

8. Selanjutnya adalah membuat tampilan untuk pilihan edit dengan membuat file baru dengan nama edit_user_view.php pada folder views, seperti berikut :
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/9#issue-658336175

9. Setelah membuat tampilan dan fungsi untuk edit dan update selanjutnya adalah menambahkan link untuk memanggil form edit pada user_view.php, sebagai berikut:
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/10#issue-658337075
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/11#issue-658338434

10. Tambahkan juga fungsi updateUser pada UserModel.php yan akan dipanggil dari controller User.php ketika melakukan update data ke database.
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/12#issue-658339411

11. Berikut tampilan untuk halaman edit user :
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/13#issue-658342472

12. Langkah yang terakhir adalah membuat tag untuk pilihan delete atau menghapus salah satu data. Dalam hal ini sebelum menghapus akan terdapat alert untuk konfirmasi penghapusan dari data tersebut. Terlebih dahulu tambahkan fungsi untuk delete dalam controller User.
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/14#issue-658343195


13. Kemudian tambahkan juga fungsi untuk delete pada UserModel 
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/15#issue-658343807

14. Untuk menambahkan link delete pada tampilan utama dapat menambahkan kode pada user_view.php, sebagai berikut :
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/16#issue-658344527
Sehingga pada tampilan utama akan terdapat tag link untuk delete.
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/17#issue-658345813

15. Kemudian untuk menambahkan alert konfirmasi sebelum menghapus data dapat menambahkan kode onclick pada link delete yang ada pada user_view.php, seperti berikut :
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/18#issue-658346618
Maka sebelum menghapus data akan muncul popup untuk mengkonfirmasi penghapusan.
https://github.com/Dheasyafiras05/login_CRUD-1800016091/issues/19#issue-658347254

