# **Technical Design Document**

![](RackMultipart20211006-4-1xw0cjm_html_16f89748a8082b37.png)

# **[Incremental Game]**

**Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **11/09/2021** | V0.1 | Diffran Nur Cahyo | Initial Document |
| **03/10/2021** | V1.0 | Diffran Nur Cahyo | Menambahkan save data local dan cloud |

**Table of Content**

[Template Version history](about:blank)[1](about:blank)

[Content version history](about:blank)[2](about:blank)

[Table of Content](about:blank)[3](about:blank)

[1Introduction](about:blank)[4](about:blank)

[2Technical Overview](about:blank)[4](about:blank)

[2.1Target System Requirements](about:blank)[4](about:blank)

[2.2Tools Used](about:blank)[4](about:blank)

[2.3Engines &amp; Middleware](about:blank)[5](about:blank)

[2.4File Format](about:blank)[5](about:blank)

[2.5Technical Code](about:blank)[5](about:blank)

[3Technical Feature](about:blank)[5](about:blank)

[3.1Feature A](about:blank)[5](about:blank)

[3.2Feature B](about:blank)[6](about:blank)

[4Technical Design](about:blank)[6](about:blank)

[4.1System Architecture](about:blank)[6](about:blank)

[4.2Class Diagram](about:blank)[7](about:blank)

[4.3Database Diagram](about:blank)[8](about:blank)

[5Administrative Data](about:blank)[8](about:blank)

[5.1Server](about:blank)[8](about:blank)

[5.2Database](about:blank)[8](about:blank)

[5.3Other](about:blank)[8](about:blank)

[6Reusable Codes](about:blank)[8](about:blank)

[6.1FB Module](about:blank)[8](about:blank)

[6.2Blablabla Module](about:blank)[9](about:blank)

[7Other Notes](about:blank)[9](about:blank)

￼

1. **Introduction**

Incremental game merupakan sebuah game yang dimana si pemain atau player hanya klik atau tap layar pada area tertentu untuk menambah koin, game ini menggunakan auto-collect system agar ketika player tidak tap layar game ini tetap berjalan.

  1. _ **Purpose &amp; Objective** _

Incremental game ditargetkan untuk pemain yang ingin menghabiskan waktunya pada saat waktu luang dan ingin menghilangkan penat pada saat kesibukan yang melanda.

  1. _ **Project Scope** _

Game ini diimplementasikan dengan fitur-fitur:

- Tap collection
- Unlock and upgrade level
- Achievement
- Auto-collect

2. **Technical Overview**
  2.1. _ **Target System Requirements** _

**Platform/OS** : Windows XP/7/8/8.1/10, Android 4.4 ke atas

**RAM** : Windows 512MB, Android 512MB

  2.2. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Programming** | Unity 3D Engine | **Unity 2019.4.28** |
| **Programming** | Android SDK + OpenJDK |
 |
| **Programming** | Android NDK |
 |
| **Service** | Firebase | **8.3.0** |

  2.3. _ **Engines &amp; Middleware** _

Game incremental ini dibuat menggunakan Unity 3D Engine. Game ini berbentuk 2D

  2.4. _ **File Format** _

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Gamvar yang dipakai dalam game |
| **Scripts** | .cs | Script Game |

  2.5. _ **Technical Code** _
    2.5.1. **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform** | Windows, Android |
| **Programming language** | C# |

3. **Technical Feature**
  3.1. _ **Fitur A** _

_Penjelasan fitur dan problem yang dihadapi, dan solusinya_

    3.1.1. **Solution 1**

Tap collect ditambahkan agar player dapat tap untuk menghasilkan coin

    3.1.2. **Solution 2**

Tap area ditambahkan agar player dapat memainkannya hanya dengan tap pada area tertentu.

    3.1.3. **Selected Implementation**

Auto-collect system diterapkan agar player bisa tetap mengumpulkan resource secara otimatis tanpa perlu tap terus.

4. **Technical Design**
  4.1. _ **Class Diagram** _

  4.2. _ **Activity Diagram** _

5. **Administrative Data**
  5.1. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google store account |
 |
 |
| Username |
 |
 |
| Password |
 |
 |

6. **Reusable Codes**

- cs : Digunakan untuk mengatur achievement, menampilkan pop up notifikasi achievement, dan mengatur tipe-tipe achievement.

- cs : Digunakan untuk mengatur resource config, resource parent, resource prefab, tap text prefab, gold idon, gold info, dan auto collect info.

- cs : Digunakan untuk menampilkan teks ketika player meng-klik coin.

- cs : Digunakan untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost.

- cs : Digunakan untuk menganalisis game dan para player yang sedang online.
