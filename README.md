# Aplikasi-NRA
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Data & Penerbitan E-KTA</title>
    <!-- Menggunakan html2canvas untuk fitur unduh gambar -->
    <script src="cloudflare.com"></script>
    <style>
        body { font-family: Arial, sans-serif; background: #f4f6f9; margin: 0; padding: 20px; color: #333; }
        .container { display: flex; flex-wrap: wrap; gap: 20px; max-width: 1200px; margin: 0 auto; }
        .panel { background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); flex: 1; min-width: 300px; }
        h2 { border-bottom: 2px solid #007bff; padding-bottom: 8px; margin-top: 0; color: #007bff; }
        .form-group { margin-bottom: 15px; }
        label { display: block; font-weight: bold; margin-bottom: 5px; font-size: 14px; }
        input, select { width: 100%; padding: 8px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
        button { background: #007bff; color: white; border: none; padding: 10px 15px; border-radius: 4px; cursor: pointer; font-weight: bold; width: 100%; }
        button:hover { background: #0056b3; }
        
        /* Desain E-KTA */
        .preview-panel { display: flex; flex-direction: column; align-items: center; }
        .card-wrapper { padding: 10px; background: #e0e0e0; border-radius: 12px; margin-bottom: 15px; }
        .id-card { width: 400px; height: 250px; background: linear-gradient(135deg, #007bff, #00d2ff); border-radius: 10px; padding: 15px; box-sizing: border-box; color: white; position: relative; font-family: 'Segoe UI', sans-serif; box-shadow: 0 4px 15px rgba(0,0,0,0.2); overflow: hidden; }
        .card-header { font-size: 16px; font-weight: bold; text-transform: uppercase; letter-spacing: 1px; border-bottom: 1px solid rgba(255,255,255,0.3); padding-bottom: 5px; margin-bottom: 15px; }
        .card-body { display: flex; gap: 15px; }
        .photo-box { width: 100px; height: 130px; background: #ddd; border: 2px solid white; border-radius: 4px; overflow: hidden; display: flex; align-items: center; justify-content: center; }
        .photo-box img { width: 100%; height: 100%; object-fit: cover; }
        .card-details { flex: 1; display: flex; flex-direction: column; gap: 8px; }
        .detail-item { font-size: 12px; }
        .detail-label { font-size: 10px; text-transform: uppercase; opacity: 0.8; }
        .detail-val { font-size: 14px; font-weight: bold; }
        .card-nra { font-size: 16px; letter-spacing: 2px; font-family: monospace; background: rgba(0,0,0,0.2); padding: 2px 5px; border-radius: 3px; display: inline-block; }
    </style>
</head>
<body>

<h1 style="text-align: center; margin-bottom: 30px;">⚡ Sistem Penerbitan E-KTA & NRA</h1>

<div class="container">
    <!-- Panel 1: Input Data -->
    <div class="panel">
        <h2>✍️ Input Data Anggota</h2>
        <form id="memberForm">
            <div class="form-group">
                <label>Nama Lengkap</label>
                <input type="text" id="inputNama" placeholder="Contoh: Andi Pratama" required>
            </div>
            <div class="form-group">
                <label>Angkatan (Tahun)</label>
                <input type="number" id="inputAngkatan" placeholder="Contoh: 2026" required>
            </div>
            <div class="form-group">
                <label>Kecamatan</label>
                <input type="text" id="inputKecamatan" placeholder="Contoh: Palu Timur" required>
            </div>
            <div class="form-group">
                <label>Foto Profil</label>
                <input type="file" id="inputFoto" accept="image/*" required>
            </div>
            <button type="submit">Generasikan E-KTA</button>
        </form>
    </div>

    <!-- Panel 2: Edit Desain -->
    <div class="panel">
        <h2>🎨 Edit Desain KTA</h2>
        <div class="form-group">
            <label>Warna Utama KTA</label>
            <input type="color" id="editWarna1" value="#007bff">
        </div>
        <div class="form-group">
            <label>Warna Gradasi KTA</label>
            <input type="color" id="editWarna2" value="#00d2ff">
        </div>
        <div class="form-group">
            <label>Warna Teks</label>
            <input type="color" id="editWarnaTeks" value="#ffffff">
        </div>
        <div class="form-group">
            <label>Ukuran Font Nama (px)</label>
            <input type="number" id="editUkuranNama" value="14" min="10" max="24">
        </div>
    </div>

    <!-- Panel 3: Preview & Cetak -->
    <div class="panel preview-panel">
        <h2>🖨️ Preview E-KTA</h2>
        <div class="card-wrapper">
            <div class="id-card" id="ktaCard">
                <div class="card-header" id="textHeader">KARTU ANGGOTA</div>
                <div class="card-body">
                    <div class="photo-box">
                        <img id="cardFoto" src="data:image/svg+xml;utf8,<svg xmlns='w3.org' width='100' height='130'><rect width='100%' height='100%' fill='%23ccc'/></svg>" alt="Foto">
                    </div>
                    <div class="card-details">
                        <div class="detail-item">
                            <div class="detail-label">Nama Anggota</div>
                            <div class="detail-val" id="cardNama">NAMA LENGKAP</div>
                        </div>
                        <div class="detail-item">
                            <div class="detail-label">Nomor Registrasi Anggota (NRA)</div>
                            <div class="card-nra" id="cardNRA">NRA.0000.000</div>
                        </div>
                        <div class="detail-item">
                            <div class="detail-label">Kecamatan / Angkatan</div>
                            <div class="detail-val" id="cardKet">WILAYAH - TAHUN</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <button id="btnDownload" style="background: #28a745;">💾 Unduh Gambar E-KTA</button>
    </div>
</div>

<script>
    // Elemen Input & Form
    const memberForm = document.getElementById('memberForm');
    const inputNama = document.getElementById('inputNama');
    const inputAngkatan = document.getElementById('inputAngkatan');
    const inputKecamatan = document.getElementById('inputKecamatan');
    const inputFoto = document.getElementById('inputFoto');

    // Elemen Preview KTA
    const ktaCard = document.getElementById('ktaCard');
    const cardNama = document.getElementById('cardNama');
    const cardNRA = document.getElementById('cardNRA');
    const cardKet = document.getElementById('cardKet');
    const cardFoto = document.getElementById('cardFoto');

    // Elemen Edit Kustomisasi
    const editWarna1 = document.getElementById('editWarna1');
    const editWarna2 = document.getElementById('editWarna2');
    const editWarnaTeks = document.getElementById('editWarnaTeks');
    const editUkuranNama = document.getElementById('editUkuranNama');
    const btnDownload = document.getElementById('btnDownload');

    // Pembuat Nomor Registrasi Anggota (NRA) Otomatis
    function generateNRA(angkatan) {
        const tahunSingkat = angkatan.toString().slice(-2);
        const nomorAcak = Math.floor(1000 + Math.random() * 9000); // 4 digit angka unik
        return `NRA.${tahunSingkat}.${nomorAcak}`;
    }

    // Aksi kirim data / submit form
    memberForm.addEventListener('submit', function(e) {
        e.preventDefault();
        
        // Update Teks KTA
        cardNama.innerText = inputNama.value.toUpperCase();
        const nraBaru = generateNRA(inputAngkatan.value);
        cardNRA.innerText = nraBaru;
        cardKet.innerText = `${inputKecamatan.value.toUpperCase()} - AKT. ${inputAngkatan.value}`;
        
        // Update File Foto
        const file = inputFoto.files[0];
        if (file) {
            const reader = new FileReader();
            reader.onload = function(e) {
                cardFoto.src = e.target.result;
            }
            reader.readAsDataURL(file);
        }
    });

    // Fitur Live Preview untuk Mengedit Desain
    function updateDesain() {
        ktaCard.style.background = `linear-gradient(135deg, ${editWarna1.value}, ${editWarna2.value})`;
        ktaCard.style.color = editWarnaTeks.value;
        cardNama.style.fontSize = `${editUkuranNama.value}px`;
    }

    editWarna1.addEventListener('input', updateDesain);
    editWarna2.addEventListener('input', updateDesain);
    editWarnaTeks.addEventListener('input', updateDesain);
    editUkuranNama.addEventListener('input', updateDesain);

    // Fitur Unduh Kartu ke Format Gambar (PNG)
    btnDownload.addEventListener('click', function() {
        html2canvas(ktaCard, { useCORS: true, scale: 2 }).then(canvas => {
            const link = document.createElement('a');
            link.download = `E-KTA_${cardNama.innerText.replace(/\s+/g, '_')}.png`;
            link.href = canvas.toDataURL('image/png');
            link.click();
        });
    });
</script>

</body>
</html>
