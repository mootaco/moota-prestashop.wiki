#### Minimum Requirements

- PHP version: `5.6.0`
- Prestashop version: `1.7.0`

#### Instalasi

Plugin `MootaPay` ini untuk Prestashop.

Ada dua cara untuk instalasi plugin ini:

  1. Download & Extract
      - Unduh versi terbaru file `mootapay.zip` [disini](https://github.com/mootaco/moota-prestashop/releases/latest)
      - Extract menggunakan ZIP Extractor pilihan anda
      - Hasil extract merupakan folder dengan nama: `mootapay`
      - Salin (copy) folder ini ke folder `/modules` pada folder  
        teratas instalasi Prestashop anda.
      - [Konfigurasi](#konfigurasi) plugin ini

  2. Melalui Prestashop Plugins Marketplace
      - Belum di-publish, menyusul

#### Konfigurasi
  1. Di sidebar pada admin Prestashop anda,  
     cari menu `Modules > Modules & Services`, lalu masuk ke halaman tersebut.  
     ![Modules & Services di sidebar menu](https://i.imgur.com/uQ9qUy5.png)

  2. Cari: `moota` lalu klik `INSTALL`  
     ![cari: moota & INSTALL](https://i.imgur.com/s6N2lHE.png)

  3. Klik `CONFIGURE`  
     ![CONFIGURE](https://i.imgur.com/P3NAA2G.png)  

  4. Anda hanya perlu mengisi `*Api Key`, dan API Key ini dapat anda dapatkan  
     di url berikut: https://app.moota.co/settings?tab=api  
     ![settings: MootaPay](https://i.imgur.com/2gJQlXQ.png)

---

#### Penjelasan
Saat ini Plugin Prestashop MootaPay hanya dapat meng-handle ketika ada  
transaksi keuangan baru pada sistem Moota (Push Notification), tetapi untuk  
kedepannya akan ada penambahan berbagai fitur lainnya.
