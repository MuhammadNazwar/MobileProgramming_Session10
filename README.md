# Session 10 - Aplikasi Ramalan Cuaca

## 1. Identitas Mahasiswa
**Muhammad Nazwar Abdillah Putra** - 41155050240029

## 2. Deskripsi Proyek
<p align="justify">
Aplikasi Ramalan Cuaca merupakan proyek pengembangan aplikasi mobile sederhana menggunakan framework React Native dan Expo dengan bahasa pemrograman TypeScript serta memanfaatkan Open-Meteo API sebagai layanan penyedia data cuaca. Praktikum ini bertujuan untuk memahami penerapan konsep integrasi API dalam pengembangan aplikasi mobile melalui pembuatan aplikasi yang dapat menampilkan informasi cuaca berdasarkan lokasi kota yang dicari oleh pengguna.
</p>
<p align="justify">
Dalam aplikasi ini, pengguna dapat mencari informasi cuaca berdasarkan nama kota. Aplikasi akan mengambil data lokasi menggunakan Geocoding API untuk memperoleh koordinat latitude dan longitude, kemudian menggunakan koordinat tersebut untuk mendapatkan informasi cuaca terkini melalui Open-Meteo API. Informasi yang ditampilkan meliputi nama kota, negara, suhu udara, kondisi cuaca, ikon cuaca, serta kecepatan angin. Pengembangan aplikasi mencakup pembuatan antarmuka pengguna (User Interface), pengelolaan state, penggunaan Fetch API untuk mengambil data, pengolahan respons JSON, serta integrasi layanan API untuk menampilkan informasi cuaca secara dinamis.
</p>

## 3. Fitur Utama
- **City Search:** Memungkinkan pengguna mencari informasi cuaca berdasarkan nama kota.
- **Current Temperature:** Menampilkan informasi suhu udara terkini dalam satuan derajat Celsius.
- **Weather Condition:** Menampilkan kondisi cuaca seperti Cerah, Berawan, Berkabut, Hujan, dan Badai Petir berdasarkan kode cuaca.
- **Weather Icon:** Menampilkan ikon yang sesuai dengan kondisi cuaca berdasarkan data yang diperoleh dari API.
- **Wind Speed:** Menampilkan informasi kecepatan angin dalam satuan km/jam.
- **Geocoding Integration:** Menggunakan Geocoding API untuk memperoleh koordinat lokasi berdasarkan nama kota yang dicari.
- **Loading Indicator:** Menampilkan indikator ketika aplikasi sedang mengambil data cuaca dari API.
- **Error Handling:** Menampilkan pesan kesalahan apabila kota tidak ditemukan atau terjadi kegagalan dalam mengambil data cuaca.

## 4. Teknologi yang Digunakan
| Teknologi | Kegunaan |
|---|---|
| React Native | Framework untuk pengembangan aplikasi mobile |
| Expo | Platform dan tool untuk mempermudah pengembangan serta menjalankan aplikasi React Native |
| TypeScript (.tsx) | Bahasa pemrograman untuk implementasi logika dan komponen aplikasi |
| Expo Router | Sistem navigasi dan pengelolaan halaman aplikasi |
| Open-Meteo API | Layanan untuk mengambil informasi cuaca terkini |
| Open-Meteo Geocoding API | API untuk mencari nama kota dan koordinat lokasi |
| Expo Vector Icons | Library untuk menampilkan ikon pada aplikasi |
| VSCodium | Code editor untuk menulis dan mengelola kode program |
| Node.js & npm | Lingkungan runtime dan pengelolaan dependency proyek |

## 5. Cara Instalasi dan Menjalankan Aplikasi
**Persyaratan:**
- Node.js dan npm.
- Expo CLI melalui NPX.
- VSCodium atau code editor lainnya.
- Expo Go pada perangkat Android atau emulator Android.
**Langkah-langkah instalasi:**
1. Clone repository dari GitHub.
   ```bash
   git clone https://github.com/MuhammadNazwar/MobileProgramming_Session10.git
   ```
2. Masuk ke direktori proyek.
   ```bash
   cd MobileProgramming_Session10
   ```
3. Instal seluruh dependency yang dibutuhkan.
   ```bash
   npm install
   ```
4. Instal Expo Vector Icons apabila belum tersedia pada proyek.
   ```bash
   npx expo install @expo/vector-icons
   ```
5. Buka proyek menggunakan VSCodium.
   ```bash
   codium .
   ```
6. Jalankan aplikasi menggunakan Expo.
   ```bash
   npx expo start
   ```
7. Setelah Expo berhasil dijalankan, scan QR Code menggunakan aplikasi Expo Go atau jalankan melalui emulator Android.
8. Aplikasi Ramalan Cuaca siap digunakan untuk mencari informasi cuaca berdasarkan nama kota.

## 6. Repository
**File utama:**
| Nama File | Keterangan |
|---|---|
| `app/index.tsx` | File halaman utama yang berisi implementasi antarmuka, pengelolaan state, serta proses pencarian dan penampilan informasi cuaca |
| `services/weatherApi.ts` | File yang berisi interface WeatherData dan fungsi untuk mengambil data lokasi serta informasi cuaca dari Open-Meteo API |
| `app.json` | File konfigurasi aplikasi Expo |
| `package.json` | File yang berisi informasi proyek, dependency, dan perintah untuk menjalankan aplikasi |
| `tsconfig.json` | File konfigurasi TypeScript |
| `assets/` | Folder yang menyimpan aset pendukung aplikasi |

## 7. Dokumentasi dan Demo
### A. Kota ditemukan ###
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/829ad102-dd49-4fb7-b0e7-0e925a555ec8" />
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/87d399c4-c7a3-436b-98be-d59e61df4b97" />
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/86b02125-82f1-4cd1-bd5c-51ee44b46b7a" />

<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/6b0b34de-4bd8-4bc1-a09d-258ef3df16e8" />
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/a8c8c68c-7f2c-414a-8d1c-aec1324805b5" />
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/05de6cb0-4302-4d89-8818-dbf18c656070" />

### B. Kota tidak ditemukan ###
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/d55c60a8-0432-45a8-abb6-c75e12110186" />
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/eb3a8916-e31b-4cda-ba73-7f9ec3b78941" />
<img width="310" height="778" alt="image" src="https://github.com/user-attachments/assets/53c13a89-fa8b-46d1-9045-4fb8c919a44a" />

---

## Kesimpulan
<p align="justify">
Melalui praktikum Session 10 ini, mahasiswa dapat memahami penerapan integrasi API dalam pengembangan aplikasi mobile menggunakan React Native, Expo, dan bahasa pemrograman TypeScript. Pembuatan aplikasi Ramalan Cuaca memberikan pemahaman mengenai penggunaan Fetch API, pengolahan data JSON, pengelolaan state menggunakan useState dan useEffect, serta proses pengambilan informasi lokasi dan cuaca berdasarkan nama kota.
</p>
<p align="justify">
Selain itu, praktikum ini juga memberikan pengalaman dalam mengintegrasikan Open-Meteo API dan Geocoding API untuk memperoleh informasi cuaca secara dinamis. Proyek ini menjadi salah satu bentuk penerapan pengembangan aplikasi mobile yang menggabungkan antarmuka pengguna, pengelolaan data, serta pemanfaatan layanan API sehingga aplikasi Ramalan Cuaca dapat menampilkan informasi suhu, kondisi cuaca, dan kecepatan angin sesuai lokasi yang dicari oleh pengguna.
</p>
