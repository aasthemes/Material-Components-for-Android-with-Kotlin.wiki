![](http://stts.edu/img/logo%20copy.png)

Welcome to the Material-Components-for-Android-with-Kotlin wiki!

Struktur package : 

1. activity => Semua file activity masuk di package ini
2. utils => Semua file utility dalam bentuk class yang bisa dimanfaatkan masuk di package ini
3. ...
4. ...
5. ...


Aturan membuat file Activity baru :

1. Masuk package sesuai kelompok, contoh kelompok 2 berarti masuk ke 'activity.menu{nomor_kelompok}' _**(lihat gambar dibawah)**_
![](https://i.snag.gy/nyRPhv.jpg)
2. Tentukan nama activity yang diinginkan, contoh 'BasicButtonActivity' seperti gambar diatas, setiap nama class yang diinginkan harus ditambahkan 'Activity' diakhirnya, misal ingin membuat class activity dengan nama 'Halo' berarti menjadi 'HaloActivity'
3. ...
4. ...
5. ...


Aturan membuat file layout baru : 

1. Tentukan nama layout xml yang diinginkan, contoh 'activity_menu_2_basic_button.xml' seperti gambar dibawah ini, setiap nama layout harus dibuat sesuai format untuk memudahkan seperti ini 'activity_menu_{nomor_kelompok}_{nama layout yang dinginkan}.xml' berarti jika ingin membuat layout 'halo' berarti menjadi 'activity_menu_2_halo.xml'
![](https://i.snag.gy/jXCDpS.jpg)
2. ...
3. ...
4. ...
5. ...

File Penting : 

1. AndroidManifest.xml
Tambahkan activity yang sudah dibuat pada file ini
2. colors.xml
Untuk sample warna tidak perlu menambahkan key baru, didalam color.xml seudah disediakan berbagai pilihan warna yang bisa digunakan
3. dimens.xml
Untuk memudahkan mengatur spasi untuk ukuran padding dan margin kita buatkan pengaturan string yang bisa dipakai
4. strings-data.xml
Digunakan untuk menyimpan data dummy, memudahkan untuk generate data jika dibutuhkan
5. strings.xml
Digunakan untuk menyimpan file string untuk translasi bahasa

###########################################################################

Rebase
VCS --> Git --> Branches
then select origin/master --> Rebase

Check Remote Branch
git branch -vv   # doubly verbose!

###########################################################################

Setting your email address for a single repository

Setting your email address for a single repository
You can change the email address associated with commits you make in a single repository. This will override your global Git config settings in this one repository, but will not affect any other repositories.

Open Git Bash.

Change the current working directory to the local repository where you want to configure the email address that you associate with your Git commits.

Set an email address in Git. You can use your GitHub-provided no-reply email address or any email address.

git config user.email "email@example.com"
Confirm that you have set the email address correctly in Git:

git config user.email
email@example.com
Add the email address to your GitHub account by setting your commit email address on GitHub, so that your commits are attributed to you and appear in your contributions graph.