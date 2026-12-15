# <h1 align="center">Laporan Praktikum Modul 14 - Graph </h1>
<p align="center">Zuhra Hanani Ramadhina - 109082500143</p>

## Dasar Teori

Graph adalah struktur data non-linear yang terdiri dari kumpulan node (vertex) dan kumpulan sisi (edge) yang menghubungkan pasangan node [1]. Berbeda dengan tree yang bersifat hierarkis, graph dapat memiliki hubungan antar node secara bebas, sehingga cocok untuk merepresentasikan jaringan seperti peta jalan, jaringan komputer, atau hubungan antar pengguna [2]. Pada modul ini, graph diimplementasikan dengan linked list menggunakan bahasa C++.

### A. Jenis dan Representasi Graph

#### 1. Graph Berarah dan Tidak Berarah
Pada graph tidak berarah (undirected graph), edge bersifat dua arah, sehingga jika node A terhubung ke node B maka node B juga terhubung ke node A. Pada graph berarah (directed graph), edge hanya berlaku satu arah [1]. Modul ini memakai graph tidak berarah, sehingga setiap koneksi dibuat dua kali, yaitu dari node pertama ke kedua dan sebaliknya.

#### 2. Adjacency List
Salah satu cara merepresentasikan graph adalah adjacency list, yaitu setiap node memiliki daftar (list) node-node yang bertetangga dengannya [1][3]. Pada implementasi linked list, list utama menyimpan seluruh node, dan tiap node memiliki list edge yang menunjuk ke node tetangganya. Representasi ini hemat memori untuk graph yang edge-nya relatif sedikit.

#### 3. Operasi Dasar
Operasi dasar pada graph meliputi pembuatan graph kosong, penambahan node, penghubungan dua node dengan edge, pemutusan hubungan, penghapusan node beserta seluruh edge yang berkaitan dengannya, dan penampilan isi graph [2].

### B. Penelusuran Graph (Traversal)

#### 1. Breadth First Search (BFS)
BFS menelusuri graph level demi level, dimulai dari node awal, lalu seluruh tetangganya, lalu tetangga dari tetangga, dan seterusnya. Penelusuran ini memakai struktur data queue (antrian) agar node dikunjungi sesuai urutan masuknya [1][3].

#### 2. Depth First Search (DFS)
DFS menelusuri graph sedalam mungkin melalui satu cabang sebelum kembali (backtrack) untuk menelusuri cabang lain. Penelusuran ini dapat dilakukan dengan rekursi atau dengan struktur data stack [1][3].

#### 3. Penanda Visited
Karena graph dapat memiliki siklus, node yang sudah dikunjungi harus ditandai (visited) agar tidak ditelusuri berulang. Tanda ini perlu di-reset sebelum setiap penelusuran baru dimulai [1].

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
File `graph.h` mendefinisikan struct `ElmNode` (berisi `info`, `visited`, pointer `firstEdge`, dan `Next`), struct `ElmEdge` (berisi pointer `Node` ke node tujuan dan `Next`), serta struct `Graph` yang menyimpan `First`. File ini juga mendeklarasikan fungsi untuk membuat graph, alokasi node dan edge, insert, connect, disconnect, delete node, print, reset visited, serta penelusuran BFS dan DFS.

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
Fungsi `CreateGraph` mengosongkan graph, `AlokasiNode` dan `AlokasiEdge` membuat node dan edge baru, dan `InsertNode` menambahkan node di akhir list. Fungsi `FindNode` mencari alamat node berdasarkan info-nya. Fungsi `ConnectNode` menghubungkan dua node dengan membuat edge dua arah (karena graph tidak berarah), sedangkan `DisconnectNode` melepas edge dari satu node ke node lain. Fungsi `DeleteNode` menghapus semua edge yang mengarah ke node tersebut, menghapus edge yang keluar darinya, lalu melepas node dari list utama. Fungsi `PrintInfoGraph` menampilkan adjacency list tiap node.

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
Pada `main.cpp`, graph dibuat dengan enam node (A sampai F) lalu dihubungkan dengan delapan edge. Program menampilkan adjacency list dan hasil traversal BFS dan DFS dari node A. Setelah itu node E dihapus dengan `DeleteNode`, program memeriksa dengan `FindNode` apakah node E benar-benar terhapus, lalu menampilkan lagi adjacency list dan hasil traversal graph yang baru.

## Unguided 

### 1.   
#### Source Code graph.h
```C++
#ifndef GRAPH_H
#define GRAPH_H

#include <iostream>
#define Nil NULL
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

// ===== Soal 1 =====
void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);
adrNode FindNode(Graph G, infoGraph X);

// ===== Soal 2 =====
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);

// ===== Soal 3 =====
void PrintBFS(Graph G, adrNode N);

#endif
```
File `graph.h` mendefinisikan `infoGraph` (char), struct `ElmNode` (berisi `info`, `visited`, `firstEdge`, dan `Next`), struct `ElmEdge` (berisi `Node` dan `Next`), dan struct `Graph` dengan pointer `first`. Pada soal, `adrEdge` tertulis pointer ke `ElmNode`, tetapi di sini dibuat pointer ke `ElmEdge` agar sesuai dengan fungsinya sebagai penunjuk edge. File ini mendeklarasikan fungsi soal 1 (`CreateGraph`, `InsertNode`, `ConnectNode`, `PrintInfoGraph`, `FindNode`), fungsi soal 2 (`ResetVisited`, `PrintDFS`), dan fungsi soal 3 (`PrintBFS`).

#### Source Code graph.cpp
```C++
#include "graph.h"

// ===== Soal 1 =====
void CreateGraph(Graph &G) {
    G.first = Nil;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = Nil;
    P->Next = Nil;

    if (G.first == Nil) {
        G.first = P;
    } else {
        adrNode Q = G.first;
        while (Q->Next != Nil) {
            Q = Q->Next;
        }
        Q->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != Nil && P->info != X) {
        P = P->Next;
    }
    return P;
}

// menambah edge dari node "dari" ke node "ke" (di akhir list edge)
void tambahEdge(adrNode dari, adrNode ke) {
    adrEdge E = new ElmEdge;
    E->Node = ke;
    E->Next = Nil;

    if (dari->firstEdge == Nil) {
        dari->firstEdge = E;
    } else {
        adrEdge Q = dari->firstEdge;
        while (Q->Next != Nil) {
            Q = Q->Next;
        }
        Q->Next = E;
    }
}

// graph tidak berarah: edge dibuat dua arah
void ConnectNode(adrNode N1, adrNode N2) {
    tambahEdge(N1, N2);
    tambahEdge(N2, N1);
}

void PrintInfoGraph(Graph G) {
    adrNode P = G.first;
    while (P != Nil) {
        cout << P->info << " :";
        adrEdge E = P->firstEdge;
        while (E != Nil) {
            cout << " " << E->Node->info;
            E = E->Next;
        }
        cout << endl;
        P = P->Next;
    }
}

// ===== Soal 2 =====
void ResetVisited(Graph G) {
    adrNode P = G.first;
    while (P != Nil) {
        P->visited = 0;
        P = P->Next;
    }
}

void DFS(adrNode N) {
    N->visited = 1;
    cout << N->info << " ";
    adrEdge E = N->firstEdge;
    while (E != Nil) {
        if (E->Node->visited == 0) {
            DFS(E->Node);
        }
        E = E->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    ResetVisited(G);
    DFS(N);
    cout << endl;
}

// ===== Soal 3 =====
void PrintBFS(Graph G, adrNode N) {
    ResetVisited(G);

    adrNode antrian[100];
    int depan = 0, belakang = 0;

    N->visited = 1;
    antrian[belakang++] = N;

    while (depan < belakang) {
        adrNode P = antrian[depan++];
        cout << P->info << " ";

        adrEdge E = P->firstEdge;
        while (E != Nil) {
            if (E->Node->visited == 0) {
                E->Node->visited = 1;
                antrian[belakang++] = E->Node;
            }
            E = E->Next;
        }
    }
    cout << endl;
}
```
Fungsi `CreateGraph` mengosongkan graph dan `InsertNode` menambahkan node baru di akhir list dengan `visited` bernilai 0. Fungsi `FindNode` mencari alamat node berdasarkan hurufnya sehingga dapat dipakai untuk `ConnectNode`. Fungsi `tambahEdge` menambahkan edge di akhir list edge sebuah node, dan `ConnectNode` memanggilnya dua kali (N1 ke N2 dan N2 ke N1) karena graph tidak berarah. Fungsi `PrintInfoGraph` menampilkan tiap node beserta tetangganya.

Untuk soal 2, `ResetVisited` mengembalikan tanda visited semua node ke 0. Fungsi `DFS` bersifat rekursif: node ditandai visited dan dicetak, lalu tiap tetangga yang belum visited ditelusuri lebih dalam. Fungsi `PrintDFS` memanggil `ResetVisited` lalu `DFS` dari node awal.

Untuk soal 3, `PrintBFS` memakai antrian berupa array: node awal dimasukkan dan ditandai visited, lalu setiap node yang diambil dari depan antrian dicetak dan tetangganya yang belum visited dimasukkan ke belakang antrian.

#### Source Code main1.cpp
```C++
#include <iostream>
#include "graph.h"
using namespace std;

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

    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    PrintInfoGraph(G);
    return 0;
}
```
Pada `main1.cpp`, delapan node (A sampai H) dimasukkan ke graph, lalu sepuluh edge dibuat dengan `ConnectNode` sesuai Gambar 14-14, dengan `FindNode` untuk mendapatkan alamat tiap node. Program menampilkan adjacency list dengan `PrintInfoGraph`. Misalnya node A terhubung ke B dan C, sedangkan node H terhubung ke D, E, F, dan G.

### Output Unguided 1 :

##### Output 
![Screenshot Output Unguided 1](output%20main1.png)


### 2. 

#### Source Code main2.cpp
```C++
#include <iostream>
#include "graph.h"
using namespace std;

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

    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    cout << "DFS dari A : ";
    PrintDFS(G, FindNode(G, 'A'));
    return 0;
}
```
Pada `main2.cpp`, graph dibuat sama seperti soal 1, lalu program memanggil `PrintDFS` dari node A. Penelusuran masuk sedalam mungkin: A, lalu B, D, H, lanjut ke E (tetangga H berikutnya), kembali ke H untuk F, lalu C, dan terakhir G. Hasilnya `A B D H E F C G`.

### Output Unguided 2 :

#### Output
![Screenshot Output Unguided 2](output%20main2.png)


### 3. 

#### Source Code main3.cpp
```C++
#include <iostream>
#include "graph.h"
using namespace std;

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

    ConnectNode(FindNode(G, 'A'), FindNode(G, 'B'));
    ConnectNode(FindNode(G, 'A'), FindNode(G, 'C'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'D'));
    ConnectNode(FindNode(G, 'B'), FindNode(G, 'E'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'F'));
    ConnectNode(FindNode(G, 'C'), FindNode(G, 'G'));
    ConnectNode(FindNode(G, 'D'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'E'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'F'), FindNode(G, 'H'));
    ConnectNode(FindNode(G, 'G'), FindNode(G, 'H'));

    cout << "BFS dari A : ";
    PrintBFS(G, FindNode(G, 'A'));
    return 0;
}
```
Pada `main3.cpp`, graph dibuat sama seperti soal 1, lalu program memanggil `PrintBFS` dari node A. Penelusuran dilakukan per level: A, lalu tetangganya (B dan C), lalu level berikutnya (D, E, F, G), dan terakhir H. Hasilnya `A B C D E F G H`.

### Output Unguided 3 :

#### Output
![Screenshot Output Unguided 3](output%20main3.png)


## Kesimpulan

Dari praktikum modul 14 dapat disimpulkan bahwa graph adalah struktur data yang terdiri dari node dan edge, dan dapat direpresentasikan dengan adjacency list menggunakan linked list. Pada graph tidak berarah, setiap koneksi harus dibuat dua arah agar hubungan antar node berlaku bolak-balik. Operasi seperti insert node, connect, dan delete node harus memperhatikan edge yang berkaitan, terutama pada penghapusan node yang harus diikuti penghapusan semua edge yang menuju dan keluar dari node tersebut.

Selain itu, penelusuran graph dapat dilakukan dengan BFS yang bekerja per level menggunakan queue, dan DFS yang menelusuri sedalam mungkin menggunakan stack atau rekursi. Penanda visited diperlukan agar node tidak dikunjungi berulang, dan hasil penelusuran bergantung pada urutan edge yang dibuat.

## Referensi

[1] T. H. Cormen, C. E. Leiserson, R. L. Rivest, and C. Stein, *Introduction to Algorithms*, 4th ed. Cambridge, MA, USA: MIT Press, 2022.

[2] A. Drozdek, *Data Structures and Algorithms in C++*, 4th ed. Boston, MA, USA: Cengage Learning, 2013.

[3] M. A. Weiss, *Data Structures and Algorithm Analysis in C++*, 4th ed. Upper Saddle River, NJ, USA: Pearson, 2014.