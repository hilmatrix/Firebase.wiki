Technical Design Document <BR>
**Incremental Game**

    1 Introduction 
Incremental Game merupakan sebuah permainan casual Click Game atau Tap Game dimana player diharuskan untuk klik berulang kali pada layar untuk bisa mendapatkan uang pada game yang selanjutnya digunakan pemain untuk menaikkan level Pekerja dari pemain. Game ini menerapkan pengecekan tombol untuk menambahkan uang,  pengecekan waktu interval untuk menghasilkan uang secara otomatis, membuat sistem Level Up, serta menerapkan Google Firebase untuk menyimpan  dan mengunduh progress pemain.

        1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual, terutama progression game agar dapat dimainkan di waktu luang para pemain.
Target utama dalam game ini adalah menaikkan level Pekerja setinggi-tingginya. Ketika permainan aktif, pemain dapat uang tiap interval waktu tertentu.
Pemain dapat klik atau tap layar di tengah untuk mendapatkan uang lebih cepat dibandingkan menunggu. 
Nilai uang yang didapat dari menunggu atau klik bisa dinaikkan dengan unlock serta menaikkan level  dari pekerja pemain.

        1.2  Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut : <BR>
    • Unlock dan Leveling Up pekerja. <BR>
    • Menambahkan uang sesuai dengan level pekerja.<BR>
    • Notifikasi penambahan uang ketika klik atau tap di tengah.<BR>
    • Notifikasi Achievement ketika Unlock pekerja.<BR>
    • Save dan Load<BR>

    2 Technical Overview
        2.1 Target System Requirements
Platform/OS: Minimum Android 4.1 (API Level 16)
RAM: 512MB
        2.2 Tools Used

        2.3 Engines & Middleware
Game akan digunakan menggunakan Unity dengan project 2D game. Game akan menggunakan Canvas, Image dan Button untuk berinteraksi dengan pemain.


![UML](https://raw.githubusercontent.com/hilmatrix/Firebase/cloud-save/Technical%20Document/DILO%20UML.jpeg)