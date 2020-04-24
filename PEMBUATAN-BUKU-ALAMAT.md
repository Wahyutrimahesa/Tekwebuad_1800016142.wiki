LANGKAH PEMBUATAN BUKU ALAMAT
1. buat folder Buku-Alamat dengan angular menggunakan perintah ng new buku-alamat
2. setelah itu kita pasangkan template nya dengan perintah ng add @angular/material
![80180685-81f21e00-862d-11ea-92c7-2e0c49a8adb8](https://user-images.githubusercontent.com/62319140/80235460-54888d00-868c-11ea-8ee6-b888061369fd.png)
3. pada app.module.ts masukan codingan seperti gambar
![80180781-ac43db80-862d-11ea-9e1a-912c28693183](https://user-images.githubusercontent.com/62319140/80235472-56eae700-868c-11ea-9621-3a470a20c7a2.png)
4. pada app.component.ts masukan fungsi" seperti dibawah
![80180844-d5646c00-862d-11ea-80c8-d7249ca2362b](https://user-images.githubusercontent.com/62319140/80235478-581c1400-868c-11ea-8c24-5f01ec386ba9.png)
![80180900-f88f1b80-862d-11ea-8928-c66496bc3417](https://user-images.githubusercontent.com/62319140/80235482-58b4aa80-868c-11ea-8cea-bd71eaed371f.png)
5. pada app.component.html
![80181067-53287780-862e-11ea-89b6-a17da043ac96](https://user-images.githubusercontent.com/62319140/80235486-59e5d780-868c-11ea-9aad-91f3b9072313.png)
6. dan pada app.component.css
![80181117-70f5dc80-862e-11ea-89b1-971cd250abce](https://user-images.githubusercontent.com/62319140/80235495-5baf9b00-868c-11ea-95c1-edf260b27955.png)
7. selanjutnya buat folder tambah-alamat dengan perintah ng g c tambah-alamat dan pada tambah-alamat.component.ts masukan coding dibawah ini
![80181283-badec280-862e-11ea-97f1-9b00604a8fe5](https://user-images.githubusercontent.com/62319140/80235498-5c483180-868c-11ea-9e46-e7616f993253.png)
8. pada tambah-alamat.component.html masukan codingan seperti dibawah
![80181342-db0e8180-862e-11ea-9478-b481dc02433e](https://user-images.githubusercontent.com/62319140/80235501-5d795e80-868c-11ea-8448-fae08aceff9f.png)
9. lalu buat juga folder detail-alamat dengan perintah ng g c detail-alamat dan pada detail-alamat.component.ts masukan coding seperti ini
![80181419-07c29900-862f-11ea-96e6-3daaebd5dab5](https://user-images.githubusercontent.com/62319140/80235503-5e11f500-868c-11ea-8834-658dce6f5678.png)
10. lalu buat juga folder detail-alamat dengan perintah ng g c detail-alamat dan pada detail-alamat.component.ts masukan coding seperti ini
![80181493-2cb70c00-862f-11ea-8499-95a763b2f2f5](https://user-images.githubusercontent.com/62319140/80235505-5eaa8b80-868c-11ea-9870-e93695c25972.png)
11. buat juga dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi dan pada dialog-konfirmasi.component.ts kita isikan seperti ini
![80181589-58d28d00-862f-11ea-9a87-85da06e0d172](https://user-images.githubusercontent.com/62319140/80235508-5fdbb880-868c-11ea-8e14-b38fc6231496.png)
12. dialog-konfirmasi.html
![80181769-acdd7180-862f-11ea-81aa-ce211984e800](https://user-images.githubusercontent.com/62319140/80235509-60744f00-868c-11ea-8f24-834e2e76ae48.png)
13. dialog-konfirmasi.html
![80181916-f62dc100-862f-11ea-919d-d232a7f63df7](https://user-images.githubusercontent.com/62319140/80235513-61a57c00-868c-11ea-852d-6a8352705ae8.png)
14. selanjutnya buat api.service.ts dengan perinta ng g service api lalu codingan dibawah diisikan pada api.service.ts
![80182783-dd260f80-8631-11ea-85d4-923961e305bb](https://user-images.githubusercontent.com/62319140/80235514-623e1280-868c-11ea-82a6-c780fe8d6cbd.png)
15. kita tambahkan codingan dibawah pada xampp\htdocs\rest-api\application\config\database.php
![80183529-2f1b6500-8633-11ea-9a80-26ca5cdb1740](https://user-images.githubusercontent.com/62319140/80235518-636f3f80-868c-11ea-8148-7e1c5a7520a5.png)
16. pada xampp\htdocs\rest-api\application\controllers\api.php tambahkan juga code seperti dibawah:
![80183589-4d816080-8633-11ea-9898-449fb0fd747f](https://user-images.githubusercontent.com/62319140/80235522-65390300-868c-11ea-86e6-65a025de54f9.png)

17. lalu bikin database buku_alamat dengan tabel alamat dan sesuaikan kolom seperti ini
![80183729-89b4c100-8633-11ea-85a7-7e3d45c999bf](https://user-images.githubusercontent.com/62319140/80235524-65d19980-868c-11ea-97fa-983426c6fc5f.png)
18. jalankan perintah ng build --base-href ./ dan pindahkan folder dist ke xampp/htdocs, ubah nama folder dist menjadi buku-alamat agar bisa dijalan dibrowser
![80183969-fd56ce00-8633-11ea-8b6f-902689bc1cfa](https://user-images.githubusercontent.com/62319140/80235528-6702c680-868c-11ea-802a-201c66a41a7a.png)
hasil network pada browser
![80184214-5e7ea180-8634-11ea-9189-6ce5c1e05d20](https://user-images.githubusercontent.com/62319140/80235531-679b5d00-868c-11ea-8b6e-893d5951801f.png)
berikut adalah hasil pembuatan aplikasi buku alamat saya :

Tambah alamat![wahyu 2](https://user-images.githubusercontent.com/62319140/80236673-096f7980-868e-11ea-836a-aa196ab2d804.jpg)
![wahyu 3](https://user-images.githubusercontent.com/62319140/80236678-0bd1d380-868e-11ea-8e2d-f627264e4090.jpg)
![wahyu 4](https://user-images.githubusercontent.com/62319140/80236681-0d030080-868e-11ea-8159-6b2249e0e388.jpg)
![wahyu 5](https://user-images.githubusercontent.com/62319140/80236684-0e342d80-868e-11ea-8d5d-9d255e0d85ba.jpg)
![wahyu 6](https://user-images.githubusercontent.com/62319140/80236686-0eccc400-868e-11ea-858f-76b3d25bb7bd.jpg)





