## Langkah - langkah membuat web aplikasi buku-alamat
1. Pastikan nodejs, npm, dan angular sudah terinstall

2. new projek di angular dengan nama buku-alamat = buka cmd masuk ke folder projek ketik "new ng buku-alamat" pada cmd, enter
_Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman._
_Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS._

3. Membuat template untuk aplikasi
* buka cmd masuk ke folder buku-alamat, ketikan perintah "ng add @angular/material",  enter
* pilih template yg akan di  gunakan, enter

4. Menerapkan template buku-alamat
* buka folder buku-alamat menggunakan sublime text,
* buka file app.module.ts dan import module -> seperti di bawah

import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
//MATERIAL DESIGN COMPONENT
import {MatToolbarModule} from '@angular/material/toolbar'; // tambahan baru
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MatToolbarModule // tambahan baru
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

4. Memasukkan komponen desain pada app.component.html
buka app.component.html, ketikan seperti di bawah

<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
![](img/md_component_toolbar.png)

5. membuat toolbar
* buka file app.component.css dan tambahkan css seperti di bawah
.spacer {
	flex-grow: 1;
}

6. Membuat Card daftar alamat
* buka app.module.ts, dan ketika seperti berikut
...
import {MatCardModule} from '@angular/material/card';
import {MatListModule} from '@angular/material/list';
import {MatIconModule} from '@angular/material/icon';
...
.
.
imports: [
..
MatCardModule,
MatListModule,
MatIconModule,
]

* Membuat desain card pada app. masukan dulu gambar beranama avatar.png ke folder src/assets.
buka file app.component.html dan kitikan seperti di bawah

<div class="container">
<mat-card>
<mat-card-header>
  <mat-card-title>Daftar Alamat</mat-card-title>
</mat-card-header>
<mat-card-content>
  <mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Nama Lengkap </h3>
      <p matLine>
        <span> nama@domain.com </span>           
      </p>           
    </mat-list-item>
  </mat-list>
 </mat-card-content>
</mat-card>
</div>

* tambahkan css seperti berikut, di app.component.css

.container{
padding: 50px 100px 50px 100px;
}

7. 
