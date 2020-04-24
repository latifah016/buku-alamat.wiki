## Langkah - langkah membuat web aplikasi buku-alamat
1. Pastikan nodejs, npm, dan angular sudah terinstall

2. new projek di angular dengan nama buku-alamat = buka cmd masuk ke folder projek ketik "new ng buku-alamat" pada cmd, enter
___Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.___
___Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.___

3. Membuat template untuk aplikasi
* buka cmd masuk ke folder buku-alamat, ketikan perintah "ng add @angular/material",  enter
* pilih template yg akan di  gunakan, enter

4. Menerapkan template buku-alamat
* buka folder buku-alamat menggunakan sublime text,
* buka file app.module.ts dan import module -> seperti di bawah

> import { BrowserModule } from '@angular/platform-browser';
> import { NgModule } from '@angular/core';
> import { AppRoutingModule } from './app-routing.module';
> import { AppComponent } from './app.component';
> import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
> //MATERIAL DESIGN COMPONENT
> import {MatToolbarModule} from '@angular/material/toolbar'; // tambahan baru
> @NgModule({
>   declarations: [
>     AppComponent
>   ],
>   imports: [
>     BrowserModule,
>     AppRoutingModule,
>     BrowserAnimationsModule,
>     MatToolbarModule // tambahan baru
>   ],
>   providers: [],
>   bootstrap: [AppComponent]
> })
> export class AppModule { }

4. Memasukkan komponen desain pada app.component.html
buka app.component.html, ketikan seperti di bawah

> <mat-toolbar color="primary">
>   Aplikasi Buku Alamat
> </mat-toolbar>
> ![](img/md_component_toolbar.png)

5. membuat toolbar
> * buka file app.component.css dan tambahkan css seperti di bawah
> .spacer {
> 	flex-grow: 1;
}

6. Membuat Card daftar alamat
* buka app.module.ts, dan ketika seperti berikut
> ...
> import {MatCardModule} from '@angular/material/card';
> import {MatListModule} from '@angular/material/list';
> import {MatIconModule} from '@angular/material/icon';
> ...
> .
> .
> imports: [
> ..
> MatCardModule,
> MatListModule,
> MatIconModule,
> ]

* Membuat desain card pada app. masukan dulu gambar beranama avatar.png ke folder src/assets.
buka file app.component.html dan kitikan seperti di bawah

> <div class="container">
> <mat-card>
> <mat-card-header>
>   <mat-card-title>Daftar Alamat</mat-card-title>
> </mat-card-header>
> <mat-card-content>
>   <mat-list>
>     <mat-list-item>
>       <img matListAvatar src="assets/avatar.png" alt="...">
>       <h3 matLine> Nama Lengkap </h3>
>       <p matLine>
>         <span> nama@domain.com </span>           
>       </p>           
>     </mat-list-item>
>   </mat-list>
>  </mat-card-content>
> </mat-card>
> </div>

* tambahkan css seperti berikut, di app.component.css

> .container{
> padding: 50px 100px 50px 100px;
> }

7. Membuat list menu
* ketik seperti di bawah
* Pada app.module.ts

> ...
> import {MatMenuModule} from '@angular/material/menu';
> ..
> .
> .

> @NgModule({
>   ...
>   imports: [
>     ...
>     MatMenuModule
>   ],
>   ...
> })
* Pada app.component.html

>  <mat-list>
>         <mat-list-item>
>           ...
>           .
>           .
>           <button mat-icon-button [matMenuTriggerFor]="menu">
>             <mat-icon>more_vert</mat-icon>
>           </button>
>           <mat-menu #menu="matMenu">
>             <button mat-menu-item>Detail</button>
>             <button mat-menu-item>Edit</button>
>             <button mat-menu-item>Delete</button>
>           </mat-menu>
>         </mat-list-item>
>  </mat-list>

8. membuat Dialog Penambahan Alamat
* menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

>  import {MatDialogModule} from '@angular/material/dialog';
>  import {MatFormFieldModule} from '@angular/material/form-field';
>  import {MatInputModule} from '@angular/material/input';
>  ...
>  @NgModule({
>   ...
>   imports: [
>     ...
>     MatDialogModule,
>     MatFormFieldModule,
>     MatInputModule,
>     ...
>   ],
>  ...
>  })

* Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
>  ng generate component tambah-alamat

* membuat atribut EntryComponents pada app.module.ts.

>  @NgModule({
>  ...
>  entryComponents:[
>     TambahAlamatComponent
>   ]
>   ...
>   })

* Mendesain tampilan html di file tambah-alamat.component.html, ketikan sbg berikut:

>  <h3 mat-dialog-title>Tambah Alamat Baru</h3>
> <div mat-dialog-content>
>     <mat-form-field style="width: 100%;">
>         <mat-label>Nama</mat-label>
>         <input matInput >
>     </mat-form-field>

>     <mat-form-field style="width: 100%;">
>         <mat-label>Alamat</mat-label>
>         <input matInput >
>     </mat-form-field>

>     <mat-form-field style="width: 100%;">
>         <mat-label>Kota</mat-label>
>         <input matInput >
>     </mat-form-field>

>     <mat-form-field style="width: 100%;">
>         <mat-label>Propinsi</mat-label>
>         <input matInput >
>     </mat-form-field>

>     <mat-form-field style="width: 100%;">
>         <mat-label>Kode Pos</mat-label>
>         <input matInput >
>     </mat-form-field>

>     <mat-form-field style="width: 100%;">
>         <mat-label>Nomer HP</mat-label>
>         <input matInput >
>     </mat-form-field>

>     <mat-form-field style="width: 100%;">
>         <mat-label>Email</mat-label>
>         <input matInput >
>     </mat-form-field>
> </div>
> <mat-dialog-actions>
>     <span class="spacer"></span>
>     <button mat-button mat-dialog-close>Batal</button>    
>     <button mat-raised-button color="primary" [mat-dialog-close]="true">Simpan</button>
>   </mat-dialog-actions>

* Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

>  import { Component } from '@angular/core';
>  //import modul dialog
>  import {MatDialog, MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
>  //import halaman dialog yang sudah dibuat pada tahap sebelumnya
> import {TambahAlamatComponent} from './tambah-alamat/tambah-alamat.component';
> @Component({
>   selector: 'app-root',
>   templateUrl: './app.component.html',
>   styleUrls: ['./app.component.css']
> })
> export class AppComponent {
>   constructor(
>   public dialog:MatDialog //menambahkan variabel dialog
>   ){}
>   //fungsi untuk menampilkan dialog penambahan alamat baru
>   buatAlamat()
>   {
> 		const dialogRef = this.dialog.open(TambahAlamatComponent, {
> 			width: '450px',      
> 		});
> 		dialogRef.afterClosed().subscribe(result => {
> 			console.log('Dialog ditutup');     
> 		});
>   	}
> }

* memanggil tambah alamat dengam mengitika seperti di bawah di folde app.component.html

>  <mat-toolbar color="primary">
>   <span>
>     Aplikasi Buku Alamat
>   </span>
>   <span class="spacer"></span>
>   <button mat-button (click)="buatAlamat()">Tambah Alamat</button>
> </mat-toolbar>

* Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
>  ng generate component detail-alamat

*Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

>  <h3 mat-dialog-title>Haryanto Effendi</h3>
> <div mat-dialog-content>
> <mat-list>
>     <h3 matSubheader>Detail Alamat</h3>
>     <mat-list-item>
>         <mat-icon matListIcon>call</mat-icon>
>         <h3 mat-line>087730300127</h3>
>         <mat-divider></mat-divider>
>     </mat-list-item>
>     <mat-list-item>
>         <mat-icon matListIcon>email</mat-icon>
>         <h3 mat-line>email@domain.com</h3>
>         <mat-divider></mat-divider>
>     </mat-list-item>
>     <mat-list-item>
>         <mat-icon matListIcon>place</mat-icon>
>         <h3 mat-line>Jl. Gaza no 34</h3>
>         <p mat-line>Kota Yogyakarta</p>
>         <p mat-line>Daerah Istimewa Yogyakarta</p>
>         <mat-divider></mat-divider>
>     </mat-list-item>
> </mat-list>
> </div>
> <mat-dialog-actions>
>     <span class="spacer"></span>
>     <button mat-button mat-dialog-close>Tutup</button>
>   </mat-dialog-actions>

* Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

> ...
> import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';
> ...
> export class AppComponent {
>   constructor(public dialog:MatDialog){}
>   ...
>   //membuka dialog detail alamat
> 	  detailAlamat()
> 	  {
> 	    const dialogRef = this.dialog.open(DetailAlamatComponent, {
> 	      width: '450px',      
> 	    });	
> 	    dialogRef.afterClosed().subscribe(result => {
> 	      console.log('The dialog was closed');     
> 	    });
> 	  }
> }

* memanggil detailAlamat() melalui tombol DETAIL pada list menu.

>  ...
>   <mat-menu #menu="matMenu">
>             <button mat-menu-item (click)="detailAlamat()">Detail</button>
>             <button mat-menu-item>Edit</button>
>             <button mat-menu-item>Delete</button>
>  </mat-menu>
>  ...

9. Membuat dialog konfirmasi hapus data