# <h1 align="center">Laporan Praktikum Modul 10 - TREE (Bagian Pertama)</h1>
<p align="center">Hilman Kanzi - 109082500214</p>

## Dasar Teori
Struktur data tree (pohon) adalah struktur data non-linier yang menyusun data secara hierarkis. Secara matematis, pohon didefinisikan sebagai graf tak-berarah yang terhubung dan tidak mengandung sirkuit [1]. Berbeda dengan array atau linked list yang datanya tersusun berurutan, data pada tree tersusun bercabang dari satu simpul utama ke simpul-simpul di bawahnya. Pada praktikum Modul 10 ini, tree diimplementasikan dalam bahasa C++ menggunakan pointer (linked list) dan fungsi-fungsi rekursif.

### A. Tree dan Binary Tree<br/>

#### 1. Terminologi Tree
Sebuah tree terdiri dari kumpulan node (simpul) yang dihubungkan oleh edge (sisi). Istilah yang digunakan pada praktikum ini adalah sebagai berikut:

1.Root: node paling atas yang tidak memiliki parent.
2.Parent dan Child: node yang berada tepat di atas disebut parent, dan node yang berada tepat di bawahnya disebut child.
3.Sibling: node-node yang memiliki parent yang sama.
4.Leaf: node yang tidak memiliki child.
5.Subtree: tree kecil yang berakar pada salah satu node, misalnya subtree kiri dan subtree kanan.
6.Depth/Height: panjang lintasan terpanjang dari root ke leaf. Jumlah level pada tree menentukan kecepatan operasi, karena waktu operasi pada tree pencarian biner sebanding dengan tinggi pohonnya [1].
#### 2. Binary Tree
Binary tree adalah tree yang setiap node-nya memiliki paling banyak dua child, yaitu child kiri (left) dan child kanan (right). Pada praktikum ini binary tree direpresentasikan dengan linked list, yaitu setiap node berupa struct yang berisi data (info atau angka) beserta dua pointer left dan right. Pointer yang bernilai Nil (NULL) menandakan bahwa node tidak memiliki child pada sisi tersebut. Seluruh tree diakses melalui pointer ke node root.
#### 3. Rekursi pada Tree
Tree memiliki sifat rekursif, karena setiap subtree dari sebuah node juga merupakan tree. Oleh karena itu hampir semua operasi pada tree (insert, search, traversal, menghitung jumlah node, dan menghitung kedalaman) paling natural ditulis secara rekursif. Fungsi rekursif harus memiliki base case (kondisi berhenti, pada tree biasanya root == Nil) dan recursive case (pemanggilan diri sendiri pada subtree yang lebih kecil) [3].

### B. Binary Search Tree (BST)<br/>

#### 1. Properti BST
Binary Search Tree adalah binary tree dengan properti tambahan: semua node pada subtree kiri bernilai lebih kecil dari node akar, semua node pada subtree kanan bernilai lebih besar dari node akar, dan subtree kiri serta kanan juga merupakan BST [1]. Properti ini membuat pencarian dapat dilakukan seperti binary search, yaitu pada tiap perbandingan setengah bagian pohon dapat diabaikan. Pada kondisi rata-rata, operasi pencarian, penambahan, dan penghapusan memiliki kompleksitas O(log n), sedangkan pada kondisi terburuk (tree menjadi miring seperti linked list) kompleksitasnya menjadi O(n), sebab kompleksitasnya bergantung pada tinggi tree [1][3].
#### 2. Operasi Dasar pada BST
1.Insert: bandingkan nilai baru dengan node saat ini. Jika lebih kecil, lanjut ke kiri. Jika lebih besar, lanjut ke kanan. Node baru disisipkan ketika menemukan posisi yang masih kosong. Jika nilainya sama dengan node yang sudah ada, maka tidak ada yang dilakukan [1].
2.Search: proses perbandingan yang sama seperti insert, sampai nilai ditemukan atau mencapai Nil (tidak ditemukan) [1].
3.Delete: terdapat tiga kasus, yaitu menghapus leaf, menghapus node dengan satu child (diganti dengan child-nya), dan menghapus node dengan dua child (diganti dengan node penerus/predesesor dari subtree yang sesuai) [1].
#### 3. Traversal Tree
Traversal adalah proses mengunjungi setiap node pada tree tepat satu kali. Pada binary tree terdapat tiga traversal depth-first, yaitu pre-order (root, kiri, kanan), in-order (kiri, root, kanan), dan post-order (kiri, kanan, root) [2]. Pada BST, traversal in-order menghasilkan data yang terurut menaik [3]. Pre-order berguna misalnya untuk menyalin tree, dan post-order berguna misalnya untuk menghapus seluruh tree, karena child harus dihapus sebelum parent-nya.

## Guided 1

### 1. rekursif.h

```C++
#ifndef REKURSIF_H
#define REKURSIF_H

// Deklarasi fungsi rekursif pangkat 2.
int pangkat_2(int x);

#endif
```
## penjelasan 
File header ini berisi deklarasi (prototype) fungsi pangkat_2(int x) yang akan dihitung secara rekursif. Baris #ifndef REKURSIF_H, #define REKURSIF_H, dan #endif merupakan include guard agar isi header tidak terbaca dua kali saat proses kompilasi. Dengan memisahkan deklarasi pada header dan implementasi pada file .cpp, program menjadi lebih modular.

### 2. rekursif.cpp

```C++
#include "rekursif.h"

//Implementasi fungsi rekursif pangkat 2.
int pangkat_2(int x) {
    // Kondisi khusus (base case)
    if (x == 0) {
        return 1;
    }
    // Pemanggilan fungsi itu sendiri (recursive case)
    else {
        return 2 * pangkat_2(x - 1);
    }
}
```
## penjelasan 
File itu berisi implementasi fungsi pangkat_2 untuk menghitung 2 pangkat x. Base case adalah ketika x == 0, fungsi mengembalikan 1 (karena 2⁰ = 1). Recursive case adalah ketika x > 0, fungsi mengembalikan 2 * pangkat_2(x - 1). Sebagai contoh, untuk x = 3 pemanggilannya adalah pangkat_2(3) = 2 * pangkat_2(2) = 2 * 2 * pangkat_2(1) = 2 * 2 * 2 * pangkat_2(0) = 2 * 2 * 2 * 1 = 8. Setiap pemanggilan mengurangi x sebesar 1 sehingga pasti berakhir di base case. Guided ini berfungsi sebagai pengantar konsep rekursi yang dipakai pada operasi-operasi tree.

### 3. main.cpp

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
  int x;

  cout << "Menghitung pangkat 2 secara rekursif" << endl;
  cout << "Masukkan nilai x: ";
  cin >> x;

  if (x < 0) {
    cout << "Nilai x harus lebih besar atau sama dengan 0." << endl;
  } else {
    cout << "2" << x << " = " << pangkat_2(x) << endl;
  }

  return 0;
}
```
## penjelasan
Program utama meminta pengguna memasukkan nilai x. Jika x < 0, program menampilkan pesan bahwa nilai harus lebih besar atau sama dengan 0, karena fungsi hanya valid untuk pangkat bilangan bulat non-negatif. Jika valid, program memanggil pangkat_2(x) dan menampilkan hasilnya ke layar.

## Guided 2

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL

#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
  int angka;
  node left, right;
};

typedef node BinTree;

bool IsEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif
```
## penjelasan
Header ini mendefinisikan ADT Binary Search Tree. struct BST merepresentasikan satu node yang berisi data bertipe int (angka) dan dua pointer, yaitu left dan right. typedef struct BST *node membuat node sebagai alias pointer ke struct tersebut, dan typedef node BinTree membuat BinTree sebagai tipe untuk pointer root. Macro #define Nil NULL dipakai sebagai penanda pointer kosong. Header juga mendeklarasikan seluruh operasi, yaitu pembuatan tree (createTree, isEmpty), alokasi memori (alokasi, dealokasi), operasi data (insertNode, searchByData, deleteNode), traversal (preOrder, inOrder, postOrder), serta operasi bantu (mostLeft, mostRight, deleteTree, size, height).

### 1. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}
```
## penjelasan
File ini berisi implementasi seluruh operasi BST:

1.isEmpty dan createTree: memeriksa apakah tree kosong dan menginisialisasi root menjadi Nil.
2.alokasi dan dealokasi: membuat node baru dengan new (left dan right diisi Nil) dan membebaskan memori dengan delete.
3.insertNode: secara rekursif membandingkan data baru dengan node saat ini, lalu bergerak ke kiri jika lebih kecil atau ke kanan jika lebih besar, dan menempatkan node ketika menemukan posisi Nil. Data yang sama dengan node yang sudah ada diabaikan.
4.searchByData: menelusuri tree secara iteratif sambil mencatat parent. Jika data ditemukan, program menampilkan data, parent, sibling, serta child kiri dan kanan.
5.preOrder, inOrder, postOrder: traversal rekursif dengan urutan root-kiri-kanan, kiri-root-kanan, dan kiri-kanan-root.
6.deleteNode: mencari node yang akan dihapus lalu menangani empat kasus, yaitu leaf, hanya punya anak kanan, hanya punya anak kiri, dan punya dua anak. Pada kasus dua anak, data node diganti dengan data successor (mostLeft dari subtree kanan), kemudian node successor tersebut dihapus.
7.mostLeft dan mostRight: menelusuri pointer left atau right sampai paling ujung untuk mendapatkan nilai terkecil atau terbesar.
8.deleteTree: menghapus seluruh node secara post-order (anak dihapus lebih dulu, baru parent).
9.size: menghitung jumlah node dengan rumus 1 + size(kiri) + size(kanan).
10.height: menghitung tinggi tree dengan mengambil nilai terbesar antara tinggi subtree kiri dan kanan ditambah 1. Tree kosong bernilai -1.

### 1. main.cpp

```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (tree == nullptr)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}
```
## penjelasan
Program utama berupa menu interaktif yang diulang dengan do-while sampai pengguna memilih 0. Pilihan menu diproses dengan switch-case: 1 untuk insert node, 2 untuk delete node, 3 untuk mencari data, 4-6 untuk menampilkan traversal PreOrder, InOrder, dan PostOrder, 7 untuk size (jumlah node), 8 untuk height, 9 dan 10 untuk menampilkan mostRight dan mostLeft, serta 11 untuk menghapus seluruh tree. Sebelum menampilkan atau menghapus data, program memeriksa apakah tree kosong agar tidak mengakses pointer Nil. Dengan menu ini seluruh fungsi pada ADT bst.h dapat diuji secara langsung. 

## Unguided 

### 1. (Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file “bstree.h”. Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”.)

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

#endif
```
### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}
```
### main.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}
```
### Output Unguided 1 :

##### Output 1
![Screenshot Output Unguided 2_1](hasil-unguided1.png)

## penjelasan unguided 1 
Soal ini meminta pembuatan ADT Binary Search Tree dengan linked list, yang dipisah menjadi bstree.h (deklarasi), bstree.cpp (implementasi), dan main.cpp (pengujian). Pada bstree.h, node didefinisikan sebagai struct Node dengan field info bertipe infotype (alias int) serta pointer left dan right, sedangkan address adalah alias pointer ke Node.

Fungsi yang diimplementasikan pada bstree.cpp:

alokasi(x): membuat node baru berisi x dengan kedua child Nil.
insertNode(root, x): menyisipkan x secara rekursif sesuai aturan BST (kecil ke kiri, besar ke kanan, duplikat diabaikan). Parameter root bertipe reference (address &) agar perubahan pointer terbawa ke pemanggil.
findNode(x, root): mencari node bernilai x secara rekursif dan mengembalikan alamat node tersebut, atau Nil jika tidak ada.
printInorder(root) dan InOrder(root): mencetak isi tree secara in-order (kiri, root, kanan). Karena tree berbentuk BST, hasil cetakan selalu terurut menaik.

Pada main.cpp, root diinisialisasi Nil, beberapa data dimasukkan dengan insertNode, lalu tree dicetak dengan InOrder. Hasil yang tampil pada terminal adalah deretan angka yang terurut menaik dan tanpa duplikat, sesuai sifat BST.

### 2. ( Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut: fungsi hitungJumlahNode( root:address ) : integer /* fungsi mengembalikan integer banyak node yang ada di dalam BST*/, fungsi hitungTotalInfo( root:address, start:integer ) : integer /* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST*/, fungsi hitungKedalaman( root:address, start:integer ) : integer /* fungsi rekursif mengembalikan integer kedalaman maksimal dari binary tree */.)

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

#endif
```
### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int kiri = hitungKedalaman(root->left, start + 1);
        int kanan = hitungKedalaman(root->right, start + 1);
        if (kiri > kanan) {
            return kiri;
        } else {
            return kanan;
        }
    }
}
```
### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 1);
    insertNode(root, 2);
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 5);
    insertNode(root, 3);
    insertNode(root, 6);
    insertNode(root, 7);
    InOrder(root);
    cout << "\n";
    cout << "kedalaman : " << hitungKedalaman(root, 0) << endl;
    cout << "jumlah node : " << hitungNode(root) << endl;
    cout << "total : " << hitungTotal(root) << endl;
    return 0;
}
```
### Output Unguided 2 :

##### Output 1
![Screenshot Output Unguided 2_1](hasil-unguided2.png)

## penjelasan unguided 2
Pada soal ini ditambahkan tiga fungsi rekursif untuk menganalisis tree:
hitungJumlahNode(root): jika root == Nil mengembalikan 0, selain itu mengembalikan 1 + hitungJumlahNode(kiri) + hitungJumlahNode(kanan). Fungsi hitungNode hanyalah pembungkus (wrapper) dari fungsi ini.
hitungTotalInfo(root, start): menjumlahkan seluruh nilai info pada tree. Jika root == Nil mengembalikan start, selain itu mengembalikan root->info ditambah total subtree kiri dan kanan. Fungsi hitungTotal memanggilnya dengan start = 0.
hitungKedalaman(root, start): start adalah level saat ini. Jika root == Nil mengembalikan start, selain itu memanggil dirinya pada anak kiri dan kanan dengan start + 1, lalu mengambil nilai yang lebih besar. Hasilnya adalah jumlah node pada lintasan terpanjang dari root ke leaf.

Pada main.cpp, data yang dimasukkan berurutan adalah 1, 2, 6, 4, 5, 3, 6, 7. Data 6 yang kedua kali diabaikan karena duplikat, sehingga tree hanya berisi 7 node. Bentuk tree-nya: 1 sebagai root, 2 sebagai anak kanan 1, 6 sebagai anak kanan 2, 4 sebagai anak kiri 6, 7 sebagai anak kanan 6, 3 sebagai anak kiri 4, dan 5 sebagai anak kanan 4. Berdasarkan struktur tersebut dihasilkan:

In-order: 1 - 2 - 3 - 4 - 5 - 6 - 7 -
Kedalaman: 5 (lintasan terpanjang 1 → 2 → 6 → 4 → 5, atau 1 → 2 → 6 → 4 → 3)
Jumlah node: 7
Total info: 1 + 2 + 3 + 4 + 5 + 6 + 7 = 28

### 3. (Print tree secara pre-order dan post-order.)

### bstree.h
```C++
#ifndef BSTREE_H_INCLUDED
#define BSTREE_H_INCLUDED

#include <iostream>
#define Nil NULL

using namespace std;

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left;
    address right;
};

address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

int hitungJumlahNode(address root);
int hitungNode(address root);
int hitungTotalInfo(address root, int start = 0);
int hitungTotal(address root);
int hitungKedalaman(address root, int start);

void printPreorder(address root);
void PreOrder(address root);
void printPostorder(address root);
void PostOrder(address root);

#endif
```
### bstree.cpp
```C++
#include "bstree.h"

address alokasi(infotype x) {
    address P = new Node;
    if (P != Nil) {
        P->info = x;
        P->left = Nil;
        P->right = Nil;
    }
    return P;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
    } else {
        if (x < root->info) {
            insertNode(root->left, x);
        } else if (x > root->info) {
            insertNode(root->right, x);
        }
    }
}

address findNode(infotype x, address root) {
    if (root == Nil || root->info == x) {
        return root;
    } else if (x < root->info) {
        return findNode(x, root->left);
    } else {
        return findNode(x, root->right);
    }
}

void printInorder(address root) {
    if (root != Nil) {
        printInorder(root->left);
        cout << root->info << " - ";
        printInorder(root->right);
    }
}

void InOrder(address root) {
    printInorder(root);
}

int hitungJumlahNode(address root) {
    if (root == Nil) {
        return 0;
    } else {
        return 1 + hitungJumlahNode(root->left) + hitungJumlahNode(root->right);
    }
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        return root->info + hitungTotalInfo(root->left, 0) + hitungTotalInfo(root->right, 0) + start;
    }
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) {
        return start;
    } else {
        int kiri = hitungKedalaman(root->left, start + 1);
        int kanan = hitungKedalaman(root->right, start + 1);
        if (kiri > kanan) {
            return kiri;
        } else {
            return kanan;
        }
    }
}

void printPreorder(address root) {
    if (root != Nil) {
        cout << root->info << " - ";
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

void PreOrder(address root) {
    printPreorder(root);
}

void printPostorder(address root) {
    if (root != Nil) {
        printPostorder(root->left);
        printPostorder(root->right);
        cout << root->info << " - ";
    }
}

void PostOrder(address root) {
    printPostorder(root);
}
```
### main.cpp
```C++
#include <iostream>
#include "bstree.h"

using namespace std;

int main() {
    cout << "Hello world!" << endl;
    address root = Nil;
    insertNode(root, 6);
    insertNode(root, 4);
    insertNode(root, 7);
    insertNode(root, 2);
    insertNode(root, 5);
    insertNode(root, 1);
    insertNode(root, 3);

    cout << "Pre-order  : ";
    PreOrder(root);
    cout << endl;

    cout << "Post-order : ";
    PostOrder(root);
    cout << endl;

    return 0;
}
```
### Output Unguided 3 :

##### Output 1
![Screenshot Output Unguided 2_1](hasil-unguided3.png)

## penjelasan unguided 3
Soal ini menambahkan dua fungsi traversal pada ADT, yaitu PreOrder (dengan printPreorder) dan PostOrder (dengan printPostorder). Pada pre-order, node dicetak terlebih dahulu sebelum dikunjungi subtree kiri dan kanannya (root, kiri, kanan). Pada post-order, node dicetak setelah kedua subtree selesai dikunjungi (kiri, kanan, root).

Pada main.cpp, data yang dimasukkan adalah 6, 4, 7, 2, 5, 1, 3. Tree yang terbentuk: 6 sebagai root, 4 sebagai anak kiri dan 7 sebagai anak kanan 6, kemudian 2 sebagai anak kiri 4, 5 sebagai anak kanan 4, 1 sebagai anak kiri 2, dan 3 sebagai anak kanan 2. Hasil traversalnya:

Pre-order : 6 - 4 - 2 - 1 - 3 - 5 - 7 -
Post-order : 1 - 3 - 2 - 5 - 4 - 7 - 6 -

Pada pre-order root (6) selalu tercetak pertama, sedangkan pada post-order root selalu tercetak terakhir. Hal ini sesuai dengan definisi masing-masing traversal.

## Kesimpulan
Berdasarkan praktikum Modul 10 tentang Tree (Bagian Pertama), dapat disimpulkan bahwa:

1.Rekursi merupakan konsep dasar yang harus dipahami sebelum mempelajari tree. Guided 1 menunjukkan bahwa fungsi rekursif harus memiliki base case agar dapat berhenti, dan pola yang sama digunakan pada seluruh operasi tree.
2.Binary Search Tree dapat diimplementasikan dengan linked list menggunakan node yang memiliki pointer left dan right. Aturan BST (nilai lebih kecil di kiri dan nilai lebih besar di kanan) membuat proses insert dan search dapat dilakukan secara rekursif dengan cara membandingkan nilai pada tiap node.
3.Operasi delete pada BST lebih kompleks dibanding insert karena harus menangani empat kasus, yaitu leaf, satu anak (kiri atau kanan), dan dua anak yang diselesaikan dengan menggantikan node dengan successor (mostLeft dari subtree kanan).
4.Fungsi rekursif seperti hitungJumlahNode, hitungTotalInfo, dan hitungKedalaman (Unguided 2) menunjukkan bahwa informasi tentang tree dapat diperoleh dengan menggabungkan hasil dari subtree kiri dan kanan. Pada data praktikum diperoleh 7 node, total info 28, dan kedalaman 5.
5.Traversal pre-order, in-order, dan post-order memberikan urutan kunjungan yang berbeda untuk tree yang sama. In-order pada BST menghasilkan data terurut menaik, sedangkan pre-order dan post-order menunjukkan posisi root pada awal dan akhir hasil kunjungan (Unguided 3).
6.Pemisahan program menjadi file header (.h), implementasi (.cpp), dan program utama (main.cpp) membuat kode lebih terstruktur sesuai konsep ADT dan mudah dikembangkan.

## Referensi
[1] Akbar, K. S. R. (2006). Penerapan Teori Pohon dalam Kajian Struktur Data (Makalah IF2153 Matematika Diskrit). Program Studi Teknik Informatika, Institut Teknologi Bandung. Diakses pada 7 Desember 2026 melalui https://informatika.stei.itb.ac.id/~rinaldi.munir/Matdis/2006-2007/Makalah/Makalah0607-24.pdf <br>[2] Side, S. (2014). Comparison of Pre Order, In Order, and Post Order Visits on Searching Data on Binary Tree. Jurnal Matematika dan Statistika serta Aplikasinya (Jurnal MSA), 2(2). Diakses pada 7 Desember 2026 melalui https://garuda.kemdiktisaintek.go.id/documents/detail/388635 <br>[3] Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). Introduction to Algorithms (4th ed.). Cambridge, MA: MIT Press.