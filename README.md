<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


    { "en": "Apa Kepanjangan Dari AC?", "id": "Alternating Current (Arus Bolak-balik)." },
    { "en": "Apa Artinya Arus Bolak-balik?", "id": "Arus Yang Arahnya Berubah Secara Periodik." },
    { "en": "Apa Bentuk Gelombang AC Yang Paling Umum?", "id": "Gelombang Sinusoidal." },
    { "en": "Siapa Yang Mempopulerkan Sistem AC?", "id": "Nikola Tesla." },
    { "en": "Apa Itu Frekuensi?", "id": "Jumlah Siklus Lengkap Per Detik." },
    { "en": "Apa Satuan Dari Frekuensi?", "id": "Hertz (Hz)." },
    { "en": "Berapa Frekuensi Listrik Jaringan Di Indonesia?", "id": "Lima Puluh Hertz (50 Hz)." },
    { "en": "Apa Itu Periode (T)?", "id": "Waktu Yang Dibutuhkan Untuk Satu Siklus." },
    { "en": "Apa Hubungan Antara Frekuensi Dan Periode?", "id": "Periode Adalah Kebalikan Dari Frekuensi (T=1/f)." },
    { "en": "Apa Satuan Dari Periode?", "id": "Detik (Seconds)." },
    { "en": "Apa Itu Amplitudo?", "id": "Nilai Puncak Maksimum Dari Gelombang." },
    { "en": "Amplitudo Menentukan Apa Pada Sinyal?", "id": "Kekuatan Atau Intensitas Sinyal." },
    { "en": "Apa Itu Nilai Puncak-ke-Puncak (Peak-to-Peak)?", "id": "Selisih Antara Puncak Maksimum Dan Minimum." },
    { "en": "Apa Itu Nilai Sesaat (Instantaneous Value)?", "id": "Nilai Tegangan Atau Arus Pada Suatu Waktu." },
    { "en": "Apa Itu Nilai Rata-rata (Average Value)?", "id": "Nilai Rata-rata Gelombang Selama Setengah Siklus." },
    { "en": "Berapa Nilai Rata-rata Gelombang Sinus Penuh?", "id": "Nol." },
    { "en": "Mengapa Nilai Rata-ratanya Nol?", "id": "Karena Area Positif Dan Negatif Sama." },
    { "en": "Apa Itu Nilai RMS?", "id": "Root Mean Square (Akar Rata-rata Kuadrat)." },
    { "en": "Nilai RMS Juga Dikenal Sebagai Nilai Apa?", "id": "Nilai Efektif." },
    { "en": "Apa Arti Nilai Efektif?", "id": "Nilai DC Yang Menghasilkan Panas Sama." },
    { "en": "Tegangan 220V Di Rumah Adalah Nilai Apa?", "id": "Nilai RMS." },
    { "en": "Bagaimana Rumus RMS Untuk Gelombang Sinus?", "id": "V_rms = V_puncak / √2." },
    { "en": "Berapa Nilai Puncak Dari Tegangan 220V RMS?", "id": "Sekitar Tiga Ratus Sebelas Volt." },
    { "en": "Alat Ukur Apa Yang Menampilkan Nilai RMS?", "id": "Multimeter AC." },
    { "en": "Apa Itu Fasa?", "id": "Posisi Relatif Gelombang Terhadap Waktu." },
    { "en": "Apa Itu Sudut Fasa?", "id": "Perbedaan Fasa Antara Dua Gelombang." },
    { "en": "Apa Artinya Dua Gelombang 'Sefasa' (In-phase)?", "id": "Puncak Dan Lembahnya Terjadi Bersamaan." },
    { "en": "Berapa Sudut Fasa Jika Sefasa?", "id": "Nol Derajat." },
    { "en": "Apa Artinya 'Berlawanan Fasa' (Out-of-phase)?", "id": "Puncak Satu Bertemu Lembah Lainnya." },
    { "en": "Berapa Sudut Fasa Jika Berlawanan Fasa?", "id": "Seratus Delapan Puluh Derajat." },
    { "en": "Apa Artinya Gelombang 'Mendahului' (Leading)?", "id": "Mencapai Puncaknya Terlebih Dahulu." },
    { "en": "Apa Artinya Gelombang 'Tertinggal' (Lagging)?", "id": "Mencapai Puncaknya Belakangan." },
    { "en": "Apa Itu Fasor?", "id": "Representasi Vektor Dari Gelombang Sinusoidal." },
    { "en": "Apa Yang Direpresentasikan Oleh Panjang Fasor?", "id": "Amplitudo Atau Nilai RMS." },
    { "en": "Apa Yang Direpresentasikan Oleh Sudut Fasor?", "id": "Sudut Fasa Relatif." },
    { "en": "Mengapa Fasor Berguna?", "id": "Menyederhanakan Perhitungan Rangkaian AC." },
    { "en": "Perhitungan AC Diubah Menjadi Apa?", "id": "Penjumlahan Vektor Atau Aljabar Kompleks." },
    { "en": "Apa Saja Komponen Pasif Dasar?", "id": "Resistor, Kapasitor, Dan Induktor." },
    { "en": "Bagaimana Perilaku Resistor Di Rangkaian AC?", "id": "Menghambat Arus Sama Seperti Di DC." },
    { "en": "Bagaimana Fasa Antara Tegangan Dan Arus Di Resistor?", "id": "Keduanya Sefasa." },
    { "en": "Hukum Apa Yang Berlaku Untuk Resistor Di AC?", "id": "Hukum Ohm (V = IR)." },
    { "en": "Apa Itu Impedansi (Z)?", "id": "Hambatan Total Terhadap Arus AC." },
    { "en": "Apa Satuan Impedansi?", "id": "Ohm (Ω)." },
    { "en": "Impedansi Adalah Besaran Skalar Atau Kompleks?", "id": "Besaran Kompleks." },
    { "en": "Impedansi Terdiri Dari Apa Saja?", "id": "Resistansi (R) Dan Reaktansi (X)." },
    { "en": "Apa Itu Resistansi (R)?", "id": "Bagian Riil Dari Impedansi." },
    { "en": "Apa Itu Reaktansi (X)?", "id": "Bagian Imajiner Dari Impedansi." },
    { "en": "Komponen Apa Yang Memiliki Reaktansi?", "id": "Kapasitor Dan Induktor." },
    { "en": "Apakah Resistor Memiliki Reaktansi?", "id": "Tidak, Reaktansinya Nol." },
    { "en": "Apa Itu Reaktansi Kapasitif (Xc)?", "id": "Hambatan Kapasitor Terhadap Arus AC." },
    { "en": "Bagaimana Hubungan Xc Dengan Frekuensi?", "id": "Berbanding Terbalik Dengan Frekuensi." },
    { "en": "Pada Frekuensi Tinggi, Xc Menjadi Bagaimana?", "id": "Sangat Kecil (Mendekati Hubung Singkat)." },
    { "en": "Pada Frekuensi Rendah (DC), Xc Menjadi Bagaimana?", "id": "Sangat Besar (Mendekati Rangkaian Terbuka)." },
    { "en": "Apa Itu Reaktansi Induktif (Xl)?", "id": "Hambatan Induktor Terhadap Arus AC." },
    { "en": "Bagaimana Hubungan Xl Dengan Frekuensi?", "id": "Berbanding Lurus Dengan Frekuensi." },
    { "en": "Pada Frekuensi Tinggi, Xl Menjadi Bagaimana?", "id": "Sangat Besar (Mendekati Rangkaian Terbuka)." },
    { "en": "Pada Frekuensi Rendah (DC), Xl Menjadi Bagaimana?", "id": "Sangat Kecil (Mendekati Hubung Singkat)." },
    { "en": "Bagaimana Fasa Arus Terhadap Tegangan Di Kapasitor?", "id": "Arus Mendahului Tegangan 90 Derajat." },
    { "en": "Bagaimana Fasa Tegangan Terhadap Arus Di Induktor?", "id": "Tegangan Mendahului Arus 90 Derajat." },
    { "en": "Jembatan Keledai Untuk Mengingatnya?", "id": "ELI The ICE Man." },
    { "en": "Apa Arti ELI?", "id": "Tegangan (E) Mendahului Arus (I) Di Induktor (L)." },
    { "en": "Apa Arti ICE?", "id": "Arus (I) Mendahului Tegangan (E) Di Kapasitor (C)." },
    { "en": "Apa Itu Rangkaian RC Seri?", "id": "Resistor Dan Kapasitor Dihubungkan Seri." },
    { "en": "Apa Itu Rangkaian RL Seri?", "id": "Resistor Dan Induktor Dihubungkan Seri." },
    { "en": "Apa Itu Rangkaian RLC Seri?", "id": "Ketiga Komponen Dihubungkan Secara Seri." },
    { "en": "Bagaimana Menghitung Impedansi Total Rangkaian Seri?", "id": "Menjumlahkan Setiap Impedansi Secara Vektor." },
    { "en": "Apa Itu Segitiga Impedansi?", "id": "Representasi Grafis Dari R, X, Dan Z." },
    { "en": "Sisi Datar Segitiga Adalah Apa?", "id": "Resistansi (R)." },
    { "en": "Sisi Tegak Segitiga Adalah Apa?", "id": "Reaktansi Total (Xl - Xc)." },
    { "en": "Sisi Miring Segitiga Adalah Apa?", "id": "Impedansi Total (Z)." },
    { "en": "Apa Itu Admitansi (Y)?", "id": "Kebalikan Dari Impedansi (Y = 1/Z)." },
    { "en": "Apa Satuan Admitansi?", "id": "Siemens (S)." },
    { "en": "Kapan Admitansi Berguna?", "id": "Dalam Analisis Rangkaian Paralel." },
    { "en": "Admitansi Terdiri Dari Apa Saja?", "id": "Konduktansi (G) Dan Suseptansi (B)." },
    { "en": "Apa Itu Konduktansi (G)?", "id": "Bagian Riil Dari Admitansi." },
    { "en": "Apa Itu Suseptansi (B)?", "id": "Bagian Imajiner Dari Admitansi." },
    { "en": "Apa Itu Daya Rata-rata?", "id": "Daya Nyata Yang Dikonsumsi Rangkaian." },
    { "en": "Apa Satuan Daya Rata-rata?", "id": "Watt (W)." },
    { "en": "Komponen Apa Yang Mengonsumsi Daya Rata-rata?", "id": "Hanya Resistor." },
    { "en": "Berapa Daya Rata-rata Kapasitor Ideal?", "id": "Nol." },
    { "en": "Berapa Daya Rata-rata Induktor Ideal?", "id": "Nol." },
    { "en": "Apa Itu Daya Reaktif (Q)?", "id": "Daya Yang Disimpan Dan Dilepaskan." },
    { "en": "Apa Satuan Daya Reaktif?", "id": "Volt-Ampere Reactive (VAR)." },
    { "en": "Komponen Apa Yang Berhubungan Dengan Daya Reaktif?", "id": "Kapasitor Dan Induktor." },
    { "en": "Apa Itu Daya Tampak (S)?", "id": "Daya Total Yang Disediakan Sumber." },
    { "en": "Apa Satuan Daya Tampak?", "id": "Volt-Ampere (VA)." },
    { "en": "Apa Itu Faktor Daya (Power Factor)?", "id": "Rasio Antara Daya Nyata Dan Daya Tampak." },
    { "en": "Berapa Nilai Faktor Daya Ideal?", "id": "Satu." },
    { "en": "Faktor Daya Satu Berarti Rangkaian Bersifat Apa?", "id": "Murni Resistif." },
    { "en": "Apa Itu Segitiga Daya?", "id": "Hubungan Geometris Antara P, Q, Dan S." },
    { "en": "Daya Nyata (P) Adalah Sisi Apa?", "id": "Sisi Datar." },
    { "en": "Daya Reaktif (Q) Adalah Sisi Apa?", "id": "Sisi Tegak." },
    { "en": "Daya Tampak (S) Adalah Sisi Apa?", "id": "Sisi Miring." },
    { "en": "Apa Itu Resonansi Dalam Rangkaian AC?", "id": "Saat Reaktansi Induktif Sama Dengan Kapasitif." },
    { "en": "Apa Yang Terjadi Pada Resonansi Seri?", "id": "Impedansi Rangkaian Mencapai Nilai Minimum." },
    { "en": "Berapa Nilai Impedansi Saat Resonansi Seri?", "id": "Sama Dengan Nilai Resistansi (Z=R)." },
    { "en": "Apa Yang Terjadi Pada Arus Saat Resonansi Seri?", "id": "Arus Rangkaian Mencapai Nilai Maksimum." },
    { "en": "Apa Itu Frekuensi Resonansi?", "id": "Frekuensi Di Mana Resonansi Terjadi." },
    { "en": "Bagaimana Rumus Frekuensi Resonansi?", "id": "f = 1 / (2π√(LC))." },
    { "en": "Apa Faktor Daya Saat Resonansi?", "id": "Satu (Murni Resistif)." },
    { "en": "Apa Yang Terjadi Pada Resonansi Paralel?", "id": "Impedansi Rangkaian Mencapai Nilai Maksimum." },
    { "en": "Apa Yang Terjadi Pada Arus Sumber Saat Resonansi Paralel?", "id": "Arus Sumber Mencapai Nilai Minimum." },
    { "en": "Rangkaian Resonansi Paralel Juga Disebut Apa?", "id": "Rangkaian Tangki (Tank Circuit)." },
    { "en": "Mengapa Disebut Rangkaian Tangki?", "id": "Karena Menyimpan Energi Yang Berosilasi." },
    { "en": "Apa Itu Faktor Kualitas (Q Factor)?", "id": "Ukuran Ketajaman Kurva Resonansi." },
    { "en": "Faktor Q Tinggi Berarti Resonansi Bagaimana?", "id": "Sangat Tajam Dan Selektif." },
    { "en": "Apa Itu Lebar Pita (Bandwidth)?", "id": "Rentang Frekuensi Di Mana Daya Setengah." },
    { "en": "Bagaimana Hubungan Antara Q Dan Bandwidth?", "id": "Berbanding Terbalik (Q Tinggi, Bandwidth Sempit)." },
    { "en": "Apa Itu Filter Elektronik?", "id": "Rangkaian Yang Melewatkan Frekuensi Tertentu." },
    { "en": "Apa Itu Filter Lolos-Rendah (Low-Pass Filter)?", "id": "Melewatkan Frekuensi Rendah, Menahan Frekuensi Tinggi." },
    { "en": "Rangkaian RC Bisa Menjadi Filter Apa?", "id": "Filter Lolos-Rendah Atau Lolos-Tinggi." },
    { "en": "Bagaimana Konfigurasi RC Lolos-Rendah?", "id": "Output Diambil Pada Kapasitor." },
    { "en": "Apa Itu Filter Lolos-Tinggi (High-Pass Filter)?", "id": "Melewatkan Frekuensi Tinggi, Menahan Frekuensi Rendah." },
    { "en": "Bagaimana Konfigurasi RC Lolos-Tinggi?", "id": "Output Diambil Pada Resistor." },
    { "en": "Apa Itu Frekuensi Cutoff?", "id": "Frekuensi Di Mana Daya Output Setengah." },
    { "en": "Rangkaian RL Bisa Menjadi Filter?", "id": "Ya, Lolos-Rendah Dan Lolos-Tinggi." },
    { "en": "Bagaimana Konfigurasi RL Lolos-Rendah?", "id": "Output Diambil Pada Resistor." },
    { "en": "Bagaimana Konfigurasi RL Lolos-Tinggi?", "id": "Output Diambil Pada Induktor." },
    { "en": "Apa Itu Filter Lolos-Pita (Band-Pass Filter)?", "id": "Hanya Melewatkan Satu Rentang Frekuensi." },
    { "en": "Bagaimana Cara Membuat Filter Lolos-Pita?", "id": "Menggunakan Rangkaian RLC Seri." },
    { "en": "Apa Itu Filter Tolak-Pita (Band-Stop Filter)?", "id": "Menolak Satu Rentang Frekuensi Tertentu." },
    { "en": "Nama Lain Filter Tolak-Pita?", "id": "Filter Takik (Notch Filter)." },
    { "en": "Bagaimana Cara Membuat Filter Tolak-Pita?", "id": "Menggunakan Rangkaian RLC Paralel." },
    { "en": "Apa Itu Filter Pasif?", "id": "Filter Yang Hanya Menggunakan Komponen Pasif." },
    { "en": "Apa Itu Filter Aktif?", "id": "Filter Yang Menggunakan Komponen Aktif (Op-Amp)." },
    { "en": "Apa Keuntungan Filter Aktif?", "id": "Dapat Memberikan Penguatan Sinyal." },
    { "en": "Rangkaian Resonansi Digunakan Dalam Aplikasi Apa?", "id": "Penala Radio Dan Televisi." },
    { "en": "Bagaimana Penala Radio Bekerja?", "id": "Mengubah Kapasitansi Untuk Memilih Frekuensi." },
    { "en": "Apa Hukum Ohm Untuk Rangkaian AC?", "id": "V = I * Z." },
    { "en": "Z Mewakili Apa?", "id": "Impedansi Kompleks." },
    { "en": "Apakah Hukum Kirchhoff Berlaku Di Rangkaian AC?", "id": "Ya, Dengan Menggunakan Fasor." },
    { "en": "Apa Itu Hukum Arus Kirchhoff (KCL) Fasor?", "id": "Jumlah Fasor Arus Di Simpul Adalah Nol." },
    { "en": "Apa Itu Hukum Tegangan Kirchhoff (KVL) Fasor?", "id": "Jumlah Fasor Tegangan Di Loop Adalah Nol." },
    { "en": "Bagaimana Menjumlahkan Impedansi Seri?", "id": "Z_total = Z1 + Z2 + ..." },
    { "en": "Bagaimana Menjumlahkan Admitansi Paralel?", "id": "Y_total = Y1 + Y2 + ..." },
    { "en": "Bagaimana Cara Mengubah Thevenin Ke Norton Di AC?", "id": "In = Vth / Zth." },
    { "en": "Zn Sama Dengan Zth?", "id": "Ya, Selalu Sama." },
    { "en": "Apa Itu Daya Kompleks (S)?", "id": "Kombinasi Vektor Daya Nyata Dan Reaktif." },
    { "en": "Rumus Daya Kompleks?", "id": "S = P + jQ." },
    { "en": "P Adalah Daya Apa?", "id": "Daya Nyata (Real Power)." },
    { "en": "Q Adalah Daya Apa?", "id": "Daya Reaktif (Reactive Power)." },
    { "en": "Rumus Lain Daya Kompleks?", "id": "S = V_rms * I_rms* (Konjugat)." },
    { "en": "Mengapa Arus Perlu Dikonjugasi?", "id": "Agar Sesuai Dengan Konvensi Segitiga Daya." },
    { "en": "Magnitudo Dari Daya Kompleks Adalah Apa?", "id": "Daya Tampak (Apparent Power)." },
    { "en": "Apa Itu Koreksi Faktor Daya?", "id": "Upaya Membuat Faktor Daya Mendekati Satu." },
    { "en": "Mengapa Koreksi Faktor Daya Penting?", "id": "Mengurangi Arus Total Dan Kehilangan Daya." },
    { "en": "Beban Industri Biasanya Bersifat Apa?", "id": "Induktif (Contohnya Motor)." },
    { "en": "Bagaimana Cara Mengoreksi Beban Induktif?", "id": "Menambahkan Kapasitor Secara Paralel." },
    { "en": "Apa Fungsi Kapasitor Koreksi?", "id": "Menyuplai Daya Reaktif Yang Dibutuhkan Induktor." },
    { "en": "Rangkaian Disebut Kapasitif Jika?", "id": "Arus Mendahului Tegangan." },
    { "en": "Rangkaian Disebut Induktif Jika?", "id": "Tegangan Mendahului Arus." },
    { "en": "Faktor Daya 'Leading' Berarti Beban Apa?", "id": "Beban Bersifat Kapasitif." },
    { "en": "Faktor Daya 'Lagging' Berarti Beban Apa?", "id": "Beban Bersifat Induktif." },
    { "en": "Apa Itu Bilangan Kompleks?", "id": "Bilangan Dengan Bagian Riil Dan Imajiner." },
    { "en": "Bentuk Rectangular Bilangan Kompleks?", "id": "z = a + jb." },
    { "en": "Bentuk Polar Bilangan Kompleks?", "id": "z = r∠θ." },
    { "en": "j Mewakili Apa?", "id": "Akar Kuadrat Dari Negatif Satu." },
    { "en": "Bagaimana Mengubah Rectangular Ke Polar?", "id": "Gunakan Teorema Pythagoras Dan Trigonometri." },
    { "en": "Penjumlahan Kompleks Lebih Mudah Dalam Bentuk Apa?", "id": "Bentuk Rectangular." },
    { "en": "Perkalian Kompleks Lebih Mudah Dalam Bentuk Apa?", "id": "Bentuk Polar." },
    { "en": "Impedansi Kapasitor Dalam Bentuk Kompleks?", "id": "Zc = -jXc = 1/(jωC)." },
    { "en": "Impedansi Induktor Dalam Bentuk Kompleks?", "id": "Zl = +jXl = jωC." },
    { "en": "Apa Itu Frekuensi Sudut (ω)?", "id": "Dua Kali Pi Dikalikan Frekuensi (2πf)." },
    { "en": "Apa Satuan Frekuensi Sudut?", "id": "Radian Per Detik." },
    { "en": "Apa Itu Transformator?", "id": "Alat Untuk Mengubah Tegangan AC." },
    { "en": "Prinsip Kerja Transformator?", "id": "Induksi Elektromagnetik Bersama." },
    { "en": "Apakah Transformator Bekerja Pada DC?", "id": "Tidak, Hanya Bekerja Pada AC." },
    { "en": "Apa Itu Transformator Step-Up?", "id": "Transformator Penaik Tegangan." },
    { "en": "Apa Itu Transformator Step-Down?", "id": "Transformator Penurun Tegangan." },
    { "en": "Apa Itu Sistem Tiga Fasa?", "id": "Sistem Kelistrikan Menggunakan Tiga Sumber AC." },
    { "en": "Bagaimana Fasa Antar Sumber?", "id": "Berbeda Fasa 120 Derajat." },
    { "en": "Apa Keuntungan Sistem Tiga Fasa?", "id": "Lebih Efisien Dan Memberikan Daya Konstan." },
    { "en": "Apa Itu Hubungan Bintang (Wye)?", "id": "Satu Ujung Terhubung Ke Titik Netral." },
    { "en": "Apa Itu Hubungan Delta?", "id": "Ujung-ujung Terhubung Membentuk Segitiga." },
    { "en": "Apa Itu Beban Seimbang?", "id": "Ketika Impedansi Ketiga Fasa Sama." },
    { "en": "Apa Akibat Beban Seimbang?", "id": "Arus Di Saluran Netral Adalah Nol." },
    { "en": "Bagaimana Analisis Rangkaian Seimbang?", "id": "Cukup Menganalisis Satu Fasa Saja." },
    { "en": "Apa Itu Tegangan Saluran?", "id": "Tegangan Antara Dua Jalur Fasa." },
    { "en": "Apa Itu Tegangan Fasa?", "id": "Tegangan Antara Jalur Fasa Dan Netral." },
    { "en": "Apa Itu Osiloskop?", "id": "Alat Untuk Melihat Bentuk Gelombang." },
    { "en": "Sumbu Vertikal Osiloskop Menunjukkan Apa?", "id": "Tegangan." },
    { "en": "Sumbu Horizontal Osiloskop Menunjukkan Apa?", "id": "Waktu." },
    { "en": "Apa Itu Generator Sinyal?", "id": "Alat Untuk Menghasilkan Sinyal AC." },
    { "en": "Apa Itu Analisis Fourier?", "id": "Menguraikan Sinyal Periodik Menjadi Sinusoida." },
    { "en": "Gelombang Kotak Terdiri Dari Apa?", "id": "Frekuensi Fundamental Dan Harmonisa Ganjil." },
    { "en": "Apa Itu Harmonisa?", "id": "Frekuensi Kelipatan Dari Frekuensi Fundamental." },
    { "en": "Distorsi Harmonik Disebabkan Oleh Apa?", "id": "Komponen Non-Linear Dalam Rangkaian." },
    { "en": "Apa Itu Respon Frekuensi?", "id": "Bagaimana Rangkaian Merespon Frekuensi Berbeda." },
    { "en": "Digambarkan Dalam Bentuk Apa?", "id": "Plot Bode." },
    { "en": "Apa Itu Daya Sesaat?", "id": "p(t) = v(t) * i(t)." },
    { "en": "Daya Sesaat Berosilasi Pada Frekuensi Berapa?", "id": "Dua Kali Frekuensi Sinyal." },
    { "en": "Apa Rumus Daya Rata-rata (P)?", "id": "P = Vrms * Irms * cos(θ)." },
    { "en": "cos(θ) Disebut Juga Apa?", "id": "Faktor Daya (Power Factor)." },
    { "en": "θ Adalah Sudut Antara Apa?", "id": "Tegangan Dan Arus." },
    { "en": "Daya Apa Yang Melakukan Kerja Nyata?", "id": "Daya Rata-rata Atau Daya Nyata." },
    { "en": "Apa Rumus Daya Reaktif (Q)?", "id": "Q = Vrms * Irms * sin(θ)." },
    { "en": "Daya Reaktif Berhubungan Dengan Energi Apa?", "id": "Energi Yang Disimpan Di L Dan C." },
    { "en": "Apa Rumus Daya Tampak (S)?", "id": "S = Vrms * Irms." },
    { "en": "Hubungan Ketiganya Dalam Segitiga Daya?", "id": "S² = P² + Q²." },
    { "en": "Tujuan Koreksi Faktor Daya?", "id": "Mengurangi Q, Sehingga S Mendekati P." },
    { "en": "Mengapa Perusahaan Listrik Peduli Faktor Daya?", "id": "Faktor Daya Rendah Menyebabkan Arus Tinggi." },
    { "en": "Arus Tinggi Menyebabkan Kehilangan Apa?", "id": "Kehilangan Daya (I²R) Di Saluran Transmisi." },
    { "en": "Apa Itu Transformator Ideal?", "id": "Transformator Tanpa Kehilangan Daya." },
    { "en": "Efisiensinya Berapa?", "id": "Seratus Persen." },
    { "en": "Bagaimana Rasio Lilitan Dan Tegangan?", "id": "Vp/Vs = Np/Ns." },
    { "en": "Bagaimana Rasio Lilitan Dan Arus?", "id": "Ip/Is = Ns/Np." },
    { "en": "Pada Trafo Step-Up, Tegangan Naik, Arus Bagaimana?", "id": "Arus Turun." },
    { "en": "Apa Itu Impedansi Tercermin (Reflected Impedance)?", "id": "Impedansi Beban Dilihat Dari Sisi Primer." },
    { "en": "Rumus Impedansi Tercermin?", "id": "Z_primer = Z_beban * (Np/Ns)²." },
    { "en": "Apa Fungsi Inti Besi Pada Trafo?", "id": "Memusatkan Fluks Magnetik." },
    { "en": "Mengapa Inti Besi Berlaminasi?", "id": "Untuk Mengurangi Kerugian Arus Eddy." },
    { "en": "Apa Itu Trafo Isolasi?", "id": "Trafo Dengan Rasio Lilitan 1:1." },
    { "en": "Apa Fungsinya?", "id": "Memberikan Isolasi Listrik Untuk Keselamatan." },
    { "en": "Apa Itu Autotransformator?", "id": "Transformator Dengan Satu Lilitan." },
    { "en": "Apa Kerugian Autotransformator?", "id": "Tidak Ada Isolasi Listrik." },
    { "en": "Apa Itu Sistem Polifasa?", "id": "Sistem Dengan Lebih Dari Satu Fasa." },
    { "en": "Sistem Paling Umum?", "id": "Sistem Tiga Fasa." },
    { "en": "Bagaimana Urutan Fasa?", "id": "Urutan Di Mana Fasa Mencapai Puncaknya." },
    { "en": "Urutan Fasa Positif?", "id": "abc." },
    { "en": "Urutan Fasa Negatif?", "id": "acb." },
    { "en": "Mengapa Urutan Fasa Penting?", "id": "Mempengaruhi Arah Putaran Motor Tiga Fasa." },
    { "en": "Pada Hubungan Bintang, Bagaimana Hubungan Tegangan?", "id": "V_saluran = √3 * V_fasa." },
    { "en": "Pada Hubungan Bintang, Bagaimana Hubungan Arus?", "id": "I_saluran = I_fasa." },
    { "en": "Pada Hubungan Delta, Bagaimana Hubungan Tegangan?", "id": "V_saluran = V_fasa." },
    { "en": "Pada Hubungan Delta, Bagaimana Hubungan Arus?", "id": "I_saluran = √3 * I_fasa." },
    { "en": "Apa Itu Saluran Netral?", "id": "Titik Sambungan Bersama Pada Hubungan Bintang." },
    { "en": "Apa Arus Di Netral Jika Beban Seimbang?", "id": "Nol." },
    { "en": "Bagaimana Menghitung Daya Total Tiga Fasa?", "id": "Tiga Kali Daya Per Fasa." },
    { "en": "Rumus Daya Total (Bintang Atau Delta)?", "id": "P_total = √3 * V_saluran * I_saluran * cos(θ)." },
    { "en": "θ Adalah Sudut Impedansi Per Fasa?", "id": "Ya, Benar." },
    { "en": "Apa Itu Analisis Per-Fasa?", "id": "Menyederhanakan Analisis Sistem Seimbang." },
    { "en": "Bagaimana Caranya?", "id": "Hanya Menganalisis Satu Fasa Ke Netral." },
    { "en": "Apa Itu Beban Tidak Seimbang?", "id": "Impedansi Ketiga Fasa Tidak Sama." },
    { "en": "Apa Akibat Beban Tidak Seimbang?", "id": "Timbul Arus Di Saluran Netral." },
    { "en": "Analisisnya Menjadi Lebih Rumit?", "id": "Ya, Harus Menganalisis Ketiga Fasa." },
    { "en": "Apa Itu Transformasi Delta-Bintang?", "id": "Mengubah Konfigurasi Beban." },
    { "en": "Untuk Apa Transformasi Ini?", "id": "Untuk Menyederhanakan Analisis Rangkaian." },
    { "en": "Apa Keuntungan Daya Tiga Fasa?", "id": "Daya Sesaatnya Konstan." },
    { "en": "Manfaat Daya Konstan?", "id": "Operasi Motor Lebih Halus Dan Efisien." },
    { "en": "Manfaat Lain Sistem Tiga Fasa?", "id": "Menghemat Bahan Konduktor (Kabel)." },
    { "en": "Bagaimana Cara Mengukur Daya Tiga Fasa?", "id": "Menggunakan Metode Dua Wattmeter." },
    { "en": "Apakah Metode Ini Bekerja Untuk Beban Tidak Seimbang?", "id": "Ya, Bekerja Untuk Beban Seimbang Dan Tidak Seimbang." },
    { "en": "Daya Total Adalah Jumlah Pembacaan Kedua Wattmeter?", "id": "Ya, Benar." },
    { "en": "Bagaimana Motor Induksi Tiga Fasa Bekerja?", "id": "Menciptakan Medan Magnet Yang Berputar." },
    { "en": "Medan Berputar Ini Menginduksi Arus Di Mana?", "id": "Di Rotor Motor." },
    { "en": "Apa Itu Generator Sinkron?", "id": "Mesin Pembangkit Listrik AC Tiga Fasa." },
    { "en": "Apa Itu Efisiensi Trafo?", "id": "η = (Daya Output / Daya Input) * 100%." },
    { "en": "Apa Saja Kerugian Pada Trafo Nyata?", "id": "Kerugian Tembaga Dan Kerugian Inti." },
    { "en": "Kerugian Tembaga Adalah Kerugian I²R?", "id": "Ya, Pada Lilitan Primer Dan Sekunder." },
    { "en": "Kerugian Inti Terdiri Dari Apa?", "id": "Kerugian Histeresis Dan Arus Eddy." },
    { "en": "Kerugian Mana Yang Konstan?", "id": "Kerugian Inti (Tidak Tergantung Beban)." },
    { "en": "Kerugian Mana Yang Bervariasi?", "id": "Kerugian Tembaga (Tergantung Kuadrat Arus Beban)." },
    { "en": "Kapan Efisiensi Trafo Maksimum?", "id": "Saat Kerugian Tembaga Sama Dengan Kerugian Inti." },
    { "en": "Apa Itu Tes Rangkaian Terbuka Trafo?", "id": "Untuk Mengukur Kerugian Inti." },
    { "en": "Apa Itu Tes Hubung Singkat Trafo?", "id": "Untuk Mengukur Kerugian Tembaga." },
    { "en": "Apa Itu Regulasi Tegangan Trafo?", "id": "Ukuran Perubahan Tegangan Output." },
    { "en": "Dari Kondisi Tanpa Beban Ke Beban Penuh?", "id": "Ya, Benar." },
    { "en": "Regulasi Tegangan Yang Baik Bernilai Bagaimana?", "id": "Bernilai Kecil." },
    { "en": "Apa Itu Trafo Arus (CT)?", "id": "Untuk Mengukur Arus Besar." },
    { "en": "Apa Itu Trafo Potensial (PT)?", "id": "Untuk Mengukur Tegangan Tinggi." },
    { "en": "Keduanya Disebut Juga Trafo Apa?", "id": "Trafo Instrumen." },
    { "en": "Sisi Sekunder CT Tidak Boleh Dibuka, Mengapa?", "id": "Menghasilkan Tegangan Sangat Tinggi Yang Berbahaya." },
    { "en": "Apa Itu Sistem Polifasa?", "id": "Sistem AC Dengan Lebih Dari Satu Fasa." },
    { "en": "Pembangkit Listrik Modern Menggunakan Sistem Apa?", "id": "Sistem Tiga Fasa." },
    { "en": "Mengapa Pengiriman Daya Jarak Jauh Menggunakan AC?", "id": "Karena Tegangan Mudah Diubah Dengan Trafo." },
    { "en": "Tegangan Transmisi Sangat Tinggi Untuk Mengurangi Apa?", "id": "Arus Dan Kehilangan Daya (I²R)." },
    { "en": "Apa Itu Gardu Induk?", "id": "Tempat Transformator Besar Ditempatkan." },
    { "en": "Fungsi Gardu Induk?", "id": "Menaikkan Atau Menurunkan Tegangan Transmisi." },
    { "en": "Apa Itu Jaringan Distribusi?", "id": "Mengirimkan Listrik Dari Gardu Ke Pelanggan." },
    { "en": "Apa Itu 'Power Grid'?", "id": "Jaringan Listrik Interkoneksi." },
    { "en": "Apa Itu Komponen Simetris?", "id": "Metode Analisis Sistem Tiga Fasa Tak Seimbang." },
    { "en": "Menguraikan Sistem Menjadi Urutan Apa?", "id": "Urutan Positif, Negatif, Dan Nol." },
    { "en": "Apa Itu Frekuensi Listrik?", "id": "Laju Perubahan Arah Arus AC." },
    { "en": "Mengapa Frekuensi Harus Dijaga Konstan?", "id": "Agar Jam Sinkron Dan Motor Berputar Tepat." },
    { "en": "Siapa Yang Menjaga Kestabilan Frekuensi Jaringan?", "id": "Operator Sistem Tenaga." },
    { "en": "Bagaimana Caranya?", "id": "Menyeimbangkan Pembangkitan Dan Beban Secara Real-time." },
    { "en": "Apa Saja Metode Analisis Rangkaian AC?", "id": "Analisis Nodal Dan Analisis Mesh." },
    { "en": "Apakah Sama Dengan Analisis DC?", "id": "Konsepnya Sama, Tapi Menggunakan Impedansi." },
    { "en": "Analisis Nodal Berbasis Hukum Apa?", "id": "Hukum Arus Kirchhoff (KCL)." },
    { "en": "Variabel Yang Dicari Dalam Analisis Nodal?", "id": "Fasor Tegangan Simpul." },
    { "en": "Persamaan Nodal Berbentuk Apa?", "id": "Sistem Persamaan Linear Dengan Bilangan Kompleks." },
    { "en": "Analisis Mesh Berbasis Hukum Apa?", "id": "Hukum Tegangan Kirchhoff (KVL)." },
    { "en": "Variabel Yang Dicari Dalam Analisis Mesh?", "id": "Fasor Arus Mesh." },
    { "en": "Apakah Teorema Superposisi Berlaku?", "id": "Ya, Untuk Rangkaian Linear." },
    { "en": "Bagaimana Cara Menggunakannya?", "id": "Hitung Efek Setiap Sumber Secara Terpisah." },
    { "en": "Apakah Teorema Thevenin Berlaku?", "id": "Ya, Sangat Berlaku." },
    { "en": "Rangkaian Ekuivalen Thevenin AC Terdiri Dari Apa?", "id": "Fasor Tegangan Thevenin (Vth)." },
    { "en": "Seri Dengan Apa?", "id": "Impedansi Thevenin (Zth)." },
    { "en": "Apakah Teorema Norton Berlaku?", "id": "Ya, Tentu Saja." },
    { "en": "Rangkaian Ekuivalen Norton AC Terdiri Dari Apa?", "id": "Fasor Arus Norton (In)." },
    { "en": "Paralel Dengan Apa?", "id": "Impedansi Norton (Zn)." },
    { "en": "Bagaimana Hubungan Zn Dan Zth?", "id": "Keduanya Selalu Sama (Zn = Zth)." },
    { "en": "Apakah Transformasi Sumber Berlaku?", "id": "Ya, Dengan Menggunakan Impedansi." },
    { "en": "Apa Itu Domain Frekuensi?", "id": "Representasi Rangkaian Menggunakan Fasor Dan Impedansi." },
    { "en": "Apa Keuntungan Domain Frekuensi?", "id": "Mengubah Persamaan Diferensial Menjadi Aljabar." },
    { "en": "Apa Itu Domain Waktu?", "id": "Representasi Rangkaian Menggunakan Fungsi Waktu." },
    { "en": "Langkah Analisis Rangkaian AC?", "id": "Ubah Ke Domain Frekuensi, Analisis, Ubah Kembali." },
    { "en": "Bagaimana Mengubah Kembali Ke Domain Waktu?", "id": "Ubah Fasor Kembali Menjadi Fungsi Sinusoidal." },
    { "en": "Apa Itu Fungsi Transfer?", "id": "Rasio Fasor Output Terhadap Fasor Input." },
    { "en": "Fungsi Transfer Adalah Fungsi Dari Apa?", "id": "Fungsi Dari Frekuensi (H(jω))." },
    { "en": "Magnitudo Fungsi Transfer Menunjukkan Apa?", "id": "Penguatan (Gain) Rangkaian." },
    { "en": "Sudut Fungsi Transfer Menunjukkan Apa?", "id": "Pergeseran Fasa Rangkaian." },
    { "en": "Apa Itu Plot Bode?", "id": "Grafik Magnitudo Dan Fasa Terhadap Frekuensi." },
    { "en": "Sumbu Frekuensi Plot Bode Berskala Apa?", "id": "Skala Logaritmik." },
    { "en": "Sumbu Magnitudo Berskala Apa?", "id": "Desibel (dB)." },
    { "en": "Apa Satuan Desibel Untuk Tegangan?", "id": "20 * log10(|H|)." },
    { "en": "Apa Itu Dekade?", "id": "Perubahan Frekuensi Sepuluh Kali Lipat." },
    { "en": "Apa Itu Oktaf?", "id": "Perubahan Frekuensi Dua Kali Lipat." },
    { "en": "Kemiringan Filter Orde Pertama Pada Plot Bode?", "id": "Dua Puluh dB Per Dekade." },
    { "en": "Apa Itu Frekuensi Cutoff (-3dB)?", "id": "Frekuensi Di Mana Magnitudo Turun 3 dB." },
    { "en": "Penurunan 3 dB Berarti Daya Turun Berapa?", "id": "Setengahnya." },
    { "en": "Apa Itu Transformasi Laplace?", "id": "Generalisasi Dari Analisis Fasor." },
    { "en": "Apa Variabel Kompleks Di Laplace?", "id": "s = σ + jω." },
    { "en": "Analisis Laplace Bisa Untuk Apa Saja?", "id": "Respon Transien Dan Keadaan Tunak." },
    { "en": "Impedansi Di Domain-s Untuk Kapasitor?", "id": "1/(sC)." },
    { "en": "Impedansi Di Domain-s Untuk Induktor?", "id": "sL." },
    { "en": "Apa Itu Pole Dan Zero?", "id": "Akar Dari Denominator Dan Numerator Fungsi Transfer." },
    { "en": "Pole Dan Zero Menentukan Apa?", "id": "Respon Frekuensi Dan Stabilitas Rangkaian." },
    { "en": "Rangkaian Stabil Jika Pole Di Mana?", "id": "Di Sisi Kiri Bidang-s." },
    { "en": "Apa Itu Respon Impuls?", "id": "Output Rangkaian Jika Inputnya Adalah Impuls." },
    { "en": "Apa Itu Respon Tangga?", "id": "Output Rangkaian Jika Inputnya Adalah Fungsi Tangga." },
    { "en": "Apa Itu Konvolusi?", "id": "Operasi Matematis Untuk Mencari Output." },
    { "en": "Output Adalah Konvolusi Dari Apa?", "id": "Input Dan Respon Impuls." },
    { "en": "Apa Itu Deret Fourier?", "id": "Menguraikan Gelombang Periodik Non-sinusoidal." },
    { "en": "Diuraikan Menjadi Apa?", "id": "Penjumlahan Gelombang Sinusoidal (Harmonisa)." },
    { "en": "Bagaimana Menganalisis Rangkaian Dengan Input Gelombang Kotak?", "id": "Gunakan Superposisi Untuk Setiap Harmonisa." },
    { "en": "Apa Itu Total Harmonic Distortion (THD)?", "id": "Ukuran Seberapa Besar Distorsi Harmonik." },
    { "en": "THD Rendah Berarti Sinyal Bagaimana?", "id": "Sinyal Mendekati Sinus Murni." },
    { "en": "Apa Itu Jaringan Dua Gerbang (Two-Port Network)?", "id": "Rangkaian Dengan Terminal Input Dan Output." },
    { "en": "Digambarkan Menggunakan Parameter Apa?", "id": "Parameter Z, Y, H, Atau ABCD." },
    { "en": "Parameter Z Disebut Juga Parameter Apa?", "id": "Parameter Impedansi Rangkaian Terbuka." },
    { "en": "Parameter Y Disebut Juga Parameter Apa?", "id": "Parameter Admitansi Hubung Singkat." },
    { "en": "Parameter H Disebut Juga Parameter Apa?", "id": "Parameter Hibrida." },
    { "en": "Di Mana Parameter H Digunakan?", "id": "Dalam Model Sinyal Kecil Transistor." },
    { "en": "Apa Itu 'Maximum Power Transfer Theorem' Untuk AC?", "id": "Teorema Transfer Daya Maksimum." },
    { "en": "Daya Maksimum Terjadi Saat Impedansi Beban Bagaimana?", "id": "Adalah Konjugat Kompleks Dari Impedansi Thevenin." },
    { "en": "Syaratnya: Z_L = ?", "id": "Z_L = Zth*." },
    { "en": "Apa Itu Konjugat Kompleks?", "id": "Mengubah Tanda Bagian Imajiner." },
    { "en": "Pencocokan Ini Menjamin Apa?", "id": "Pencocokan Resistansi Dan Pembatalan Reaktansi." },
    { "en": "Apa Itu Gelombang Berjalan (Traveling Wave)?", "id": "Gelombang Yang Merambat Melalui Medium." },
    { "en": "Contohnya?", "id": "Gelombang Tegangan Dan Arus Di Saluran Transmisi." },
    { "en": "Apa Itu Saluran Transmisi?", "id": "Struktur Untuk Memandu Gelombang (Kabel Koaksial)." },
    { "en": "Kapan Kabel Biasa Menjadi Saluran Transmisi?", "id": "Ketika Panjangnya Sebanding Panjang Gelombang." },
    { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Yang Dilihat Oleh Gelombang." },
    { "en": "Apa Yang Terjadi Jika Beban Tidak Cocok?", "id": "Terjadi Refleksi Gelombang." },
    { "en": "Refleksi Menyebabkan Apa?", "id": "Gelombang Berdiri (Standing Wave)." },
    { "en": "Apa Itu VSWR?", "id": "Voltage Standing Wave Ratio." },
    { "en": "VSWR Mengukur Apa?", "id": "Tingkat Ketidakcocokan Impedansi." },
    { "en": "VSWR Ideal Bernilai Berapa?", "id": "Satu." },
    { "en": "Apa Itu Smith Chart?", "id": "Alat Grafis Untuk Analisis Saluran Transmisi." },
    { "en": "Apa Itu 'Lumped-Element Model'?", "id": "Model Rangkaian Di Mana Komponen Dianggap Titik." },
    { "en": "Kapan Model Ini Berlaku?", "id": "Ketika Ukuran Rangkaian Jauh Lebih Kecil." },
    { "en": "Lebih Kecil Dari Apa?", "id": "Dari Panjang Gelombang Sinyal." },
    { "en": "Apa Itu 'Distributed-Element Model'?", "id": "Model Untuk Saluran Transmisi." },
    { "en": "Apa Itu Kondisi Transien?", "id": "Perilaku Rangkaian Sesaat Setelah Perubahan." },
    { "en": "Apa Itu Kondisi Keadaan Tunak (Steady-state)?", "id": "Perilaku Rangkaian Setelah Waktu Lama." },
    { "en": "Analisis Fasor Adalah Untuk Kondisi Apa?", "id": "Kondisi Keadaan Tunak Sinusoidal." },
    { "en": "Analisis Laplace Untuk Kondisi Apa?", "id": "Untuk Respon Total (Transien + Tunak)." },
    { "en": "Apa Itu Rangkaian Orde Pertama?", "id": "Rangkaian Dengan Satu Elemen Penyimpan Energi." },
    { "en": "Contohnya?", "id": "Rangkaian RC Atau RL." },
    { "en": "Apa Itu Rangkaian Orde Kedua?", "id": "Rangkaian Dengan Dua Elemen Penyimpan Energi." },
    { "en": "Contohnya?", "id": "Rangkaian RLC." },
    { "en": "Respon Alami Rangkaian RLC Bisa Berosilasi?", "id": "Ya, Jika Kurang Teredam (Underdamped)." },
    { "en": "Apa Itu Dualitas Dalam Rangkaian?", "id": "Konsep Pasangan (Seri/Paralel, L/C, Tegangan/Arus)." },
    { "en": "Rangkaian RL Seri Adalah Dual Dari Apa?", "id": "Rangkaian RC Paralel." },
    { "en": "Apa Itu Resistansi Efektif?", "id": "Resistansi Total Kawat Pada Frekuensi AC." },
    { "en": "Mengapa Berbeda Dari Resistansi DC?", "id": "Karena Adanya 'Skin Effect'." },
    { "en": "Apa Itu 'Skin Effect'?", "id": "Kecenderungan Arus Mengalir Di Permukaan Konduktor." },
    { "en": "'Skin Effect' Lebih Signifikan Pada Frekuensi Bagaimana?", "id": "Pada Frekuensi Yang Sangat Tinggi." },
    { "en": "Apa Itu Kapasitor Ideal?", "id": "Kapasitor Tanpa Resistansi Atau Induktansi." },
    { "en": "Apa Model Kapasitor Nyata?", "id": "Kapasitor Ideal Dengan ESR Dan ESL." },
    { "en": "Apa Itu ESR?", "id": "Equivalent Series Resistance (Resistansi Seri Ekuivalen)." },
    { "en": "Apa Itu ESL?", "id": "Equivalent Series Inductance (Induktansi Seri Ekuivalen)." },
    { "en": "Apa Itu Induktor Ideal?", "id": "Induktor Tanpa Resistansi Atau Kapasitansi." },
    { "en": "Apa Model Induktor Nyata?", "id": "Induktor Ideal Dengan Resistansi Seri Dan Kapasitansi Paralel." },
    { "en": "Kapasitansi Paralel Menyebabkan Apa?", "id": "Frekuensi Resonansi Diri (SRF)." },
    { "en": "Apa Itu Gelombang Kotak?", "id": "Gelombang Periodik Yang Berganti Antara Dua Level." },
    { "en": "Analisis Fourier Gelombang Kotak Menghasilkan Apa?", "id": "Fundamental Dan Harmonisa Ganjil." },
    { "en": "Apa Itu Gelombang Segitiga?", "id": "Gelombang Periodik Dengan Bentuk Segitiga." },
    { "en": "Apa Itu Gelombang Gigi Gergaji?", "id": "Gelombang Periodik Dengan Bentuk Gigi Gergaji." },
    { "en": "Bentuk Gelombang Ini Disebut Non-sinusoidal?", "id": "Ya, Benar." },
    { "en": "Bagaimana Rangkaian Linear Merespon Gelombang Non-sinusoidal?", "id": "Responnya Adalah Jumlah Respon Tiap Harmonisa." },
    { "en": "Prinsip Apa Yang Digunakan?", "id": "Prinsip Superposisi." },
    { "en": "Apa Itu Multimeter 'True RMS'?", "id": "Mengukur Nilai RMS Akurat Untuk Semua Gelombang." },
    { "en": "Multimeter Murah Mengukur Apa?", "id": "Nilai Rata-rata Yang Dikalibrasi Untuk Sinus." },
    { "en": "Apakah Akan Akurat Untuk Gelombang Kotak?", "id": "Tidak, Akan Menunjukkan Pembacaan Yang Salah." },
    { "en": "Apa Itu Osiloskop?", "id": "Alat Untuk Memvisualisasikan Tegangan Terhadap Waktu." },
    { "en": "Apa Itu Pengukuran 'Peak-to-Peak'?", "id": "Mengukur Dari Puncak Negatif Ke Puncak Positif." },
    { "en": "Apa Itu 'Rise Time'?", "id": "Waktu Yang Dibutuhkan Sinyal Naik." },
    { "en": "Dari Berapa Persen?", "id": "Dari 10% Hingga 90% Amplitudo." },
    { "en": "Apa Itu 'Fall Time'?", "id": "Waktu Yang Dibutuhkan Sinyal Turun." },
    { "en": "Apa Itu 'Duty Cycle'?", "id": "Persentase Waktu Saat Sinyal Tinggi." },
    { "en": "Gelombang Kotak Ideal Memiliki 'Duty Cycle' Berapa?", "id": "Lima Puluh Persen." },
    { "en": "Apa Itu LCR Meter?", "id": "Alat Untuk Mengukur Induktansi, Kapasitansi, Resistansi." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menerapkan Sinyal AC Dan Mengukur Impedansi." },
    { "en": "Apa Itu Penganalisis Spektrum (Spectrum Analyzer)?", "id": "Menampilkan Sinyal Dalam Domain Frekuensi." },
    { "en": "Sumbu Horizontalnya Adalah Apa?", "id": "Frekuensi." },
    { "en": "Sumbu Vertikalnya Adalah Apa?", "id": "Amplitudo Atau Daya." },
    { "en": "Penganalisis Spektrum Berguna Untuk Melihat Apa?", "id": "Harmonisa, Distorsi, Dan Interferensi." },
    { "en": "Apa Itu Penganalisis Jaringan (Network Analyzer)?", "id": "Mengukur Respon Frekuensi Sebuah Jaringan." },
    { "en": "Apa Yang Diukur?", "id": "Parameter-S (Refleksi Dan Transmisi)." },
    { "en": "Apa Itu Generator Sinyal?", "id": "Sumber Sinyal AC Untuk Pengujian." },
    { "en": "Bisa Menghasilkan Bentuk Gelombang Apa Saja?", "id": "Sinus, Kotak, Segitiga, Dan Lainnya." },
    { "en": "Apa Itu Penyelidik Osiloskop (Oscilloscope Probe)?", "id": "Kabel Untuk Menghubungkan Osiloskop Ke Rangkaian." },
    { "en": "Apa Efek Penyelidik Pada Rangkaian?", "id": "Menambah Beban Kapasitif Kecil." },
    { "en": "Apa Itu Penyelidik 10x?", "id": "Meningkatkan Impedansi Input Sepuluh Kali Lipat." },
    { "en": "Tujuannya?", "id": "Mengurangi Efek Pembebanan Pada Rangkaian." },
    { "en": "Apa Itu Kompensasi Penyelidik?", "id": "Menyesuaikan Kapasitansi Penyelidik Agar Sesuai." },
    { "en": "Tujuannya?", "id": "Untuk Mendapatkan Tampilan Gelombang Kotak Sempurna." },
    { "en": "Apa Itu 'Ground Loop'?", "id": "Loop Yang Terbentuk Oleh Koneksi Ground." },
    { "en": "Apa Masalahnya?", "id": "Dapat Menimbulkan Derau 50/60 Hz (Hum)." },
    { "en": "Bagaimana Cara Menghindarinya Saat Pengukuran?", "id": "Hubungkan Semua Ground Alat Ke Satu Titik." },
    { "en": "Apa Itu Penyelidik Diferensial?", "id": "Mengukur Perbedaan Tegangan Antara Dua Titik." },
    { "en": "Kapan Ini Berguna?", "id": "Saat Mengukur Sinyal Yang Tidak Mereferensi Ground." },
    { "en": "Apa Itu Penyelidik Arus (Current Probe)?", "id": "Mengukur Arus Tanpa Memutus Rangkaian." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mendeteksi Medan Magnet Di Sekitar Kawat." },
    { "en": "Apa Itu 'Jitter'?", "id": "Variasi Waktu Pada Tepi Sinyal Periodik." },
    { "en": "Apa Itu 'Phase Noise'?", "id": "Derau Dalam Fasa Sebuah Osilator." },
    { "en": "Keduanya Adalah Ukuran Ketidakstabilan Sinyal?", "id": "Ya, Benar." },
    { "en": "Apa Itu 'Settling Time'?", "id": "Waktu Yang Dibutuhkan Output Untuk Stabil." },
    { "en": "Apa Itu 'Overshoot'?", "id": "Ketika Output Melebihi Nilai Akhirnya." },
    { "en": "Apa Itu 'Ringing'?", "id": "Osilasi Teredam Setelah Transisi Cepat." },
    { "en": "Penyebabnya?", "id": "Induktansi Dan Kapasitansi Parasitik." },
    { "en": "Apa Itu Kondisi Mula (Initial Condition)?", "id": "Tegangan Kapasitor Atau Arus Induktor Awal." },
    { "en": "Tegangan Kapasitor Bisa Berubah Seketika?", "id": "Tidak Bisa." },
    { "en": "Arus Induktor Bisa Berubah Seketika?", "id": "Tidak Bisa." },
    { "en": "Apa Itu Respon Alami?", "id": "Perilaku Rangkaian Tanpa Sumber Eksternal." },
    { "en": "Apa Itu Respon Paksa?", "id": "Perilaku Rangkaian Akibat Sumber Eksternal." },
    { "en": "Respon Total Adalah Jumlah Keduanya?", "id": "Ya." },
    { "en": "Apa Itu Sistem Orde Pertama?", "id": "Sistem Dengan Satu Elemen Penyimpan Energi." },
    { "en": "Respon Alaminya Berbentuk Apa?", "id": "Eksponensial Meluruh." },
    { "en": "Apa Itu Sistem Orde Kedua?", "id": "Sistem Dengan Dua Elemen Penyimpan Energi." },
    { "en": "Responnya Bisa Berosilasi?", "id": "Ya (Kasus Underdamped)." },
    { "en": "Apa Itu Redaman (Damping)?", "id": "Efek Disipasi Energi (Oleh Resistor)." },
    { "en": "Apa Itu Faktor Redaman?", "id": "Menentukan Apakah Respon Berosilasi Atau Tidak." },
    { "en": "Apa Itu Transformator Frekuensi Audio?", "id": "Trafo Untuk Mencocokkan Impedansi Di Rangkaian Audio." },
    { "en": "Apa Itu Trafo Frekuensi Radio (RF)?", "id": "Trafo Untuk Rangkaian Frekuensi Sangat Tinggi." },
    { "en": "Apa Itu Inti Udara?", "id": "Induktor Tanpa Inti Feromagnetik." },
    { "en": "Apa Itu Inti Serbuk Besi?", "id": "Inti Untuk Menekan Derau Frekuensi Tinggi." },
    { "en": "Apa Itu Ferit?", "id": "Material Keramik Magnetik." },
    { "en": "Manik Ferit (Ferrite Bead) Digunakan Untuk Apa?", "id": "Sebagai Filter Derau Frekuensi Tinggi." },
    { "en": "Apa Itu 'Skin Depth'?", "id": "Kedalaman Penetrasi Arus AC Dalam Konduktor." },
    { "en": "Apa Itu 'Transmission Line'?", "id": "Saluran Transmisi." },
    { "en": "Kapan Kabel Dianggap Saluran Transmisi?", "id": "Saat Panjangnya Signifikan Dibanding Panjang Gelombang." },
    { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Mengubah AC Menjadi DC." },
    { "en": "Apa Itu Inverter?", "id": "Mengubah DC Menjadi AC." },
    { "en": "Apa Itu Siklokonverter?", "id": "Mengubah AC Satu Frekuensi Ke Frekuensi Lain." },
    { "en": "Mengapa Lampu Pijar Berkedip Jika Dilihat Dari Samping?", "id": "Karena Arus AC Mencapai Nol Seratus Kali Per Detik." },
    { "en": "Mengapa Lampu Neon Membutuhkan Ballast?", "id": "Untuk Memberi Tegangan Awal Dan Membatasi Arus." },
    { "en": "Ballast Lama Adalah Komponen Apa?", "id": "Induktor Besar." },
    { "en": "Ballast Elektronik Bekerja Pada Frekuensi Bagaimana?", "id": "Frekuensi Sangat Tinggi." },
    { "en": "Apa Keuntungannya?", "id": "Lebih Efisien Dan Tidak Berkedip." },
    { "en": "Bagaimana Cara Kerja Kompor Induksi?", "id": "Medan Magnet AC Menginduksi Arus Eddy." },
    { "en": "Arus Eddy Memanaskan Apa?", "id": "Langsung Memanaskan Dasar Panci Besi." },
    { "en": "Apa Itu Pengisian Nirkabel (Wireless Charging)?", "id": "Transfer Daya AC Melalui Induksi Magnetik." },
    { "en": "Bagaimana Motor Listrik AC Bekerja?", "id": "Medan Magnet Berputar Menarik Rotor." },
    { "en": "Apa Itu Motor Sinkron?", "id": "Rotor Berputar Sama Cepat Dengan Medan Magnet." },
    { "en": "Apa Itu Motor Asinkron (Induksi)?", "id": "Rotor Berputar Sedikit Lebih Lambat." },
    { "en": "Perbedaan Kecepatan Ini Disebut Apa?", "id": "Slip." },
    { "en": "Mengapa Motor Induksi Satu Fasa Perlu Kapasitor?", "id": "Untuk Membantu Menciptakan Medan Magnet Berputar." },
    { "en": "Apa Itu Speaker?", "id": "Mengubah Sinyal Listrik AC Menjadi Suara." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Arus AC Menggerakkan Kumparan Dalam Medan Magnet." },
    { "en": "Apa Itu Mikrofon Dinamis?", "id": "Mengubah Suara Menjadi Sinyal Listrik AC." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Gelombang Suara Menggerakkan Kumparan Dalam Medan Magnet." },
    { "en": "Prinsipnya Kebalikan Dari Speaker?", "id": "Ya, Benar." },
    { "en": "Apa Itu 'Ground Loop Hum'?", "id": "Derau Dengung 50/60 Hz Akibat Grounding." },
    { "en": "Solusinya?", "id": "Gunakan Trafo Isolasi Audio Atau Putuskan Loop." },
    { "en": "Apa Itu 'Crossover' Pada Speaker?", "id": "Jaringan Filter Untuk Membagi Frekuensi." },
    { "en": "Frekuensi Rendah Dikirim Ke Mana?", "id": "Ke Woofer." },
    { "en": "Frekuensi Tinggi Dikirim Ke Mana?", "id": "Ke Tweeter." },
    { "en": "Filter Ini Menggunakan Komponen Apa?", "id": "Induktor, Kapasitor, Dan Resistor." },
    { "en": "Apa Itu Gitar Listrik?", "id": "Menggunakan Pickup Magnetik Untuk Menangkap Getaran." },
    { "en": "Pickup Adalah Komponen Apa?", "id": "Induktor (Kumparan) Dengan Magnet Permanen." },
    { "en": "Getaran Senar Logam Mengubah Apa?", "id": "Mengubah Fluks Magnet, Menginduksi Tegangan AC." },
    { "en": "Apa Itu 'Hum' Pada Gitar Listrik?", "id": "Interferensi 50/60 Hz Yang Ditangkap Pickup." },
    { "en": "Pickup 'Humbucker' Mengurangi 'Hum'?", "id": "Ya, Dengan Menggunakan Dua Kumparan Berlawanan." },
    { "en": "Apa Itu GFCI?", "id": "Ground Fault Circuit Interrupter." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mendeteksi Perbedaan Arus Antara Jalur Panas Dan Netral." },
    { "en": "Perbedaan Arus Menandakan Apa?", "id": "Ada Kebocoran Arus Ke Tanah." },
    { "en": "Apa Itu 'Dimmer' Lampu Sederhana?", "id": "Menggunakan TRIAC Untuk Memotong Sebagian Gelombang AC." },
    { "en": "Mengapa 'Dimmer' Sederhana Berdengung?", "id": "Karena Pemotongan Gelombang Yang Tiba-tiba." },
    { "en": "Apa Itu Catu Daya Switching (SMPS)?", "id": "Catu Daya Yang Sangat Efisien." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Mengubah AC Ke DC, Lalu 'Memotong' DC." },
    { "en": "'Memotong' Pada Frekuensi Bagaimana?", "id": "Frekuensi Sangat Tinggi." },
    { "en": "Apa Keuntungannya?", "id": "Ukuran Trafo Dan Komponen Bisa Kecil." },
    { "en": "Apa Kerugiannya?", "id": "Menghasilkan Derau Frekuensi Tinggi (EMI)." },
    { "en": "Apa Itu EMI Filter?", "id": "Filter Untuk Menekan Derau Yang Dihasilkan SMPS." },
    { "en": "Apa Itu 'Power Factor Correction' (PFC)?", "id": "Sirkuit Untuk Membuat SMPS Terlihat Resistif." },
    { "en": "Mengapa Jaringan Transmisi Menggunakan AC Tegangan Tinggi?", "id": "Tegangan Tinggi Berarti Arus Rendah." },
    { "en": "Arus Rendah Mengurangi Kehilangan Apa?", "id": "Kehilangan Daya (P = I²R)." },
    { "en": "Apa Itu 'Corona Discharge'?", "id": "Pelepasan Listrik Dari Konduktor Tegangan Tinggi." },
    { "en": "Terdengar Seperti Apa?", "id": "Suara Berdesis." },
    { "en": "Apa Itu Insulator?", "id": "Komponen Keramik Untuk Mengisolasi Kabel." },
    { "en": "Apa Itu Gardu Induk?", "id": "Tempat Transformator Besar Untuk Mengubah Tegangan." },
    { "en": "Apa Itu 'Blackout'?", "id": "Pemadaman Listrik Skala Besar." },
    { "en": "Apa Itu 'Brownout'?", "id": "Penurunan Tegangan Jaringan." },
    { "en": "Apa Itu Stabilizer Tegangan?", "id": "Alat Untuk Menjaga Tegangan Output Tetap Stabil." },
    { "en": "Apa Itu UPS?", "id": "Uninterruptible Power Supply." },
    { "en": "Apa Fungsinya?", "id": "Memberi Daya Cadangan Saat Listrik Padam." },
    { "en": "Inverter Mengubah Apa?", "id": "DC Dari Baterai Menjadi AC." },
    { "en": "Output Inverter Murah Berbentuk Apa?", "id": "Gelombang Kotak Termodifikasi." },
    { "en": "Output Inverter Mahal Berbentuk Apa?", "id": "Gelombang Sinus Murni." },
    { "en": "Apa Itu Arus Eddy?", "id": "Arus Berputar Yang Diinduksi Dalam Konduktor." },
    { "en": "Arus Eddy Menyebabkan Apa?", "id": "Pemanasan Dan Kehilangan Energi." },
    { "en": "Di Mana Arus Eddy Dimanfaatkan?", "id": "Rem Magnetik Dan Kompor Induksi." },
    { "en": "Apa Itu Pengelasan Busur Listrik (Arc Welding)?", "id": "Menggunakan Busur Listrik AC/DC Untuk Melelehkan Logam." },
    { "en": "Apa Itu 'Tesla Coil'?", "id": "Transformator Resonansi Untuk Menghasilkan Tegangan Sangat Tinggi." },
    { "en": "Apa Itu 'Jacob's Ladder'?", "id": "Busur Listrik Yang Naik Di Antara Dua Kawat." },
    { "en": "Apa Itu Bola Plasma?", "id": "Bola Kaca Berisi Gas Menghasilkan Sulur Listrik." },
    { "en": "Apa Itu Penangkal Petir?", "id": "Menyediakan Jalur Aman Untuk Sambaran Petir." },
    { "en": "Petir Adalah Fenomena AC Atau DC?", "id": "Fenomena DC Berdenyut Yang Sangat Kompleks." },
    { "en": "Apa Itu 'Stray Capacitance'?", "id": "Kapasitansi Yang Tidak Diinginkan Antar Konduktor." },
    { "en": "Apa Itu 'Stray Inductance'?", "id": "Induktansi Yang Tidak Diinginkan Pada Kawat." },
    { "en": "Keduanya Menjadi Masalah Pada Frekuensi Bagaimana?", "id": "Pada Frekuensi Tinggi." },
    { "en": "Apa Itu Rangkaian Tercetak (PCB)?", "id": "Papan Dengan Jalur Tembaga Untuk Menghubungkan Komponen." },
    { "en": "Pada Frekuensi Tinggi, Jalur PCB Bertindak Sebagai Apa?", "id": "Induktor, Kapasitor, Dan Saluran Transmisi." },
    { "en": "Apa Itu 'Ground Plane'?", "id": "Lapisan Tembaga Besar Sebagai Referensi Ground." },
    { "en": "Apa Manfaatnya?", "id": "Mengurangi Derau Dan Impedansi Ground." },
    { "en": "Apa Itu Kapasitor Bypass/Decoupling?", "id": "Kapasitor Untuk Menstabilkan Catu Daya IC." },
    { "en": "Ditempatkan Di Mana?", "id": "Sedekat Mungkin Dengan Pin Daya IC." },
    { "en": "Apa Itu Manik Ferit (Ferrite Bead)?", "id": "Filter Pasif Untuk Menekan Derau Frekuensi Tinggi." },
    { "en": "Bertindak Seperti Apa?", "id": "Seperti Induktor Yang Merugi Pada Frekuensi Tinggi." },
    { "en": "Apa Itu Elektrolisis?", "id": "Menggunakan Arus DC Untuk Mengurai Senyawa." },
    { "en": "Apakah Elektrolisis Bekerja Dengan AC?", "id": "Tidak Efektif." },
    { "en": "Apa Itu Pelapisan Elektro (Electroplating)?", "id": "Melapisi Logam Menggunakan Arus DC." },
    { "en": "Mengapa AC Berbahaya?", "id": "Dapat Menyebabkan Otot Berkontraksi Dan Sulit Lepas." },
    { "en": "Arus Mengikuti Jalur Dengan Hambatan Bagaimana?", "id": "Dengan Hambatan Paling Rendah." },
    { "en": "Apa Itu 'Touch Current'?", "id": "Arus Kecil Yang Mengalir Saat Menyentuh Casing." },
    { "en": "Standar Keamanan Membatasi Arus Ini?", "id": "Ya, Hingga Level Yang Aman." },
    { "en": "Apa Itu Sistem IT, TT, TN?", "id": "Standar Sistem Pentanahan (Grounding)." },
    { "en": "Apa Itu Isolasi Ganda (Double Insulation)?", "id": "Peralatan Dengan Dua Lapisan Isolasi." },
    { "en": "Simbolnya?", "id": "Dua Kotak Saling Tumpuk." },
    { "en": "Apa Itu Jaringan Listrik (Power Grid)?", "id": "Sistem Interkoneksi Untuk Penyaluran Listrik." },
    { "en": "Terdiri Dari Apa Saja?", "id": "Pembangkit, Transmisi, Dan Distribusi." },
    { "en": "Apa Itu Pembangkit Listrik?", "id": "Tempat Energi Diubah Menjadi Listrik." },
    { "en": "Komponen Utamanya?", "id": "Turbin Dan Generator." },
    { "en": "Apa Itu Jaringan Transmisi?", "id": "Menyalurkan Listrik Jarak Jauh." },
    { "en": "Menggunakan Tegangan Sangat Tinggi?", "id": "Ya (Contoh: 500 kV)." },
    { "en": "Apa Itu Jaringan Distribusi?", "id": "Menyalurkan Listrik Ke Pelanggan." },
    { "en": "Tegangannya Lebih Rendah?", "id": "Ya (Contoh: 20 kV dan 220V)." },
    { "en": "Apa Itu Beban (Load)?", "id": "Peralatan Yang Mengonsumsi Energi Listrik." },
    { "en": "Apa Tantangan Utama Operator Jaringan?", "id": "Menyeimbangkan Pembangkitan Dan Beban." },
    { "en": "Apa Yang Terjadi Jika Beban Melebihi Pembangkitan?", "id": "Frekuensi Jaringan Akan Turun." },
    { "en": "Apa Yang Terjadi Jika Pembangkitan Melebihi Beban?", "id": "Frekuensi Jaringan Akan Naik." },
    { "en": "Apa Itu 'Load Shedding'?", "id": "Pemadaman Terencana Untuk Mencegah 'Blackout'." },
    { "en": "Apa Itu 'Smart Grid'?", "id": "Jaringan Listrik Dengan Komunikasi Dua Arah." },
    { "en": "Tujuannya?", "id": "Meningkatkan Efisiensi, Keandalan, Dan Keamanan." },
    { "en": "Apa Itu Energi Terbarukan?", "id": "Energi Dari Sumber Alami (Matahari, Angin)." },
    { "en": "Apa Tantangannya?", "id": "Sifatnya Intermiten (Tidak Selalu Tersedia)." },
    { "en": "Solusinya?", "id": "Penyimpanan Energi Dan Jaringan Pintar." },
    { "en": "Contoh Penyimpanan Energi?", "id": "Baterai Skala Besar, Pembangkit Pompa Air." },
    { "en": "Apa Itu HVDC?", "id": "High-Voltage Direct Current." },
    { "en": "Untuk Apa Transmisi HVDC Digunakan?", "id": "Transmisi Jarak Sangat Jauh Atau Bawah Laut." },
    { "en": "Apa Keuntungannya Dibanding HVAC?", "id": "Kehilangan Daya Lebih Rendah, Tidak Ada Batas Jarak." },
    { "en": "Apa Kerugiannya?", "id": "Memerlukan Stasiun Konverter Yang Mahal." },
    { "en": "Apa Itu Konverter?", "id": "Mengubah AC Ke DC Dan Sebaliknya." },
    { "en": "Apa Itu Harmonisa?", "id": "Gelombang Sinusoidal Dengan Frekuensi Kelipatan Fundamental." },
    { "en": "Penyebab Harmonisa Dalam Jaringan?", "id": "Beban Non-Linear (Elektronika Daya)." },
    { "en": "Contoh Beban Non-Linear?", "id": "Catu Daya Switching, Drive Motor." },
    { "en": "Apa Dampak Buruk Harmonisa?", "id": "Pemanasan Berlebih, Gangguan, Efisiensi Menurun." },
    { "en": "Solusinya?", "id": "Menggunakan Filter Harmonisa." },
    { "en": "Apa Itu 'Sag' Tegangan?", "id": "Penurunan Tegangan Jangka Pendek." },
    { "en": "Apa Itu 'Swell' Tegangan?", "id": "Kenaikan Tegangan Jangka Pendek." },
    { "en": "Apa Itu Transien?", "id": "Lonjakan Tegangan Sangat Cepat." },
    { "en": "Penyebabnya?", "id": "Sambaran Petir Atau Operasi Switching." },
    { "en": "Apa Itu Kualitas Daya (Power Quality)?", "id": "Ukuran Seberapa Baik Catu Daya AC." },
    { "en": "Masalah Kualitas Daya Meliputi Apa?", "id": "Sag, Swell, Transien, Harmonisa." },
    { "en": "Solusi Melindungi Peralatan?", "id": "Gunakan UPS Atau 'Power Conditioner'." },
    { "en": "Apa Itu Pentanahan (Grounding/Earthing)?", "id": "Menghubungkan Rangkaian Ke Tanah." },
    { "en": "Apa Tujuan Utama Pentanahan?", "id": "Keselamatan." },
    { "en": "Bagaimana Melindungi Dari Sengatan?", "id": "Memberi Jalur Aman Untuk Arus Bocor." },
    { "en": "Apa Itu Arus Bocor?", "id": "Arus Yang Mengalir Keluar Jalur Normal." },
    { "en": "Pentanahan Juga Membantu Mengurangi Derau?", "id": "Ya, Dengan Menyediakan Referensi Tegangan Stabil." },
    { "en": "Apa Itu Ikatan Ekuipotensial (Equipotential Bonding)?", "id": "Menghubungkan Semua Bagian Logam Bersama." },
    { "en": "Tujuannya?", "id": "Mencegah Timbulnya Beda Tegangan Berbahaya." },
    { "en": "Apa Itu Sekring?", "id": "Komponen Pengaman Sekali Pakai." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Kawatnya Meleleh Jika Arus Berlebih." },
    { "en": "Apa Itu 'Circuit Breaker' (Pemutus Sirkuit)?", "id": "Saklar Pengaman Otomatis Yang Bisa Direset." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Menggunakan Efek Termal Atau Elektromagnetik." },
    { "en": "Apa Itu MCB?", "id": "Miniature Circuit Breaker." },
    { "en": "Apa Itu MCCB?", "id": "Molded Case Circuit Breaker." },
    { "en": "Apa Itu ACB?", "id": "Air Circuit Breaker (Untuk Arus Sangat Besar)." },
    { "en": "Apa Itu 'Arc Flash'?", "id": "Ledakan Listrik Akibat Hubung Singkat." },
    { "en": "'Arc Flash' Sangat Berbahaya?", "id": "Ya, Menghasilkan Panas Dan Tekanan Ekstrem." },
    { "en": "Apa Alat Pelindung Diri (APD) Listrik?", "id": "Sarung Tangan Isolasi, Pelindung Wajah, Pakaian Tahan Api." },
    { "en": "Apa Itu Peringkat IP?", "id": "Ingress Protection (Perlindungan Masuk)." },
    { "en": "Digit Pertama Untuk Perlindungan Terhadap Apa?", "id": "Benda Padat (Debu)." },
    { "en": "Digit Kedua Untuk Perlindungan Terhadap Apa?", "id": "Cairan (Air)." },
    { "en": "Apa Itu 'Insulation Resistance Test'?", "id": "Menguji Kualitas Isolasi Kabel Atau Motor." },
    { "en": "Alat Apa Yang Digunakan?", "id": "Megohmmeter Atau 'Megger'." },
    { "en": "Alat Ini Menggunakan Tegangan Tinggi?", "id": "Ya, Tegangan DC Tinggi." },
    { "en": "Apa Itu 'Continuity Test'?", "id": "Memeriksa Apakah Ada Sambungan (Tidak Putus)." },
    { "en": "Apa Itu 'Phase Sequence Indicator'?", "id": "Alat Untuk Memeriksa Urutan Fasa." },
    { "en": "Apa Itu 'Vampire Power'?", "id": "Daya Yang Dikonsumsi Peralatan Saat Standby." },
    { "en": "Peralatan Modern Lebih Efisien Dalam Mode Standby?", "id": "Ya, Peraturan Semakin Ketat." },
    { "en": "Apa Itu Sistem Tenaga Tak Terputus (UPS)?", "id": "Uninterruptible Power Supply." },
    { "en": "Apa Itu Generator Cadangan (Genset)?", "id": "Generator Diesel Atau Bensin Untuk Listrik Cadangan." },
    { "en": "Apa Itu 'Automatic Transfer Switch' (ATS)?", "id": "Saklar Otomatis Antara PLN Dan Genset." },
    { "en": "Apa Itu 'Cogeneration'?", "id": "Memproduksi Listrik Dan Panas Secara Bersamaan." },
    { "en": "Meningkatkan Efisiensi Energi Total?", "id": "Ya, Secara Signifikan." },
    { "en": "Apa Itu Pembangkit Listrik Terdistribusi?", "id": "Pembangkit Skala Kecil Dekat Beban." },
    { "en": "Contohnya?", "id": "Panel Surya Atap, Turbin Angin Kecil." },
    { "en": "Apa Itu 'Microgrid'?", "id": "Jaringan Listrik Lokal Yang Bisa Beroperasi Mandiri." },
    { "en": "Bisa Terhubung Atau Terpisah Dari Jaringan Utama?", "id": "Ya, Benar." },
    { "en": "Apa Itu Kendaraan Listrik (EV)?", "id": "Mobil Yang Digerakkan Oleh Motor Listrik." },
    { "en": "Baterainya Diisi Ulang Menggunakan Listrik AC?", "id": "Ya, Melalui Pengisi Daya Internal." },
    { "en": "Apa Itu Pengisian Cepat DC?", "id": "Mengisi Baterai Langsung Dengan Arus DC Besar." },
    { "en": "Apa Itu 'Vehicle-to-Grid' (V2G)?", "id": "EV Bisa Menyuplai Listrik Kembali Ke Jaringan." },
    { "en": "Apa Itu Sel Bahan Bakar (Fuel Cell)?", "id": "Menghasilkan Listrik Dari Reaksi Kimia." },
    { "en": "Contoh Bahan Bakar?", "id": "Hidrogen." },
    { "en": "Outputnya Adalah Listrik DC?", "id": "Ya, Dan Produk Sampingannya Adalah Air." },
    { "en": "Apa Itu Termokopel?", "id": "Sensor Suhu Yang Menghasilkan Tegangan DC." },
    { "en": "Apa Itu Efek Piezoelektrik?", "id": "Material Menghasilkan Tegangan AC Saat Bergetar." },
    { "en": "Apa Itu Kabel Koaksial?", "id": "Kabel Dengan Konduktor Pusat Dan Pelindung." },
    { "en": "Untuk Apa Digunakan?", "id": "Sinyal Frekuensi Tinggi (TV, Internet)." },
    { "en": "Apa Itu Serat Optik?", "id": "Memandu Sinyal Cahaya (Bukan Listrik)." },
    { "en": "Apa Itu 'Electromagnetic Compatibility' (EMC)?", "id": "Kemampuan Perangkat Bekerja Tanpa Menyebabkan Gangguan." },
    { "en": "Terdiri Dari Dua Aspek?", "id": "Emisi Dan Kekebalan (Immunity)." },
    { "en": "Apa Itu Emisi?", "id": "Gangguan Yang Dihasilkan Perangkat." },
    { "en": "Apa Itu Kekebalan?", "id": "Kemampuan Tahan Terhadap Gangguan." },
    { "en": "Apa Itu 'Anechoic Chamber'?", "id": "Ruangan Khusus Untuk Pengujian EMC." },
    { "en": "Dindingnya Dilapisi Apa?", "id": "Bahan Penyerap Gelombang Radio." },
    { "en": "Ringkasan: AC Adalah Singkatan Dari?", "id": "Arus Bolak-balik (Alternating Current)." },
    { "en": "Ringkasan: Bentuk Gelombang Paling Umum?", "id": "Sinusoidal." },
    { "en": "Ringkasan: Tiga Komponen Pasif?", "id": "Resistor, Kapasitor, Induktor." },
    { "en": "Ringkasan: Hambatan Total Di AC Disebut?", "id": "Impedansi (Z)." },
    { "en": "Ringkasan: Impedansi Terdiri Dari Apa?", "id": "Resistansi (R) Dan Reaktansi (X)." },
    { "en": "Ringkasan: Kapasitor Melawan Apa?", "id": "Perubahan Tegangan." },
    { "en": "Ringkasan: Induktor Melawan Apa?", "id": "Perubahan Arus." },
    { "en": "Ringkasan: Apa Itu Fasor?", "id": "Vektor Untuk Menganalisis Rangkaian AC." },
    { "en": "Ringkasan: Apa Itu Resonansi?", "id": "Ketika Reaktansi Kapasitif Sama Dengan Induktif." },
    { "en": "Ringkasan: Apa Itu Faktor Daya?", "id": "Ukuran Seberapa Efektif Daya Digunakan." },
    { "en": "Apa Perbedaan Utama AC Dan DC?", "id": "Arah Aliran Arus." },
    { "en": "Mana Yang Lebih Mudah Diubah Tegangannya?", "id": "AC, Menggunakan Transformator." },
    { "en": "Mana Yang Lebih Mudah Disimpan?", "id": "DC, Dalam Baterai." },
    { "en": "Elektronik Modern Menggunakan DC Atau AC?", "id": "Sebagian Besar Menggunakan DC Internal." },
    { "en": "Jadi Perlu Apa Di Dalamnya?", "id": "Catu Daya (Penyearah) Untuk Mengubah AC Ke DC." },
    { "en": "Apa Hubungan Listrik Dan Magnetisme?", "id": "Saling Terkait Erat (Elektromagnetisme)." },
    { "en": "Arus Listrik Menghasilkan Apa?", "id": "Medan Magnet." },
    { "en": "Perubahan Medan Magnet Menghasilkan Apa?", "id": "GGL Listrik (Induksi)." },
    { "en": "Ini Adalah Prinsip Dasar Dari Apa?", "id": "Generator, Motor, Dan Transformator." },
    { "en": "Apa Itu Sudut Fasa?", "id": "Perbedaan Waktu Antara Gelombang Tegangan Dan Arus." },
    { "en": "Di Resistor, Sudut Fasanya Berapa?", "id": "Nol Derajat." },
    { "en": "Di Induktor Murni, Sudut Fasanya Berapa?", "id": "Plus Sembilan Puluh Derajat." },
    { "en": "Di Kapasitor Murni, Sudut Fasanya Berapa?", "id": "Minus Sembilan Puluh Derajat." },
    { "en": "Daya Nyata Hanya Diserap Oleh Apa?", "id": "Resistansi." },
    { "en": "Daya Reaktif Dipertukarkan Oleh Apa?", "id": "Reaktansi (Induktor Dan Kapasitor)." },
    { "en": "Mengapa Koreksi Faktor Daya Dilakukan?", "id": "Agar Arus Dari Sumber Sekecil Mungkin." },
    { "en": "Tujuannya Meningkatkan Efisiensi Jaringan?", "id": "Ya, Benar." },
    { "en": "Apa Itu 'Leading' Power Factor?", "id": "Arus Mendahului Tegangan (Beban Kapasitif)." },
    { "en": "Apa Itu 'Lagging' Power Factor?", "id": "Arus Tertinggal Dari Tegangan (Beban Induktif)." },
    { "en": "Apa Satuan Nilai Efektif?", "id": "Volt RMS Atau Ampere RMS." },
    { "en": "Semua Peralatan Listrik Punya Peringkat Tegangan?", "id": "Ya, Menunjukkan Tegangan Operasi Normalnya." },
    { "en": "Apa Yang Terjadi Jika Tegangan Terlalu Rendah?", "id": "Peralatan Mungkin Tidak Bekerja Optimal." },
    { "en": "Apa Yang Terjadi Jika Tegangan Terlalu Tinggi?", "id": "Peralatan Bisa Rusak." },
    { "en": "Apa Itu Analisis Keadaan Tunak (Steady-state)?", "id": "Analisis Setelah Semua Efek Awal Hilang." },
    { "en": "Analisis Fasor Adalah Analisis Keadaan Tunak?", "id": "Ya, Untuk Input Sinusoidal." },
    { "en": "Apa Itu Sistem Linear?", "id": "Outputnya Sebanding Dengan Input." },
    { "en": "Rangkaian RLC Adalah Sistem Linear?", "id": "Ya, Jika Komponennya Ideal." },
    { "en": "Dioda Atau Transistor Adalah Komponen Linear?", "id": "Tidak, Mereka Adalah Non-Linear." },
    { "en": "Apa Dampak Komponen Non-Linear?", "id": "Menghasilkan Distorsi Harmonik." },
    { "en": "Apakah Suara 'Hum' 50/60 Hz Itu Harmonisa?", "id": "Bukan, Itu Adalah Frekuensi Fundamental Jaringan." },
    { "en": "'Hum' 100/120 Hz Adalah Harmonisa?", "id": "Ya, Harmonisa Kedua, Sering Dari Penyearah." },
    { "en": "Apa Frekuensi Itu?", "id": "Ukuran Seberapa Cepat Sesuatu Berosilasi." },
    { "en": "Apa Amplitudo Itu?", "id": "Ukuran Seberapa Besar Osilasi Tersebut." },
    { "en": "Apa Fasa Itu?", "id": "Ukuran Posisi Awal Osilasi." },
    { "en": "Ketiganya Adalah Karakteristik Utama Gelombang Sinus?", "id": "Ya, Benar." },
    { "en": "Apa Itu Impedansi Kompleks?", "id": "Cara Menggabungkan Resistansi Dan Reaktansi." },
    { "en": "Bagian Riil Adalah Apa?", "id": "Resistansi (Disipasi Energi)." },
    { "en": "Bagian Imajiner Adalah Apa?", "id": "Reaktansi (Penyimpanan Energi)." },
    { "en": "Apa Itu Osilasi Teredam?", "id": "Osilasi Yang Amplitudonya Mengecil." },
    { "en": "Penyebabnya?", "id": "Adanya Resistansi Yang Membuang Energi." },
    { "en": "Apa Itu Frekuensi Alami?", "id": "Frekuensi Osilasi Rangkaian Tanpa Redaman." },
    { "en": "Apa Itu Frekuensi Teredam?", "id": "Frekuensi Osilasi Rangkaian Dengan Redaman." },
    { "en": "Mana Yang Lebih Rendah?", "id": "Frekuensi Teredam Selalu Lebih Rendah." },
    { "en": "Bagaimana Cara Kerja Antena?", "id": "Mengubah Gelombang Elektromagnetik Menjadi Sinyal AC." },
    { "en": "Dan Sebaliknya?", "id": "Ya, Mengubah Sinyal AC Menjadi Gelombang Elektromagnetik." },
    { "en": "Panjang Antena Terkait Dengan Apa?", "id": "Panjang Gelombang Sinyal AC." },
    { "en": "Apa Itu 'AC Coupling'?", "id": "Menghubungkan Rangkaian Menggunakan Kapasitor." },
    { "en": "Tujuannya?", "id": "Melewatkan Sinyal AC Tapi Memblokir Komponen DC." },
    { "en": "Apa Itu 'DC Coupling'?", "id": "Menghubungkan Rangkaian Secara Langsung." },
    { "en": "Apa Itu 'Ground'?", "id": "Titik Referensi Tegangan Nol." },
    { "en": "Apakah 'Ground' Dan 'Neutral' Sama?", "id": "Tidak Sama, Tapi Sering Dihubungkan Di Satu Titik." },
    { "en": "'Ground' Untuk Keamanan, 'Neutral' Untuk Jalur Kembali?", "id": "Ya, Itu Fungsi Utamanya." },
    { "en": "Apa Itu Sirkuit Terbuka?", "id": "Jalur Terputus, Arus Nol." },
    { "en": "Apa Itu Sirkuit Hubung Singkat?", "id": "Jalur Berhambatan Nol, Arus Sangat Besar." },
    { "en": "Sekring Melindungi Dari Apa?", "id": "Kondisi Arus Berlebih (Overcurrent)." },
    { "en": "Arus Berlebih Disebabkan Oleh Apa?", "id": "Hubung Singkat Atau Beban Berlebih." },
    { "en": "Pentingnya Memahami Rangkaian AC?", "id": "Karena Hampir Semua Listrik Dunia Menggunakan AC." },
    { "en": "Dari Pembangkit Hingga Ke Rumah Kita?", "id": "Ya, Semuanya Adalah Sistem AC." },
    { "en": "Bahkan Saat Mengisi Ponsel?", "id": "Ya, Pengisi Daya Mengubah AC Dari Stop Kontak." },
    { "en": "Mengapa Belajar Fasor Itu Penting?", "id": "Membuat Analisis AC Jauh Lebih Mudah." },
    { "en": "Apa Itu 'Lag'?", "id": "Tertinggal (Contoh: Arus Lagging)." },
    { "en": "Apa Itu 'Lead'?", "id": "Mendahului (Contoh: Arus Leading)." },
    { "en": "Apa Yang Membuat Arus 'Lag'?", "id": "Beban Induktif." },
    { "en": "Apa Yang Membuat Arus 'Lead'?", "id": "Beban Kapasitif." },
    { "en": "Apa Satuan Resistansi, Reaktansi, Impedansi?", "id": "Semuanya Dalam Satuan Ohm (Ω)." },
    { "en": "Apa Satuan Konduktansi, Suseptansi, Admitansi?", "id": "Semuanya Dalam Satuan Siemens (S)." },
    { "en": "Apa Itu Gelombang Sinus?", "id": "Bentuk Gelombang Paling Murni Dan Fundamental." },
    { "en": "Mengapa Begitu?", "id": "Karena Hanya Memiliki Satu Frekuensi." },
    { "en": "Gelombang Lain Adalah Gabungan Sinus?", "id": "Ya, Menurut Teori Fourier." },
    { "en": "Apakah Analisis AC Sulit?", "id": "Membutuhkan Pemahaman Konsep Dan Matematika." },
    { "en": "Kunci Untuk Menguasainya?", "id": "Latihan Dan Memvisualisasikan Perilaku Komponen." },
    { "en": "Apakah Listrik AC Bisa Dirasakan?", "id": "Ya, Sebagai Sengatan Dan Getaran." },
    { "en": "Mengapa Ada Bunyi Dengung Di Dekat Trafo?", "id": "Getaran Inti Besi Pada Frekuensi Jaringan." },
    { "en": "Apakah Konsep Ini Hanya Teori?", "id": "Tidak, Sangat Praktis Dan Relevan Sehari-hari." },
    { "en": "Setiap Peralatan Elektronik Melibatkan Rangkaian AC?", "id": "Ya, Setidaknya Di Bagian Catu Dayanya." },
    { "en": "Apa Intisari Rangkaian AC?", "id": "Studi Tentang Perilaku Rangkaian Terhadap Sinyal." },
    { "en": "Sinyal Yang Berubah Seiring Waktu?", "id": "Ya, Terutama Yang Berbentuk Sinusoidal." },
    { "en": "Apa Itu Semikonduktor?", "id": "Bahan Antara Konduktor Dan Isolator." },
    { "en": "Contoh Bahan Semikonduktor Paling Umum?", "id": "Silikon (Si) Dan Germanium (Ge)." },
    { "en": "Apa Itu Doping?", "id": "Menambahkan Atom Asing Untuk Mengubah Sifat." },
    { "en": "Doping Menghasilkan Dua Tipe Semikonduktor Apa?", "id": "Tipe-N Dan Tipe-P." },
    { "en": "Apa Pembawa Muatan Mayoritas Di Tipe-N?", "id": "Elektron." },
    { "en": "Atom Dopannya Disebut Apa?", "id": "Atom Donor (Contoh: Fosfor)." },
    { "en": "Apa Pembawa Muatan Mayoritas Di Tipe-P?", "id": "Hole (Lubang)." },
    { "en": "Apa Itu Hole?", "id": "Kekosongan Elektron Bertindak Seperti Muatan Positif." },
    { "en": "Atom Dopannya Disebut Apa?", "id": "Atom Akseptor (Contoh: Boron)." },
    { "en": "Apa Yang Terbentuk Saat Tipe-P Dan Tipe-N Bertemu?", "id": "Sambungan P-N (P-N Junction)." },
    { "en": "Sambungan P-N Adalah Dasar Dari Komponen Apa?", "id": "Dioda Dan Transistor." },
    { "en": "Apa Itu Daerah Deplesi (Depletion Region)?", "id": "Area Dekat Sambungan Yang Kehabisan Muatan." },
    { "en": "Apa Itu Dioda?", "id": "Komponen Yang Melewatkan Arus Satu Arah." },
    { "en": "Apa Itu Bias Maju (Forward Bias)?", "id": "Memberi Tegangan Positif Ke Sisi-P." },
    { "en": "Apa Yang Terjadi Saat Bias Maju?", "id": "Dioda Menghantar Arus." },
    { "en": "Apa Itu Bias Mundur (Reverse Bias)?", "id": "Memberi Tegangan Negatif Ke Sisi-P." },
    { "en": "Apa Yang Terjadi Saat Bias Mundur?", "id": "Dioda Menghambat Arus." },
    { "en": "Berapa Jatuh Tegangan Maju Dioda Silikon?", "id": "Sekitar Nol Koma Tujuh Volt." },
    { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus Sangat Kecil Saat Bias Mundur." },
    { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Rangkaian Pengubah AC Menjadi DC." },
    { "en": "Komponen Apa Yang Digunakan?", "id": "Dioda." },
    { "en": "Apa Itu Dioda Zener?", "id": "Dioda Khusus Untuk Regulasi Tegangan." },
    { "en": "Bekerja Pada Daerah Apa?", "id": "Daerah Tembus (Breakdown) Saat Bias Mundur." },
    { "en": "Apa Itu Dioda Pemancar Cahaya (LED)?", "id": "Dioda Yang Mengeluarkan Cahaya Saat Bias Maju." },
    { "en": "Apa Itu Fotodioda?", "id": "Dioda Yang Menghasilkan Arus Saat Terkena Cahaya." },
    { "en": "Apa Itu Transistor?", "id": "Komponen Sebagai Saklar Atau Penguat." },
    { "en": "Dua Jenis Utama Transistor?", "id": "BJT (Bipolar Junction Transistor) Dan FET (Field-Effect Transistor)." },
    { "en": "BJT Terdiri Dari Tiga Terminal Apa?", "id": "Basis, Kolektor, Dan Emitor." },
    { "en": "Arus Kecil Di Mana Mengontrol Arus Besar?", "id": "Arus Basis Mengontrol Arus Kolektor." },
    { "en": "Dua Tipe BJT?", "id": "NPN Dan PNP." },
    { "en": "Apa Itu Daerah Kerja Transistor?", "id": "Cut-off, Aktif, Dan Saturasi." },
    { "en": "Daerah Mana Untuk Aplikasi Saklar?", "id": "Cut-off Dan Saturasi." },
    { "en": "Daerah Mana Untuk Aplikasi Penguat?", "id": "Daerah Aktif." },
    { "en": "Apa Itu FET?", "id": "Transistor Yang Dikontrol Oleh Medan Listrik." },
    { "en": "Tiga Terminal FET?", "id": "Gate, Drain, Dan Source." },
    { "en": "Tegangan Di Mana Mengontrol Arus?", "id": "Tegangan Gate Mengontrol Arus Drain." },
    { "en": "Apa Keuntungan FET Dibanding BJT?", "id": "Impedansi Input Sangat Tinggi." },
    { "en": "Jenis FET Yang Paling Umum?", "id": "MOSFET (Metal-Oxide-Semiconductor FET)." },
    { "en": "Apa Itu Thyristor?", "id": "Komponen Semikonduktor Sebagai Saklar Daya." },
    { "en": "Contoh Thyristor?", "id": "SCR (Silicon-Controlled Rectifier) Dan TRIAC." },
    { "en": "Bagaimana Cara Mengaktifkan SCR?", "id": "Dengan Memberi Pulsa Sesaat Ke Gerbang." },
    { "en": "Bagaimana Cara Mematikan SCR?", "id": "Arus Harus Turun Di Bawah Arus Tahan." },
    { "en": "TRIAC Adalah Saklar AC Atau DC?", "id": "Saklar Untuk Rangkaian AC." },
    { "en": "Di Mana TRIAC Digunakan?", "id": "Dalam Rangkaian Dimmer Lampu Dan Kontrol Motor." },
    { "en": "Apa Itu Sirkuit Terpadu (IC)?", "id": "Ribuan Atau Jutaan Komponen Dalam Satu Chip." },
    { "en": "Bahan Dasar IC?", "id": "Silikon." },
    { "en": "Apa Itu Wafer?", "id": "Kepingan Silikon Tipis Dasar Pembuatan IC." },
    { "en": "Apa Itu Fotolitografi?", "id": "Proses Untuk Mencetak Pola Sirkuit." },
    { "en": "Menggunakan Cahaya Apa?", "id": "Cahaya Ultraviolet." },
    { "en": "Apa Itu Op-Amp?", "id": "Penguat Operasional, Blok Bangunan Serbaguna." },
    { "en": "Apa Itu Logika Digital?", "id": "Elektronik Berbasis Level Biner (0 Dan 1)." },
    { "en": "Apa Itu Gerbang Logika?", "id": "Sirkuit Dasar Untuk Operasi Logika." },
    { "en": "Contoh Gerbang Logika?", "id": "AND, OR, NOT." },
    { "en": "Apa Itu Flip-Flop?", "id": "Sirkuit Bistabil, Elemen Memori Dasar." },
    { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Kecil Dalam Satu Chip." },
    { "en": "Apa Itu Sensor?", "id": "Mengubah Besaran Fisik Menjadi Sinyal Listrik." },
    { "en": "Contoh Sensor Semikonduktor?", "id": "Sensor Suhu, Sensor Cahaya, Sensor Efek Hall." },
    { "en": "Apa Itu Efek Fotovoltaik?", "id": "Menghasilkan Tegangan Listrik Dari Cahaya." },
    { "en": "Ini Adalah Prinsip Dasar Dari Apa?", "id": "Sel Surya (Solar Cell)." },
    { "en": "Apa Itu 'Band Gap'?", "id": "Energi Yang Dibutuhkan Elektron Untuk Menjadi Konduksi." },
    { "en": "'Band Gap' Menentukan Apa?", "id": "Sifat Listrik Dan Optik Semikonduktor." },
    { "en": "Bahan Dengan 'Band Gap' Besar Adalah?", "id": "Isolator." },
    { "en": "Bahan Tanpa 'Band Gap' Adalah?", "id": "Konduktor." },
    { "en": "Apa Itu Rekombinasi?", "id": "Ketika Elektron Dan Hole Bersatu Kembali." },
    { "en": "Apa Yang Terjadi Saat Rekombinasi?", "id": "Energi Dilepaskan Sebagai Panas Atau Cahaya." },
    { "en": "Ini Adalah Prinsip Kerja Komponen Apa?", "id": "Light Emitting Diode (LED)." },
    { "en": "Apa Itu Heatsink?", "id": "Komponen Untuk Membuang Panas." },
    { "en": "Mengapa Semikonduktor Daya Membutuhkan Heatsink?", "id": "Karena Menghasilkan Banyak Panas Saat Bekerja." },
    { "en": "Apa Itu Disipasi Daya?", "id": "Energi Listrik Yang Diubah Menjadi Panas." },
    { "en": "Apa Itu ESD?", "id": "Electrostatic Discharge (Pelepasan Listrik Statis)." },
    { "en": "Mengapa ESD Berbahaya Untuk Komponen?", "id": "Dapat Merusak Lapisan Oksida Tipis MOSFET." },
    { "en": "Solusinya?", "id": "Gunakan Gelang Anti-statis Dan Alas Kerja." },
    { "en": "Apa Itu Optocoupler?", "id": "Mengirim Sinyal Menggunakan Cahaya." },
    { "en": "Terdiri Dari Apa?", "id": "Sebuah LED Dan Fototransistor Dalam Satu Paket." },
    { "en": "Apa Tujuannya?", "id": "Memberikan Isolasi Listrik (Galvanic Isolation)." },
    { "en": "Apa Itu Transistor IGBT?", "id": "Insulated Gate Bipolar Transistor." },
    { "en": "Apa Keunggulannya?", "id": "Menggabungkan Kecepatan MOSFET Dan Kemampuan Arus BJT." },
    { "en": "Di Mana IGBT Digunakan?", "id": "Aplikasi Daya Tinggi (Inverter, Kontrol Motor)." },
    { "en": "Apa Itu Dioda Schottky?", "id": "Dioda Dengan Jatuh Tegangan Maju Rendah." },
    { "en": "Apa Keuntungannya?", "id": "Waktu Switching Sangat Cepat." },
    { "en": "Di Mana Ini Digunakan?", "id": "Catu Daya Switching, Rangkaian Frekuensi Tinggi." },
    { "en": "Apa Itu Varactor (Varicap Diode)?", "id": "Dioda Yang Kapasitansinya Berubah Dengan Tegangan." },
    { "en": "Di Mana Varactor Digunakan?", "id": "Dalam Rangkaian Penala Elektronik (Tuner)." },
    { "en": "Apa Itu Semikonduktor Senyawa?", "id": "Terbuat Dari Dua Elemen Atau Lebih." },
    { "en": "Contohnya?", "id": "Gallium Arsenide (GaAs)." },
    { "en": "Apa Keunggulan GaAs Dibanding Silikon?", "id": "Lebih Cepat, Digunakan Di Frekuensi Sangat Tinggi." },
    { "en": "Di Mana GaAs Digunakan?", "id": "Ponsel, Komunikasi Satelit." },
    { "en": "Apa Itu Semikonduktor Organik?", "id": "Berbasis Karbon." },
    { "en": "Aplikasi Potensialnya?", "id": "Layar OLED Fleksibel, Sel Surya Organik." },
    { "en": "Apa Fungsi Utama Penguat (Amplifier)?", "id": "Meningkatkan Kekuatan Sinyal." },
    { "en": "Besaran Apa Saja Yang Bisa Dikuatkan?", "id": "Tegangan, Arus, Atau Daya." },
    { "en": "Apa Itu Penguatan (Gain)?", "id": "Rasio Sinyal Output Terhadap Sinyal Input." },
    { "en": "Penguatan Bisa Dinyatakan Dalam Apa?", "id": "Rasio Numerik Atau Desibel (dB)." },
    { "en": "Komponen Aktif Apa Yang Digunakan?", "id": "Transistor Atau Op-Amp." },
    { "en": "Apa Itu Titik Bias (Biasing)?", "id": "Menetapkan Titik Operasi DC Untuk Transistor." },
    { "en": "Mengapa Pembiasan Penting?", "id": "Agar Transistor Bekerja Di Daerah Aktif." },
    { "en": "Apa Itu Garis Beban (Load Line)?", "id": "Grafik Untuk Menganalisis Titik Operasi." },
    { "en": "Apa Itu Titik Q (Quiescent Point)?", "id": "Titik Operasi Saat Tidak Ada Sinyal AC." },
    { "en": "Apa Tiga Konfigurasi Dasar Penguat BJT?", "id": "Common-Emitter, Common-Collector, Common-Base." },
    { "en": "Konfigurasi Mana Yang Paling Umum?", "id": "Common-Emitter." },
    { "en": "Apa Ciri Penguat Common-Emitter?", "id": "Penguatan Tegangan Dan Arus Tinggi." },
    { "en": "Outputnya Sefasa Atau Terbalik?", "id": "Terbalik Fasa (180 Derajat)." },
    { "en": "Apa Ciri Penguat Common-Collector?", "id": "Penguatan Tegangan Hampir Satu." },
    { "en": "Nama Lainnya?", "id": "Pengikut Emitor (Emitter Follower)." },
    { "en": "Apa Fungsinya?", "id": "Sebagai Penyangga (Buffer), Mencocokkan Impedansi." },
    { "en": "Impedansi Inputnya Bagaimana?", "id": "Sangat Tinggi." },
    { "en": "Impedansi Outputnya Bagaimana?", "id": "Sangat Rendah." },
    { "en": "Apa Ciri Penguat Common-Base?", "id": "Penguatan Arus Hampir Satu." },
    { "en": "Di Mana Ini Digunakan?", "id": "Aplikasi Frekuensi Sangat Tinggi (RF)." },
    { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Mengembalikan Sebagian Sinyal Output Ke Input." },
    { "en": "Apa Itu Umpan Balik Negatif?", "id": "Umpan Balik Yang Mengurangi Sinyal Input." },
    { "en": "Apa Manfaat Umpan Balik Negatif?", "id": "Menstabilkan Penguatan, Mengurangi Distorsi, Mengubah Impedansi." },
    { "en": "Apa Itu Umpan Balik Positif?", "id": "Umpan Balik Yang Memperkuat Sinyal Input." },
    { "en": "Apa Efek Umpan Balik Positif?", "id": "Menyebabkan Ketidakstabilan Atau Osilasi." },
    { "en": "Digunakan Dalam Rangkaian Apa?", "id": "Osilator Dan Pemicu Schmitt." },
    { "en": "Apa Itu Penguat Operasional (Op-Amp)?", "id": "Penguat Diferensial Berpenguatan Sangat Tinggi." },
    { "en": "Apa Ciri Op-Amp Ideal?", "id": "Penguatan Tak Hingga, Impedansi Input Tak Hingga." },
    { "en": "Dan Ciri Lainnya?", "id": "Impedansi Output Nol." },
    { "en": "Dua Aturan Emas Analisis Op-Amp?", "id": "Arus Input Nol, Tegangan Antar Input Nol." },
    { "en": "Apa Itu Penguat Pembalik (Inverting Amplifier)?", "id": "Outputnya Berlawanan Fasa Dengan Input." },
    { "en": "Penguatannya Ditentukan Oleh Apa?", "id": "Rasio Dua Resistor Eksternal." },
    { "en": "Apa Itu Penguat Non-Pembalik?", "id": "Outputnya Sefasa Dengan Input." },
    { "en": "Apa Itu Distorsi?", "id": "Perubahan Bentuk Sinyal Yang Tidak Diinginkan." },
    { "en": "Apa Itu Distorsi 'Clipping'?", "id": "Puncak Sinyal Terpotong Karena Melebihi Batas." },
    { "en": "Apa Itu Distorsi 'Crossover'?", "id": "Cacat Dekat Titik Nol Pada Penguat Push-Pull." },
    { "en": "Apa Itu Lebar Pita (Bandwidth) Penguat?", "id": "Rentang Frekuensi Yang Dapat Dikuatkan." },
    { "en": "Apa Itu 'Gain-Bandwidth Product'?", "id": "Hasil Kali Penguatan Dan Lebar Pita." },
    { "en": "Nilainya Konstan Untuk Op-Amp?", "id": "Ya, Hampir Konstan." },
    { "en": "Jika Penguatan Dinaikkan, Lebar Pita Bagaimana?", "id": "Akan Menurun." },
    { "en": "Apa Itu Osilator?", "id": "Rangkaian Yang Menghasilkan Sinyal Periodik." },
    { "en": "Apakah Osilator Butuh Sinyal Input?", "id": "Tidak, Menghasilkan Sinyal Dari Catu Daya DC." },
    { "en": "Apa Dua Syarat Terjadinya Osilasi?", "id": "Penguatan Loop Satu, Pergeseran Fasa Nol." },
    { "en": "Syarat Ini Dikenal Sebagai Apa?", "id": "Kriteria Barkhausen." },
    { "en": "Apa Saja Jenis Osilator?", "id": "Osilator RC, LC, Dan Kristal." },
    { "en": "Osilator RC Menggunakan Jaringan Apa?", "id": "Jaringan Resistor-Kapasitor Untuk Umpan Balik." },
    { "en": "Contoh Osilator RC?", "id": "Osilator Pergeseran Fasa, Jembatan Wien." },
    { "en": "Bentuk Gelombang Yang Dihasilkan?", "id": "Gelombang Sinusoidal." },
    { "en": "Osilator LC Menggunakan Jaringan Apa?", "id": "Jaringan Induktor-Kapasitor (Rangkaian Tangki)." },
    { "en": "Contoh Osilator LC?", "id": "Osilator Colpitts Dan Hartley." },
    { "en": "Di Mana Osilator LC Digunakan?", "id": "Rangkaian Frekuensi Radio (RF)." },
    { "en": "Apa Itu Osilator Kristal?", "id": "Menggunakan Kristal Kuarsa Sebagai Elemen Resonansi." },
    { "en": "Apa Keunggulan Osilator Kristal?", "id": "Stabilitas Frekuensi Sangat Tinggi." },
    { "en": "Di Mana Osilator Kristal Digunakan?", "id": "Jam Tangan, Komputer, Pemancar Radio." },
    { "en": "Apa Itu Osilator Relaksasi?", "id": "Osilator Yang Bekerja Berdasarkan Pengisian/Pengosongan RC." },
    { "en": "Bentuk Gelombang Yang Dihasilkan?", "id": "Gelombang Non-Sinusoidal (Kotak, Segitiga)." },
    { "en": "Contoh Osilator Relaksasi?", "id": "Multivibrator Astabil." },
    { "en": "Apa Itu Multivibrator Astabil?", "id": "Osilator Yang Tidak Memiliki Keadaan Stabil." },
    { "en": "Apa Itu 'Slew Rate'?", "id": "Laju Perubahan Maksimum Tegangan Output Op-Amp." },
    { "en": "Apa Akibatnya Jika 'Slew Rate' Terlampaui?", "id": "Sinyal Output Akan Terdistorsi." },
    { "en": "Apa Itu Penguat Diferensial?", "id": "Menguatkan Selisih Antara Dua Sinyal Input." },
    { "en": "Apa Kemampuannya Yang Penting?", "id": "Menolak Derau Mode Bersama (Common-Mode Noise)." },
    { "en": "Apa Itu CMRR?", "id": "Common-Mode Rejection Ratio." },
    { "en": "CMRR Tinggi Itu Baik Atau Buruk?", "id": "Sangat Baik." },
    { "en": "Apa Itu Penguat Instrumentasi?", "id": "Penguat Diferensial Presisi Tinggi." },
    { "en": "Apa Itu Penguat 'Push-Pull'?", "id": "Menggunakan Dua Transistor Untuk Masing-masing Setengah Gelombang." },
    { "en": "Tujuannya?", "id": "Meningkatkan Efisiensi Dan Kemampuan Daya." },
    { "en": "Kelas Penguat Apa Yang Paling Efisien?", "id": "Kelas D." },
    { "en": "Bagaimana Cara Kerja Penguat Kelas D?", "id": "Menggunakan PWM Untuk Bekerja Sebagai Saklar." },
    { "en": "Kelas Penguat Apa Yang Paling Linear?", "id": "Kelas A." },
    { "en": "Apa Kerugian Kelas A?", "id": "Efisiensi Sangat Rendah." },
    { "en": "Kelas Penguat Apa Yang Paling Umum Di Audio?", "id": "Kelas AB." },
    { "en": "Apa Itu Penguat 'Cascode'?", "id": "Kombinasi Untuk Meningkatkan Lebar Pita." },
    { "en": "Apa Itu Penguat Darlington?", "id": "Dua Transistor BJT Terhubung Untuk Penguatan Arus." },
    { "en": "Penguatan Arusnya Menjadi Bagaimana?", "id": "Sangat Tinggi." },
    { "en": "Apa Itu Model Sinyal Kecil?", "id": "Model Linear Dari Transistor Di Sekitar Titik Bias." },
    { "en": "Untuk Apa Model Ini Digunakan?", "id": "Untuk Menganalisis Perilaku AC Penguat." },
    { "en": "Apa Itu Parameter Hibrida (h-parameters)?", "id": "Salah Satu Jenis Model Sinyal Kecil." },
    { "en": "Apa Itu Penguat Terkopel RC?", "id": "Tahapan Penguat Dihubungkan Dengan Kapasitor." },
    { "en": "Apa Fungsi Kapasitor Kopling?", "id": "Memblokir DC, Melewatkan Sinyal AC." },
    { "en": "Apa Itu Penguat Terkopel Langsung (DC)?", "id": "Tahapan Dihubungkan Langsung Tanpa Kapasitor." },
    { "en": "Apa Keuntungannya?", "id": "Bisa Menguatkan Sinyal DC." },
    { "en": "Apa Itu Penguat Terkopel Trafo?", "id": "Tahapan Dihubungkan Dengan Transformator." },
    { "en": "Untuk Apa Ini Digunakan?", "id": "Pencocokan Impedansi Di Penguat RF." },
    { "en": "Apa Itu Derau (Noise) Dalam Penguat?", "id": "Sinyal Acak Yang Tidak Diinginkan." },
    { "en": "Sumber Derau Utama?", "id": "Derau Termal (Johnson) Dan Derau Tembak (Shot)." },
    { "en": "Apa Itu 'Noise Figure'?", "id": "Ukuran Seberapa Banyak Derau Ditambahkan Oleh Penguat." },
    { "en": "'Noise Figure' Rendah Berarti Penguat Bagaimana?", "id": "Sangat Bagus, Menambah Sedikit Derau." },
    { "en": "Apa Itu LNA?", "id": "Low-Noise Amplifier." },
    { "en": "Apa Itu Logika Digital?", "id": "Sistem Berbasis Dua Keadaan: Tinggi Dan Rendah." },
    { "en": "Dua Keadaan Ini Direpresentasikan Sebagai Apa?", "id": "Satu (Tinggi) Dan Nol (Rendah)." },
    { "en": "Apa Itu Bit?", "id": "Unit Informasi Terkecil (Satu Atau Nol)." },
    { "en": "Apa Itu Gerbang Logika?", "id": "Blok Bangunan Dasar Sirkuit Digital." },
    { "en": "Apa Saja Gerbang Logika Dasar?", "id": "AND, OR, NOT." },
    { "en": "Apa Output Gerbang AND?", "id": "Tinggi Hanya Jika Semua Input Tinggi." },
    { "en": "Apa Output Gerbang OR?", "id": "Tinggi Jika Salah Satu Input Tinggi." },
    { "en": "Apa Output Gerbang NOT?", "id": "Membalik Input (Tinggi Jadi Rendah)." },
    { "en": "Gerbang NOT Disebut Juga Apa?", "id": "Inverter." },
    { "en": "Apa Itu Gerbang NAND?", "id": "Gerbang AND Diikuti Inverter." },
    { "en": "Apa Itu Gerbang NOR?", "id": "Gerbang OR Diikuti Inverter." },
    { "en": "Gerbang Mana Yang Disebut Universal?", "id": "NAND Dan NOR." },
    { "en": "Mengapa Disebut Universal?", "id": "Bisa Membentuk Semua Gerbang Lainnya." },
    { "en": "Apa Itu Gerbang XOR?", "id": "Exclusive OR." },
    { "en": "Apa Output Gerbang XOR?", "id": "Tinggi Jika Inputnya Berbeda." },
    { "en": "Apa Itu Aljabar Boolean?", "id": "Matematika Untuk Menganalisis Dan Menyederhanakan Logika." },
    { "en": "Siapa Yang Mengembangkannya?", "id": "George Boole." },
    { "en": "Apa Itu Tabel Kebenaran?", "id": "Tabel Yang Menunjukkan Output Untuk Semua Kombinasi." },
    { "en": "Apa Itu Sirkuit Kombinasional?", "id": "Outputnya Hanya Bergantung Pada Input Saat Ini." },
    { "en": "Contoh Sirkuit Kombinasional?", "id": "Encoder, Decoder, Multiplexer." },
    { "en": "Apa Itu Sirkuit Sekuensial?", "id": "Outputnya Bergantung Pada Input Dan Keadaan Sebelumnya." },
    { "en": "Artinya Sirkuit Ini Punya Apa?", "id": "Memori." },
    { "en": "Elemen Memori Dasar Disebut Apa?", "id": "Latch Atau Flip-Flop." },
    { "en": "Apa Itu Latch?", "id": "Sirkuit Bistabil Yang Transparan." },
    { "en": "Apa Itu Flip-Flop?", "id": "Sirkuit Bistabil Yang Dipicu Tepi (Edge-triggered)." },
    { "en": "Apa Itu Sinyal Clock?", "id": "Pulsa Periodik Untuk Sinkronisasi Sirkuit." },
    { "en": "Apa Itu Sirkuit Sinkron?", "id": "Semua Flip-Flop Berubah Keadaan Bersama Clock." },
    { "en": "Apa Tipe Flip-Flop Yang Umum?", "id": "SR, D, JK, Dan T." },
    { "en": "Apa Fungsi D Flip-Flop?", "id": "Menyimpan Data Satu Bit." },
    { "en": "Apa Fungsi T Flip-Flop?", "id": "Mengubah Keadaan (Toggle) Setiap Pulsa Clock." },
    { "en": "Apa Itu Pencacah (Counter)?", "id": "Sirkuit Yang Menghitung Jumlah Pulsa Clock." },
    { "en": "Dibangun Dari Apa?", "id": "Rangkaian Flip-Flop." },
    { "en": "Apa Itu Register?", "id": "Sekelompok Flip-Flop Untuk Menyimpan Data." },
    { "en": "Apa Itu Register Geser (Shift Register)?", "id": "Bisa Menggeser Data Bit Demi Bit." },
    { "en": "Apa Itu Memori?", "id": "Sirkuit Untuk Menyimpan Sejumlah Besar Data." },
    { "en": "Apa Itu RAM?", "id": "Random-Access Memory (Memori Baca-Tulis)." },
    { "en": "Apa Itu ROM?", "id": "Read-Only Memory (Memori Hanya Baca)." },
    { "en": "RAM Bersifat Volatil?", "id": "Ya, Data Hilang Saat Daya Mati." },
    { "en": "ROM Bersifat Non-Volatil?", "id": "Ya, Data Tetap Ada Tanpa Daya." },
    { "en": "Apa Itu Sirkuit Terpadu (IC)?", "id": "Sirkuit Lengkap Dalam Satu Chip Silikon." },
    { "en": "Apa Itu Keluarga Logika?", "id": "Sekelompok IC Dengan Karakteristik Serupa." },
    { "en": "Keluarga Logika Yang Populer?", "id": "TTL Dan CMOS." },
    { "en": "Apa Itu TTL?", "id": "Transistor-Transistor Logic." },
    { "en": "Berapa Tegangan Catu Daya TTL?", "id": "Lima Volt." },
    { "en": "Apa Itu CMOS?", "id": "Complementary Metal-Oxide-Semiconductor." },
    { "en": "Apa Keuntungan CMOS Dibanding TTL?", "id": "Konsumsi Daya Jauh Lebih Rendah." },
    { "en": "Apa Itu Level Tegangan Logika?", "id": "Rentang Tegangan Untuk Logika Tinggi Dan Rendah." },
    { "en": "Apa Itu 'Noise Margin'?", "id": "Kekebalan Sirkuit Terhadap Derau Tegangan." },
    { "en": "Apa Itu 'Fan-Out'?", "id": "Jumlah Maksimum Input Yang Bisa Digerakkan Satu Output." },
    { "en": "Apa Itu 'Propagation Delay'?", "id": "Waktu Tunda Sinyal Melewati Gerbang." },
    { "en": "Frekuensi Maksimum Sirkuit Dibatasi Oleh Apa?", "id": "Akumulasi 'Propagation Delay'." },
    { "en": "Apa Itu 'Race Condition'?", "id": "Hasil Bergantung Pada Penundaan Sinyal Yang Berbeda." },
    { "en": "Apa Itu 'Glitch'?", "id": "Pulsa Palsu Sesaat Akibat 'Race Condition'." },
    { "en": "Apa Itu 'State Machine'?", "id": "Model Abstrak Untuk Sirkuit Sekuensial." },
    { "en": "Apa Itu Diagram Keadaan?", "id": "Representasi Grafis Dari 'State Machine'." },
    { "en": "Apa Itu Mikrokontroler?", "id": "Mengintegrasikan CPU, Memori, Dan Periferal." },
    { "en": "Apa Itu FPGA?", "id": "Field-Programmable Gate Array." },
    { "en": "Apa Keuntungan FPGA?", "id": "Sirkuit Digital Bisa Diprogram Ulang." },
    { "en": "Bahasa Apa Yang Digunakan Untuk Mendesain FPGA?", "id": "HDL (Hardware Description Language) Seperti VHDL." },
    { "en": "Apa Itu 'Multiplexer' (MUX)?", "id": "Memilih Satu Dari Banyak Jalur Input." },
    { "en": "Disebut Juga Apa?", "id": "Selektor Data." },
    { "en": "Apa Itu 'Demultiplexer' (DEMUX)?", "id": "Mengirim Satu Input Ke Salah Satu Jalur Output." },
    { "en": "Disebut Juga Apa?", "id": "Distributor Data." },
    { "en": "Apa Itu 'Encoder'?", "id": "Mengubah Input Aktif Menjadi Kode Biner." },
    { "en": "Apa Itu 'Decoder'?", "id": "Mengubah Kode Biner Menjadi Output Aktif." },
    { "en": "Contoh Decoder?", "id": "Decoder BCD Ke Tujuh Segmen." },
    { "en": "Apa Itu 'Arithmetic Logic Unit' (ALU)?", "id": "Bagian CPU Yang Melakukan Operasi Aritmetika." },
    { "en": "Operasi Apa Saja?", "id": "Penjumlahan, Pengurangan, Dan Operasi Logika." },
    { "en": "Apa Itu 'Adder'?", "id": "Sirkuit Untuk Menjumlahkan Bilangan Biner." },
    { "en": "Apa Itu 'Half Adder'?", "id": "Menjumlahkan Dua Bit Tunggal." },
    { "en": "Apa Itu 'Full Adder'?", "id": "Menjumlahkan Dua Bit Dan Satu 'Carry-in'." },
    { "en": "Apa Itu 'Look-Up Table' (LUT)?", "id": "Memori Yang Digunakan Untuk Mengimplementasikan Fungsi Logika." },
    { "en": "Di Mana LUT Digunakan?", "id": "Di Dalam FPGA." },
    { "en": "Apa Itu 'Floating Input'?", "id": "Input CMOS Yang Tidak Terhubung." },
    { "en": "Apa Masalahnya?", "id": "Menyebabkan Perilaku Tidak Tentu Dan Konsumsi Arus." },
    { "en": "Solusinya?", "id": "Gunakan Resistor 'Pull-up' Atau 'Pull-down'." },
    { "en": "Apa Itu 'Pull-up Resistor'?", "id": "Menarik Input Ke Level Tinggi." },
    { "en": "Apa Itu 'Pull-down Resistor'?", "id": "Menarik Input Ke Level Rendah." },
    { "en": "Apa Itu 'Open-Drain Output'?", "id": "Output Yang Hanya Bisa Menarik Ke Rendah." },
    { "en": "Memerlukan Apa?", "id": "Resistor 'Pull-up' Eksternal." },
    { "en": "Apa Itu 'Tri-State Logic'?", "id": "Logika Dengan Tiga Keadaan." },
    { "en": "Apa Saja Tiga Keadaan Itu?", "id": "Tinggi, Rendah, Dan Impedansi Tinggi." },
    { "en": "Apa Itu Keadaan Impedansi Tinggi?", "id": "Output Terputus Secara Elektrik." },
    { "en": "Untuk Apa Ini Digunakan?", "id": "Untuk Berbagi Jalur Bus." },
    { "en": "Apa Itu Bus?", "id": "Sekelompok Kawat Untuk Transfer Data." },
    { "en": "Contoh Bus?", "id": "Bus Alamat, Bus Data." },
    { "en": "Apa Itu 'Setup Time'?", "id": "Data Harus Stabil Sebelum Tepi Clock." },
    { "en": "Apa Itu 'Hold Time'?", "id": "Data Harus Stabil Setelah Tepi Clock." },
    { "en": "Apa Akibat Pelanggaran Waktu Ini?", "id": "Metastabilitas." },
    { "en": "Apa Itu Metastabilitas?", "id": "Keadaan Tak Tentu Antara Tinggi Dan Rendah." },
    { "en": "Apa Itu 'Clock Skew'?", "id": "Perbedaan Waktu Kedatangan Clock Di Titik Berbeda." },
    { "en": "Apa Itu 'Clock Domain Crossing'?", "id": "Mentransfer Data Antara Domain Clock Berbeda." },
    { "en": "Memerlukan Sirkuit Khusus?", "id": "Ya, Untuk Mencegah Metastabilitas." },
    { "en": "Apa Fungsi Catu Daya?", "id": "Menyediakan Energi Listrik Untuk Rangkaian." },
    { "en": "Apa Itu Penyearah (Rectifier)?", "id": "Mengubah Tegangan AC Menjadi DC." },
    { "en": "Apa Itu Penyearah Setengah Gelombang?", "id": "Menggunakan Satu Dioda." },
    { "en": "Apa Itu Penyearah Gelombang Penuh?", "id": "Menggunakan Empat Dioda (Jembatan)." },
    { "en": "Apa Keuntungannya?", "id": "Lebih Efisien Dan 'Ripple' Lebih Kecil." },
    { "en": "Apa Itu 'Ripple'?", "id": "Sisa Variasi AC Pada Output DC." },
    { "en": "Komponen Apa Untuk Menghaluskan 'Ripple'?", "id": "Kapasitor Filter." },
    { "en": "Kapasitor Lebih Besar, 'Ripple' Bagaimana?", "id": "Semakin Kecil." },
    { "en": "Apa Itu Regulator Tegangan?", "id": "Menjaga Tegangan Output Tetap Konstan." },
    { "en": "Apa Itu Regulator Linear?", "id": "Bekerja Seperti Resistor Variabel." },
    { "en": "Contoh IC nya?", "id": "LM7805 Untuk Tegangan +5V." },
    { "en": "Apa Kerugian Regulator Linear?", "id": "Tidak Efisien, Membuang Panas." },
    { "en": "Apa Itu 'Dropout Voltage'?", "id": "Beda Minimum Antara Vin Dan Vout." },
    { "en": "Apa Itu Regulator LDO?", "id": "Low-Dropout, Bekerja Dengan Beda Tegangan Kecil." },
    { "en": "Apa Itu Catu Daya Switching (SMPS)?", "id": "Catu Daya Yang Sangat Efisien." },
    { "en": "Bagaimana Prinsip Kerjanya?", "id": "Menggunakan Saklar Elektronik Berkecepatan Tinggi." },
    { "en": "Apa Kerugian SMPS?", "id": "Menghasilkan Derau Elektromagnetik (EMI)." },
    { "en": "Apa Itu Konverter 'Buck'?", "id": "SMPS Untuk Menurunkan Tegangan DC." },
    { "en": "Apa Itu Konverter 'Boost'?", "id": "SMPS Untuk Menaikkan Tegangan DC." },
    { "en": "Apa Itu Konverter 'Buck-Boost'?", "id": "Bisa Menaikkan Atau Menurunkan Tegangan DC." },
    { "en": "Komponen Kunci Dalam SMPS?", "id": "Saklar (MOSFET), Induktor, Dioda, Kapasitor." },
    { "en": "Apa Itu Resistor?", "id": "Menghambat Aliran Arus Listrik." },
    { "en": "Apa Satuan Resistansi?", "id": "Ohm (Ω)." },
    { "en": "Apa Itu Kode Warna Resistor?", "id": "Cincin Warna Untuk Menandai Nilai Resistansi." },
    { "en": "Apa Itu Toleransi Resistor?", "id": "Rentang Penyimpangan Nilai Yang Diizinkan." },
    { "en": "Apa Itu Peringkat Daya Resistor?", "id": "Daya Maksimum Yang Bisa Didisipasi." },
    { "en": "Dinyatakan Dalam Satuan Apa?", "id": "Watt (W)." },
    { "en": "Apa Yang Terjadi Jika Daya Terlampaui?", "id": "Resistor Akan Terbakar." },
    { "en": "Apa Itu Potensiometer?", "id": "Resistor Yang Nilainya Bisa Diatur." },
    { "en": "Memiliki Berapa Terminal?", "id": "Tiga Terminal." },
    { "en": "Digunakan Sebagai Apa?", "id": "Pembagi Tegangan Variabel (Kontrol Volume)." },
    { "en": "Apa Itu Termistor?", "id": "Resistansinya Berubah Dengan Suhu." },
    { "en": "Apa Itu LDR (Light Dependent Resistor)?", "id": "Resistansinya Berubah Dengan Intensitas Cahaya." },
    { "en": "Apa Itu Varistor?", "id": "Resistansinya Berubah Dengan Tegangan." },
    { "en": "Digunakan Untuk Apa?", "id": "Proteksi Terhadap Lonjakan Tegangan." },
    { "en": "Apa Itu Kapasitor?", "id": "Menyimpan Energi Dalam Medan Listrik." },
    { "en": "Apa Satuan Kapasitansi?", "id": "Farad (F)." },
    { "en": "Terdiri Dari Apa?", "id": "Dua Pelat Konduktor Dipisahkan Dielektrik." },
    { "en": "Apa Itu Dielektrik?", "id": "Bahan Isolator." },
    { "en": "Kapasitor Memblokir Arus Apa?", "id": "Arus DC." },
    { "en": "Kapasitor Melewatkan Arus Apa?", "id": "Arus AC." },
    { "en": "Jenis-jenis Kapasitor?", "id": "Keramik, Elektrolit, Film, Tantalum." },
    { "en": "Kapasitor Mana Yang Terpolarisasi?", "id": "Elektrolit Dan Tantalum." },
    { "en": "Apa Artinya Terpolarisasi?", "id": "Memiliki Kaki Positif Dan Negatif." },
    { "en": "Apa Yang Terjadi Jika Dipasang Terbalik?", "id": "Bisa Meledak." },
    { "en": "Kapasitor Mana Yang Punya Kapasitansi Besar?", "id": "Kapasitor Elektrolit." },
    { "en": "Apa Itu Kapasitor Variabel?", "id": "Kapasitansi Bisa Diatur." },
    { "en": "Digunakan Di Mana?", "id": "Rangkaian Penala Radio." },
    { "en": "Apa Itu Induktor?", "id": "Menyimpan Energi Dalam Medan Magnet." },
    { "en": "Disebut Juga Apa?", "id": "Kumparan (Coil) Atau Choke." },
    { "en": "Apa Satuan Induktansi?", "id": "Henry (H)." },
    { "en": "Induktor Melawan Apa?", "id": "Perubahan Arus Yang Melewatinya." },
    { "en": "Apa Itu Inti Induktor?", "id": "Bahan Di Dalam Kumparan." },
    { "en": "Apa Fungsi Inti?", "id": "Meningkatkan Nilai Induktansi." },
    { "en": "Jenis Inti Yang Umum?", "id": "Udara, Besi, Ferit." },
    { "en": "Kapan Inti Udara Digunakan?", "id": "Frekuensi Sangat Tinggi." },
    { "en": "Apa Itu Transformator?", "id": "Dua Atau Lebih Induktor Yang Terkopel." },
    { "en": "Apa Itu Sekring (Fuse)?", "id": "Komponen Pengaman Sekali Pakai." },
    { "en": "Melindungi Dari Apa?", "id": "Arus Berlebih." },
    { "en": "Apa Itu 'Circuit Breaker'?", "id": "Sekring Yang Bisa Direset." },
    { "en": "Apa Itu Relay?", "id": "Saklar Yang Dioperasikan Secara Elektromagnetik." },
    { "en": "Terdiri Dari Apa?", "id": "Kumparan (Elektromagnet) Dan Kontak Saklar." },
    { "en": "Apa Keuntungannya?", "id": "Mengisolasi Sirkuit Kontrol Dari Beban." },
    { "en": "Apa Itu Saklar?", "id": "Membuka Atau Menutup Rangkaian." },
    { "en": "Apa Itu SPST?", "id": "Single Pole, Single Throw." },
    { "en": "Apa Itu SPDT?", "id": "Single Pole, Double Throw." },
    { "en": "Apa Itu Tombol Tekan (Push Button)?", "id": "Saklar Sesaat." },
    { "en": "Dua Jenisnya?", "id": "Normally Open (NO) Dan Normally Closed (NC)." },
    { "en": "Apa Itu Baterai?", "id": "Sumber Energi Listrik DC Portabel." },
    { "en": "Bagaimana Cara Kerja Baterai?", "id": "Mengubah Energi Kimia Menjadi Listrik." },
    { "en": "Apa Beda Baterai Primer Dan Sekunder?", "id": "Primer Sekali Pakai, Sekunder Bisa Diisi Ulang." },
    { "en": "Apa Itu Sel Surya?", "id": "Mengubah Energi Cahaya Menjadi Listrik." },
    { "en": "Apa Itu Motor?", "id": "Mengubah Energi Listrik Menjadi Gerak." },
    { "en": "Apa Itu Generator?", "id": "Mengubah Energi Gerak Menjadi Listrik." },
    { "en": "Apa Itu Speaker?", "id": "Mengubah Sinyal Listrik Menjadi Suara." },
    { "en": "Apa Itu Mikrofon?", "id": "Mengubah Suara Menjadi Sinyal Listrik." },
    { "en": "Apa Itu Antena?", "id": "Mengubah Gelombang Elektromagnetik Menjadi Sinyal Listrik." },
    { "en": "Dan Sebaliknya?", "id": "Ya." },
    { "en": "Apa Itu Kristal Kuarsa?", "id": "Komponen Untuk Menghasilkan Frekuensi Sangat Stabil." },
    { "en": "Bekerja Berdasarkan Efek Apa?", "id": "Efek Piezoelektrik." },
    { "en": "Digunakan Dalam Rangkaian Apa?", "id": "Osilator." },
    { "en": "Apa Itu Kabel?", "id": "Konduktor Untuk Menghubungkan Komponen." },
    { "en": "Bahan Konduktor Yang Umum?", "id": "Tembaga." },
    { "en": "Bahan Isolator Yang Umum?", "id": "Plastik (PVC)." },
    { "en": "Apa Itu 'Printed Circuit Board' (PCB)?", "id": "Papan Tempat Komponen Dirakit." },
    { "en": "Jalur Di PCB Terbuat Dari Apa?", "id": "Tembaga." },
    { "en": "Apa Itu 'Breadboard'?", "id": "Papan Untuk Merakit Prototipe Sementara." },
    { "en": "Apa Itu Transduser?", "id": "Mengubah Satu Bentuk Energi Ke Bentuk Lain." },
    { "en": "Apa Itu Sensor?", "id": "Jenis Transduser Yang Mendeteksi Besaran Fisik." },
    { "en": "Output Sensor Biasanya Berupa Sinyal Apa?", "id": "Sinyal Listrik." },
    { "en": "Apa Itu Aktuator?", "id": "Jenis Transduser Yang Menghasilkan Gerakan." },
    { "en": "Contoh Aktuator?", "id": "Motor, Solenoid, Relay." },
    { "en": "Sensor Dibagi Menjadi Dua Kategori Apa?", "id": "Analog Dan Digital." },
    { "en": "Apa Output Sensor Analog?", "id": "Sinyal Kontinu (Tegangan Atau Arus)." },
    { "en": "Apa Output Sensor Digital?", "id": "Sinyal Diskrit (Tinggi/Rendah Atau Data Biner)." },
    { "en": "Apa Itu Sensor Suhu?", "id": "Mengukur Panas Atau Dingin." },
    { "en": "Contoh Sensor Suhu?", "id": "Termistor, Termokopel, RTD, IC Suhu." },
    { "en": "Bagaimana Termistor Bekerja?", "id": "Resistansinya Berubah Secara Signifikan Dengan Suhu." },
    { "en": "Apa Itu Termistor NTC?", "id": "Negative Temperature Coefficient (Resistansi Turun)." },
    { "en": "Apa Itu Termistor PTC?", "id": "Positive Temperature Coefficient (Resistansi Naik)." },
    { "en": "Bagaimana Termokopel Bekerja?", "id": "Menghasilkan Tegangan Kecil Akibat Efek Seebeck." },
    { "en": "Apa Itu Sensor Cahaya?", "id": "Mendeteksi Keberadaan Atau Intensitas Cahaya." },
    { "en": "Contoh Sensor Cahaya?", "id": "LDR, Fotodioda, Fototransistor." },
    { "en": "Bagaimana LDR Bekerja?", "id": "Resistansinya Berkurang Saat Cahaya Terang." },
    { "en": "Bagaimana Fotodioda Bekerja?", "id": "Menghasilkan Arus Saat Terkena Cahaya." },
    { "en": "Apa Itu Sensor Jarak?", "id": "Mengukur Jarak Ke Sebuah Objek." },
    { "en": "Jenis Sensor Jarak?", "id": "Ultrasonik, Inframerah, Laser." },
    { "en": "Bagaimana Sensor Ultrasonik Bekerja?", "id": "Mengukur Waktu Tempuh Pantulan Gelombang Suara." },
    { "en": "Bagaimana Sensor Jarak Inframerah Bekerja?", "id": "Mengukur Intensitas Pantulan Cahaya Inframerah." },
    { "en": "Apa Itu Akselerometer?", "id": "Mengukur Percepatan Atau Getaran." },
    { "en": "Di Mana Akselerometer Digunakan?", "id": "Ponsel (Rotasi Layar), Airbag Mobil." },
    { "en": "Apa Itu Giroskop?", "id": "Mengukur Kecepatan Sudut Atau Orientasi." },
    { "en": "Di Mana Giroskop Digunakan?", "id": "Navigasi, Stabilisasi Gambar Kamera." },
    { "en": "Apa Itu IMU?", "id": "Inertial Measurement Unit." },
    { "en": "IMU Adalah Gabungan Sensor Apa?", "id": "Akselerometer Dan Giroskop (Seringkali Magnetometer)." },
    { "en": "Apa Itu Sensor Efek Hall?", "id": "Mendeteksi Keberadaan Medan Magnet." },
    { "en": "Digunakan Untuk Apa?", "id": "Mendeteksi Posisi, Kecepatan, Arus." },
    { "en": "Apa Itu Sensor Tekanan?", "id": "Mengukur Tekanan Fluida (Cairan Atau Gas)." },
    { "en": "Prinsip Kerjanya?", "id": "Mengukur Defleksi Membran." },
    { "en": "Apa Itu 'Strain Gauge'?", "id": "Sensor Untuk Mengukur Regangan Mekanis." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Resistansinya Berubah Saat Bentuknya Berubah." },
    { "en": "Apa Itu 'Load Cell'?", "id": "Sensor Berat, Menggunakan 'Strain Gauge'." },
    { "en": "Apa Itu Mikrofon?", "id": "Sensor Yang Mengubah Gelombang Suara." },
    { "en": "Diubah Menjadi Apa?", "id": "Menjadi Sinyal Listrik." },
    { "en": "Jenis Mikrofon Yang Umum?", "id": "Kondenser, Dinamis." },
    { "en": "Apa Itu Sensor Gas?", "id": "Mendeteksi Keberadaan Gas Tertentu." },
    { "en": "Contohnya?", "id": "Sensor Asap, Sensor Karbon Monoksida." },
    { "en": "Apa Itu Sensor Kelembaban?", "id": "Mengukur Kandungan Uap Air Di Udara." },
    { "en": "Disebut Juga Apa?", "id": "Higrometer." },
    { "en": "Apa Itu Sensor pH?", "id": "Mengukur Tingkat Keasaman Atau Basa." },
    { "en": "Apa Itu GPS?", "id": "Global Positioning System." },
    { "en": "Berfungsi Sebagai Sensor Apa?", "id": "Sensor Posisi Geografis." },
    { "en": "Apa Itu 'Reed Switch'?", "id": "Saklar Yang Diaktifkan Oleh Magnet." },
    { "en": "Digunakan Di Mana?", "id": "Alarm Pintu Dan Jendela." },
    { "en": "Apa Itu Sensor PIR?", "id": "Passive Infrared Sensor." },
    { "en": "Untuk Apa Sensor PIR?", "id": "Mendeteksi Gerakan Berdasarkan Panas Tubuh." },
    { "en": "Mengapa Disebut Pasif?", "id": "Karena Hanya Menerima Radiasi Inframerah." },
    { "en": "Apa Itu 'Rotary Encoder'?", "id": "Sensor Untuk Mengukur Posisi Sudut." },
    { "en": "Memberikan Output Berupa Apa?", "id": "Pulsa Digital." },
    { "en": "Apa Beda Dengan Potensiometer?", "id": "Bisa Berputar Terus Menerus." },
    { "en": "Apa Itu Sensor Kapasitif?", "id": "Mendeteksi Perubahan Kapasitansi." },
    { "en": "Digunakan Untuk Apa?", "id": "Sensor Sentuh, Mengukur Level Cairan." },
    { "en": "Apa Itu Sensor Induktif?", "id": "Mendeteksi Objek Logam." },
    { "en": "Bagaimana Cara Kerjanya?", "id": "Objek Logam Mengganggu Medan Magnetnya." },
    { "en": "Apa Itu 'Flow Sensor'?", "id": "Sensor Untuk Mengukur Laju Aliran Fluida." },
    { "en": "Apa Itu 'Signal Conditioning'?", "id": "Memproses Sinyal Sensor Agar Siap Digunakan." },
    { "en": "Meliputi Proses Apa Saja?", "id": "Penguatan, Penyaringan, Dan Linearisasi." },
    { "en": "Mengapa Perlu Penguatan?", "id": "Karena Output Sensor Seringkali Sangat Lemah." },
    { "en": "Mengapa Perlu Penyaringan?", "id": "Untuk Menghilangkan Derau (Noise)." },
    { "en": "Apa Itu Resolusi Sensor?", "id": "Perubahan Terkecil Yang Bisa Diukur." },
    { "en": "Apa Itu Akurasi Sensor?", "id": "Seberapa Dekat Pengukuran Dengan Nilai Sebenarnya." },
    { "en": "Apa Itu Presisi Sensor?", "id": "Seberapa Konsisten Pengukuran Yang Berulang." },
    { "en": "Apa Itu Waktu Respon?", "id": "Seberapa Cepat Sensor Merespon Perubahan." },
    { "en": "Apa Itu Kalibrasi?", "id": "Menyesuaikan Sensor Agar Sesuai Dengan Standar." },
    { "en": "Mengapa Sensor Perlu Dikalibrasi?", "id": "Untuk Memastikan Akurasi Pengukuran." },
    { "en": "Apa Itu 'Drift'?", "id": "Pergeseran Lambat Pembacaan Sensor Seiring Waktu." },
    { "en": "Apa Itu Histeresis Sensor?", "id": "Pembacaan Berbeda Tergantung Arah Perubahan." },
    { "en": "Apa Itu Antarmuka Sensor?", "id": "Cara Sensor Berkomunikasi Dengan Mikrokontroler." },
    { "en": "Antarmuka Digital Yang Umum?", "id": "I2C, SPI, UART." },
    { "en": "Apa Itu I2C?", "id": "Bus Komunikasi Dua Kawat." },
    { "en": "Apa Itu SPI?", "id": "Bus Komunikasi Tiga Atau Empat Kawat." },
    { "en": "Mana Yang Lebih Cepat?", "id": "SPI Umumnya Lebih Cepat Dari I2C." },
    { "en": "Apa Itu Sensor MEMS?", "id": "Micro-Electro-Mechanical Systems." },
    { "en": "Artinya?", "id": "Sensor Miniatur Yang Dibuat Di Atas Chip." },
    { "en": "Contoh Sensor MEMS?", "id": "Akselerometer Dan Giroskop Di Ponsel." },
    { "en": "Apa Itu 'Sensor Fusion'?", "id": "Menggabungkan Data Dari Beberapa Sensor." },
    { "en": "Tujuannya?", "id": "Untuk Mendapatkan Hasil Yang Lebih Akurat." },
    { "en": "Contoh 'Sensor Fusion'?", "id": "Menggabungkan IMU Dan GPS Untuk Navigasi." },
    { "en": "Apa Itu ADC?", "id": "Analog-to-Digital Converter." },
    { "en": "Fungsinya?", "id": "Mengubah Sinyal Sensor Analog Menjadi Digital." },
    { "en": "Apa Itu DAC?", "id": "Digital-to-Analog Converter." },
    { "en": "Fungsinya?", "id": "Mengubah Sinyal Digital Menjadi Analog." },
    { "en": "Apa Itu Op-Amp?", "id": "Penguat Operasional." },
    { "en": "Fungsi Dasarnya?", "id": "Penguat Diferensial Berpenguatan Sangat Tinggi." },
    { "en": "Memiliki Berapa Input?", "id": "Dua Input (Pembalik Dan Non-pembalik)." },
    { "en": "Input Pembalik Ditandai Apa?", "id": "Tanda Minus (-)." },
    { "en": "Input Non-pembalik Ditandai Apa?", "id": "Tanda Plus (+)." },
    { "en": "Op-Amp Memerlukan Catu Daya?", "id": "Ya, Biasanya Catu Daya Ganda (+V Dan -V)." },
    { "en": "Apa Ciri Op-Amp Ideal?", "id": "Penguatan Loop Terbuka Tak Hingga." },
    { "en": "Ciri Ideal Lainnya?", "id": "Impedansi Input Tak Hingga." },
    { "en": "Dan Juga?", "id": "Impedansi Output Nol." },
    { "en": "Dan Lebar Pitanya?", "id": "Lebar Pita Tak Hingga." },
    { "en": "Apa Itu Penguatan Loop Terbuka?", "id": "Penguatan Op-Amp Tanpa Jaringan Umpan Balik." },
    { "en": "Nilainya Sangat Besar?", "id": "Ya, Ratusan Ribu Kali." },
    { "en": "Apa Itu Umpan Balik Negatif?", "id": "Menghubungkan Sebagian Output Ke Input Pembalik." },
    { "en": "Mengapa Umpan Balik Negatif Penting?", "id": "Untuk Mengontrol Penguatan Dan Menstabilkan Rangkaian." },
    { "en": "Dua Aturan Emas Analisis Op-Amp?", "id": "Tidak Ada Arus Masuk Ke Input." },
    { "en": "Aturan Emas Kedua?", "id": "Perbedaan Tegangan Antar Input Adalah Nol." },
    { "en": "Aturan Kedua Berlaku Kapan?", "id": "Hanya Saat Umpan Balik Negatif Digunakan." },
    { "en": "Apa Itu Penguat Pembalik (Inverting Amplifier)?", "id": "Outputnya Berlawanan Fasa 180 Derajat." },
    { "en": "Penguatannya Ditentukan Oleh Apa?", "id": "Rasio Resistor Umpan Balik Dan Input." },
    { "en": "Rumusnya?", "id": "G = -Rf / Rin." },
    { "en": "Apa Itu 'Virtual Ground'?", "id": "Simpul Yang Tegangannya Nol Tapi Tidak Terhubung Ground." },
    { "en": "Di Mana 'Virtual Ground' Ditemukan?", "id": "Pada Input Pembalik Penguat Pembalik." },
    { "en": "Apa Itu Penguat Non-Pembalik?", "id": "Outputnya Sefasa Dengan Input." },
    { "en": "Rumus Penguatannya?", "id": "G = 1 + (Rf / Rin)." },
    { "en": "Apa Itu Pengikut Tegangan (Voltage Follower)?", "id": "Rangkaian Op-Amp Dengan Penguatan Satu." },
    { "en": "Bagaimana Konfigurasinya?", "id": "Hubungkan Output Langsung Ke Input Pembalik." },
    { "en": "Apa Fungsinya?", "id": "Sebagai Penyangga (Buffer) Impedansi." },
    { "en": "Apa Itu Penyangga Impedansi?", "id": "Mengisolasi Sumber Sinyal Dari Beban." },
    { "en": "Memiliki Impedansi Input Tinggi Dan Output Rendah?", "id": "Ya, Benar." },
    { "en": "Apa Itu Penguat Penjumlah (Summing Amplifier)?", "id": "Outputnya Adalah Jumlah Tertimbang Dari Beberapa Input." },
    { "en": "Apa Itu Penguat Diferensial?", "id": "Menguatkan Selisih Antara Dua Sinyal Input." },
    { "en": "Apa Itu CMRR?", "id": "Common-Mode Rejection Ratio." },
    { "en": "CMRR Mengukur Apa?", "id": "Kemampuan Menolak Sinyal Yang Sama Di Kedua Input." },
    { "en": "CMRR Tinggi Itu Baik?", "id": "Sangat Baik." },
    { "en": "Apa Itu Integrator?", "id": "Rangkaian Yang Outputnya Adalah Integral Input." },
    { "en": "Bagaimana Membuatnya Dengan Op-Amp?", "id": "Ganti Resistor Umpan Balik Dengan Kapasitor." },
    { "en": "Apa Itu Diferensiator?", "id": "Rangkaian Yang Outputnya Adalah Turunan Input." },
    { "en": "Bagaimana Membuatnya Dengan Op-Amp?", "id": "Ganti Resistor Input Dengan Kapasitor." },
    { "en": "Masalah Praktis Diferensiator?", "id": "Tidak Stabil Dan Menguatkan Derau Frekuensi Tinggi." },
    { "en": "Apa Itu Komparator?", "id": "Membandingkan Dua Tegangan." },
    { "en": "Outputnya Berupa Apa?", "id": "Tinggi Atau Rendah (Tegangan Saturasi)." },
    { "en": "Apakah Komparator Menggunakan Umpan Balik Negatif?", "id": "Tidak, Bekerja Dalam Loop Terbuka." },
    { "en": "Apa Itu Pemicu Schmitt?", "id": "Komparator Dengan Histeresis." },
    { "en": "Apa Itu Histeresis?", "id": "Memiliki Dua Level Tegangan Ambang Berbeda." },
    { "en": "Fungsinya?", "id": "Memberikan Kekebalan Terhadap Derau." },
    { "en": "Menggunakan Umpan Balik Apa?", "id": "Umpan Balik Positif." },
    { "en": "Apa Itu Filter Aktif?", "id": "Filter Yang Menggunakan Op-Amp." },
    { "en": "Apa Keuntungannya Dibanding Filter Pasif?", "id": "Bisa Memberi Penguatan Dan Mudah Disetel." },
    { "en": "Contoh Topologi Filter Aktif?", "id": "Sallen-Key." },
    { "en": "Apa Itu Osilator Jembatan Wien?", "id": "Osilator Penghasil Gelombang Sinus Menggunakan Op-Amp." },
    { "en": "Apa Itu 'Slew Rate'?", "id": "Laju Perubahan Maksimum Tegangan Output." },
    { "en": "Apa Akibatnya Jika Terlampaui?", "id": "Bentuk Gelombang Output Akan Terdistorsi." },
    { "en": "Apa Itu Tegangan Ofset Input?", "id": "Ketidaksempurnaan Yang Menyebabkan Output Tidak Nol." },
    { "en": "Apa Itu Arus Bias Input?", "id": "Arus DC Kecil Yang Dibutuhkan Oleh Input." },
    { "en": "Op-Amp Dengan Input FET Punya Arus Bias Bagaimana?", "id": "Sangat Kecil." },
    { "en": "Apa Itu 'Gain-Bandwidth Product'?", "id": "Hasil Kali Penguatan Dan Lebar Pita." },
    { "en": "Untuk Op-Amp Tertentu, Nilainya Konstan?", "id": "Ya, Hampir Konstan." },
    { "en": "Apa Itu Tegangan Saturasi?", "id": "Tegangan Output Maksimum Dan Minimum." },
    { "en": "Dibatasi Oleh Apa?", "id": "Tegangan Catu Daya." },
    { "en": "Apa Itu Op-Amp 'Rail-to-Rail'?", "id": "Outputnya Bisa Mencapai Sangat Dekat Catu Daya." },
    { "en": "Apa Itu Penguat Instrumentasi?", "id": "Penguat Diferensial Presisi Tinggi." },
    { "en": "Ciri Khasnya?", "id": "Impedansi Input Sangat Tinggi, CMRR Sangat Tinggi." },
    { "en": "Dibangun Dari Berapa Op-Amp?", "id": "Biasanya Tiga Op-Amp." },
    { "en": "Apa Itu Penyearah Presisi?", "id": "Menyearahkan Sinyal Sangat Kecil Menggunakan Op-Amp." },
    { "en": "Mengatasi Masalah Apa?", "id": "Mengatasi Jatuh Tegangan 0.7V Pada Dioda." },
    { "en": "Disebut Juga Apa?", "id": "Superdioda." },
    { "en": "Apa Itu Konverter Arus-ke-Tegangan?", "id": "Mengubah Input Arus Menjadi Output Tegangan." },
    { "en": "Nama Lainnya?", "id": "Penguat Transimpedansi." },
    { "en": "Di Mana Ini Digunakan?", "id": "Dengan Fotodioda." },
    { "en": "Apa Itu 'Logarithmic Amplifier'?", "id": "Outputnya Adalah Logaritma Dari Input." },
    { "en": "Menggunakan Komponen Apa Di Umpan Balik?", "id": "Dioda Atau Transistor." },
    { "en": "Apa Itu 'Peak Detector'?", "id": "Menyimpan Nilai Tegangan Puncak." },
    { "en": "Bagaimana Membuatnya?", "id": "Menggunakan Op-Amp, Dioda, Dan Kapasitor." },
    { "en": "Apa Itu Catu Daya Ganda?", "id": "Menyediakan Tegangan Positif, Negatif, Dan Ground." },
    { "en": "Bisakah Op-Amp Bekerja Dengan Catu Daya Tunggal?", "id": "Ya, Dengan Pembiasan Yang Tepat." },
    { "en": "Apa Itu 'Ground Semu' (Virtual Ground)?", "id": "Titik Referensi Buatan, Biasanya Setengah Vcc." },
    { "en": "Op-Amp Populer Serbaguna?", "id": "LM741." },
    { "en": "Op-Amp Populer Untuk Catu Daya Tunggal?", "id": "LM358 (Dual) Atau LM324 (Quad)." },
    { "en": "Apa Itu Op-Amp Presisi?", "id": "Op-Amp Dengan Ofset Dan Derau Sangat Rendah." },
    { "en": "Apa Itu Op-Amp Kecepatan Tinggi?", "id": "Op-Amp Dengan 'Slew Rate' Dan Lebar Pita Besar." },
    { "en": "Apa Itu 'Power Op-Amp'?", "id": "Op-Amp Yang Bisa Memberi Arus Output Besar." },
    { "en": "Apa Simbol Op-Amp?", "id": "Segitiga." },
    { "en": "Apakah Op-Amp Membutuhkan Banyak Komponen Eksternal?", "id": "Tidak, Itu Salah Satu Keunggulannya." },
    { "en": "Penguatan Loop Tertutup Ditentukan Oleh Komponen Apa?", "id": "Komponen Eksternal (Biasanya Resistor)." },
    { "en": "Bukan Oleh Op-Amp Itu Sendiri?", "id": "Bukan, Selama Penguatan Loop Terbuka Besar." },
    { "en": "Apa Itu 'Unity Gain Bandwidth'?", "id": "Frekuensi Di Mana Penguatan Op-Amp Menjadi Satu." },
    { "en": "Sama Dengan 'Gain-Bandwidth Product'?", "id": "Ya, Benar." },
    { "en": "Apa Itu 'Phase Margin'?", "id": "Ukuran Stabilitas Rangkaian Umpan Balik." },
    { "en": "'Phase Margin' Yang Baik Mencegah Apa?", "id": "Osilasi Dan 'Ringing'." },
    { "en": "Apa Itu Kompensasi Frekuensi?", "id": "Menyesuaikan Respon Untuk Memastikan Stabilitas." },
    { "en": "Op-Amp 741 Terkompensasi Secara Internal?", "id": "Ya, Sehingga Mudah Digunakan." },
    { "en": "Apa Itu 'Active Filter'?", "id": "Filter Yang Menggunakan Op-Amp Atau Transistor." },
    { "en": "Apa Keunggulannya Dibanding Filter Pasif?", "id": "Bisa Memberi Penguatan, Tidak Perlu Induktor." },
    { "en": "Apa Itu Topologi Sallen-Key?", "id": "Topologi Populer Untuk Filter Aktif Orde Dua." },
    { "en": "Apa Itu Osilator?", "id": "Rangkaian Penghasil Gelombang Periodik Tanpa Input." },
    { "en": "Apa Kriteria Osilasi Barkhausen?", "id": "Penguatan Loop Satu, Total Pergeseran Fasa Nol." },
    { "en": "Osilator Apa Yang Menghasilkan Gelombang Sinus?", "id": "Osilator Jembatan Wien, Colpitts, Hartley." },
    { "en": "Osilator Apa Yang Menghasilkan Gelombang Kotak?", "id": "Multivibrator Astabil." },
    { "en": "Bagaimana Membuat Generator Gelombang Segitiga?", "id": "Mengintegrasikan Output Generator Gelombang Kotak." },
    { "en": "Apa Itu 'Window Comparator'?", "id": "Mendeteksi Jika Sinyal Berada Dalam Rentang Tegangan." },
    { "en": "Dibuat Dari Berapa Komparator?", "id": "Dua Komparator Dan Gerbang Logika." },
    { "en": "Apa Itu 'Sample-and-Hold Circuit'?", "id": "Mencuplik Sinyal Analog Dan Menahannya Tetap." },
    { "en": "Di Mana Ini Digunakan?", "id": "Di Depan Analog-to-Digital Converter (ADC)." },
    { "en": "Apa Itu 'Precision Rectifier'?", "id": "Menyearahkan Sinyal AC Kecil Secara Akurat." },
    { "en": "Menggunakan Apa Untuk Mengatasi Jatuh Tegangan Dioda?", "id": "Op-Amp Dalam Loop Umpan Balik." },
    { "en": "Apa Itu 'Peak Detector'?", "id": "Sirkuit Yang Menangkap Dan Menahan Nilai Puncak." },
    { "en": "Apa Itu 'Clamping Circuit'?", "id": "Menggeser Level DC Sinyal AC." },
    { "en": "Apa Itu 'Clipping Circuit'?", "id": "Memotong Bagian Sinyal Di Atas Atau Bawah Level." },
    { "en": "Dioda Zener Bisa Digunakan Sebagai 'Clipper'?", "id": "Ya, Untuk Membatasi Tegangan." },
    { "en": "Apa Itu 'Voltage-to-Frequency Converter' (VFC)?", "id": "Output Frekuensi Sebanding Dengan Input Tegangan." },
    { "en": "Apa Itu 'Frequency-to-Voltage Converter' (FVC)?", "id": "Output Tegangan Sebanding Dengan Input Frekuensi." },
    { "en": "Apa Itu 'Phase-Locked Loop' (PLL)?", "id": "Sistem Umpan Balik Untuk Sinkronisasi Fasa." },
    { "en": "Komponen Utamanya?", "id": "Phase Detector, Low-Pass Filter, VCO." },
    { "en": "Aplikasi PLL?", "id": "Sintesis Frekuensi, Demodulasi FM." },
    { "en": "Apa Itu 'Audio Mixer'?", "id": "Menggabungkan Beberapa Sinyal Audio Menjadi Satu." },
    { "en": "Rangkaian Dasarnya Menggunakan Apa?", "id": "Penguat Penjumlah Op-Amp." },
    { "en": "Apa Itu 'Equalizer' Grafis?", "id": "Mengatur Penguatan Pada Pita-pita Frekuensi Berbeda." },
    { "en": "Dibangun Dari Rangkaian Apa?", "id": "Sekumpulan Filter Lolos-Pita (Band-pass Filter)." },
    { "en": "Apa Itu 'Audio Power Amplifier'?", "id": "Penguat Untuk Mengerakkan Speaker." },
    { "en": "Membutuhkan Apa?", "id": "Kemampuan Memberi Arus Dan Daya Besar." },
    { "en": "Apa Itu 'Pre-amplifier'?", "id": "Penguat Awal Untuk Sinyal Sangat Lemah." },
    { "en": "Contoh Sinyal Lemah?", "id": "Sinyal Dari Mikrofon Atau Pickup Gitar." },
    { "en": "Apa Ciri 'Pre-amplifier' Yang Baik?", "id": "Memiliki Derau (Noise) Sangat Rendah." },
    { "en": "Apa Itu Pengatur Nada (Tone Control)?", "id": "Mengatur Bass Dan Treble." },
    { "en": "Sirkuit Dasarnya Adalah Apa?", "id": "Filter Lolos-Rendah Dan Lolos-Tinggi Variabel." },
    { "en": "Apa Itu 'Crossover Network'?", "id": "Memisahkan Frekuensi Untuk Speaker Multi-way." },
    { "en": "Apa Itu 'Digital-to-Analog Converter' (DAC)?", "id": "Mengubah Data Digital Menjadi Tegangan Analog." },
    { "en": "Apa Itu DAC R-2R Ladder?", "id": "Tipe DAC Populer Menggunakan Jaringan Resistor." },
    { "en": "Apa Itu 'Analog-to-Digital Converter' (ADC)?", "id": "Mengubah Tegangan Analog Menjadi Data Digital." },
    { "en": "Tipe ADC Yang Paling Cepat?", "id": "Flash ADC." },
    { "en": "Tipe ADC Yang Paling Umum?", "id": "Successive Approximation Register (SAR) ADC." },
    { "en": "Apa Itu 'Howland Current Source'?", "id": "Sirkuit Op-Amp Untuk Menghasilkan Arus Konstan." },
    { "en": "Apa Itu 'Gyrator'?", "id": "Sirkuit Op-Amp Yang Mensimulasikan Induktor." },
    { "en": "Mengapa Perlu Mensimulasikan Induktor?", "id": "Induktor Fisik Besar, Mahal, Dan Tidak Ideal." },
    { "en": "Apa Itu 'Negative Impedance Converter'?", "id": "Sirkuit Yang Menghasilkan Resistansi Negatif." },
    { "en": "Apa Itu 'Wheatstone Bridge'?", "id": "Sirkuit Untuk Mengukur Perubahan Resistansi Kecil." },
    { "en": "Digunakan Dengan Sensor Apa?", "id": "'Strain Gauge' Dan RTD." },
    { "en": "Output Jembatan Diperkuat Oleh Apa?", "id": "Penguat Instrumentasi." },
    { "en": "Apa Itu 'Charge Amplifier'?", "id": "Penguat Untuk Sensor Piezoelektrik." },
    { "en": "Apa Itu 'Transimpedance Amplifier'?", "id": "Nama Lain Untuk Konverter Arus-ke-Tegangan." },
    { "en": "Apa Itu 'Lock-In Amplifier'?", "id": "Alat Untuk Mengukur Sinyal Sangat Kecil." },
    { "en": "Bagaimana Caranya?", "id": "Dengan Mendeteksi Sinyal Pada Frekuensi Referensi." },
    { "en": "Sangat Efektif Menolak Derau?", "id": "Ya, Sangat Efektif." },
    { "en": "Apa Itu 'Class-D Amplifier'?", "id": "Penguat Audio Switching Efisiensi Tinggi." },
    { "en": "Menggunakan Teknik Modulasi Apa?", "id": "Pulse Width Modulation (PWM)." },
    { "en": "Outputnya Perlu Filter?", "id": "Ya, Filter Lolos-Rendah Untuk Menghilangkan Frekuensi Switching." },
    { "en": "Apa Itu 'Linear Power Supply'?", "id": "Catu Daya Berbasis Trafo Dan Regulator Linear." },
    { "en": "Apa Keunggulannya?", "id": "Derau Sangat Rendah." },
    { "en": "Apa Kerugiannya?", "id": "Berat, Besar, Dan Tidak Efisien." },
    { "en": "Apa Itu 'Switching Power Supply'?", "id": "Catu Daya Berbasis Konverter Switching." },
    { "en": "Apa Keunggulannya?", "id": "Ringan, Kecil, Dan Sangat Efisien." },
    { "en": "Apa Kerugiannya?", "id": "Menghasilkan Derau Elektromagnetik." },
    { "en": "Catu Daya Komputer Adalah Jenis Apa?", "id": "Switching Power Supply." },
    { "en": "Pengisi Daya Ponsel Adalah Jenis Apa?", "id": "Switching Power Supply." },
    { "en": "Apa Itu 'Constant Current Source'?", "id": "Sumber Yang Memberikan Arus Konstan." },
    { "en": "Digunakan Untuk Apa?", "id": "Mengerakkan LED, Mengisi Baterai." },
    { "en": "Apa Itu 'Constant Voltage Source'?", "id": "Sumber Yang Memberikan Tegangan Konstan." },
    { "en": "Contohnya?", "id": "Baterai, Catu Daya Laboratorium." },
    { "en": "Apa Itu 'Active Diode'?", "id": "Nama Lain Untuk Penyearah Presisi." },
    { "en": "Apa Itu 'PID Controller'?", "id": "Proportional-Integral-Derivative Controller." },
    { "en": "Sistem Kontrol Umpan Balik Yang Umum?", "id": "Ya, Sangat Umum Dalam Industri." },
    { "en": "Bisa Diimplementasikan Dengan Op-Amp?", "id": "Ya, Sebagai Kontroler Analog." },
    { "en": "Apa Itu 'Analog Computer'?", "id": "Komputer Yang Bekerja Dengan Besaran Analog." },
    { "en": "Blok Bangunannya?", "id": "Op-Amp (Sebagai Penjumlah, Integrator, Dll)." },
    { "en": "Apa Itu 'Function Generator'?", "id": "Alat Penghasil Berbagai Bentuk Gelombang." },
    { "en": "Sirkuit Dasarnya?", "id": "Gabungan Integrator Dan Pemicu Schmitt." },
    { "en": "Apa Itu 'Wien Bridge Oscillator'?", "id": "Osilator Populer Untuk Menghasilkan Gelombang Sinus." },
    { "en": "Jaringan Umpan Baliknya Berupa Apa?", "id": "Filter Lolos-Pita RC." },
    { "en": "Apa Itu 'Colpitts Oscillator'?", "id": "Osilator LC." },
    { "en": "Umpan Baliknya Menggunakan Apa?", "id": "Pembagi Tegangan Kapasitif." },
    { "en": "Apa Itu 'Hartley Oscillator'?", "id": "Juga Osilator LC." },
    { "en": "Umpan Baliknya Menggunakan Apa?", "id": "Pembagi Tegangan Induktif (Induktor Bertap)." },
    { "en": "Osilator Mana Yang Paling Stabil?", "id": "Osilator Kristal." },
    { "en": "Apa Itu 'Relaxation Oscillator'?", "id": "Osilator Berbasis Pengisian/Pengosongan Kapasitor." },
    { "en": "Contohnya?", "id": "Multivibrator Astabil IC 555." },
    { "en": "Apa Itu 'Voltage Controlled Oscillator' (VCO)?", "id": "Frekuensi Outputnya Dikontrol Oleh Tegangan." },
    { "en": "Di Mana VCO Digunakan?", "id": "PLL, Sintesis Frekuensi, Musik Elektronik." },
    { "en": "Langkah Pertama 'Troubleshooting'?", "id": "Verifikasi Masalah Dan Amati Gejala." },
    { "en": "Langkah Kedua?", "id": "Periksa Hal Paling Sederhana Terlebih Dahulu." },
    { "en": "Contoh Hal Sederhana?", "id": "Catu Daya, Sekring, Kabel, Saklar." },
    { "en": "Mengapa Perlu Menggunakan Indra?", "id": "Cari Komponen Terbakar, Bau Aneh, Suara Aneh." },
    { "en": "Apa Prinsip 'Divide and Conquer'?", "id": "Bagi Rangkaian Menjadi Blok Fungsional." },
    { "en": "Tujuannya?", "id": "Mengisolasi Bagian Mana Yang Bermasalah." },
    { "en": "Alat Paling Penting Untuk 'Troubleshooting'?", "id": "Multimeter Dan Osiloskop." },
    { "en": "Apa Yang Diukur Dengan Multimeter?", "id": "Tegangan DC/AC, Arus, Resistansi, Kontinuitas." },
    { "en": "Apa Itu Tes Kontinuitas?", "id": "Memeriksa Apakah Ada Sambungan (Tidak Putus)." },
    { "en": "Multimeter Berbunyi Saat Ada Kontinuitas?", "id": "Ya, Benar." },
    { "en": "Kapan Osiloskop Dibutuhkan?", "id": "Saat Berurusan Dengan Sinyal Yang Berubah Waktu." },
    { "en": "Apa Yang Bisa Dilihat Dengan Osiloskop?", "id": "Bentuk Gelombang, Amplitudo, Frekuensi, Derau." },
    { "en": "Mengapa Perlu Skema Rangkaian?", "id": "Sebagai Peta Untuk Memahami Cara Kerja Rangkaian." },
    { "en": "'Troubleshooting' Tanpa Skema Sulit?", "id": "Sangat Sulit, Seperti Mencari Jalan Buta." },
    { "en": "Apa Itu 'Datasheet' Komponen?", "id": "Dokumen Spesifikasi Teknis." },
    { "en": "Informasi Apa Yang Penting Di 'Datasheet'?", "id": "'Pinout', Peringkat Maksimum, Karakteristik Tipikal." },
    { "en": "Masalah Umum Pemula: Polaritas Terbalik?", "id": "Ya, Terutama Pada Kapasitor Elektrolit Dan IC." },
    { "en": "Masalah Umum Lainnya: Solderan Buruk?", "id": "Ya, 'Cold Joint' Atau Hubung Singkat." },
    { "en": "Apa Itu 'Cold Solder Joint'?", "id": "Solderan Tidak Menyatu Sempurna, Koneksi Buruk." },
    { "en": "Apa Itu 'Solder Bridge'?", "id": "Timah Menghubungkan Dua Titik Yang Seharusnya Tidak." },
    { "en": "Solusinya?", "id": "Gunakan 'Solder Wick' Untuk Menghilangkan Kelebihan." },
    { "en": "Mengapa Perlu Mengukur Tegangan Catu Daya Dulu?", "id": "Memastikan Rangkaian Mendapat Daya Yang Benar." },
    { "en": "Apa Itu 'Signal Tracing'?", "id": "Menelusuri Jalur Sinyal Dari Input Ke Output." },
    { "en": "Menggunakan Alat Apa?", "id": "Osiloskop." },
    { "en": "Apa Itu 'Signal Injection'?", "id": "Menyuntikkan Sinyal Uji Ke Rangkaian." },
    { "en": "Menggunakan Alat Apa?", "id": "Generator Sinyal." },
    { "en": "Apa Itu 'Intermittent Fault'?", "id": "Masalah Yang Timbul Dan Hilang." },
    { "en": "Bagaimana Cara Memicunya?", "id": "Ketuk Papan, Goyangkan Kabel, Panaskan/Dinginkan." },
    { "en": "Apa Itu Semprotan Pembeku (Freeze Spray)?", "id": "Untuk Mendinginkan Komponen Secara Cepat." },
    { "en": "Berguna Untuk Menemukan Apa?", "id": "Komponen Rusak Yang Sensitif Terhadap Suhu." },
    { "en": "Apa Itu 'Hot Air Gun'?", "id": "Digunakan Untuk Memanaskan Komponen." },
    { "en": "Apa Aturan Emas Saat Mengganti Komponen?", "id": "Ganti Dengan Komponen Yang Nilai Dan Tipenya Sama." },
    { "en": "Di Mana Mencari Informasi Pengganti?", "id": "Buku Persamaan Komponen Atau Forum Online." },
    { "en": "Mengapa Perlu Menggunakan 'Socket' Untuk IC?", "id": "Memudahkan Penggantian Tanpa Menyolder Ulang." },
    { "en": "Apa Risiko Melepas Komponen?", "id": "Bisa Merusak Jalur Tembaga Di PCB." },
    { "en": "Alat Apa Untuk Melepas Solderan?", "id": "Pompa Sedot Timah Atau 'Solder Wick'." },
    { "en": "Mengapa Keselamatan Itu Nomor Satu?", "id": "Karena Listrik Tidak Terlihat Dan Berbahaya." },
    { "en": "Aturan Pertama Saat Bekerja Dengan Tegangan Tinggi?", "id": "Matikan, Cabut, Dan Pastikan Daya Benar-benar Mati." },
    { "en": "Apa Itu Kapasitor 'Bleeder'?", "id": "Resistor Untuk Mengosongkan Muatan Kapasitor." },
    { "en": "Mengapa Perlu Mengisolasi Diri Dari Ground?", "id": "Mencegah Tubuh Menjadi Jalur Arus Listrik." },
    { "en": "Gunakan Sepatu Karet?", "id": "Ya, Itu Adalah Isolator Yang Baik." },
    { "en": "Apa Itu Trafo Isolasi?", "id": "Memberikan Isolasi Galvanik Dari Jaringan Listrik." },
    { "en": "Apa Itu ESD?", "id": "Electrostatic Discharge." },
    { "en": "Mengapa ESD Merusak Komponen CMOS?", "id": "Menembus Lapisan Oksida Gerbang Yang Sangat Tipis." },
    { "en": "Bagaimana Mencegah ESD?", "id": "Gunakan Gelang Anti-statis, Sentuh Logam Ter-ground." },
    { "en": "Apa Praktik Terbaik Saat Mendesain?", "id": "Beri Label Jelas, Gunakan 'Test Point'." },
    { "en": "Mengapa Perlu 'Decoupling Capacitor'?", "id": "Menstabilkan Catu Daya Dan Memfilter Derau." },
    { "en": "Di Mana Ditempatkan?", "id": "Sedekat Mungkin Dengan Pin Daya IC." },
    { "en": "Mengapa Layout PCB Itu Penting?", "id": "Layout Buruk Bisa Menyebabkan Derau Dan Osilasi." },
    { "en": "Aturan Penting Layout?", "id": "Jalur Pendek, Pisahkan Analog Dan Digital." },
    { "en": "Apa Itu 'Star Grounding'?", "id": "Menghubungkan Semua Ground Ke Satu Titik Pusat." },
    { "en": "Tujuannya?", "id": "Mencegah 'Ground Loop'." },
    { "en": "Mengapa Penting Membaca Ulasan Komponen?", "id": "Mengetahui Masalah Umum Atau Kualitasnya." },
    { "en": "Apa Itu 'Counterfeit Component'?", "id": "Komponen Palsu Atau Di Bawah Standar." },
    { "en": "Risikonya?", "id": "Kinerja Buruk Dan Tingkat Kegagalan Tinggi." },
    { "en": "Bagaimana Menghindarinya?", "id": "Beli Dari Distributor Resmi Dan Terpercaya." },
    { "en": "Apa Itu 'Confirmation Bias' Dalam 'Troubleshooting'?", "id": "Hanya Mencari Bukti Yang Mendukung Dugaan Awal." },
    { "en": "Bagaimana Mengatasinya?", "id": "Terbuka Terhadap Kemungkinan Lain, Coba Buktikan Dugaan Salah." },
    { "en": "Mengapa Dokumentasi Perbaikan Penting?", "id": "Membantu Diri Sendiri Atau Orang Lain Di Masa Depan." },
    { "en": "Apa Itu 'Known Good Unit'?", "id": "Unit Referensi Yang Bekerja Baik." },
    { "en": "Berguna Untuk Apa?", "id": "Sebagai Pembanding Saat Melakukan Pengukuran." },
    { "en": "Apa Itu 'Shotgunning'?", "id": "Mengganti Banyak Komponen Secara Acak." },
    { "en": "Apakah Ini Metode Yang Baik?", "id": "Tidak, Tidak Efisien Dan Bisa Menambah Masalah." },
    { "en": "Apa Alternatifnya?", "id": "Pendekatan Logis Dan Sistematis." },
    { "en": "Apa Itu 'Root Cause Analysis'?", "id": "Mencari Akar Penyebab Suatu Masalah." },
    { "en": "Penting Untuk Mencegah Masalah Terulang?", "id": "Ya, Sangat Penting." },
    { "en": "Apa Itu 'Human Error'?", "id": "Kesalahan Yang Dibuat Oleh Manusia." },
    { "en": "Contohnya?", "id": "Memasang Komponen Terbalik, Salah Baca Skema." },
    { "en": "Bagaimana Menguranginya?", "id": "Periksa Ulang, Istirahat Cukup, Jangan Terburu-buru." },
    { "en": "Apa Itu 'Component Substitution'?", "id": "Menggunakan Komponen Pengganti Yang Setara." },
    { "en": "Apa Yang Harus Diperhatikan?", "id": "Parameter Kunci (Tegangan, Arus, Daya, Kecepatan)." },
    { "en": "Kapan Harus Menyerah?", "id": "Ketika Waktu Dan Biaya Perbaikan Melebihi Nilai." },
    { "en": "Apa Keterampilan Paling Berharga?", "id": "Kesabaran Dan Kemauan Untuk Terus Belajar." },
    { "en": "Mengapa Forum Online Bermanfaat?", "id": "Bisa Belajar Dari Pengalaman Orang Lain." },
    { "en": "Apa Yang Harus Disertakan Saat Bertanya?", "id": "Gejala Jelas, Skema, Foto, Pengukuran." },
    { "en": "Apa Itu 'Troubleshooting Flowchart'?", "id": "Diagram Alur Untuk Memandu Proses Diagnostik." },
    { "en": "Apakah Simulasi Bisa Membantu?", "id": "Ya, Untuk Memverifikasi Perilaku Rangkaian Normal." },
    { "en": "Perangkat Lunak Simulasi Yang Populer?", "id": "LTspice, Multisim." },
    { "en": "Apakah Simulasi Selalu Sama Dengan Dunia Nyata?", "id": "Tidak, Tidak Memperhitungkan Komponen Parasitik." },
    { "en": "Apa Itu Komponen Parasitik?", "id": "Resistansi, Kapasitansi, Induktansi Yang Tidak Diinginkan." },
    { "en": "Menjadi Masalah Pada Frekuensi Bagaimana?", "id": "Frekuensi Tinggi." },
    { "en": "Langkah Terakhir Setelah Memperbaiki?", "id": "Uji Rangkaian Secara Menyeluruh." },
    { "en": "Dan Merapikan Pekerjaan?", "id": "Ya, Potong Kaki Komponen, Bersihkan Fluks." },
    { "en": "Apa Pelajaran Dari Setiap Perbaikan?", "id": "Setiap Masalah Adalah Kesempatan Belajar." },
    { "en": "Apa Itu 'Skin Effect'?", "id": "Arus AC Cenderung Mengalir Di Permukaan Konduktor." },
    { "en": "Kapan 'Skin Effect' Menjadi Signifikan?", "id": "Pada Frekuensi Yang Sangat Tinggi." },
    { "en": "Apa Akibat Dari 'Skin Effect'?", "id": "Meningkatkan Resistansi Efektif Sebuah Kawat." },
    { "en": "Apa Itu Saluran Transmisi?", "id": "Struktur Untuk Memandu Gelombang Elektromagnetik." },
    { "en": "Kapan Sebuah Kabel Dianggap Saluran Transmisi?", "id": "Saat Panjangnya Sebanding Dengan Panjang Gelombang." },
    { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Yang Dilihat Oleh Gelombang Merambat." },
    { "en": "Apa Yang Terjadi Jika Beban Tidak Cocok?", "id": "Sebagian Gelombang Akan Dipantulkan Kembali." },
    { "en": "Pantulan Ini Menyebabkan Fenomena Apa?", "id": "Gelombang Berdiri (Standing Waves)." },
    { "en": "Apa Itu VSWR?", "id": "Voltage Standing Wave Ratio, Ukuran Ketidakcocokan." },
    { "en": "Nilai VSWR Idealnya Berapa?", "id": "Satu, Menandakan Tidak Ada Pantulan." },
    { "en": "Apa Itu 'Impedance Matching'?", "id": "Menyesuaikan Impedansi Beban Dengan Saluran." },
    { "en": "Tujuannya?", "id": "Memaksimalkan Transfer Daya Dan Menghilangkan Pantulan." },
    { "en": "Apa Itu Jembatan AC?", "id": "Rangkaian Jembatan Yang Digunakan Dengan Sumber AC." },
    { "en": "Untuk Apa Jembatan AC Digunakan?", "id": "Mengukur Nilai Induktansi Dan Kapasitansi." },
    { "en": "Contoh Jembatan AC?", "id": "Jembatan Maxwell, Jembatan Hay, Jembatan Schering." },
    { "en": "Kondisi Setimbang Jembatan AC?", "id": "Ketika Perkalian Silang Impedansi Adalah Sama." },
    { "en": "Apa Itu 'Q Meter'?", "id": "Alat Untuk Mengukur Faktor Kualitas (Q) Kumparan." },
    { "en": "Prinsip Kerjanya Berbasis Apa?", "id": "Prinsip Resonansi Seri." },
    { "en": "Apa Model Kapasitor Nyata?", "id": "Kapasitor Ideal Dengan ESR Dan ESL." },
    { "en": "Apa Itu ESR?", "id": "Equivalent Series Resistance." },
    { "en": "ESR Menyebabkan Apa?", "id": "Pemanasan Pada Kapasitor Dan Kehilangan Daya." },
    { "en": "Apa Itu ESL?", "id": "Equivalent Series Inductance." },
    { "en": "ESL Menjadi Penting Pada Frekuensi Bagaimana?", "id": "Pada Frekuensi Yang Sangat Tinggi." },
    { "en": "Apa Model Induktor Nyata?", "id": "Induktor Ideal Dengan Resistansi Seri Dan Kapasitansi Paralel." },
    { "en": "Kapasitansi Paralel Menyebabkan Apa?", "id": "Frekuensi Resonansi Diri (Self-Resonant Frequency)." },
    { "en": "Di Atas Frekuensi Ini, Induktor Bertindak Seperti Apa?", "id": "Bertindak Seperti Kapasitor." },
    { "en": "Apa Itu 'Grounding'?", "id": "Menghubungkan Rangkaian Ke Potensial Referensi Tanah." },
    { "en": "Apa Itu 'Shielding'?", "id": "Menggunakan Konduktor Untuk Memblokir Medan Elektromagnetik." },
    { "en": "Kabel Koaksial Adalah Contoh 'Shielding'?", "id": "Ya, Benar Sekali." },
    { "en": "Apa Itu 'Crosstalk'?", "id": "Interferensi Antara Jalur Sinyal Yang Berdekatan." },
    { "en": "Penyebabnya?", "id": "Kopling Kapasitif Dan Induktif." },
    { "en": "Bagaimana Cara Menguranginya?", "id": "Jaga Jarak Jalur, Gunakan 'Ground Plane'." },
    { "en": "Apa Itu Gelombang Non-Sinusoidal?", "id": "Gelombang Periodik Yang Bukan Sinus (Kotak, Segitiga)." },
    { "en": "Terdiri Dari Apa Saja Gelombang Ini?", "id": "Frekuensi Fundamental Dan Banyak Harmonisa." },
    { "en": "Bagaimana Rangkaian Linear Meresponnya?", "id": "Setiap Harmonisa Diperlakukan Secara Terpisah." },
    { "en": "Prinsip Apa Yang Digunakan?", "id": "Prinsip Superposisi." },
    { "en": "Apa Itu 'AC Coupling'?", "id": "Menggunakan Kapasitor Untuk Menghubungkan Tahapan." },
    { "en": "Apa Fungsinya?", "id": "Melewatkan Sinyal AC Dan Memblokir Komponen DC." },
    { "en": "Apa Itu 'DC Blocking Capacitor'?", "id": "Nama Lain Untuk Kapasitor Kopling." },
    { "en": "Apa Itu 'Bypass Capacitor'?", "id": "Kapasitor Untuk Menyediakan Jalur Pintas AC." },
    { "en": "Jalur Pintas Ke Mana?", "id": "Ke Ground." },
    { "en": "Apa Tujuannya?", "id": "Memfilter Derau Dari Jalur Catu Daya." },
    { "en": "Disebut Juga Apa?", "id": "'Decoupling Capacitor'." },
    { "en": "Apa Itu 'Flyback Diode'?", "id": "Dioda Untuk Melindungi Dari Lonjakan Induktif." },
    { "en": "Dipasang Di Mana?", "id": "Paralel Terbalik Dengan Beban Induktif (Relay)." },
    { "en": "Apa Itu 'Snubber Circuit'?", "id": "Jaringan RC Untuk Meredam 'Ringing'." },
    { "en": "Di Mana Ini Digunakan?", "id": "Melintasi Saklar Atau Thyristor." },
    { "en": "Apa Itu 'Inrush Current'?", "id": "Lonjakan Arus Awal Saat Perangkat Dinyalakan." },
    { "en": "Penyebabnya?", "id": "Pengisian Kapasitor Atau Magnetisasi Trafo." },
    { "en": "Bagaimana Cara Membatasinya?", "id": "Gunakan Termistor NTC Atau Rangkaian 'Soft-Start'." },
    { "en": "Apa Itu Motor Universal?", "id": "Motor Yang Bisa Berjalan Di AC Dan DC." },
    { "en": "Contohnya?", "id": "Bor Tangan, Blender." },
    { "en": "Mengapa Motor Induksi Tidak Bisa Berjalan Di DC?", "id": "Membutuhkan Perubahan Fluks Magnetik." },
    { "en": "Apa Itu 'Variable Frequency Drive' (VFD)?", "id": "Alat Untuk Mengontrol Kecepatan Motor Induksi AC." },
    { "en": "Bagaimana Caranya?", "id": "Dengan Mengubah Frekuensi Tegangan AC." },
    { "en": "Apa Itu 'Power Inverter'?", "id": "Mengubah DC Menjadi AC." },
    { "en": "Apa Beda 'Modified' dan 'Pure Sine Wave'?", "id": "Kemurnian Bentuk Gelombang Sinusoidal." },
    { "en": "Mana Yang Lebih Baik Untuk Peralatan Sensitif?", "id": "Inverter 'Pure Sine Wave'." },
    { "en": "Apa Itu 'Linear Power Supply'?", "id": "Catu Daya Berbasis Trafo Besar." },
    { "en": "Apa Kelemahannya?", "id": "Berat Dan Tidak Efisien." },
    { "en": "Apa Keunggulannya?", "id": "Output Sangat Bersih (Derau Rendah)." },
    { "en": "Apa Itu 'Switching Power Supply' (SMPS)?", "id": "Catu Daya Berbasis Saklar Elektronik." },
    { "en": "Apa Keunggulannya?", "id": "Ringan, Kecil, Dan Efisien." },
    { "en": "Apa Kelemahannya?", "id": "Menghasilkan Derau Frekuensi Tinggi." },
    { "en": "Apa Itu 'Class-D Amplifier'?", "id": "Penguat Audio Switching Efisiensi Tinggi." },
    { "en": "Menggunakan Modulasi Apa?", "id": "Pulse Width Modulation (PWM)." },
    { "en": "Apa Itu 'Phase Angle'?", "id": "Sudut Fasa." },
    { "en": "Apa Pengaruhnya Terhadap Daya?", "id": "Menentukan Faktor Daya." },
    { "en": "Apa Itu Suseptansi (B)?", "id": "Ukuran Kemudahan Arus AC Mengalir." },
    { "en": "Kebalikan Dari Apa?", "id": "Kebalikan Dari Reaktansi." },
    { "en": "Apa Itu Konduktansi (G)?", "id": "Kebalikan Dari Resistansi." },
    { "en": "Admitansi (Y) Adalah Gabungan Dari Apa?", "id": "Konduktansi (G) Dan Suseptansi (B)." },
    { "en": "Rumusnya?", "id": "Y = G + jB." },
    { "en": "Apa Itu Jaringan Listrik Tiga Fasa?", "id": "Menggunakan Tiga Gelombang AC Yang Berbeda Fasa." },
    { "en": "Berapa Perbedaan Fasanya?", "id": "Seratus Dua Puluh Derajat." },
    { "en": "Apa Keuntungannya?", "id": "Penyaluran Daya Lebih Efisien Dan Konstan." },
    { "en": "Apa Itu 'Power Line Communication' (PLC)?", "id": "Mengirim Data Melalui Kabel Jaringan Listrik." },
    { "en": "Apa Itu 'Balanced' vs 'Unbalanced Load'?", "id": "Beban Seimbang Vs. Beban Tidak Seimbang." },
    { "en": "Apa Dampak Beban Tidak Seimbang?", "id": "Menimbulkan Arus Di Saluran Netral." },
    { "en": "Apa Itu 'Safety Ground'?", "id": "Kabel Pentanahan Untuk Keselamatan." },
    { "en": "Berwarna Apa?", "id": "Biasanya Hijau Atau Hijau-Kuning." },
    { "en": "Apa Itu 'Neutral Wire'?", "id": "Kabel Netral, Jalur Kembali Arus." },
    { "en": "Berwarna Apa?", "id": "Biasanya Biru Atau Putih." },
    { "en": "Apa Itu 'Hot Wire'?", "id": "Kabel Fasa Atau Kabel Bertegangan." },
    { "en": "Berwarna Apa?", "id": "Hitam, Merah, Coklat." },
    { "en": "Apa Itu 'Galvanic Isolation'?", "id": "Mengisolasi Rangkaian Secara Elektrik." },
    { "en": "Bagaimana Caranya?", "id": "Menggunakan Trafo Atau Optocoupler." },
    { "en": "Tujuannya?", "id": "Keselamatan Dan Memutus 'Ground Loop'." },
    { "en": "Mengapa Lampu LED Berkedip Saat Dimatikan?", "id": "Sisa Muatan Atau Arus Bocor Kecil." },
    { "en": "Apa Itu 'Flicker-Free'?", "id": "Cahaya Tanpa Kedipan Yang Terlihat." },
    { "en": "Penting Untuk Aplikasi Apa?", "id": "Perekaman Video Kecepatan Tinggi." }




        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
