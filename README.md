<?php
session_start();

// 1. PENERAPAN OOP PHP (Class, Property, Encapsulation, Constructor, & Minimal 3 Method)
class InventarisBarang {
    // Encapsulation (private & protected properties)
    private $kodeBarang;
    private $namaBarang;
    private $kategori;
    private $stok;
    private $hargaSatuan;

    // Constructor
    public function __construct($kode, $nama, $kategori, $stok, $harga) {
        $this->kodeBarang = htmlspecialchars(trim($kode));
        $this->namaBarang = htmlspecialchars(trim($nama));
        $this->kategori = htmlspecialchars(trim($kategori));
        $this->stok = (int)$stok;
        $this->hargaSatuan = (float)$harga;
    }

    // Method 1: Getter untuk mengambil data barang (Encapsulation)
    public function getDetailBarang() {
        return [
            'kode' => $this->kodeBarang,
            'nama' => $this->namaBarang,
            'kategori' => $this->kategori,
            'stok' => $this->stok,
            'harga' => $this->hargaSatuan,
            'total_nilai' => $this->hitungTotalNilai(),
            'status' => $this->cekStatusStok()
        ];
    }

    // Method 2: Menghitung total nilai aset barang
    public function hitungTotalNilai() {
        return $this->stok * $this->hargaSatuan;
    }

    // Method 3: Logika percabangan untuk status stok barang
    public function cekStatusStok() {
        if ($this->stok == 0) {
            return ['label' => 'Habis', 'badge' => 'danger'];
        } elseif ($this->stok <= 5) {
            return ['label' => 'Menipis', 'badge' => 'warning text-dark'];
        } else {
            return ['label' => 'Tersedia', 'badge' => 'success'];
        }
    }

    // Method 4: Validasi input data barang (Logika Validasi)
    public static function validasiInput($kode, $nama, $stok, $harga) {
        if (empty($kode) || empty($nama)) {
            return "Kode Barang dan Nama Barang wajib diisi!";
        }
        if ($stok < 0) {
            return "Jumlah stok tidak boleh kurang dari 0!";
        }
        if ($harga <= 0) {
            return "Harga satuan harus lebih besar dari Rp 0!";
        }
        return true; // Valid
    }
}

// Inisialisasi penyimpanan data sementara menggunakan Session
if (!isset($_SESSION['daftar_inventaris'])) {
    $_SESSION['daftar_inventaris'] = [];
}

$pesanError = "";
$pesanSukses = "";

// 2. PROSES PENGOLAHAN DATA (Input & Validasi)
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['tambah_barang'])) {
    $kode = $_POST['kode_barang'];
    $nama = $_POST['nama_barang'];
    $kategori = $_POST['kategori'];
    $stok = $_POST['stok'];
    $harga = $_POST['harga'];

    // Jalankan validasi
    $hasilValidasi = InventarisBarang::validasiInput($kode, $nama, $stok, $harga);

    // Cek duplikasi kode barang menggunakan perulangan foreach
    $kodeSudahAda = false;
    foreach ($_SESSION['daftar_inventaris'] as $item) {
        if (strtolower($item['kode']) === strtolower(trim($kode))) {
            $kodeSudahAda = true;
            break;
        }
    }

    if ($hasilValidasi !== true) {
        $pesanError = $hasilValidasi;
    } elseif ($kodeSudahAda) {
        $pesanError = "Kode barang '$kode' sudah terdaftar! Gunakan kode lain.";
    } else {
        // Buat Object baru dari class InventarisBarang
        $barangBaru = new InventarisBarang($kode, $nama, $kategori, $stok, $harga);
        $_SESSION['daftar_inventaris'][] = $barangBaru->getDetailBarang();
        $pesanSukses = "Data barang berhasil ditambahkan ke inventaris!";
    }
}

// Fitur Reset/Hapus Semua Data
if (isset($_GET['aksi']) && $_GET['aksi'] === 'reset') {
    $_SESSION['daftar_inventaris'] = [];
    header("Location: index.php");
    exit;
}
?>

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Pengelolaan Inventaris Barang</title>
    <!-- Menggunakan Bootstrap 5 CDN untuk Styling -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container py-5">
    <div class="text-center mb-4">
        <h2 class="fw-bold text-primary">Sistem Pengelolaan Inventaris Barang</h2>
        <p class="text-muted">Aplikasi Berbasis PHP OOP - UAS Pemrograman Web 2</p>
    </div>

    <div class="row g-4">
        <!-- BAGIAN INPUT DATA -->
        <div class="col-md-4">
            <div class="card shadow-sm border-0">
                <div class="card-header bg-primary text-white fw-semibold">
                    + Tambah Barang Inventaris
                </div>
                <div class="card-body">
                    <?php if ($pesanError): ?>
                        <div class="alert alert-danger py-2"><?= $pesanError; ?></div>
                    <?php endif; ?>

                    <?php if ($pesanSukses): ?>
                        <div class="alert alert-success py-2"><?= $pesanSukses; ?></div>
                    <?php endif; ?>

                    <form method="POST" action="">
                        <div class="mb-3">
                            <label class="form-label">Kode Barang</label>
                            <input type="text" name="kode_barang" class="form-control" placeholder="Contoh: BRG-001">
                        </div>
                        <div class="mb-3">
                            <label class="form-label">Nama Barang</label>
                            <input type="text" name="nama_barang" class="form-control" placeholder="Contoh: Laptop Asus">
                        </div>
                        <div class="mb-3">
                            <label class="form-label">Kategori</label>
                            <select name="kategori" class="form-select">
                                <option value="Elektronik">Elektronik</option>
                                <option value="ATK & Kantor">ATK & Kantor</option>
                                <option value="Furnitur">Furnitur</option>
                                <option value="Lainnya">Lainnya</option>
                            </select>
                        </div>
                        <div class="mb-3">
                            <label class="form-label">Jumlah Stok</label>
                            <input type="number" name="stok" class="form-control" value="0">
                        </div>
                        <div class="mb-3">
                            <label class="form-label">Harga Satuan (Rp)</label>
                            <input type="number" name="harga" class="form-control" placeholder="Contoh: 5000000">
                        </div>
                        <button type="submit" name="tambah_barang" class="btn btn-primary w-100">Simpan Barang</button>
                    </form>
                </div>
            </div>
        </div>

        <!-- BAGIAN OUTPUT TABEL DATA -->
        <div class="col-md-8">
            <div class="card shadow-sm border-0">
                <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center">
                    <span class="fw-semibold">Daftar Inventaris Barang</span>
                    <a href="?aksi=reset" class="btn btn-sm btn-outline-light" onclick="return confirm('Hapus semua data?')">Reset Data</a>
                </div>
                <div class="card-body">
                    <div class="table-responsive">
                        <table class="table table-bordered table-hover align-middle">
                            <thead class="table-secondary text-center">
                                <tr>
                                    <th>No</th>
                                    <th>Kode</th>
                                    <th>Nama Barang</th>
                                    <th>Kategori</th>
                                    <th>Stok</th>
                                    <th>Harga Satuan</th>
                                    <th>Total Nilai</th>
                                    <th>Status</th>
                                </tr>
                            </thead>
                            <tbody>
                                <?php 
                                // 3. PERULANGAN (FOREACH) & KALKULASI TOTAL
                                $totalSeluruhAset = 0;
                                $totalUnit = 0;

                                if (empty($_SESSION['daftar_inventaris'])): ?>
                                    <tr>
                                        <td colspan="8" class="text-center text-muted py-4">Belum ada data barang. Silakan input melalui form di samping.</td>
                                    </tr>
                                <?php else: 
                                    $no = 1;
                                    foreach ($_SESSION['daftar_inventaris'] as $brg): 
                                        $totalSeluruhAset += $brg['total_nilai'];
                                        $totalUnit += $brg['stok'];
                                ?>
                                    <tr>
                                        <td class="text-center"><?= $no++; ?></td>
                                        <td class="fw-bold"><?= $brg['kode']; ?></td>
                                        <td><?= $brg['nama']; ?></td>
                                        <td><?= $brg['kategori']; ?></td>
                                        <td class="text-center"><?= $brg['stok']; ?></td>
                                        <td class="text-end">Rp <?= number_format($brg['harga'], 0, ',', '.'); ?></td>
                                        <td class="text-end fw-semibold">Rp <?= number_format($brg['total_nilai'], 0, ',', '.'); ?></td>
                                        <td class="text-center">
                                            <span class="badge bg-<?= $brg['status']['badge']; ?>">
                                                <?= $brg['status']['label']; ?>
                                            </span>
                                        </td>
                                    </tr>
                                <?php endforeach; endif; ?>
                            </tbody>
                            <?php if (!empty($_SESSION['daftar_inventaris'])): ?>
                            <tfoot class="table-light fw-bold">
                                <tr>
                                    <td colspan="4" class="text-end">Total Keseluruhan:</td>
                                    <td class="text-center"><?= $totalUnit; ?> Unit</td>
                                    <td></td>
                                    <td class="text-end text-primary">Rp <?= number_format($totalSeluruhAset, 0, ',', '.'); ?></td>
                                    <td></td>
                                </tr>
                            </tfoot>
                            <?php endif; ?>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

</body>
</html>
