# <h1 align="center">Laporan Praktikum Modul 14 - GRAPH</h1>
<p align="center">Hilman Kanzi - 109082500214</p>

## Dasar Teori
Graph atau graf merupakan salah satu struktur data non-linear yang digunakan untuk menggambarkan hubungan antara sekumpulan objek. Dalam graph, objek direpresentasikan sebagai vertex (simpul), sedangkan hubungan antara objek tersebut direpresentasikan sebagai edge (sisi). Graph banyak digunakan dalam kehidupan sehari-hari, misalnya untuk menggambarkan hubungan pertemanan, jaringan komputer, jalur transportasi, dan hubungan antarhalaman pada website.

Berbeda dengan struktur data linear seperti array dan linked list yang memiliki urutan tertentu, graph memungkinkan setiap simpul terhubung dengan beberapa simpul lainnya. Hubungan tersebut dapat membentuk berbagai pola sesuai kebutuhan permasalahan yang ingin diselesaikan.

Graph biasanya dituliskan dalam bentuk \(G = (V,E)\), dengan \(V\) sebagai kumpulan vertex dan \(E\) sebagai kumpulan edge yang menghubungkan vertex tersebut.
### A. Komponen-Komponen Graph<br/>
...
#### 1. Vertex (Simpul)
Vertex atau simpul merupakan bagian utama dari graph yang digunakan untuk merepresentasikan suatu objek atau data. Setiap vertex memiliki informasi atau nilai yang membedakannya dari vertex lainnya.

Contohnya, pada graph yang terdapat dalam praktikum ini, setiap vertex direpresentasikan menggunakan karakter A, B, C, D, E, F, G, dan H. Setiap karakter tersebut dianggap sebagai satu simpul yang nantinya dapat dihubungkan dengan simpul lainnya.
#### 2. Edge (Sisi)
Edge atau sisi merupakan penghubung antara dua vertex dalam sebuah graph. Edge menunjukkan adanya hubungan atau keterkaitan antara satu simpul dengan simpul lainnya.

Sebagai contoh, apabila terdapat edge yang menghubungkan vertex A dengan vertex B, berarti kedua simpul tersebut memiliki hubungan secara langsung. Pada program praktikum ini, hubungan antarvertex dibuat menggunakan fungsi ConnectNode().
#### 3. Degree (Derajat)
Degree merupakan jumlah edge yang terhubung dengan suatu vertex. Pada undirected graph, degree dihitung berdasarkan jumlah sisi yang terhubung pada simpul tersebut.

Sebagai contoh, apabila vertex A terhubung dengan vertex B dan C, maka degree dari vertex A adalah 2. Konsep degree dapat digunakan untuk mengetahui banyaknya hubungan yang dimiliki oleh suatu simpul dalam graph.

### B. Jenis-Jenis Graph<br/>
...
#### 1. Directed Graph
Directed Graph atau graf berarah merupakan graph yang setiap edge-nya memiliki arah tertentu. Hubungan antara dua vertex tidak selalu berlaku secara bolak-balik. Contohnya, apabila terdapat hubungan dari A menuju B, belum tentu terdapat hubungan dari B menuju A.
#### 2. Undirected Graph
Undirected Graph atau graf tidak berarah merupakan graph yang memiliki hubungan dua arah antara dua vertex. Artinya, apabila vertex A terhubung dengan vertex B, maka vertex B juga terhubung dengan vertex A.

Pada program praktikum Modul 14, konsep Undirected Graph digunakan dalam fungsi ConnectNode(), karena setiap kali dua node dihubungkan, program membuat dua edge, yaitu dari node pertama ke node kedua dan sebaliknya.
#### 3. Weighted Graph
Weighted Graph merupakan graph yang setiap edge-nya memiliki nilai atau bobot tertentu. Bobot tersebut dapat menunjukkan jarak, biaya, waktu, atau ukuran lainnya.

Contohnya adalah graph yang menggambarkan jarak antar kota. Setiap hubungan antar kota memiliki bobot berupa jarak dalam kilometer.
#### 4. Unweighted Graph
Unweighted Graph merupakan graph yang setiap edge-nya tidak memiliki bobot tertentu. Graph hanya menunjukkan ada atau tidaknya hubungan antara dua vertex tanpa memperhatikan nilai jarak atau biaya.

Graph yang digunakan dalam program praktikum ini merupakan graph tanpa bobot karena hubungan antar node hanya menunjukkan keterhubungan antara satu node dengan node lainnya.
## Guided 

### 1. graph.h

```C++
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif
```
## penjelasan 
File graph.h merupakan file header yang digunakan untuk mendeklarasikan struktur data dan fungsi-fungsi yang dibutuhkan dalam pembuatan Graph. Pada bagian awal terdapat #ifndef GRAPH_H, #define GRAPH_H, dan #endif yang berfungsi sebagai pelindung agar file header tidak didefinisikan berulang kali ketika dipanggil oleh file lain. Selanjutnya, library iostream digunakan agar program dapat melakukan proses input dan output, seperti menampilkan informasi Graph ke layar.

Pada bagian deklarasi tipe data, typedef char infoGraph digunakan untuk menentukan bahwa informasi yang disimpan pada setiap Node memiliki tipe data karakter atau huruf. Kemudian, adrNode didefinisikan sebagai pointer yang menunjuk ke struktur ElmNode, sedangkan adrEdge merupakan pointer yang menunjuk ke struktur ElmEdge. Kedua pointer tersebut digunakan untuk menghubungkan Node dan Edge di dalam Graph.

Struktur ElmNode digunakan untuk menyimpan data setiap simpul atau Node pada Graph. Di dalamnya terdapat variabel info untuk menyimpan karakter atau informasi Node, visited untuk menandai apakah Node sudah dikunjungi saat proses traversal, firstEdge untuk menunjuk ke Edge pertama yang terhubung dengan Node tersebut, dan Next untuk menunjuk ke Node berikutnya pada linked list utama.

Selanjutnya, struktur ElmEdge digunakan untuk menyimpan hubungan atau koneksi antar-Node. Struktur ini memiliki atribut Node yang berisi alamat Node tujuan dan Next yang menunjuk ke Edge berikutnya. Dengan adanya struktur ini, setiap Node dapat memiliki beberapa hubungan dengan Node lainnya.

Struktur Graph merupakan struktur utama yang digunakan untuk menyimpan kumpulan Node. Di dalamnya terdapat pointer First yang menunjuk ke Node pertama pada Graph. Melalui pointer tersebut, program dapat mengakses seluruh Node yang tersimpan dalam Graph.

Pada bagian akhir file terdapat deklarasi beberapa prosedur dan fungsi, seperti CreateGraph, AlokasiNode, AlokasiEdge, InsertNode, FindNode, ConnectNode, DisconnectNode, dan DeleteNode. Selain itu, terdapat juga fungsi untuk menampilkan Graph dan menjalankan traversal, yaitu PrintInfoGraph, ResetVisited, PrintBFS, dan PrintDFS. Semua fungsi tersebut nantinya akan dibuat secara lengkap pada file graph.cpp.
### 2. graph.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```
## penjelasan
File graph.cpp merupakan file implementasi yang berisi proses kerja dari seluruh fungsi yang sebelumnya telah dideklarasikan pada graph.h. Pada bagian awal, program memanggil file graph.h serta library iostream, queue, dan stack. Library queue digunakan untuk membantu proses traversal BFS, sedangkan library stack digunakan untuk membantu proses traversal DFS.

Fungsi CreateGraph(Graph &G) digunakan untuk membuat Graph dalam kondisi kosong. Caranya dengan mengatur nilai G.First menjadi NULL, sehingga Graph belum memiliki Node yang tersimpan di dalamnya. Fungsi ini biasanya dipanggil terlebih dahulu sebelum program mulai menambahkan Node.

Fungsi AlokasiNode(infoGraph data) digunakan untuk membuat Node baru menggunakan perintah new ElmNode. Setelah memori berhasil dialokasikan, program mengisi atribut info dengan data yang diterima melalui parameter data. Atribut visited diberi nilai awal 0 karena Node belum dikunjungi, sedangkan firstEdge dan Next diatur menjadi NULL. Setelah semua atribut diinisialisasi, alamat Node baru dikembalikan menggunakan return nodeBaru.

Fungsi AlokasiEdge(adrNode nodeTujuan) digunakan untuk membuat Edge baru yang akan menghubungkan suatu Node dengan Node tujuan. Program mengalokasikan memori menggunakan new ElmEdge, kemudian mengisi atribut Node dengan alamat Node tujuan yang diterima melalui parameter. Atribut Next diatur menjadi NULL karena Edge baru belum terhubung dengan Edge lainnya. Setelah itu, alamat Edge dikembalikan agar dapat digunakan pada proses penghubungan Node.

Prosedur InsertNode(Graph &G, infoGraph data) digunakan untuk menambahkan Node baru ke dalam Graph. Pertama, program memanggil AlokasiNode(data) untuk membuat Node baru. Jika G.First masih bernilai NULL, berarti Graph masih kosong sehingga Node baru langsung dijadikan sebagai Node pertama. Namun, jika Graph sudah memiliki Node, program menggunakan pointer nodeBantu untuk menelusuri linked list sampai menemukan Node terakhir. Setelah itu, atribut Next dari Node terakhir diarahkan ke Node baru. Proses ini menggunakan konsep insert last, yaitu menambahkan Node pada bagian akhir linked list.

Fungsi FindNode(Graph G, infoGraph data) digunakan untuk mencari Node berdasarkan informasi atau karakter yang dimilikinya. Pencarian dimulai dari Node pertama dengan menggunakan pointer nodeBantu. Program memeriksa nilai info pada setiap Node. Jika ditemukan Node yang memiliki informasi sesuai dengan data yang dicari, alamat Node tersebut langsung dikembalikan. Jika seluruh Node sudah diperiksa tetapi tidak ditemukan kecocokan, fungsi akan mengembalikan NULL.

Prosedur ConnectNode(Graph &G, infoGraph info1, infoGraph info2) digunakan untuk menghubungkan dua Node sehingga membentuk hubungan pada Graph. Pertama, program mencari alamat kedua Node menggunakan fungsi FindNode. Jika kedua Node berhasil ditemukan, program membuat Edge pertama yang menghubungkan Node1 ke Node2. Edge tersebut dimasukkan pada bagian awal daftar Edge milik Node1. Selanjutnya, program membuat Edge kedua yang menghubungkan Node2 ke Node1 dan memasukkannya pada bagian awal daftar Edge milik Node2. Proses ini dilakukan karena Graph yang digunakan merupakan Undirected Graph, sehingga hubungan antar-Node bersifat dua arah. Jika salah satu Node tidak ditemukan, program akan menampilkan pesan bahwa Node tidak ditemukan.

Prosedur DisconnectNode(adrNode node1, adrNode node2) digunakan untuk memutus hubungan antara dua Node. Program terlebih dahulu memeriksa apakah kedua alamat Node tidak bernilai NULL. Setelah itu, pointer edgeBantu digunakan untuk mencari Edge yang mengarah ke Node2 pada daftar Edge milik Node1. Pointer PrevE digunakan untuk menyimpan posisi Edge sebelumnya. Jika Edge yang dicari ditemukan, program akan menghapusnya. Apabila Edge berada di posisi pertama, pointer firstEdge langsung diarahkan ke Edge berikutnya. Namun, jika Edge berada di tengah atau akhir, pointer sebelumnya diarahkan ke Edge setelah Edge yang akan dihapus. Setelah hubungan tersebut dilepas dari linked list, memori Edge dibebaskan menggunakan delete.

Prosedur DeleteNode(Graph &G, infoGraph X) digunakan untuk menghapus sebuah Node berdasarkan informasi yang diberikan, termasuk seluruh Edge yang terhubung dengannya. Pertama, program mencari Node yang akan dihapus menggunakan fungsi FindNode. Jika Node tidak ditemukan, program menampilkan pesan dan menghentikan proses penghapusan. Jika Node ditemukan, program memeriksa seluruh Node lain di dalam Graph untuk menghapus Edge yang mengarah ke Node tersebut menggunakan DisconnectNode. Selanjutnya, seluruh Edge yang masih tersimpan pada daftar Edge milik Node yang akan dihapus dibebaskan dari memori menggunakan delete. Setelah itu, Node dilepas dari linked list utama. Jika Node yang dihapus merupakan Node pertama, G.First diarahkan ke Node berikutnya. Jika bukan Node pertama, program mencari Node sebelumnya dan menghubungkan Next-nya ke Node setelah Node yang dihapus. Terakhir, memori Node dibebaskan menggunakan delete nodeHapus.

Prosedur PrintInfoGraph(Graph G) digunakan untuk menampilkan seluruh isi Graph dalam bentuk Adjacency List. Program melakukan perulangan dari Node pertama sampai Node terakhir menggunakan pointer nodeBantu. Untuk setiap Node, program menampilkan informasi Node tersebut, kemudian menelusuri seluruh Edge yang dimilikinya menggunakan pointer edgeBantu. Informasi Node tujuan dari setiap Edge ditampilkan sehingga pengguna dapat mengetahui Node mana saja yang saling terhubung. Setelah seluruh Edge pada satu Node selesai ditampilkan, program melanjutkan pemeriksaan ke Node berikutnya.

Prosedur ResetVisited(Graph &G) digunakan untuk mengatur ulang status kunjungan seluruh Node sebelum proses traversal dilakukan. Program menelusuri setiap Node mulai dari G.First, kemudian mengatur atribut visited menjadi 0. Hal ini penting agar proses BFS maupun DFS dapat dijalankan kembali dari kondisi awal tanpa dipengaruhi oleh status kunjungan dari proses traversal sebelumnya.

Fungsi PrintBFS(Graph G, infoGraph StartInfo) digunakan untuk menjalankan proses traversal dengan metode Breadth First Search atau BFS. Metode ini melakukan penelusuran Graph berdasarkan tingkat kedekatan dari Node awal. Pertama, program memanggil ResetVisited untuk mengatur seluruh status kunjungan menjadi 0, kemudian mencari Node awal menggunakan FindNode. Jika Node awal tidak ditemukan, proses langsung dihentikan. Jika ditemukan, program membuat sebuah Queue menggunakan library queue dan memasukkan Node awal ke dalam Queue menggunakan push. Status Node awal kemudian diubah menjadi 1 sebagai tanda bahwa Node tersebut sudah dikunjungi. Selama Queue belum kosong, program mengambil Node paling depan menggunakan front, kemudian menghapusnya dari Queue menggunakan pop. Informasi Node tersebut ditampilkan ke layar. Setelah itu, program memeriksa seluruh Edge yang terhubung dengan Node tersebut. Jika terdapat Node tujuan yang belum dikunjungi, statusnya diubah menjadi 1 dan Node tersebut dimasukkan ke dalam Queue. Proses ini terus berulang sampai seluruh Node yang dapat dijangkau dari Node awal selesai dikunjungi.

Fungsi PrintDFS(Graph G, infoGraph StartInfo) digunakan untuk menjalankan traversal dengan metode Depth First Search atau DFS. Berbeda dengan BFS yang menggunakan Queue, DFS pada program ini menggunakan Stack untuk menyimpan Node yang akan dikunjungi. Pertama, program mengatur ulang status kunjungan menggunakan ResetVisited, kemudian mencari Node awal menggunakan FindNode. Jika Node awal tidak ditemukan, fungsi langsung dihentikan. Jika ditemukan, Node awal dimasukkan ke dalam Stack menggunakan push. Selama Stack masih berisi Node, program mengambil Node paling atas menggunakan top, kemudian menghapusnya menggunakan pop. Program memeriksa apakah Node tersebut belum pernah dikunjungi. Jika belum, status visited diubah menjadi 1 dan informasi Node ditampilkan. Selanjutnya, program memeriksa seluruh Node tetangga melalui daftar Edge. Node tetangga yang belum dikunjungi dimasukkan ke dalam Stack. Proses ini dilakukan berulang kali sampai Stack kosong. Dengan cara tersebut, DFS akan menelusuri salah satu jalur sedalam mungkin sebelum melanjutkan ke jalur lainnya.
### 3. main.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```
## penjelasan
File main.cpp merupakan program utama yang digunakan untuk menjalankan seluruh fungsi Graph yang telah dibuat pada file graph.cpp. Pada bagian awal, program memanggil graph.h sebagai file header utama serta library iostream, queue, dan stack. Setelah itu, terdapat using namespace std agar program dapat menggunakan fungsi-fungsi dari standar C++ tanpa harus menuliskan awalan std::.

Di dalam fungsi main(), pertama-tama program membuat variabel G dengan tipe data Graph. Setelah itu, fungsi CreateGraph(G) dipanggil untuk menginisialisasi Graph dalam keadaan kosong. Langkah ini diperlukan agar pointer First memiliki nilai awal NULL sebelum proses penambahan Node dilakukan.

Selanjutnya, program menambahkan enam Node ke dalam Graph menggunakan fungsi InsertNode, yaitu Node A, B, C, D, E, dan F. Setiap pemanggilan InsertNode akan membuat satu Node baru dan memasukkannya ke bagian akhir linked list utama. Dengan demikian, Graph memiliki enam Node yang tersusun sesuai urutan penambahannya.

Setelah seluruh Node berhasil dibuat, program mulai menghubungkan Node satu dengan Node lainnya menggunakan fungsi ConnectNode. Hubungan yang dibuat adalah A dengan B, A dengan D, B dengan C, D dengan C, B dengan E, C dengan E, C dengan F, serta E dengan F. Karena Graph yang digunakan merupakan Undirected Graph, setiap hubungan yang dibuat akan berlaku dua arah. Sebagai contoh, ketika Node A dihubungkan dengan Node B, Node A memiliki hubungan menuju Node B dan Node B juga memiliki hubungan menuju Node A.

Setelah proses penghubungan selesai, program menampilkan tulisan REPRESENTASI ADJACENCY LIST, kemudian memanggil fungsi PrintInfoGraph(G). Fungsi tersebut menampilkan setiap Node beserta seluruh Node tetangganya. Melalui tampilan ini, pengguna dapat melihat hubungan antar-Node dalam bentuk Adjacency List. Urutan tetangga yang ditampilkan mengikuti proses penambahan Edge, karena setiap Edge baru dimasukkan pada bagian awal daftar Edge.

Berikutnya, program menampilkan bagian HASIL TRAVERSAL dan menjalankan dua metode penelusuran Graph. Pertama, fungsi PrintBFS(G, 'A') dipanggil untuk melakukan penelusuran menggunakan metode Breadth First Search dengan Node A sebagai titik awal. Proses BFS akan mengunjungi Node berdasarkan tingkat kedekatannya dari Node awal dengan bantuan Queue. Setelah BFS selesai, program memanggil PrintDFS(G, 'A') untuk melakukan penelusuran menggunakan metode Depth First Search. Pada proses ini, Node A kembali digunakan sebagai titik awal dan penelusuran dilakukan dengan bantuan Stack. Kedua fungsi tersebut akan menampilkan urutan Node yang berhasil dikunjungi.

Selanjutnya, program menjalankan proses penghapusan Node E dengan memanggil DeleteNode(G, 'E'). Fungsi ini akan mencari Node E, menghapus seluruh hubungan atau Edge yang terhubung dengannya, kemudian menghapus Node E dari linked list utama Graph. Setelah proses penghapusan selesai, program memanggil FindNode(G, 'E') untuk memastikan apakah Node E masih terdapat di dalam Graph. Jika hasil pencarian adalah NULL, program menampilkan pesan Node E berhasil terhapus. Sebaliknya, jika Node E masih ditemukan, program menampilkan pesan bahwa Node E tidak berhasil terhapus.

Setelah Node E dihapus, program kembali menampilkan bagian REPRESENTASI ADJACENCY LIST dengan memanggil PrintInfoGraph(G). Tujuannya adalah untuk memperlihatkan perubahan hubungan antar-Node setelah Node E dihapus. Node lain yang sebelumnya terhubung dengan Node E tidak lagi memiliki hubungan menuju Node tersebut.

Pada bagian terakhir, program kembali menjalankan traversal BFS dan DFS dengan Node A sebagai titik awal. Pemanggilan PrintBFS(G, 'A') dan PrintDFS(G, 'A') bertujuan untuk melihat hasil penelusuran Graph setelah Node E dihapus. Dengan membandingkan hasil traversal sebelum dan sesudah penghapusan, pengguna dapat memahami pengaruh penghapusan sebuah Node terhadap struktur dan hubungan yang terdapat di dalam Graph.

Secara keseluruhan, program main.cpp digunakan untuk menguji fungsi-fungsi yang telah dibuat pada graph.cpp, mulai dari pembuatan Graph, penambahan Node, penghubungan Node, penampilan Adjacency List, traversal BFS dan DFS, hingga penghapusan Node. Melalui program ini, proses kerja struktur data Graph dapat dipahami secara langsung berdasarkan hasil yang ditampilkan ketika program dijalankan.
## Unguided 

### 1. (![Screenshot](soal-ungguided1.PNG))

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);

#endif
```
### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}
```
### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);

    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Screenshot Output](ss-hasil-ungguided1.png)

### penjelasan unguided 1 
# 1. Penjelasan File graph.h

File graph.h merupakan file header yang digunakan untuk mendeklarasikan struktur data dan fungsi-fungsi yang dibutuhkan dalam pembuatan program Graph. Pada bagian awal terdapat #ifndef GRAPH_H_INCLUDED dan #define GRAPH_H_INCLUDED yang berfungsi untuk mencegah file header dipanggil lebih dari satu kali saat proses kompilasi. Library iostream digunakan untuk mendukung proses input dan output, sedangkan using namespace std digunakan agar program dapat menggunakan fungsi standar C++ tanpa harus menuliskan awalan std::.

Deklarasi typedef char infoGraph digunakan untuk menentukan bahwa informasi yang disimpan pada setiap node memiliki tipe data karakter. Selanjutnya, adrNode merupakan pointer yang digunakan untuk menunjuk alamat node, sedangkan adrEdge merupakan pointer yang digunakan untuk menunjuk alamat edge.

Struktur ElmNode digunakan untuk menyimpan informasi setiap node dalam graph. Variabel info berfungsi untuk menyimpan data node, visited digunakan untuk menandai apakah node sudah dikunjungi atau belum, firstEdge digunakan untuk menunjuk ke edge pertama yang terhubung dengan node, dan Next digunakan untuk menunjuk ke node berikutnya dalam daftar utama graph.

Struktur ElmEdge digunakan untuk menyimpan hubungan antar node. Variabel Node berfungsi untuk menunjuk ke node tujuan yang terhubung, sedangkan Next digunakan untuk menunjuk ke edge berikutnya. Sementara itu, struktur Graph memiliki pointer first yang digunakan untuk menunjuk ke node pertama dalam graph.

Pada bagian akhir file terdapat deklarasi fungsi CreateGraph(), AlokasiNode(), AlokasiEdge(), InsertNode(), FindNode(), ConnectNode(), dan PrintInfoGraph(). Fungsi-fungsi tersebut digunakan untuk membuat graph, mengalokasikan memori, menambahkan node, mencari node, menghubungkan node, serta menampilkan hubungan antar node dalam bentuk Adjacency List.

# 2. Penjelasan File graph.cpp

File graph.cpp merupakan file implementasi yang berisi proses kerja dari fungsi-fungsi yang telah dideklarasikan pada graph.h. File ini digunakan untuk mengelola struktur graph, mulai dari proses pembuatan node, penambahan node, pencarian node, penghubungan antar node, hingga menampilkan hasil representasi graph.

Fungsi CreateGraph() digunakan untuk membuat graph dalam keadaan kosong dengan mengatur pointer G.first menjadi NULL. Dengan begitu, program mengetahui bahwa belum ada node yang dimasukkan ke dalam graph.

Fungsi AlokasiNode() digunakan untuk membuat node baru menggunakan alokasi memori dinamis dengan perintah new ElmNode. Data yang diterima akan disimpan ke dalam variabel info, kemudian status visited diatur menjadi 0 karena node belum dikunjungi. Pointer firstEdge dan Next juga diatur menjadi NULL sebagai kondisi awal sebelum node memiliki hubungan dengan node lainnya.

Fungsi AlokasiEdge() digunakan untuk membuat edge baru yang berfungsi sebagai penghubung antar node. Alamat node tujuan disimpan pada variabel Node, sedangkan pointer Next diatur menjadi NULL karena edge yang baru dibuat belum memiliki edge lanjutan.

Fungsi InsertNode() digunakan untuk menambahkan node baru ke dalam graph. Program terlebih dahulu membuat node menggunakan fungsi AlokasiNode(). Jika graph masih kosong, node baru akan langsung ditempatkan sebagai node pertama melalui pointer first. Namun, jika graph sudah memiliki node, program akan menelusuri daftar node menggunakan pointer bantu sampai menemukan node terakhir, kemudian node baru dimasukkan pada bagian akhir daftar.

Fungsi FindNode() digunakan untuk mencari node berdasarkan karakter atau informasi yang diberikan. Proses pencarian dimulai dari node pertama melalui pointer G.first, kemudian program memeriksa setiap node sampai data yang dicari ditemukan. Jika node ditemukan, fungsi akan mengembalikan alamat node tersebut, sedangkan jika tidak ditemukan, fungsi akan mengembalikan NULL.

Fungsi ConnectNode() digunakan untuk menghubungkan dua node yang terdapat dalam graph. Program terlebih dahulu memeriksa apakah kedua node memiliki alamat yang valid atau tidak bernilai NULL. Jika keduanya tersedia, program membuat dua edge menggunakan fungsi AlokasiEdge(). Edge pertama menghubungkan node pertama ke node kedua, sedangkan edge kedua menghubungkan node kedua ke node pertama. Dengan demikian, hubungan yang terbentuk bersifat dua arah atau termasuk Undirected Graph.

Fungsi PrintInfoGraph() digunakan untuk menampilkan seluruh node beserta node lain yang terhubung dengannya. Program menelusuri daftar node utama menggunakan pointer bantu, kemudian memeriksa setiap edge yang terdapat pada node tersebut. Jika node tidak memiliki hubungan, program akan menampilkan keterangan (tidak ada). Namun, jika memiliki hubungan, program akan menampilkan seluruh informasi node tetangganya. Fungsi ini menunjukkan penerapan representasi graph menggunakan Adjacency List.

# 3. Penjelasan File main.cpp

File main.cpp merupakan file utama yang digunakan untuk menjalankan program Unguided 1. Pada bagian awal terdapat pemanggilan graph.h yang berisi deklarasi struktur data dan fungsi-fungsi graph yang akan digunakan selama program dijalankan.

Program dimulai dengan membuat variabel graph bernama G, kemudian memanggil fungsi CreateGraph(G) untuk menginisialisasi graph dalam keadaan kosong. Setelah itu, program menambahkan delapan node, yaitu A, B, C, D, E, F, G, dan H menggunakan fungsi InsertNode(). Setiap node dimasukkan satu per satu agar seluruh data tersimpan dalam daftar utama graph.

Setelah seluruh node berhasil dimasukkan, program mencari alamat masing-masing node menggunakan fungsi FindNode(). Hasil pencarian disimpan ke dalam variabel pointer A, B, C, D, E, F, GNode, dan H. Penyimpanan alamat tersebut bertujuan agar setiap node dapat digunakan dalam proses penghubungan antar node.

Selanjutnya, program menghubungkan node menggunakan fungsi ConnectNode() sesuai dengan susunan graph pada soal. Hubungan yang dibuat adalah node A dengan B dan C, node B dengan D dan E, node C dengan F dan G, serta node D, E, F, dan G masing-masing terhubung dengan node H. Karena fungsi ConnectNode() membuat hubungan dua arah, setiap edge yang terbentuk dapat ditelusuri dari kedua node yang saling terhubung.

Setelah seluruh node dan hubungan berhasil dibuat, program menampilkan tulisan REPRESENTASI GRAPH (GAMBAR 14-14) menggunakan perintah cout. Kemudian, fungsi PrintInfoGraph(G) dipanggil untuk menampilkan seluruh node beserta daftar node yang terhubung dengannya. Hasil tersebut menunjukkan bagaimana graph direpresentasikan menggunakan Adjacency List.

Pada bagian akhir, program menjalankan perintah return 0 yang menandakan bahwa program telah selesai dijalankan dengan normal. Dengan demikian, file main.cpp berfungsi sebagai pengatur jalannya program mulai dari pembuatan graph, penambahan node, penghubungan node, hingga menampilkan hasil representasi graph.

# 4. Penjelasan Output Unguided 1

Berdasarkan hasil output Unguided 1, program berhasil menampilkan representasi graph yang terdiri dari delapan node, yaitu A, B, C, D, E, F, G, dan H. Setiap node memiliki hubungan dengan node lainnya sesuai dengan susunan yang telah ditentukan pada file main.cpp.

Pada hasil output, node A terhubung dengan node C dan B, sedangkan node B terhubung dengan node E, D, dan A. Node C memiliki hubungan dengan node G, F, dan A. Selanjutnya, node D terhubung dengan node H dan B, node E terhubung dengan node H dan B, node F terhubung dengan node H dan C, serta node G terhubung dengan node H dan C. Sementara itu, node H memiliki hubungan dengan node G, F, E, dan D.

Urutan hubungan yang ditampilkan pada output dapat terlihat berbeda dari urutan pemanggilan fungsi ConnectNode() di dalam main.cpp. Hal ini terjadi karena fungsi ConnectNode() memasukkan edge baru pada bagian awal daftar hubungan atau menggunakan konsep Insert First. Oleh karena itu, edge yang terakhir dimasukkan akan ditampilkan lebih dahulu.

Dari hasil tersebut, dapat diketahui bahwa program berhasil menerapkan struktur data Graph menggunakan representasi Adjacency List. Setiap node dapat menyimpan informasi mengenai node lain yang terhubung dengannya melalui pointer dan linked list. Dengan demikian, Unguided 1 memberikan pemahaman mengenai proses pembentukan graph, penambahan node, pencarian node, penghubungan antar node, serta penampilan hubungan antar node menggunakan bahasa pemrograman C++.
### 2. (![Screenshot soal](soal-ungguided2.PNG))

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);

#endif
```
### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

void ResetVisited(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        bantu->visited = 0;
        bantu = bantu->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge edgeBantu = N->firstEdge;
    while (edgeBantu != NULL) {
        if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
            PrintDFS(G, edgeBantu->Node);
        }
        edgeBantu = edgeBantu->Next;
    }
}
```
### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN DFS MULAI DARI NODE A ===" << endl;
    PrintDFS(G, A);
    cout << endl;

    return 0;
}
```
### Output Unguided 2 :

##### Output 2
![Screenshot output](ss-hasil-ungguided2.PNG)

### penjelasan unguided 2
# 1. Penjelasan File graph.h

File graph.h merupakan file header yang digunakan untuk mendeklarasikan struktur data dan fungsi-fungsi yang diperlukan dalam pembuatan program Graph. Pada bagian awal terdapat #ifndef GRAPH_H_INCLUDED dan #define GRAPH_H_INCLUDED yang berfungsi untuk mencegah file header dipanggil lebih dari satu kali saat proses kompilasi. Library iostream digunakan untuk mendukung proses input dan output, sedangkan using namespace std digunakan agar program dapat menggunakan fungsi standar C++ tanpa harus menuliskan awalan std::.

Deklarasi typedef char infoGraph digunakan untuk menentukan bahwa informasi yang disimpan pada setiap node memiliki tipe data karakter. Selanjutnya, adrNode merupakan pointer yang digunakan untuk menunjuk alamat node, sedangkan adrEdge merupakan pointer yang digunakan untuk menunjuk alamat edge.

Struktur ElmNode digunakan untuk menyimpan informasi setiap node dalam graph. Variabel info berfungsi untuk menyimpan data node, visited digunakan untuk menandai apakah node sudah dikunjungi atau belum, firstEdge digunakan untuk menunjuk ke edge pertama yang terhubung dengan node, dan Next digunakan untuk menunjuk ke node berikutnya dalam daftar utama graph.

Struktur ElmEdge digunakan untuk menyimpan hubungan antar node. Variabel Node berfungsi untuk menunjuk ke node tujuan yang terhubung, sedangkan Next digunakan untuk menunjuk ke edge berikutnya. Sementara itu, struktur Graph memiliki pointer first yang digunakan untuk menunjuk ke node pertama dalam graph.

Pada bagian akhir file terdapat deklarasi fungsi seperti CreateGraph(), AlokasiNode(), AlokasiEdge(), InsertNode(), FindNode(), ConnectNode(), PrintInfoGraph(), ResetVisited(), dan PrintDFS(). Fungsi-fungsi tersebut digunakan untuk membuat graph, mengalokasikan memori, menambahkan node, mencari node, menghubungkan node, menampilkan hubungan antar node, mengatur status kunjungan, serta melakukan penelusuran menggunakan algoritma Depth First Search (DFS).

# 2. Penjelasan File graph.cpp

File graph.cpp merupakan file implementasi yang berisi proses kerja dari fungsi-fungsi yang telah dideklarasikan pada graph.h. Pada file ini terdapat beberapa fungsi yang digunakan untuk membangun graph menggunakan representasi Adjacency List serta menerapkan algoritma Depth First Search (DFS) untuk melakukan penelusuran node.

Fungsi CreateGraph() digunakan untuk membuat graph dalam keadaan kosong dengan mengatur pointer G.first menjadi NULL. Dengan begitu, program mengetahui bahwa belum ada node yang dimasukkan ke dalam graph.

Fungsi AlokasiNode() digunakan untuk membuat node baru menggunakan alokasi memori dinamis dengan perintah new ElmNode. Data yang diterima akan disimpan ke dalam variabel info, kemudian status visited diatur menjadi 0 karena node belum dikunjungi. Pointer firstEdge dan Next juga diatur menjadi NULL sebagai kondisi awal sebelum node memiliki hubungan dengan node lainnya.

Fungsi AlokasiEdge() digunakan untuk membuat edge baru yang berfungsi sebagai penghubung antar node. Alamat node tujuan disimpan pada variabel Node, sedangkan pointer Next diatur menjadi NULL karena edge yang baru dibuat belum memiliki edge lanjutan.

Fungsi InsertNode() digunakan untuk menambahkan node baru ke dalam graph. Program terlebih dahulu membuat node menggunakan fungsi AlokasiNode(). Jika graph masih kosong, node baru akan langsung ditempatkan sebagai node pertama melalui pointer first. Namun, jika graph sudah memiliki node, program akan menelusuri daftar node menggunakan pointer bantu sampai menemukan node terakhir, kemudian node baru dimasukkan pada bagian akhir.

Fungsi FindNode() digunakan untuk mencari node berdasarkan karakter atau informasi yang diberikan. Proses pencarian dimulai dari node pertama melalui pointer G.first, kemudian program memeriksa setiap node sampai data yang dicari ditemukan. Jika node ditemukan, fungsi akan mengembalikan alamat node tersebut, sedangkan jika tidak ditemukan, fungsi akan mengembalikan NULL.

Fungsi ConnectNode() digunakan untuk menghubungkan dua node yang terdapat dalam graph. Program terlebih dahulu memeriksa apakah kedua node memiliki alamat yang valid atau tidak bernilai NULL. Jika keduanya tersedia, program membuat dua edge menggunakan fungsi AlokasiEdge(). Edge pertama menghubungkan node pertama ke node kedua, sedangkan edge kedua menghubungkan node kedua ke node pertama. Dengan demikian, hubungan yang terbentuk bersifat dua arah atau termasuk Undirected Graph.

Fungsi PrintInfoGraph() digunakan untuk menampilkan seluruh node beserta node lain yang terhubung dengannya. Program menelusuri daftar node utama menggunakan pointer bantu, kemudian memeriksa setiap edge yang terdapat pada node tersebut. Jika node tidak memiliki hubungan, program akan menampilkan keterangan (tidak ada). Namun, jika memiliki hubungan, program akan menampilkan seluruh informasi node tetangganya. Fungsi ini menunjukkan penerapan representasi graph menggunakan Adjacency List.

Fungsi ResetVisited() digunakan untuk mengatur kembali status kunjungan seluruh node menjadi 0. Program melakukan penelusuran dari node pertama sampai node terakhir, kemudian mengubah nilai visited setiap node menjadi 0. Fungsi ini diperlukan agar proses penelusuran DFS dapat dimulai dari kondisi awal tanpa dipengaruhi oleh status kunjungan sebelumnya.

Fungsi PrintDFS() digunakan untuk melakukan penelusuran graph menggunakan algoritma Depth First Search dengan metode rekursif. Proses dimulai dengan memeriksa apakah node bernilai NULL atau sudah pernah dikunjungi. Jika salah satu kondisi tersebut terpenuhi, proses penelusuran akan dihentikan. Jika node belum dikunjungi, program mengubah nilai visited menjadi 1 dan menampilkan informasi node tersebut. Selanjutnya, program memeriksa seluruh edge yang terhubung dengan node tersebut. Apabila ditemukan node tetangga yang belum dikunjungi, fungsi PrintDFS() akan memanggil dirinya sendiri untuk melanjutkan penelusuran secara mendalam. Proses ini terus berlangsung sampai seluruh node yang dapat dijangkau berhasil dikunjungi.

# 3. Penjelasan File main.cpp

File main.cpp merupakan file utama yang digunakan untuk menjalankan program Unguided 2. Pada bagian awal terdapat pemanggilan graph.h yang berisi deklarasi struktur data dan fungsi-fungsi graph yang akan digunakan selama program dijalankan.

Program dimulai dengan membuat variabel graph bernama G, kemudian memanggil fungsi CreateGraph(G) untuk menginisialisasi graph dalam keadaan kosong. Setelah itu, program menambahkan delapan node, yaitu A, B, C, D, E, F, G, dan H menggunakan fungsi InsertNode(). Setiap node dimasukkan satu per satu agar seluruh data tersimpan dalam daftar utama graph.

Setelah seluruh node berhasil dimasukkan, program mencari alamat masing-masing node menggunakan fungsi FindNode(). Hasil pencarian disimpan ke dalam variabel pointer A, B, C, D, E, F, GNode, dan H. Penyimpanan alamat tersebut bertujuan agar setiap node dapat digunakan dalam proses penghubungan antar node.

Selanjutnya, program menghubungkan node menggunakan fungsi ConnectNode() sesuai dengan susunan graph pada soal. Hubungan yang dibuat adalah node A dengan B dan C, node B dengan D dan E, node C dengan F dan G, serta node D, E, F, dan G masing-masing terhubung dengan node H. Karena fungsi ConnectNode() membuat hubungan dua arah, setiap edge yang terbentuk dapat ditelusuri dari kedua node yang saling terhubung.

Setelah seluruh node berhasil dihubungkan, program menampilkan tulisan REPRESENTASI GRAPH (GAMBAR 14-14) dan memanggil fungsi PrintInfoGraph(G). Perintah tersebut digunakan untuk menampilkan seluruh node beserta daftar node yang terhubung dengannya. Hasilnya menunjukkan representasi graph dalam bentuk Adjacency List sehingga hubungan antar node dapat dilihat dengan jelas.

Tahap berikutnya adalah melakukan penelusuran menggunakan algoritma Depth First Search. Sebelum proses dimulai, program memanggil fungsi ResetVisited(G) untuk memastikan seluruh node memiliki status belum dikunjungi. Kemudian, program menampilkan keterangan PENELUSURAN DFS MULAI DARI NODE A dan menjalankan fungsi PrintDFS(G, A). Proses penelusuran dimulai dari node A, kemudian program mengunjungi node tetangga yang belum dikunjungi secara mendalam sebelum kembali untuk melanjutkan jalur lainnya.

Pada bagian akhir, program menampilkan hasil penelusuran DFS dan mengakhiri proses menggunakan perintah return 0. Dengan demikian, program Unguided 2 menunjukkan penerapan representasi Adjacency List serta algoritma Depth First Search menggunakan metode rekursif dalam bahasa pemrograman C++.

# 4. Penjelasan Output Unguided 2

Berdasarkan hasil output Unguided 2, program berhasil menampilkan representasi graph yang terdiri dari delapan node, yaitu A, B, C, D, E, F, G, dan H. Setiap node memiliki hubungan dengan node lainnya sesuai dengan susunan yang telah ditentukan pada file main.cpp. Hasil tersebut menunjukkan bahwa proses pembuatan node dan penghubungan antar node menggunakan Adjacency List telah berhasil dilakukan.

Pada bagian penelusuran DFS, program memulai proses dari node A dan mengunjungi node-node yang terhubung secara mendalam. Setiap node yang telah dikunjungi akan diberi nilai visited sebesar 1 sehingga tidak dikunjungi kembali. Proses ini dilakukan secara rekursif sampai seluruh node yang dapat dijangkau dari node awal berhasil ditelusuri.

Urutan hasil DFS mengikuti susunan edge yang tersimpan pada setiap node. Hal ini terjadi karena fungsi ConnectNode() memasukkan edge baru pada bagian awal daftar hubungan atau menggunakan konsep Insert First. Oleh karena itu, urutan penelusuran dapat berbeda apabila urutan pemanggilan fungsi ConnectNode() diubah.

Melalui hasil output tersebut, dapat diketahui bahwa algoritma DFS bekerja dengan menelusuri satu jalur secara mendalam sebelum kembali untuk mengunjungi jalur lainnya. Dengan demikian, program Unguided 2 berhasil menerapkan algoritma Depth First Search menggunakan metode rekursif pada struktur data Graph.
### 3. (![Screenshot soal](soal-ungguided3.PNG))

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);
void PrintBFS(Graph G, adrNode N);

#endif
```
### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

void ResetVisited(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        bantu->visited = 0;
        bantu = bantu->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge edgeBantu = N->firstEdge;
    while (edgeBantu != NULL) {
        if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
            PrintDFS(G, edgeBantu->Node);
        }
        edgeBantu = edgeBantu->Next;
    }
}

void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) {
        return;
    }

    const int MAX_QUEUE = 100;
    adrNode queueArr[MAX_QUEUE];
    int front = 0;
    int rear = 0;

    N->visited = 1;
    queueArr[rear++] = N;

    while (front < rear) {
        adrNode current = queueArr[front++];
        cout << current->info << " ";

        adrEdge edgeBantu = current->firstEdge;
        while (edgeBantu != NULL) {
            if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
                edgeBantu->Node->visited = 1;
                if (rear < MAX_QUEUE) {
                    queueArr[rear++] = edgeBantu->Node;
                }
            }
            edgeBantu = edgeBantu->Next;
        }
    }
}
```
### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN DFS MULAI DARI NODE A ===" << endl;
    PrintDFS(G, A);
    cout << endl << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN BFS MULAI DARI NODE A ===" << endl;
    PrintBFS(G, A);
    cout << endl;

    return 0;
}
```
### Output Unguided 3 :

##### Output 3
![Screenshot output](ss-hasil-ungguided3.PNG)

### penjelasan unguided 3
# 1. Penjelasan File graph.h

File graph.h merupakan file header yang digunakan untuk mendeklarasikan struktur data dan fungsi-fungsi yang diperlukan dalam pembuatan program Graph. Pada bagian awal terdapat #ifndef GRAPH_H_INCLUDED dan #define GRAPH_H_INCLUDED yang berfungsi untuk mencegah file header dipanggil lebih dari satu kali saat proses kompilasi. Library iostream digunakan untuk mendukung proses input dan output, sedangkan using namespace std digunakan agar program dapat menggunakan fungsi standar C++ tanpa harus menuliskan awalan std::.

Deklarasi typedef char infoGraph digunakan untuk menentukan bahwa informasi yang disimpan pada setiap node memiliki tipe data karakter. Selanjutnya, adrNode merupakan pointer yang digunakan untuk menunjuk alamat node, sedangkan adrEdge merupakan pointer yang digunakan untuk menunjuk alamat edge.

Struktur ElmNode digunakan untuk menyimpan informasi setiap node dalam graph. Variabel info berfungsi untuk menyimpan data node, visited digunakan untuk menandai apakah node sudah dikunjungi atau belum, firstEdge digunakan untuk menunjuk ke edge pertama yang terhubung dengan node, dan Next digunakan untuk menunjuk ke node berikutnya dalam daftar utama graph.

Struktur ElmEdge digunakan untuk menyimpan hubungan antar node. Variabel Node berfungsi untuk menunjuk ke node tujuan yang terhubung, sedangkan Next digunakan untuk menunjuk ke edge berikutnya. Sementara itu, struktur Graph memiliki pointer first yang digunakan untuk menunjuk ke node pertama dalam graph.

Pada bagian akhir file terdapat deklarasi beberapa fungsi, seperti CreateGraph(), AlokasiNode(), AlokasiEdge(), InsertNode(), FindNode(), ConnectNode(), PrintInfoGraph(), ResetVisited(), PrintDFS(), dan PrintBFS(). Fungsi-fungsi tersebut digunakan untuk membuat graph, mengalokasikan memori, menambahkan node, mencari node, menghubungkan node, menampilkan hubungan antar node, mengatur status kunjungan, serta melakukan penelusuran menggunakan algoritma DFS dan BFS.

# 2. Penjelasan File graph.cpp

File graph.cpp merupakan file implementasi yang berisi proses kerja dari seluruh fungsi yang telah dideklarasikan pada graph.h. File ini menjadi bagian utama dalam pengelolaan graph karena di dalamnya terdapat proses pembuatan node, penambahan node, pencarian node, penghubungan node, serta penerapan algoritma DFS dan BFS.

Fungsi CreateGraph() digunakan untuk membuat graph dalam keadaan kosong dengan mengatur pointer G.first menjadi NULL. Dengan begitu, program mengetahui bahwa belum ada node yang dimasukkan ke dalam graph.

Fungsi AlokasiNode() digunakan untuk membuat node baru menggunakan alokasi memori dinamis dengan perintah new ElmNode. Data yang diterima akan disimpan ke dalam variabel info, kemudian status visited diatur menjadi 0 karena node belum dikunjungi. Pointer firstEdge dan Next juga diatur menjadi NULL sebagai kondisi awal sebelum node memiliki hubungan dengan node lainnya.

Fungsi AlokasiEdge() digunakan untuk membuat edge baru yang berfungsi sebagai penghubung antar node. Alamat node tujuan disimpan pada variabel Node, sedangkan pointer Next diatur menjadi NULL karena edge yang baru dibuat belum memiliki edge lanjutan.

Fungsi InsertNode() digunakan untuk menambahkan node baru ke dalam graph. Program terlebih dahulu membuat node menggunakan fungsi AlokasiNode(). Jika graph masih kosong, node baru akan langsung ditempatkan sebagai node pertama melalui pointer first. Namun, jika graph sudah memiliki node, program akan menelusuri daftar node menggunakan pointer bantu sampai menemukan node terakhir, kemudian node baru dimasukkan pada bagian akhir.

Fungsi FindNode() digunakan untuk mencari node berdasarkan karakter atau informasi yang diberikan. Proses pencarian dimulai dari node pertama melalui pointer G.first, kemudian program memeriksa setiap node sampai data yang dicari ditemukan. Jika node ditemukan, fungsi akan mengembalikan alamat node tersebut, sedangkan jika tidak ditemukan, fungsi akan mengembalikan NULL.

Fungsi ConnectNode() digunakan untuk menghubungkan dua node yang terdapat dalam graph. Sebelum membuat hubungan, program memeriksa apakah kedua node memiliki alamat yang valid atau tidak bernilai NULL. Jika kedua node tersedia, program membuat dua edge menggunakan fungsi AlokasiEdge(). Edge pertama menghubungkan node pertama ke node kedua, sedangkan edge kedua menghubungkan node kedua ke node pertama. Dengan demikian, hubungan yang terbentuk bersifat dua arah atau termasuk Undirected Graph.

Fungsi PrintInfoGraph() digunakan untuk menampilkan seluruh node beserta node lain yang terhubung dengannya. Program akan menelusuri daftar node utama menggunakan pointer bantu, kemudian memeriksa setiap edge yang terdapat pada node tersebut. Jika node tidak memiliki hubungan, program akan menampilkan keterangan (tidak ada). Namun, jika memiliki hubungan, program akan menampilkan seluruh informasi node tetangganya. Fungsi ini menunjukkan penerapan representasi graph menggunakan Adjacency List.

Fungsi ResetVisited() digunakan untuk mengatur kembali status kunjungan seluruh node menjadi 0. Program melakukan penelusuran dari node pertama sampai node terakhir, kemudian mengubah nilai visited setiap node menjadi 0. Fungsi ini diperlukan agar proses DFS dan BFS dapat dilakukan secara terpisah tanpa dipengaruhi oleh status kunjungan dari proses sebelumnya.

Fungsi PrintDFS() digunakan untuk melakukan penelusuran graph menggunakan algoritma Depth First Search dengan metode rekursif. Proses dimulai dengan memeriksa apakah node bernilai NULL atau sudah pernah dikunjungi. Jika salah satu kondisi tersebut terpenuhi, proses akan dihentikan. Jika node belum dikunjungi, program mengubah nilai visited menjadi 1 dan menampilkan informasi node tersebut. Selanjutnya, program menelusuri seluruh edge yang terhubung dengan node tersebut. Apabila ditemukan node tetangga yang belum dikunjungi, fungsi PrintDFS() akan memanggil dirinya sendiri untuk melanjutkan penelusuran secara mendalam. Proses ini terus berlangsung sampai tidak ada lagi node tetangga yang dapat dikunjungi.

Fungsi PrintBFS() digunakan untuk melakukan penelusuran graph menggunakan algoritma Breadth First Search dengan bantuan array sebagai Queue. Pada bagian awal terdapat variabel MAX_QUEUE yang menentukan kapasitas maksimum antrean sebanyak 100 node. Array queueArr digunakan untuk menyimpan alamat node yang akan dikunjungi, sedangkan variabel front digunakan untuk menunjukkan posisi pengambilan data dan rear digunakan untuk menunjukkan posisi penambahan data.

Proses BFS dimulai dengan memeriksa apakah node awal bernilai NULL. Jika node awal tersedia, program mengubah status visited menjadi 1 dan memasukkan node tersebut ke dalam antrean. Selanjutnya, program mengambil node berdasarkan posisi front, kemudian menampilkan informasi node tersebut. Setelah itu, program memeriksa seluruh node tetangga melalui daftar edge. Jika terdapat node tetangga yang belum dikunjungi, statusnya diubah menjadi 1 dan alamatnya dimasukkan ke dalam antrean selama kapasitas Queue masih tersedia. Proses tersebut dilakukan secara berulang sampai seluruh node yang dapat dijangkau selesai ditelusuri.

# 3. Penjelasan File main.cpp

File main.cpp merupakan file utama yang digunakan untuk menjalankan program Unguided 3. Pada bagian awal terdapat pemanggilan graph.h yang berisi deklarasi struktur data dan fungsi-fungsi graph yang akan digunakan selama program dijalankan.

Program dimulai dengan membuat variabel graph bernama G, kemudian memanggil fungsi CreateGraph(G) untuk menginisialisasi graph dalam keadaan kosong. Setelah itu, program menambahkan delapan node, yaitu A, B, C, D, E, F, G, dan H menggunakan fungsi InsertNode(). Setiap node dimasukkan satu per satu agar seluruh data tersimpan dalam daftar utama graph.

Setelah seluruh node berhasil dimasukkan, program mencari alamat masing-masing node menggunakan fungsi FindNode(). Hasil pencarian disimpan ke dalam variabel pointer A, B, C, D, E, F, GNode, dan H. Penyimpanan alamat tersebut bertujuan agar setiap node dapat digunakan dalam proses penghubungan antar node.

Selanjutnya, program menghubungkan node menggunakan fungsi ConnectNode() sesuai dengan susunan graph pada soal. Hubungan yang dibuat adalah node A dengan B dan C, node B dengan D dan E, node C dengan F dan G, serta node D, E, F, dan G masing-masing terhubung dengan node H. Karena fungsi ConnectNode() membuat hubungan dua arah, setiap edge yang terbentuk dapat ditelusuri dari kedua node yang saling terhubung.

Setelah proses pembentukan graph selesai, program menampilkan tulisan REPRESENTASI GRAPH (GAMBAR 14-14) dan memanggil fungsi PrintInfoGraph(G). Perintah tersebut digunakan untuk menampilkan seluruh node beserta daftar node yang terhubung dengannya. Hasilnya menunjukkan representasi graph dalam bentuk Adjacency List sehingga hubungan antar node dapat dilihat dengan jelas.

Tahap berikutnya adalah melakukan penelusuran menggunakan algoritma Depth First Search. Sebelum proses dimulai, program memanggil ResetVisited(G) untuk memastikan seluruh node memiliki status belum dikunjungi. Kemudian, program menampilkan keterangan PENELUSURAN DFS MULAI DARI NODE A dan menjalankan fungsi PrintDFS(G, A). Proses ini dimulai dari node A dan dilanjutkan dengan menelusuri salah satu jalur sedalam mungkin sebelum kembali untuk mengunjungi jalur lainnya.

Setelah proses DFS selesai, program kembali memanggil ResetVisited(G) agar status seluruh node menjadi 0. Hal ini dilakukan karena penelusuran BFS membutuhkan kondisi awal yang bersih dan tidak boleh dipengaruhi oleh hasil penelusuran DFS sebelumnya.

Selanjutnya, program menampilkan keterangan PENELUSURAN BFS MULAI DARI NODE A dan memanggil fungsi PrintBFS(G, A). Algoritma BFS akan memulai penelusuran dari node A, kemudian mengunjungi node-node tetangga berdasarkan tingkat kedekatannya. Dalam proses ini, array digunakan sebagai Queue untuk menyimpan node yang akan dikunjungi sehingga node yang lebih dahulu masuk akan diproses lebih dahulu.

Pada bagian akhir, program mengakhiri proses dengan perintah return 0 yang menunjukkan bahwa program telah selesai dijalankan dengan normal. Melalui Unguided 3 ini, dapat dipahami bahwa graph dapat direpresentasikan menggunakan Adjacency List dan ditelusuri menggunakan dua algoritma yang berbeda, yaitu DFS dengan metode rekursif dan BFS dengan bantuan array sebagai Queue.

# 4. Penjelasan Output Unguided 3

Berdasarkan hasil output Unguided 3, program berhasil menampilkan representasi graph yang terdiri dari delapan node, yaitu A, B, C, D, E, F, G, dan H. Setiap node memiliki daftar hubungan dengan node lainnya sesuai dengan susunan yang telah dibuat pada file main.cpp. Hasil tersebut membuktikan bahwa proses pembuatan node dan penghubungan antar node menggunakan Adjacency List telah berjalan.

Pada bagian penelusuran DFS, program memulai proses dari node A dan menelusuri graph secara mendalam melalui hubungan antar node. Urutan node yang ditampilkan mengikuti susunan edge pada setiap node, karena edge baru dimasukkan pada bagian awal daftar hubungan. Oleh karena itu, urutan hasil DFS dapat berbeda apabila urutan penghubungan node diubah.

Pada bagian penelusuran BFS, program juga memulai proses dari node A, tetapi penelusuran dilakukan berdasarkan tingkat kedekatan setiap node dari titik awal. Node yang memiliki hubungan langsung dengan A akan diproses terlebih dahulu sebelum program melanjutkan ke node pada tingkat berikutnya. Proses ini menggunakan array sebagai Queue dengan prinsip FIFO (First In First Out).

Dari hasil tersebut, dapat diketahui bahwa DFS dan BFS memiliki cara kerja yang berbeda meskipun menggunakan graph yang sama. DFS lebih mengutamakan penelusuran secara mendalam pada suatu jalur, sedangkan BFS mengutamakan penelusuran berdasarkan tingkat kedekatan node. Dengan demikian, program Unguided 3 berhasil menunjukkan penerapan dua algoritma traversal graph menggunakan bahasa pemrograman C++.

## Kesimpulan
Berdasarkan praktikum Modul 14 tentang Graph, dapat disimpulkan bahwa graph merupakan salah satu struktur data non-linear yang digunakan untuk merepresentasikan hubungan antara objek melalui vertex dan edge. Dalam penerapannya, graph dapat dibuat menggunakan representasi Adjacency List yang memanfaatkan linked list dan pointer untuk menyimpan node serta hubungan antar node.

Pada bagian Guided, praktikum mempelajari cara membuat dan mengelola graph menggunakan bahasa pemrograman C++. Operasi yang diterapkan meliputi pembuatan graph, penambahan node, pencarian node, menghubungkan node, memutus hubungan, menghapus node, serta menampilkan hubungan antar node. Selain itu, terdapat penerapan algoritma BFS dan DFS untuk melakukan penelusuran graph.

Pada Unguided 1, praktikum berfokus pada pembuatan graph menggunakan representasi Adjacency List. Program berhasil menerapkan proses penambahan node, pencarian node, penghubungan node, dan menampilkan hubungan antar node.

Pada Unguided 2, praktikum mengembangkan program sebelumnya dengan menambahkan algoritma Depth First Search (DFS). Algoritma ini menggunakan metode rekursif untuk menelusuri graph secara mendalam, yaitu dengan mengunjungi salah satu jalur terlebih dahulu sebelum melanjutkan ke jalur lainnya.

Pada Unguided 3, praktikum menerapkan dua algoritma penelusuran graph, yaitu DFS dan Breadth First Search (BFS). DFS menggunakan proses rekursif, sedangkan BFS menggunakan array sebagai Queue untuk menyimpan node yang akan dikunjungi. Dengan adanya kedua algoritma tersebut, dapat diketahui bahwa setiap metode memiliki cara kerja yang berbeda dalam menelusuri hubungan antar node.

Melalui praktikum ini, saya menjadi lebih memahami bagaimana struktur data graph dibentuk, bagaimana hubungan antar node disimpan, serta bagaimana algoritma DFS dan BFS bekerja dalam melakukan penelusuran. Materi ini juga memberikan pemahaman mengenai pentingnya penggunaan pointer, linked list, stack, dan queue dalam penerapan struktur data graph menggunakan bahasa pemrograman C++.

## Referensi
Berikut referensi yang dapat digunakan untuk mendukung pembahasan teori Graph, Adjacency List, BFS, dan DFS.

[1] Valiente, G. (2022). "Adjacency Maps and Efficient Graph Algorithms." Algorithms, 15(2), 67. https://doi.org/10.3390/a15020067.

[2] Schiller, B., Deusser, C., Castrillon, J., & Strufe, T. (2016). "Compile- and Run-Time Approaches for the Selection of Efficient Data Structures for Dynamic Graph Analysis." EPJ Data Science, 5, Article 11. https://doi.org/10.1140/epjds/s13688-016-0072-4.

[3] Inggiantowi, H. (2009). "Perbandingan Algoritma Penelusuran Depth First Search dan Breadth First Search pada Graf serta Aplikasinya." Makalah IF2091 Struktur Diskrit, Institut Teknologi Bandung.

[4] Morin, P. (2013). Open Data Structures: An Introduction. Athabasca University Press. https://opendatastructures.org/.

Referensi [1] dan [2] merupakan artikel jurnal ilmiah, sedangkan [3] merupakan makalah akademik dan [4] merupakan buku referensi. Referensi tersebut mendukung pembahasan representasi graph, struktur data, serta algoritma penelusuran.
<br>...
