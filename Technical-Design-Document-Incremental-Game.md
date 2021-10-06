# Techincal Design Document Incremental Game(Firebase/Local)

## Content version History
| Time  | Ver | Author | Changes |
| ------------- | ------------- | ------------- | ------------- |
| 11 - 9 - 2021  | 0.0  | Charly J.A | Initial Document |
| 02 - 10 - 2021 | 1.0  | Charly J.A | Penambahan repository baru,gitignore,readme,penambahan 2 branch(local dan firebase) dan penambahan fitur untuk menyimpan local dan memaluli firebase       |

## Table of Content
1. Introduction  
1.1. Purpose & Objective  
1.2. Project Scope  
2. Technical Overview  
2.1. Target System Requirements  
2.2. Tools Used  
2.3. Engines & Middleware  
2.4. File Format  
2.5. Technical Code  
3. Technical Feature  
3.1 Passive koin/Autocollect koin  
3.1.1 Solution 1  
3.1.2 Solution 2  
3.1.3 Selected Implementation  
3.2.1 Solution 1  
3.2.2 Solution 2  
3.2.3 Selected Implementation  
4. Technical Design  
4.1. System Architecture  
4.2. Class Diagram  
4.3. Database Diagram  
5. Administrative Data  
5.1. Server  
5.2. Database  
5.3. Other  
6. Reusable Codes  
6.1. UserDataManager.Progress.Gold  
6.1.1. Description  
6.1.2. How to Use  
6.2. GameManager.AddGold(Double value)  
6.2.1. Description  
6.2.2. How to Use  
6.3. UserDataManager.Save(bool uploadToCloud = false)  
6.3.1. Description  
6.3.2. How to Use  


## 1. Introduction
Incremental game adalah game yang cara bermainnya di klik.Game ini merupakan yang gameplaynya terdiri atas pemain yang melakukan Tindakan simple yaitu dengan mengklik berulang terus menerus agar mendapat koin dan menupgrade koin yang bisa di ambil.

## 1.1 Purpose & Objective
Target dari game incremental ini untuk para user casual terutama penggemar passive kliker.Game ini dapat di mainkan di sela – sela waktu para user.Tujuan utama game ini untuk mendapatkan score dan mengupgrade agar koin yang di dapat bertambah banyak walaupun passive sampai tidak ada batasnya.

## 1.2 Project Scope
Pada game ini mengimplementasikan fitur – fitur sebagai berikut :
* Area permainan/playfield dengan klik mengunakan mouse.
* Koin
* Passive koin/koin otomatis
* Upgrade/peningkatan resource
* Papan pencapaian koin

## 2. Technical Overview
## 2.1 Target System Requirements
Platform/OS: Desktop, Window 10  
RAM: 16 gb  
## 2.2 Tool Used
| User | Tool | Use |
| ------------- | ------------- | ------------- |
| Prog  | Unity | Ver 2018.3.f1 |
| Prog | Visual Studio Code | 1.60.1 |
| Prog | Firebase | 8.3.0 |
## 2.3 Engines & Middleware
Pembuatan Singleton pada script yang dibuat.
## 2.4 File Format
| File Type | Extension | Description |
| ------------- | ------------- | ------------- |
| Asset | .png | Sprite used in game |
| Script | .cs | Scripts used by unity |
| json | .json | file used by firebase |
## 2.5 Technical Code
### 2.5.1 Technical specification
| Type | Description |
| ------------- | ------------- |
| Platform : | Desktop, Window 10 |
| Programming Language | C# |
## 3.Technical Feature
## 3.1 Passive koin/Autocollect koin
Pada game ini,Koin akan selalu ditambah dengan cara klik/tap pada area permainan/playfield namun akan membuang waktu untuk mengumpulkan koin sebanyak banyaknya
### 3.1.1 Solution 1
Game di berikan fitur upgrade penambahan koin,dengan ini user mampu meningkatkan system passive koin.Dengan ini user dapat mendapatkan koin passive yang lebih banyak dari sebelum upgrade.
### 3.1.2 Solution 2
Di dalam game,Ada fitu passive koin atau auto collect.Dengan ini user dapat mendapat koin dengan tanpa melakukan sesuatu hanya dengan menunggu koin sampai terkumpul.
### 3.1.3 Selected Implementation
Kedua solusi memiliki sisi fun terhadap user yang meningkatkan kemampuan klcik dalam mengumpulkan koin dengan atau tidak berinteraksi ke game.
## 3.2 Data Saving
Menyimpan data game Ketika game tidak mengulang dari awal lagi.
### 3.2.1 Solution 1
Menyimpan data ke local saat pemain memainkan game secara offline agar menyimpan data lebih cepat
### 3.2.2 Solution 2
Menyimpan data ke cloud firebase saat memainkan game secara online agar jika storage di computer/android hilang masih ada di database firebase
### 3.2.3 Selected Implementation
Kedua solusi bagus karena data bisa di simpan dengan cepat dengan local dan data ke cloud saat bermain perangkat lain atau clear storage device
## 4.Technical Design
## 4.1 Class Diagram
![classdiagramchar](https://user-images.githubusercontent.com/68793983/136179988-62d76af2-515b-4a60-8b4d-15fe33cc6cfd.png)
## 4.2 Activity Diagram
![dqaw](https://user-images.githubusercontent.com/68793983/136063752-c85e77a0-9701-4d1f-955b-8ba1715d14e6.png)
## 5 Administrative Data
## 5.1 server/cloud database
| Item | Value | Note |
| ------------- | ------------- | ------------- |
| Host Ip | Dyanamic ip | ip firebase berubah - ubah |
| Domain Name | gs://dilo---incremental-game-4007c.appspot.com | Storage Firebase |
| Google Firebase Account | charly.535180137@stu.untar.ac.id | Email Firebase |
## 6	Reusable Codes
## 6.1	UserDataManager.Progress.Gold
### 6.1.1	Description
Modul ini digunakan untuk menyimpan nilai koin emas dalam game ini. Jika pemain terus mengklik koin, nilai modul dapat meningkat, dan jika nilai modul digunakan untuk membeli/mengupgrade item, nilai modul dapat berkurang.
### 6.1.2	How to Use
Gunakan modul ini ketika kita ingin menambah atau mengurangi koin emas dalam permainan. Modul ini juga dapat digunakan untuk perbandingan harga komoditas. Contoh: jika nilai modul ini lebih kecil dari harga barang, maka kita tidak dapat membeli barang tersebut.
## 6.2	GameManager.AddGold(Double value)
### 6.2.1	Description
Modul ini digunakan untuk menambahkan nilai koin emas ke dalam game. Saat memanggil modul ini, nilai modul UserDataManager.Progress.Gold otomatis akan meningkat sesuai dengan nilai parameter, dan menyimpan pencapaian pemain dengan memanggil modul UserDataManager.Save(bool uploadToCloud = false).
### 6.2.2	How to Use
Gunakan modul ini saat kita ingin menambah/mengurangi koin emas di dalam game. Contoh penggunaannya adalah memanggil modul GameManager.Instance.AddGold (-upgradeCost) di skrip TapArea.CS setelah mengupgrade item, yang akan mengurangi nilai koin emas dalam game.
## 6.3	UserDataManager.Save(bool uploadToCloud = false)
### 6.3.1	Description
Modul ini digunakan untuk menyimpan pencapaian pemain ke penyimpanan lokal dan cloud. Dalam modul ini, Anda dapat memilih apakah akan menyimpan pencapaian pemain di cloud, tergantung pada nilai parameter itu sendiri.
### 6.3.2	How to Use
Bila ingin menyimpan suatu pencapaian pemain ke cloud atau local storage, maka kita tinggal memanggil modul tersebut. Apabila kita ingin menyimpannya ke cloud storage maka tinggal kasih nilai true pada parameter dalam modul.

