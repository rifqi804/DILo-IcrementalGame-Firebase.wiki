# Content History Version
| Time  | Ver |	Author | Changes/Improvement |
| ---- | :----: | :----: | :----: |
12/09/2021 | 0.01 | Rifqi Andhika Pratama | Game Build
03/10/2021 | 0.02 | Rifqi Andhika Pratama | Menambahkan Firebase


# 1. Introduction
- Incremental game biasa disebut dengan game idle atau game clicking yang dimana mekanisme dari gameplay-nya hanya dengan meng-click jika itu pc atau men-tap layar jika di android/ios secara berulang-ulang.

> ## 1.1 Purpose & Objective
- Target utama untuk game ini adalah pemain yang menyukai game idle dan menyukai grinding di setiap permainannya.

- Tujuan dari game ini adalah mengumpulkan resource atau in-game currency sebanyak - banyaknya untuk dapat mengupgrade skill atau hal lainnya yang dapat menambah keseruan dalam bermain.

> ## 1.2 Project Scope
 Dalam game ini akan di implementasikan beberapa fitur:
 * Tap/Clicking coin
 * Upgrade yang bisa membuat koin yang dihasilkan lebih banyak
 * Auto collect
 * Achievement

***

# 2. Technical Overview
> ## 2.1 Target System Requirements
- Platform:  Android
- RAM: 512

> ## 2.2 Tool Used
| Users        | Tool           | Use  |
| ------------- |:-------------:| :-----:|
| Programmer      | Unity | 2018.3.3f1 |
| Programmer      | Java SDK | jdk_v1.8.0 and jre_v1.8.0 |
| Programmer      | Firebase | Google Firebase |


> ## 2.3 Engines & Middleware
 - Game ini dibuat dengan menggunakan Unity2D game engine. Dan menggunakan firebase sebagai tempat penyimpanan untuk progress dari permainan user.

> ## 2.4 File Format
|         |            |   |
| ------------- |:-------------:| :-----:|
| Asset      | .png | Image used in game |
| Script      | .cs | Game script |

> ## 2.5 Technical Code
| Platform      | Android Mobile    |   
| ---------------- |:-------------:| 
| Programming Language      | C# |

***
# 3. Technical Feature
## 3.1 Tap/Clicking Objek Koin dan Upgrade
- Pada game, objek koin dapat di tekan atau di tap yang akan menghasilkan penambahan pada koin yang dikumpulkan, dan juga ada fitur upgrade yang juga dapat ditekan yang nantinya akan memberikan efek untuk koin yang dihasilkan pada saat menekan layar bertambah lebih banyak


### 3.1.1 Implementasi Tap Text
- Angka koin yang didapat akan tampil melayang beberapa saat untuk memberi tahu ke pemain berapa banyak koin yang didapat pada saat menekan layar.


### **3.1.2 Solution** 
- Membuat sebuah game script bernama game manager yang nantinya akan mengatur tampilan layar permainan pada saat game dimulai dan menampilkan jumlah koin yang didapat pemain setiap kali menekan layar.





## 3.2 Upgrade Yang berguna Untuk Menambah Koin yang Akan didapatkan
- Fitur upgrade ditambahkan untuk mempermudah pemain dalam permainan sehingga terdapat tujuan yang didapat selama memainkan game yaitu untuk mengupgrade dan mendapat lebih banyak koin.


### **3.2.1 Implementasi List Upgrade**
- Menambahkan sebuah tampilan list yang berisi upgrade yang bisa dilakukan dan efek yang akan berpengaruh jika kita melakukan upgrade tersebut serta persyaratan yang harus dipenuhi untuk melakukan upgrade

***
# 4. Technical Design
> ## 4.1 Class Diagram
![](https://github.com/rifqi804/DILo-IcrementalGame-Firebase/blob/pic/Diagram%20Class.png)
> ## 4.2 Activity Diagram
![](https://github.com/rifqi804/DILo-IcrementalGame-Firebase/blob/pic/Activity%20Diagram.png)

***

# 5. Administrative Data
> ## 5.1 Other
|  Item             |  Value         |       Note      |
|:--------------|:---------:|:-----------:|
|   Google Firebase            |   Account Google        |    Masuk Menggunakan Acount Google        |
|  Username             |   Rifqi Andhika Pratama        |   Owner          |
|  Username             |    mentordga@gmail.com       |     Editor        |

***

# 6. Other Notes





