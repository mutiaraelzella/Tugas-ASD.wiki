Welcome to the Tugas-ASD wiki!

MENGENAL SIMPLE SEARCH & BINARY SEARCH

Chapter 1: Introduction to Algorithms
Algoritma bisa didefinisikan sebagai sekumpulan instruksi untuk menyelesaikan suatu task atau suatu tugas tertentu. Disini akan membahas sejumlah algoritma yang sengaja dipilih karena beberapa alasan alasan pertama adalah karena algoritma tersebut cepat lalu karena algoritma tersebut juga menyelesaikan problem-problem yang cukup menarik atau kombinasi dari keduanya. Disini kita juga tidak hanya mempelajari pyhton saja melainkan juga mempelajari bahasa pemrograman lainnya. 

**Binary Search** merupakan sebuah teknik pencarian data dengancara berulang kali membagi separuh dari jumlah data yang dicari sampai sehingga memperkecil lokasi pencarian menjadi satu data. Dengan teknik ini kita akan membuang setengah dari jumlah data. Apabila ditemukan kecocokan data maka program akan mengembalikan output, jika tidak pencarian akan terus berlanjut hingga akhir dari pembagian jumlah data tersebut. Binary search ini sendiri merupakan suatu algoritma dimana inputan dari algoritma ini adalah suatu list yang terdiri dari sejumlah elemen yang terurut. 
**Simple Search** adalah metode paling sederhana, yaitu dengan memasukkan kata kunci (Keywords), baik dari judul, pengarang, atau subjek. Anda dapat memasukkan lebih dari satu kata kunci dalam Simple Search untuk memperluas hasil pencarian.  

<img width="295" alt="Screenshot 2024-03-05 232931" src="https://github.com/mutiaraelzella/Tugas-ASD/assets/162337785/e4b898be-4df6-4ad2-8013-fd3fe616e010">

**Logaritma** merupakan kebalikan dari pemangkatan dari eksponensial.
<img width="155" alt="Screenshot 2024-03-05 233713" src="https://github.com/mutiaraelzella/Tugas-ASD/assets/162337785/7edc1f7d-f8fb-4059-a296-c3a99a1dd615">

**Binary Search in Pyhton** 
Contoh Binary Search menggunakan array
`low = 0
high = len(list) -1`
<img width="109" alt="Screenshot 2024-03-05 234628" src="https://github.com/mutiaraelzella/Tugas-ASD/assets/162337785/fc85cae4-c61a-48ee-b20f-441b9da2cd96">

`#Cari Elemen Tengah
mid = (low + high)/2
guess = list[mid]`

`if guess < item:
   low = mid + 1`
<img width="117" alt="Screenshot 2024-03-05 235341" src="https://github.com/mutiaraelzella/Tugas-ASD/assets/162337785/7633bc3e-a58c-443f-aedb-f851b5dde1f5">
`#Implementasi 
def binary_search(list, item):
  low = 0
  high = len(list)-1

  while low <= high:
    mid = (low + high)//2
    guess = list[mid]
    if guess == item:
      return mid
    if guess > item:
      high = mid -1
    else:
      low = mid + 1 
  return None

my_list = [1,3,5,7,9]
print(binary_search(my_list, 3)) # => 1`

`print(binary_search(my_list, -1))`

