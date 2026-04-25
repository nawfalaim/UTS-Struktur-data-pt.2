Nama     : Keysha Nawfal Alim </br>
NPM      : 25161562017 </br>
Kelas    : 2A Informatika </br></br>
<img width="720" height="720" alt="WhatsApp Image 2026-04-24 at 00 47 31" src="https://github.com/nawfalaim/file-foto/blob/41be803a6f598b0d146117e9ea9b829fd493251f/pall.jpeg" />
</br></br>

# Fungsi Rekrusif
Fungsi rekursif adalah teknik pemrograman di mana sebuah fungsi memanggil dirinya sendiri secara langsung maupun tidak langsung untuk menyelesaikan masalah. Fungsi ini memecah masalah kompleks menjadi sub-masalah yang lebih kecil, mengulangi proses hingga mencapai kondisi berhenti (base case) agar tidak terjadi perulangan tak terbatas.

Untuk UTS part 2 pada mata kuliah Struktur Data ini, kita disuruh untuk membuat deret Fibonacci dengan menggunakan fungsi rekrusif. </br>
</br> </br>

## Deskripsi tugas
Barisan Fibonacci  0, 1, 1, 2, 3, 5, 8, 13, 21, …. Dapat dinyatakan secara rekursif sebagai berikut:
<img width="294" height="128" alt="2" src="https://github.com/nawfalaim/file-foto/blob/41be803a6f598b0d146117e9ea9b829fd493251f/tugas.jpeg" />
buat sebuah program Java yang dapat mencetak deret Fibonacci hingga suku ke-n menggunakan pendekatan rekursif
</br> </br>

## Code
import java.util.Scanner;

public class FibonacciRekursif {

    // fungsi rekursif
    public static int fibonacci(int n) {
        if (n == 0) {
            return 0;
        } else if (n == 1) {
            return 1;
        } else {
            return fibonacci(n - 1) + fibonacci(n - 2);
        }
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Masukkan jumlah suku Fibonacci: ");
        int n = input.nextInt();

        System.out.println("Deret Fibonacci hingga suku ke-" + n + " adalah:");

        for (int i = 0; i <= n; i++) {
            System.out.print(fibonacci(i) + " ");
        }

        input.close();
    }
}

</br> </br>

## Output
Jika user memasukkan n = 7
<img width="588" height="246" alt="Screenshot 2026-04-21 133453" src="https://github.com/nawfalaim/file-foto/blob/41be803a6f598b0d146117e9ea9b829fd493251f/7.jpeg" />

Jika user memasukkan n = 12
<img width="624" height="227" alt="Screenshot 2026-04-21 133513" src="https://github.com/nawfalaim/file-foto/blob/41be803a6f598b0d146117e9ea9b829fd493251f/12.jpeg" />

Jika user memasukkan n = 18
<img width="835" height="263" alt="Screenshot 2026-04-21 133536" src="https://github.com/nawfalaim/file-foto/blob/41be803a6f598b0d146117e9ea9b829fd493251f/18.jpeg" />