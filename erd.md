```mermaid
erDiagram
    BARANG {
        int id_barang PK
        string nama
        string varian
        decimal harga_beli
        decimal harga_jual
    }

    PESANAN {
        int id_pesanan PK
        int id_pelanggan FK
        int id_barang FK
        int qty
        date tgl_pesan
    }

    PEMBELI {
        int id_pembeli PK
        string nama
        string jns_kelamin
        string alamat
        string kode_pos
        string kota
        date tgl_lahir
    }

    PEMBELIAN {
        int id_pembelian PK
        int id_barang FK
        int id_suplier FK
        int qty
        date tgl
    }

    SUPLIER {
        int id_suplier PK
        string nama
        string alamat
        string kode_pos
        string kota
    }

    BARANG ||--o{ PESANAN : "1 ke banyak"
    PEMBELI ||--o{ PESANAN : "1 ke banyak"
    BARANG ||--o{ PEMBELIAN : "1 ke banyak"
    SUPLIER ||--o{ PEMBELIAN : "1 ke banyak"
```