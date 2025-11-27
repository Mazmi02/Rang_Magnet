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


  { "en": "Apa Definisi Dari Rangkaian Magnet?", "id": "Jalur Tertutup Untuk Fluks Magnet." },
  { "en": "Apa Satuan SI Untuk Fluks Magnet?", "id": "Weber." },
  { "en": "Apa Simbol Untuk Fluks Magnet?", "id": "Phi." },
  { "en": "Apa Satuan CGS Untuk Fluks Magnet?", "id": "Maxwell." },
  { "en": "Apa Itu MMF (Magnetomotive Force)?", "id": "Gaya Pendorong Fluks Magnet." },
  { "en": "Apa Satuan Dari MMF (Magnetomotive Force)?", "id": "Ampere Turn." },
  { "en": "Apa Rumus Dasar MMF (Magnetomotive Force)?", "id": "Jumlah Lilitan Dikali Arus." },
  { "en": "Apa Definisi Dari Reluktansi Magnet?", "id": "Hambatan Terhadap Aliran Fluks." },
  { "en": "Apa Satuan Dari Reluktansi?", "id": "Ampere Turn Per Weber." },
  { "en": "Apa Analogi Reluktansi Dalam Rangkaian Listrik?", "id": "Resistansi Atau Hambatan." },
  { "en": "Apa Rumus Reluktansi Bahan?", "id": "Panjang Dibagi Permeabilitas Kali Luas." },
  { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Kemampuan Bahan Mengalirkan Fluks." },
  { "en": "Apa Simbol Untuk Permeabilitas?", "id": "Mu." },
  { "en": "Apa Satuan Dari Permeabilitas?", "id": "Henry Per Meter." },
  { "en": "Apa Itu Permeabilitas Ruang Hampa?", "id": "Permeabilitas Nol Atau Mu Nol." },
  { "en": "Berapa Nilai Permeabilitas Ruang Hampa?", "id": "Empat Pi Kali Sepuluh Pangkat Minus Tujuh." },
  { "en": "Apa Definisi Permeabilitas Relatif?", "id": "Perbandingan Permeabilitas Bahan Dan Vakum." },
  { "en": "Apa Satuan Permeabilitas Relatif?", "id": "Tidak Memiliki Satuan." },
  { "en": "Apa Itu Kerapatan Fluks Magnet?", "id": "Fluks Per Satuan Luas." },
  { "en": "Apa Simbol Kerapatan Fluks Magnet?", "id": "B." },
  { "en": "Apa Satuan SI Kerapatan Fluks?", "id": "Tesla." },
  { "en": "Apa Hubungan Tesla Dan Gauss?", "id": "Satu Tesla Sama Dengan Sepuluh Ribu Gauss." },
  { "en": "Apa Rumus Kerapatan Fluks?", "id": "Fluks Dibagi Luas Penampang." },
  { "en": "Apa Itu Intensitas Medan Magnet?", "id": "Gaya Magnet Per Satuan Panjang." },
  { "en": "Apa Simbol Intensitas Medan Magnet?", "id": "H." },
  { "en": "Apa Satuan Intensitas Medan Magnet?", "id": "Ampere Turn Per Meter." },
  { "en": "Apa Hubungan B Dan H?", "id": "B Sama Dengan Mu Kali H." },
  { "en": "Apa Bunyi Hukum Hopkinson?", "id": "Fluks Sama Dengan MMF Dibagi Reluktansi." },
  { "en": "Hukum Hopkinson Mirip Dengan Hukum Apa?", "id": "Hukum Ohm Listrik." },
  { "en": "Apa Itu Permeance Dalam Rangkaian Magnet?", "id": "Kebalikan Dari Reluktansi." },
  { "en": "Apa Satuan Dari Permeance?", "id": "Weber Per Ampere Turn." },
  { "en": "Apa Sifat Bahan Feromagnetik?", "id": "Permeabilitas Sangat Tinggi." },
  { "en": "Contoh Bahan Feromagnetik Adalah?", "id": "Besi, Nikel, Dan Kobalt." },
  { "en": "Apa Sifat Bahan Paramagnetik?", "id": "Permeabilitas Sedikit Di Atas Satu." },
  { "en": "Contoh Bahan Paramagnetik Adalah?", "id": "Aluminium Dan Platinum." },
  { "en": "Apa Sifat Bahan Diamagnetik?", "id": "Permeabilitas Kurang Dari Satu." },
  { "en": "Contoh Bahan Diamagnetik Adalah?", "id": "Tembaga Dan Emas." },
  { "en": "Apa Itu Kurva B-H?", "id": "Grafik Magnetisasi Bahan." },
  { "en": "Apa Yang Dimaksud Dengan Saturasi Magnet?", "id": "Kondisi Fluks Maksimum Tercapai." },
  { "en": "Apa Itu Histeresis Magnetik?", "id": "Keterlambatan Densitas Fluks Terhadap Gaya." },
  { "en": "Apa Itu Rugi Histeresis?", "id": "Energi Hilang Akibat Pembalikan Magnetisasi." },
  { "en": "Apa Itu Retentivitas Magnet?", "id": "Sisa Magnetisme Setelah Gaya Hilang." },
  { "en": "Apa Itu Koersivitas Magnet?", "id": "Gaya Untuk Menghilangkan Sisa Magnet." },
  { "en": "Apa Itu Arus Eddy (Eddy Current)?", "id": "Arus Sirkulasi Dalam Inti Besi." },
  { "en": "Bagaimana Cara Mengurangi Arus Eddy?", "id": "Menggunakan Inti Berlaminasi." },
  { "en": "Apa Tujuan Laminasi Inti Magnet?", "id": "Meningkatkan Resistansi Jalur Arus Eddy." },
  { "en": "Apa Itu Fringing Effect (Efek Fringing)?", "id": "Penyebaran Fluks Di Celah Udara." },
  { "en": "Apa Dampak Efek Fringing?", "id": "Mengurangi Kerapatan Fluks Celah Udara." },
  { "en": "Apa Itu Kebocoran Fluks (Leakage Flux)?", "id": "Fluks Yang Tidak Melalui Jalur Berguna." },
  { "en": "Apa Itu Faktor Kebocoran Magnet?", "id": "Rasio Fluks Total Terhadap Fluks Berguna." },
  { "en": "Nilai Faktor Kebocoran Biasanya Adalah?", "id": "Lebih Besar Dari Satu." },
  { "en": "Apa Hukum Dasar Elektromagnetisme?", "id": "Hukum Ampere Dan Faraday." },
  { "en": "Apa Bunyi Hukum Ampere?", "id": "Integral H Sepanjang Jalur Tertutup." },
  { "en": "Apa Bunyi Hukum Faraday?", "id": "GGL Induksi Sebanding Perubahan Fluks." },
  { "en": "Apa Itu Hukum Lenz?", "id": "Arah Induksi Melawan Penyebabnya." },
  { "en": "Apa Itu Induktansi Diri?", "id": "Sifat Menentang Perubahan Arus Sendiri." },
  { "en": "Apa Satuan Induktansi?", "id": "Henry." },
  { "en": "Apa Rumus Induktansi Solenoida?", "id": "Mu Kali N Kuadrat Kali A Per L." },
  { "en": "Apa Itu Induktansi Bersama?", "id": "Induksi Akibat Perubahan Arus Kumparan Lain." },
  { "en": "Apa Faktor Yang Mempengaruhi Induktansi?", "id": "Lilitan, Luas, Panjang, Dan Bahan Inti." },
  { "en": "Apa Itu Solenoida?", "id": "Kumparan Kawat Panjang Melingkar." },
  { "en": "Apa Itu Toroida?", "id": "Kumparan Berbentuk Cincin." },
  { "en": "Apa Kelebihan Toroida?", "id": "Medan Magnet Terkurung Di Dalam." },
  { "en": "Apa Itu Celah Udara (Air Gap)?", "id": "Pemisahan Fisik Dalam Jalur Magnet." },
  { "en": "Apa Efek Celah Udara Terhadap Reluktansi?", "id": "Meningkatkan Reluktansi Total." },
  { "en": "Apa Rumus Reluktansi Celah Udara?", "id": "Panjang Celah Dibagi Mu Nol Kali Luas." },
  { "en": "Apa Hubungan Arus Dan Fluks?", "id": "Berbanding Lurus Sebelum Saturasi." },
  { "en": "Apa Itu Reluctivity?", "id": "Kebalikan Dari Permeabilitas." },
  { "en": "Apa Itu Magnet Permanen?", "id": "Bahan Dengan Retentivitas Tinggi." },
  { "en": "Apa Bahan Terbaik Magnet Permanen?", "id": "Alnico Atau Neodymium." },
  { "en": "Apa Itu Elektromagnet?", "id": "Magnet Dari Aliran Listrik." },
  { "en": "Apa Keuntungan Elektromagnet?", "id": "Kekuatan Magnet Bisa Diatur." },
  { "en": "Apa Itu Inti Udara?", "id": "Kumparan Tanpa Inti Besi." },
  { "en": "Apa Kelemahan Inti Udara?", "id": "Permeabilitas Rendah." },
  { "en": "Apa Itu Inti Besi Lunak?", "id": "Bahan Mudah Dimagnetisasi Dan Demagnetisasi." },
  { "en": "Mengapa Besi Lunak Dipakai Di Transformator?", "id": "Rugi Histeresis Rendah." },
  { "en": "Apa Itu Kurva Magnetisasi Awal?", "id": "Kurva Saat Bahan Pertama Dimagnetisasi." },
  { "en": "Apa Itu Titik Curie?", "id": "Suhu Hilangnya Sifat Feromagnetik." },
  { "en": "Apa Yang Terjadi Di Atas Titik Curie?", "id": "Bahan Menjadi Paramagnetik." },
  { "en": "Apa Itu Domain Magnet?", "id": "Daerah Momen Magnetik Searah." },
  { "en": "Apa Yang Terjadi Pada Domain Saat Saturasi?", "id": "Semua Domain Searah Medan Luar." },
  { "en": "Apa Satuan Energi Medan Magnet?", "id": "Joule." },
  { "en": "Apa Rumus Energi Tersimpan Di Induktor?", "id": "Setengah L Kali I Kuadrat." },
  { "en": "Apa Rumus Kerapatan Energi Magnet?", "id": "Setengah B Kuadrat Dibagi Mu." },
  { "en": "Apa Analogi GGL Listrik Di Magnet?", "id": "Gaya Gerak Magnet." },
  { "en": "Apa Analogi Arus Listrik Di Magnet?", "id": "Fluks Magnet." },
  { "en": "Apa Analogi Konduktivitas Di Magnet?", "id": "Permeabilitas." },
  { "en": "Apa Beda Rangkaian Listrik Dan Magnet?", "id": "Tidak Ada Aliran Fisik Di Magnet." },
  { "en": "Apakah Fluks Magnet Bisa Bocor?", "id": "Ya, Melalui Udara Sekitar." },
  { "en": "Apakah Arus Listrik Bisa Bocor?", "id": "Hampir Tidak Jika Isolator Baik." },
  { "en": "Apa Itu Rangkaian Magnet Seri?", "id": "Fluks Yang Sama Mengalir Di Seluruh Bagian." },
  { "en": "Bagaimana Reluktansi Total Rangkaian Seri?", "id": "Jumlah Semua Reluktansi Komponen." },
  { "en": "Apa Itu Rangkaian Magnet Paralel?", "id": "Fluks Terbagi Ke Beberapa Jalur." },
  { "en": "Bagaimana MMF (Magnetomotive Force) Di Rangkaian Paralel?", "id": "Sama Di Setiap Cabang Paralel." },
  { "en": "Apa Itu Aturan Tangan Kanan?", "id": "Menentukan Arah Medan Magnet." },
  { "en": "Apa Fungsi Jempol Di Aturan Tangan Kanan?", "id": "Menunjukkan Arah Arus." },
  { "en": "Apa Fungsi Jari Di Aturan Tangan Kanan?", "id": "Menunjukkan Arah Medan Magnet." },
  { "en": "Apa Itu Kaidah Sekrup Putar Kanan?", "id": "Menentukan Arah Maju Medan Magnet." },
  { "en": "Apa Efek Suhu Pada Magnet Permanen?", "id": "Mengurangi Kekuatan Magnet." },
  { "en": "Apa Itu Demagnetisasi?", "id": "Proses Menghilangkan Sifat Magnet." },
  { "en": "Apa Satuan CGS Untuk Gaya Gerak Magnet?", "id": "Gilbert." },
  { "en": "Apa Satuan CGS Untuk Intensitas Medan Magnet?", "id": "Oersted." },
  { "en": "Apa Hubungan Antara Weber Dan Maxwell?", "id": "Satu Weber Sama Dengan Seratus Juta Maxwell." },
  { "en": "Apa Hubungan Antara Ampere Turn Dan Gilbert?", "id": "Satu Ampere Turn Sekitar Satu Koma Dua Gilbert." },
  { "en": "Apa Itu Bahan Feromagnetik Lunak?", "id": "Bahan Yang Mudah Dimagnetisasi Dan Demagnetisasi." },
  { "en": "Apa Itu Bahan Feromagnetik Keras?", "id": "Bahan Yang Sulit Didemagnetisasi." },
  { "en": "Bahan Apa Yang Cocok Untuk Magnet Permanen?", "id": "Bahan Feromagnetik Keras." },
  { "en": "Bahan Apa Yang Cocok Untuk Inti Transformator?", "id": "Bahan Feromagnetik Lunak." },
  { "en": "Apa Contoh Bahan Feromagnetik Lunak?", "id": "Besi Lunak Dan Baja Silikon." },
  { "en": "Apa Contoh Bahan Feromagnetik Keras?", "id": "Alnico Dan Ferit Keras." },
  { "en": "Apa Definisi Koefisien Kopling Magnet?", "id": "Derajat Keterkaitan Fluks Antar Dua Kumparan." },
  { "en": "Berapa Nilai Maksimum Koefisien Kopling?", "id": "Satu Atau Seratus Persen." },
  { "en": "Apa Arti Koefisien Kopling Bernilai Nol?", "id": "Tidak Ada Fluks Yang Saling Terkait." },
  { "en": "Apa Rumus Tegangan Induksi Pada Kumparan?", "id": "N Dikali Perubahan Fluks Terhadap Waktu." },
  { "en": "Apa Tanda Negatif Pada Hukum Faraday?", "id": "Menunjukkan Arah Tegangan Melawan Perubahan Fluks." },
  { "en": "Apa Itu Fluks Bersama Atau Mutual Flux?", "id": "Fluks Yang Melingkupi Dua Kumparan Sekaligus." },
  { "en": "Apa Itu Fluks Bocor Atau Leakage Flux?", "id": "Fluks Yang Hanya Melingkupi Satu Kumparan." },
  { "en": "Bagaimana Cara Meminimalkan Fluks Bocor?", "id": "Mendekatkan Jarak Antar Kumparan." },
  { "en": "Apa Itu Rugi Inti Pada Mesin Listrik?", "id": "Energi Yang Hilang Menjadi Panas Di Inti." },
  { "en": "Apa Dua Komponen Utama Rugi Inti?", "id": "Rugi Histeresis Dan Rugi Arus Eddy." },
  { "en": "Bagaimana Hubungan Rugi Histeresis Dengan Frekuensi?", "id": "Berbanding Lurus Dengan Frekuensi." },
  { "en": "Bagaimana Hubungan Rugi Arus Eddy Dengan Frekuensi?", "id": "Berbanding Lurus Dengan Kuadrat Frekuensi." },
  { "en": "Apa Itu Laminasi Pada Inti Magnet?", "id": "Menyusun Pelat Tipis Terisolasi." },
  { "en": "Mengapa Inti Magnet Dibuat Berlaminasi?", "id": "Untuk Mengurangi Rugi Arus Eddy." },
  { "en": "Apa Isolator Yang Digunakan Antar Laminasi?", "id": "Lapisan Pernis Atau Oksida Tipis." },
  { "en": "Apa Itu Faktor Stacking Pada Inti Laminasi?", "id": "Rasio Luas Besi Murni Terhadap Luas Total." },
  { "en": "Berapa Kisaran Nilai Faktor Stacking?", "id": "Biasanya Nol Koma Sembilan." },
  { "en": "Apa Itu Magnetostriksi?", "id": "Perubahan Fisik Bahan Saat Ada Medan Magnet." },
  { "en": "Apa Penyebab Suara Dengung Pada Trafo?", "id": "Efek Magnetostriksi Pada Inti Besi." },
  { "en": "Apa Itu Garis Gaya Magnet?", "id": "Garis Imajiner Menunjukkan Arah Medan Magnet." },
  { "en": "Ke Mana Arah Garis Gaya Di Luar Magnet?", "id": "Dari Kutub Utara Ke Kutub Selatan." },
  { "en": "Ke Mana Arah Garis Gaya Di Dalam Magnet?", "id": "Dari Kutub Selatan Ke Kutub Utara." },
  { "en": "Apakah Garis Gaya Magnet Bisa Berpotongan?", "id": "Tidak Pernah Saling Berpotongan." },
  { "en": "Apa Yang Terjadi Jika Magnet Potong Dua?", "id": "Terbentuk Dua Magnet Baru Lengkap." },
  { "en": "Apa Itu Monopole Magnet?", "id": "Kutub Magnet Tunggal Yang Teoritis." },
  { "en": "Apakah Monopole Magnet Sudah Ditemukan?", "id": "Belum Pernah Ditemukan Secara Eksperimental." },
  { "en": "Apa Itu Pelindung Magnetik Atau Magnetic Shielding?", "id": "Mengarahkan Fluks Magnet Menjauhi Daerah Tertentu." },
  { "en": "Bahan Apa Untuk Pelindung Magnetik Terbaik?", "id": "Mu Metal Atau Permalloy." },
  { "en": "Mengapa Mu Metal Bagus Untuk Shielding?", "id": "Karena Permeabilitasnya Sangat Tinggi." },
  { "en": "Apa Bunyi Hukum Biot Savart?", "id": "Menghitung Medan Magnet Dari Arus Listrik." },
  { "en": "Hukum Biot Savart Berlaku Untuk Apa?", "id": "Konduktor Pembawa Arus Bentuk Apapun." },
  { "en": "Apa Itu Gaya Lorentz?", "id": "Gaya Pada Muatan Bergerak Di Medan Magnet." },
  { "en": "Apa Rumus Gaya Lorentz Pada Kawat Lurus?", "id": "B Dikali I Dikali L Sinus Teta." },
  { "en": "Apa Fungsi Kaidah Tangan Kiri Fleming?", "id": "Menentukan Arah Gaya Pada Motor." },
  { "en": "Apa Fungsi Kaidah Tangan Kanan Fleming?", "id": "Menentukan Arah Arus Pada Generator." },
  { "en": "Jari Telunjuk Pada Kaidah Fleming Menunjukkan?", "id": "Arah Medan Magnet." },
  { "en": "Jari Tengah Pada Kaidah Fleming Menunjukkan?", "id": "Arah Arus Listrik." },
  { "en": "Ibu Jari Pada Kaidah Fleming Menunjukkan?", "id": "Arah Gerakan Atau Gaya." },
  { "en": "Apa Itu Gaya Tarik Magnet?", "id": "Gaya Menarik Antara Dua Permukaan Magnet." },
  { "en": "Apa Rumus Gaya Tarik Persatuan Luas?", "id": "B Kuadrat Dibagi Dua Mu Nol." },
  { "en": "Apa Satuan Gaya Tarik Magnet?", "id": "Newton." },
  { "en": "Apa Efek Celah Udara Pada Gaya Tarik?", "id": "Mengurangi Gaya Tarik Secara Signifikan." },
  { "en": "Apa Itu Reluktansi Spesifik?", "id": "Reluktansi Per Satuan Kubus Bahan." },
  { "en": "Apa Itu Permeance Spesifik?", "id": "Permeabilitas Bahan Itu Sendiri." },
  { "en": "Apa Itu Rangkaian Magnet Majemuk?", "id": "Rangkaian Seri Dan Paralel Digabung." },
  { "en": "Bagaimana Menghitung Reluktansi Total Seri?", "id": "Dijumlahkan Seperti Resistor Seri." },
  { "en": "Bagaimana Menghitung Reluktansi Total Paralel?", "id": "Dihitung Seperti Resistor Paralel." },
  { "en": "Apa Itu Arus Magnetisasi?", "id": "Arus Yang Diperlukan Membangkitkan Fluks." },
  { "en": "Mengapa Arus Magnetisasi Trafo Bukan Sinusoidal?", "id": "Karena Sifat Saturasi Dan Histeresis Inti." },
  { "en": "Apa Itu Suseptibilitas Magnetik?", "id": "Ukuran Bahan Menjadi Magnet Di Medan Luar." },
  { "en": "Apa Simbol Suseptibilitas Magnetik?", "id": "Chi Magnetik." },
  { "en": "Apa Hubungan Permeabilitas Relatif Dan Suseptibilitas?", "id": "Mu Relatif Sama Dengan Satu Tambah Chi." },
  { "en": "Berapa Nilai Suseptibilitas Ruang Hampa?", "id": "Nol." },
  { "en": "Berapa Nilai Suseptibilitas Bahan Diamagnetik?", "id": "Negatif Dan Kecil." },
  { "en": "Berapa Nilai Suseptibilitas Bahan Paramagnetik?", "id": "Positif Dan Kecil." },
  { "en": "Berapa Nilai Suseptibilitas Bahan Feromagnetik?", "id": "Positif Dan Sangat Besar." },
  { "en": "Apa Itu Momen Dipol Magnet?", "id": "Kekuatan Dan Arah Magnet." },
  { "en": "Apa Satuan Momen Dipol Magnet?", "id": "Ampere Meter Persegi." },
  { "en": "Apa Penyebab Kemagnetan Pada Tingkat Atom?", "id": "Spin Elektron Dan Gerakan Orbital." },
  { "en": "Apa Itu Spin Elektron?", "id": "Rotasi Elektron Pada Sumbu Sendiri." },
  { "en": "Apa Kontributor Utama Kemagnetan Besi?", "id": "Spin Elektron Yang Tidak Berpasangan." },
  { "en": "Apa Itu Antiferromagnetisme?", "id": "Momen Magnetik Tetangga Berlawanan Arah." },
  { "en": "Apa Itu Ferrimagnetisme?", "id": "Momen Berlawanan Tapi Tidak Sama Besar." },
  { "en": "Contoh Bahan Ferrimagnetik Adalah?", "id": "Magnetite Dan Ferrite." },
  { "en": "Apa Keuntungan Bahan Ferrite?", "id": "Resistivitas Tinggi Mengurangi Arus Eddy." },
  { "en": "Dimana Bahan Ferrite Sering Digunakan?", "id": "Aplikasi Frekuensi Tinggi Seperti Radio." },
  { "en": "Apa Itu Kurva Demagnetisasi?", "id": "Kuadran Kedua Dari Loop Histeresis." },
  { "en": "Apa Pentingnya Kurva Demagnetisasi?", "id": "Menentukan Kualitas Magnet Permanen." },
  { "en": "Apa Itu Produk Energi (Energy Product)?", "id": "Energi Maksimum Yang Disimpan Magnet Permanen." },
  { "en": "Dimana Titik Operasi Magnet Permanen Terbaik?", "id": "Di Nilai Produk Energi Maksimum." },
  { "en": "Apa Itu Load Line (Garis Beban) Magnet?", "id": "Garis Yang Ditentukan Oleh Dimensi Celah." },
  { "en": "Apa Itu Reluctant Motor?", "id": "Motor Yang Bergerak Menuju Reluktansi Minimum." },
  { "en": "Apa Prinsip Kerja Solenoida Valve?", "id": "Inti Besi Bergerak Saat Ada Arus." },
  { "en": "Apa Itu Relay Reed Switch?", "id": "Saklar Magnetik Dalam Tabung Kaca." },
  { "en": "Apa Kelebihan Reed Switch?", "id": "Tahan Debu Dan Korosi." },
  { "en": "Apa Itu Efek Hall?", "id": "Tegangan Akibat Medan Magnet Pada Konduktor." },
  { "en": "Apa Kegunaan Sensor Efek Hall?", "id": "Mengukur Kekuatan Medan Magnet." },
  { "en": "Apa Itu Gaussmeter?", "id": "Alat Ukur Kerapatan Fluks Magnet." },
  { "en": "Apa Itu Fluxmeter?", "id": "Alat Ukur Total Fluks Magnet." },
  { "en": "Prinsip Fluxmeter Berdasarkan Hukum Apa?", "id": "Hukum Induksi Faraday." },
  { "en": "Apa Itu Magnetic Circuit Breaker?", "id": "Pemutus Sirkuit Berbasis Solenoida." },
  { "en": "Kapan Magnetic Circuit Breaker Bekerja?", "id": "Saat Terjadi Lonjakan Arus Instan." },
  { "en": "Apa Beda Thermal Dan Magnetic Breaker?", "id": "Thermal Lambat, Magnetic Cepat." },
  { "en": "Apa Itu Superkonduktor Dalam Magnet?", "id": "Penolak Sempurna Medan Magnet." },
  { "en": "Apa Itu Efek Meissner?", "id": "Medan Magnet Ditolak Dari Superkonduktor." },
  { "en": "Apa Keuntungan Magnet Superkonduktor?", "id": "Medan Magnet Sangat Kuat Tanpa Panas." },
  { "en": "Dimana Magnet Superkonduktor Digunakan?", "id": "Mesin MRI Dan Kereta Maglev." },
  { "en": "Apa Bunyi Hukum Kirchoff Untuk Fluks Magnet?", "id": "Jumlah Fluks Pada Percabangan Nol." },
  { "en": "Hukum Kirchoff Fluks Analog Dengan Apa?", "id": "Hukum Arus Kirchoff Listrik." },
  { "en": "Apa Bunyi Hukum Kirchoff Untuk MMF (Magnetomotive Force)?", "id": "Jumlah MMF Pada Loop Nol." },
  { "en": "Hukum Kirchoff MMF Analog Dengan Apa?", "id": "Hukum Tegangan Kirchoff Listrik." },
  { "en": "Apa Itu Persamaan Steinmetz?", "id": "Rumus Menghitung Rugi Histeresis." },
  { "en": "Variabel Utama Dalam Persamaan Steinmetz Adalah?", "id": "Kerapatan Fluks Maksimum." },
  { "en": "Berapa Nilai Eksponen Steinmetz Untuk Besi Silikon?", "id": "Sekitar Satu Koma Enam." },
  { "en": "Apa Itu Daerah Linear Pada Kurva B-H?", "id": "Bagian Permeabilitas Relatif Konstan." },
  { "en": "Apa Itu Knee Point Pada Kurva Magnetisasi?", "id": "Titik Peralihan Menuju Saturasi." },
  { "en": "Mengapa Transformator Dioperasikan Dekat Knee Point?", "id": "Memaksimalkan Efisiensi Penggunaan Inti." },
  { "en": "Apa Efek Celah Udara Pada Kurva B-H?", "id": "Membuat Kurva Lebih Miring." },
  { "en": "Mengapa Celah Udara Mencegah Saturasi Dini?", "id": "Karena Menambah Reluktansi Rangkaian." },
  { "en": "Apa Fungsi Cincin Bayangan Atau Shading Coil?", "id": "Mencegah Dengung Pada Kontaktor AC." },
  { "en": "Bagaimana Cara Kerja Shading Coil?", "id": "Membuat Pergeseran Fasa Fluks." },
  { "en": "Apa Itu Chattering Pada Relay Magnetik?", "id": "Getaran Kontak Akibat Fluks Nol." },
  { "en": "Apa Itu Plunger Pada Solenoida?", "id": "Inti Besi Yang Bergerak." },
  { "en": "Kapan Gaya Tarik Solenoida Paling Kuat?", "id": "Saat Celah Udara Minimum." },
  { "en": "Apa Itu Holding Current Pada Relay?", "id": "Arus Minimal Menahan Kontak." },
  { "en": "Apa Itu Drop Out Current Pada Relay?", "id": "Arus Saat Kontak Terlepas." },
  { "en": "Mana Lebih Besar Arus Pick Up Atau Drop Out?", "id": "Arus Pick Up Lebih Besar." },
  { "en": "Apa Itu Epstein Square?", "id": "Alat Uji Rugi Inti Besi." },
  { "en": "Apa Kegunaan Utama Epstein Square?", "id": "Mengukur Rugi Histeresis Dan Eddy." },
  { "en": "Apa Itu Ballistic Galvanometer?", "id": "Alat Ukur Muatan Atau Fluks." },
  { "en": "Apa Satuan Konduktansi Magnetik?", "id": "Henry." },
  { "en": "Apa Istilah Lain Untuk Permeance?", "id": "Daya Hantar Magnet." },
  { "en": "Apa Itu Reluktivitas?", "id": "Kebalikan Dari Permeabilitas." },
  { "en": "Apa Satuan Reluktivitas?", "id": "Meter Per Henry." },
  { "en": "Apa Itu Faktor Laminasi?", "id": "Rasio Volume Besi Terhadap Total." },
  { "en": "Apa Pengaruh Karat Antar Laminasi?", "id": "Meningkatkan Arus Eddy Antar Pelat." },
  { "en": "Apa Itu Grain Oriented Steel?", "id": "Baja Dengan Butiran Searah." },
  { "en": "Apa Keuntungan Grain Oriented Steel?", "id": "Permeabilitas Tinggi Pada Arah Gilingan." },
  { "en": "Apa Itu Non Oriented Steel?", "id": "Sifat Magnetik Sama Segala Arah." },
  { "en": "Dimana Non Oriented Steel Digunakan?", "id": "Pada Motor Listrik Berputar." },
  { "en": "Dimana Grain Oriented Steel Digunakan?", "id": "Pada Inti Transformator Daya." },
  { "en": "Apa Itu Magnetostriksi Positif?", "id": "Bahan Memanjang Searah Medan." },
  { "en": "Apa Itu Magnetostriksi Negatif?", "id": "Bahan Memendek Searah Medan." },
  { "en": "Nikel Termasuk Jenis Magnetostriksi Apa?", "id": "Magnetostriksi Negatif." },
  { "en": "Besi Termasuk Jenis Magnetostriksi Apa?", "id": "Magnetostriksi Positif." },
  { "en": "Apa Itu Remanence Magnetik?", "id": "Nilai B Saat H Nol." },
  { "en": "Apa Beda Remanence Dan Retentivitas?", "id": "Remanence Tergantung Nilai Awal Saturasi." },
  { "en": "Apa Itu Energi Koersif?", "id": "Energi Untuk Menghilangkan Magnetisasi." },
  { "en": "Apa Itu Flux Linkage?", "id": "Hasil Kali Lilitan Dan Fluks." },
  { "en": "Apa Satuan Flux Linkage?", "id": "Weber Turns." },
  { "en": "Bagaimana Menghitung Induktansi Dari Flux Linkage?", "id": "Flux Linkage Dibagi Arus." },
  { "en": "Apa Itu Skin Effect Pada Inti Magnet?", "id": "Fluks Terkonsentrasi Di Permukaan." },
  { "en": "Kapan Skin Effect Magnetik Terjadi?", "id": "Pada Frekuensi Sangat Tinggi." },
  { "en": "Bagaimana Mengatasi Skin Effect Magnetik?", "id": "Menggunakan Inti Serbuk Atau Ferrite." },
  { "en": "Apa Itu Serbuk Besi Atau Iron Powder?", "id": "Inti Magnet Dari Partikel Terisolasi." },
  { "en": "Apa Kelebihan Inti Serbuk Besi?", "id": "Rugi Eddy Current Sangat Rendah." },
  { "en": "Apa Itu Permalloy?", "id": "Paduan Besi Dan Nikel." },
  { "en": "Apa Keunggulan Utama Permalloy?", "id": "Permeabilitas Awal Sangat Tinggi." },
  { "en": "Apa Itu Supermalloy?", "id": "Permalloy Dengan Tambahan Molybdenum." },
  { "en": "Apa Itu Alnico?", "id": "Paduan Aluminium Nikel Kobalt." },
  { "en": "Apa Keunggulan Alnico?", "id": "Stabilitas Suhu Yang Sangat Baik." },
  { "en": "Apa Kelemahan Alnico?", "id": "Koersivitas Rendah Mudah Demagnetisasi." },
  { "en": "Apa Itu Magnet Neodymium Iron Boron?", "id": "Magnet Permanen Terkuat Saat Ini." },
  { "en": "Apa Kelemahan Magnet Neodymium?", "id": "Rentan Korosi Dan Suhu Rendah." },
  { "en": "Apa Itu Samarium Cobalt?", "id": "Magnet Tanah Jarang Tahan Panas." },
  { "en": "Kapan Menggunakan Samarium Cobalt?", "id": "Aplikasi Suhu Tinggi Ekstrem." },
  { "en": "Apa Itu Lodestone?", "id": "Magnet Alami Dari Mineral Magnetite." },
  { "en": "Apa Itu Kutub Konsekuen?", "id": "Kutub Yang Terbentuk Antara Dua Kutub." },
  { "en": "Apa Itu Magnetic Keeper?", "id": "Besi Penutup Kutub Magnet U." },
  { "en": "Apa Fungsi Magnetic Keeper?", "id": "Menjaga Kekuatan Magnet Saat Disimpan." },
  { "en": "Apa Itu Magnetic Levitation (Maglev)?", "id": "Melayang Menggunakan Gaya Tolak Magnet." },
  { "en": "Apa Itu Diamagnetic Levitation?", "id": "Melayang Di Atas Bahan Diamagnetik." },
  { "en": "Apa Syarat Terjadinya Induksi Elektromagnetik?", "id": "Ada Perubahan Fluks Terhadap Waktu." },
  { "en": "Apa Itu GGL Gerak (Motional EMF)?", "id": "GGL Akibat Konduktor Memotong Fluks." },
  { "en": "Rumus GGL Gerak Pada Kawat Lurus?", "id": "B Kali L Kali V." },
  { "en": "V Dalam Rumus GGL Gerak Adalah?", "id": "Kecepatan Gerak Konduktor." },
  { "en": "Apa Itu Rugi Tembaga Pada Induktor?", "id": "Panas Akibat Resistansi Kawat Lilitan." },
  { "en": "Bagaimana Mengurangi Rugi Tembaga?", "id": "Menggunakan Kawat Diameter Lebih Besar." },
  { "en": "Apa Itu Lilitan Bifilar?", "id": "Lilitan Non Induktif." },
  { "en": "Bagaimana Cara Membuat Lilitan Bifilar?", "id": "Kawat Dilipat Dua Lalu Digulung." },
  { "en": "Apa Tujuan Lilitan Bifilar?", "id": "Menghilangkan Medan Magnet Diri." },
  { "en": "Apa Itu Konstanta Waktu Induktor?", "id": "Waktu Arus Mencapai Enam Puluh Persen." },
  { "en": "Rumus Konstanta Waktu Rangkaian RL Seri?", "id": "L Dibagi R." },
  { "en": "Apa Satuan Konstanta Waktu?", "id": "Detik." },
  { "en": "Apa Yang Terjadi Saat Saklar Induktor Dibuka?", "id": "Tegangan Lonjakan Tinggi Terjadi." },
  { "en": "Apa Itu Dioda Flyback?", "id": "Pengaman Lonjakan Tegangan Induktor." },
  { "en": "Dimana Dioda Flyback Pasang?", "id": "Paralel Terbalik Dengan Induktor." },
  { "en": "Apa Fungsi Snubber Circuit?", "id": "Meredam Lonjakan Tegangan Transien." },
  { "en": "Apa Itu Komponen Parasitik Induktor?", "id": "Kapasitansi Antar Lilitan." },
  { "en": "Apa Efek Kapasitansi Parasitik?", "id": "Resonansi Diri Pada Frekuensi Tinggi." },
  { "en": "Apa Itu Self Resonant Frequency?", "id": "Frekuensi Dimana Induktor Jadi Kapasitif." },
  { "en": "Apa Itu Core Saturation?", "id": "Inti Tidak Bisa Menambah Fluks." },
  { "en": "Apa Tanda Fisik Induktor Saturasi?", "id": "Arus Melonjak Dan Induktor Panas." },
  { "en": "Apa Itu Permeabilitas Diferensial?", "id": "Kemiringan Kurva B-H Pada Titik Tertentu." },
  { "en": "Apa Itu Permeabilitas Inkremental?", "id": "Permeabilitas Saat Ada Bias DC." },
  { "en": "Mengapa Induktor Filter Butuh Celah Udara?", "id": "Mencegah Saturasi Akibat Arus DC." },
  { "en": "Apa Itu Tesla Meter?", "id": "Alat Ukur Kekuatan Medan Magnet." },
  { "en": "Satu Tesla Sama Dengan Berapa Mililesla?", "id": "Seribu Militesla." },
  { "en": "Satu Tesla Sama Dengan Berapa Mikrotesla?", "id": "Satu Juta Mikrotesla." },
  { "en": "Berapa Medan Magnet Bumi Rata Rata?", "id": "Sekitar Lima Puluh Mikrotesla." },
  { "en": "Apa Itu Inklinasi Magnetik?", "id": "Sudut Medan Magnet Dengan Horizontal." },
  { "en": "Apa Itu Deklinasi Magnetik?", "id": "Beda Utara Magnet Dan Sejati." },
  { "en": "Apa Itu Magnetic Screening?", "id": "Melindungi Alat Dari Medan Magnet." },
  { "en": "Prinsip Dasar Generator Listrik Adalah?", "id": "Konduktor Memotong Garis Gaya Magnet." },
  { "en": "Prinsip Dasar Motor Listrik Adalah?", "id": "Interaksi Dua Medan Magnet." },
  { "en": "Apa Arti Luas Area Loop Histeresis?", "id": "Energi Yang Hilang Per Siklus." },
  { "en": "Bahan Dengan Loop Histeresis Sempit Disebut?", "id": "Bahan Magnetik Lunak." },
  { "en": "Bahan Dengan Loop Histeresis Lebar Disebut?", "id": "Bahan Magnetik Keras." },
  { "en": "Apa Efek Celah Udara Pada Induktansi?", "id": "Menurunkan Nilai Induktansi Total." },
  { "en": "Apa Efek Celah Udara Pada Arus Saturasi?", "id": "Meningkatkan Batas Arus Saturasi." },
  { "en": "Apa Itu Reluktansi Seri Ekuivalen?", "id": "Penjumlahan Reluktansi Semua Bagian Seri." },
  { "en": "Apa Itu Tegangan Magnetik Jatuh?", "id": "Perkalian Fluks Dengan Reluktansi." },
  { "en": "Jumlah Tegangan Magnetik Jatuh Sama Dengan?", "id": "Total Gaya Gerak Magnet Sumber." },
  { "en": "Apa Itu Reactance Leakage Atau Reaktansi Bocor?", "id": "Hambatan Akibat Fluks Yang Bocor." },
  { "en": "Apa Efek Reaktansi Bocor Pada Trafo?", "id": "Menyebabkan Jatuh Tegangan Output." },
  { "en": "Apa Itu Fluks Sisa Atau Residual Flux?", "id": "Fluks Tertinggal Saat Arus Nol." },
  { "en": "Apa Kegunaan Fluks Sisa Pada Generator?", "id": "Membangkitkan Tegangan Awal Tanpa Baterai." },
  { "en": "Apa Itu Self Excited Generator?", "id": "Generator Yang Memanfaatkan Fluks Sisa." },
  { "en": "Apa Itu Flashing The Field?", "id": "Memulihkan Fluks Sisa Yang Hilang." },
  { "en": "Apa Itu Efek Barkhausen?", "id": "Lompatan Kecil Saat Magnetisasi Berubah." },
  { "en": "Apa Bukti Fisik Efek Barkhausen?", "id": "Bunyi Desis Pada Speaker Penguat." },
  { "en": "Apa Itu Gyromagnetic Ratio?", "id": "Rasio Momen Magnetik Terhadap Momentum." },
  { "en": "Apa Itu Larmor Precession?", "id": "Putaran Momen Magnetik Dalam Medan." },
  { "en": "Apa Dasar Teknologi MRI (Magnetic Resonance Imaging)?", "id": "Resonansi Inti Atom Hidrogen." },
  { "en": "Berapa Kuat Medan Magnet Mesin MRI?", "id": "Biasanya Satu Hingga Tiga Tesla." },
  { "en": "Apa Itu Fluxgate Magnetometer?", "id": "Sensor Arah Medan Magnet Sensitif." },
  { "en": "Apa Itu SQUID Magnetometer?", "id": "Sensor Magnet Paling Sensitif Didunia." },
  { "en": "SQUID Singkatan Dari Apa?", "id": "Superconducting Quantum Interference Device." },
  { "en": "Apa Itu Giant Magnetoresistance (GMR)?", "id": "Perubahan Resistansi Besar Akibat Magnet." },
  { "en": "Dimana Teknologi GMR (Giant Magnetoresistance) Dipakai?", "id": "Head Pembaca Hard Disk Drive." },
  { "en": "Apa Itu Magnetokalorik Effect?", "id": "Perubahan Suhu Saat Dimagnetisasi." },
  { "en": "Aplikasi Efek Magnetokalorik Adalah?", "id": "Pendingin Magnetik Tanpa Kompresor." },
  { "en": "Apa Itu Ferrofluid?", "id": "Cairan Yang Tertarik Medan Magnet." },
  { "en": "Apa Komposisi Ferrofluid?", "id": "Nanopartikel Besi Dalam Pelumas." },
  { "en": "Apa Kegunaan Ferrofluid Pada Speaker?", "id": "Mendinginkan Voice Coil Speaker." },
  { "en": "Apa Itu Teras Toroida?", "id": "Inti Magnet Berbentuk Donat." },
  { "en": "Mengapa Toroida Minim Interferensi?", "id": "Fluks Terkunci Di Dalam Inti." },
  { "en": "Apa Itu Rogowski Coil?", "id": "Sensor Arus AC Fleksibel." },
  { "en": "Apakah Rogowski Coil Memiliki Inti Besi?", "id": "Tidak, Menggunakan Inti Udara." },
  { "en": "Apa Kelebihan Rogowski Coil?", "id": "Tidak Mengalami Saturasi Magnetik." },
  { "en": "Apa Output Dari Rogowski Coil?", "id": "Tegangan Sebanding Turunan Arus." },
  { "en": "Apa Itu Linear Variable Differential Transformer (LVDT)?", "id": "Sensor Posisi Berbasis Induksi Magnet." },
  { "en": "Apa Bagian Bergerak Pada LVDT?", "id": "Inti Besi Di Tengah Kumparan." },
  { "en": "Apa Prinsip Kerja LVDT?", "id": "Perubahan Kopling Magnetik Antar Kumparan." },
  { "en": "Apa Itu Resolver Pada Motor?", "id": "Sensor Sudut Putaran Rotor." },
  { "en": "Apa Itu Tacho Generator?", "id": "Generator Kecil Pengukur Kecepatan." },
  { "en": "Apa Itu Magnetic Amplifier?", "id": "Penguat Sinyal Menggunakan Saturasi Inti." },
  { "en": "Kapan Magnetic Amplifier Populer?", "id": "Sebelum Era Transistor Ditemukan." },
  { "en": "Apa Itu Transducer Magnetik?", "id": "Pengubah Besaran Fisik Ke Sinyal." },
  { "en": "Apa Itu Pickup Gitar Listrik?", "id": "Transducer Magnetik Merasakan Getaran Senar." },
  { "en": "Bagaimana Pickup Gitar Bekerja?", "id": "Senar Logam Mengganggu Medan Magnet." },
  { "en": "Apa Itu Voice Coil Motor?", "id": "Aktuator Linier Presisi Tinggi." },
  { "en": "Dimana Voice Coil Motor Digunakan?", "id": "Penggerak Lensa Kamera Fokus." },
  { "en": "Apa Itu Stepper Motor?", "id": "Motor Bergerak Dalam Langkah Diskrit." },
  { "en": "Apa Peran Magnet Pada Stepper Motor?", "id": "Mengunci Rotor Pada Posisi Tertentu." },
  { "en": "Apa Itu Detent Torque?", "id": "Torsi Penahan Saat Motor Mati." },
  { "en": "Apa Itu BLDC (Brushless DC Motor)?", "id": "Motor DC Tanpa Sikat Karbon." },
  { "en": "Apa Yang Berputar Pada BLDC Motor?", "id": "Magnet Permanen Sebagai Rotor." },
  { "en": "Apa Itu Back EMF (Electromotive Force)?", "id": "GGL Lawan Arah Tegangan Sumber." },
  { "en": "Apa Penyebab Terjadinya Back EMF?", "id": "Putaran Rotor Memotong Fluks." },
  { "en": "Apa Fungsi Back EMF Pada Motor?", "id": "Membatasi Arus Jangkar Motor." },
  { "en": "Kapan Back EMF Bernilai Nol?", "id": "Saat Motor Diam Atau Ditahan." },
  { "en": "Apa Itu Magnetic Bearing?", "id": "Bantalan Tanpa Kontak Fisik." },
  { "en": "Apa Keuntungan Magnetic Bearing?", "id": "Tanpa Gesekan Dan Tanpa Pelumas." },
  { "en": "Apa Itu Halbach Array?", "id": "Susunan Magnet Memperkuat Satu Sisi." },
  { "en": "Apa Keunikan Halbach Array?", "id": "Sisi Lain Hampir Tanpa Medan." },
  { "en": "Aplikasi Halbach Array Adalah?", "id": "Kulkas Magnet Dan Kereta Maglev." },
  { "en": "Apa Itu Kawat Email Atau Enamel?", "id": "Kawat Tembaga Berlapis Isolator Tipis." },
  { "en": "Mengapa Kawat Magnet Harus Berisolasi?", "id": "Mencegah Hubung Singkat Antar Lilitan." },
  { "en": "Apa Itu Fill Factor Kawat?", "id": "Rasio Tembaga Terhadap Jendela Inti." },
  { "en": "Apa Itu Proximity Effect?", "id": "Arus Terdesak Akibat Konduktor Tetangga." },
  { "en": "Apa Beda Skin Effect Dan Proximity?", "id": "Skin Diri Sendiri, Proximity Tetangga." },
  { "en": "Apa Itu Litz Wire?", "id": "Kawat Anyaman Banyak Serabut." },
  { "en": "Apa Fungsi Litz Wire?", "id": "Mengurangi Skin Effect Frekuensi Tinggi." },
  { "en": "Apa Itu Inti C-Core?", "id": "Inti Pita Gulung Dipotong Dua." },
  { "en": "Apa Itu Inti E-I?", "id": "Laminasi Bentuk Huruf E I." },
  { "en": "Apa Keuntungan Inti E-I?", "id": "Murah Dan Mudah Dirakit." },
  { "en": "Apa Kelemahan Inti E-I?", "id": "Banyak Celah Udara Sambungan." },
  { "en": "Apa Itu Pot Core?", "id": "Inti Ferit Menutup Seluruh Kumparan." },
  { "en": "Apa Keuntungan Pot Core?", "id": "Shielding Sangat Baik." },
  { "en": "Apa Itu Planar Transformer?", "id": "Trafo Tipis Menggunakan PCB." },
  { "en": "Apa Itu Stray Capacitance?", "id": "Kapasitansi Parasit Antar Gulungan." },
  { "en": "Apa Itu Interwinding Capacitance?", "id": "Kapasitansi Antara Primer Dan Sekunder." },
  { "en": "Bagaimana Cara Mengurangi Interwinding Capacitance?", "id": "Menambah Jarak Atau Shielding." },
  { "en": "Apa Itu Electrostatic Shield Pada Trafo?", "id": "Lembaran Tembaga Antara Gulungan." },
  { "en": "Apa Fungsi Electrostatic Shield?", "id": "Memblokir Noise Frekuensi Tinggi." },
  { "en": "Apa Itu Impedansi Magnetik?", "id": "Istilah Lain Untuk Reluktansi AC." },
  { "en": "Apa Itu Permeabilitas Kompleks?", "id": "Permeabilitas Dengan Komponen Rugi." },
  { "en": "Apa Itu Magnetic Viscosity?", "id": "Keterlambatan Perubahan Magnetisasi Waktu." },
  { "en": "Apa Itu Piezomagnetism?", "id": "Magnetisasi Akibat Tekanan Mekanis." },
  { "en": "Apa Itu Magneto-Optic Effect?", "id": "Cahaya Berubah Saat Lewat Magnet." },
  { "en": "Apa Itu Efek Faraday Optik?", "id": "Rotasi Polarisasi Cahaya Oleh Magnet." },
  { "en": "Apa Itu Isolator Optik?", "id": "Alat Satu Arah Untuk Cahaya." },
  { "en": "Apa Itu Gauss Gun Atau Coilgun?", "id": "Penembak Proyektil Menggunakan Solenoida." },
  { "en": "Apa Itu Railgun?", "id": "Penembak Menggunakan Gaya Lorentz." },
  { "en": "Apa Beda Coilgun Dan Railgun?", "id": "Coilgun Pakai Tarikan, Railgun Tolakan." },
  { "en": "Apa Itu Electromagnetic Forming?", "id": "Membentuk Logam Dengan Gaya Magnet." },
  { "en": "Apa Itu Induction Heating?", "id": "Memanaskan Logam Dengan Arus Eddy." },
  { "en": "Apa Syarat Logam Untuk Induction Heating?", "id": "Harus Konduktif Secara Listrik." },
  { "en": "Apakah Plastik Bisa Dipanaskan Induksi?", "id": "Tidak Bisa Karena Isolator." },
  { "en": "Apa Itu Degaussing?", "id": "Menghilangkan Medan Magnet Sisa." },
  { "en": "Bagaimana Cara Melakukan Degaussing?", "id": "Memberi Medan AC Yang Mengecil." },
  { "en": "Dimana Degaussing Sering Dipakai?", "id": "Layar TV Tabung Dan Kapal." },
  { "en": "Apa Tujuan Degaussing Kapal Perang?", "id": "Menghindari Deteksi Ranjau Magnetik." },
  { "en": "Apa Itu Reaksi Jangkar Atau Armature Reaction?", "id": "Distorsi Medan Utama Oleh Arus Jangkar." },
  { "en": "Apa Efek Reaksi Jangkar Terhadap Fluks Utama?", "id": "Melemahkan Dan Membelokkan Fluks Utama." },
  { "en": "Apa Itu Komutasi Pada Mesin Arus Searah?", "id": "Pembalikan Arah Arus Pada Kumparan." },
  { "en": "Apa Penyebab Bunga Api Pada Sikat Motor?", "id": "Kegagalan Proses Komutasi Yang Sempurna." },
  { "en": "Apa Itu Interpole Atau Kutub Bantu?", "id": "Kutub Kecil Untuk Memperbaiki Komutasi." },
  { "en": "Dimana Posisi Interpole Dipasang?", "id": "Di Antara Kutub Magnet Utama." },
  { "en": "Apa Itu Kumparan Kompensasi?", "id": "Lilitan Untuk Menetralkan Reaksi Jangkar." },
  { "en": "Apa Itu Skewing Pada Rotor Motor?", "id": "Memiringkan Alur Rotor Terhadap Poros." },
  { "en": "Apa Tujuan Skewing Pada Rotor?", "id": "Mengurangi Torsi Cogging Dan Kebisingan." },
  { "en": "Apa Itu Cogging Torque?", "id": "Torsi Denyut Akibat Interaksi Slot." },
  { "en": "Apa Itu Magnetic Locking?", "id": "Gigi Rotor Terkunci Dengan Gigi Stator." },
  { "en": "Apa Istilah Lain Untuk Magnetic Locking?", "id": "Crawling Atau Merangkak." },
  { "en": "Apa Itu Slot Harmonics?", "id": "Gelombang Harmonik Akibat Celah Alur." },
  { "en": "Apa Itu Distributed Winding Atau Lilitan Terdistribusi?", "id": "Lilitan Disebar Ke Beberapa Alur." },
  { "en": "Apa Keuntungan Lilitan Terdistribusi?", "id": "Menghasilkan Gelombang GGL Lebih Sinusoidal." },
  { "en": "Apa Itu Concentrated Winding Atau Lilitan Terpusat?", "id": "Semua Lilitan Dalam Satu Alur Besar." },
  { "en": "Apa Itu Pitch Factor Atau Faktor Kisar?", "id": "Rasio Tegangan Lilitan Pendek Dan Penuh." },
  { "en": "Apa Itu Distribution Factor Atau Faktor Distribusi?", "id": "Faktor Pengurang Akibat Penyebaran Lilitan." },
  { "en": "Apa Itu Winding Factor Atau Faktor Lilitan?", "id": "Perkalian Faktor Kisar Dan Faktor Distribusi." },
  { "en": "Apa Itu Fractional Slot Winding?", "id": "Jumlah Alur Bukan Kelipatan Jumlah Kutub." },
  { "en": "Apa Itu Air Gap Power?", "id": "Daya Yang Menyeberang Dari Stator Rotor." },
  { "en": "Apa Itu Magnetic Pull Unbalanced?", "id": "Gaya Tarik Tidak Simetris Pada Rotor." },
  { "en": "Apa Akibat Magnetic Pull Unbalanced?", "id": "Getaran Dan Kerusakan Bantalan Poros." },
  { "en": "Apa Itu Amorphous Metal Atau Logam Amorf?", "id": "Logam Dengan Struktur Atom Tidak Teratur." },
  { "en": "Apa Keunggulan Trafo Inti Amorf?", "id": "Rugi Tanpa Beban Sangat Rendah." },
  { "en": "Apa Itu Nanocrystalline Material?", "id": "Bahan Magnetik Butiran Ukuran Nano." },
  { "en": "Apa Keunggulan Nanocrystalline?", "id": "Permeabilitas Tinggi Di Frekuensi Tinggi." },
  { "en": "Apa Itu Magnetic Aging Atau Penuaan Magnet?", "id": "Penurunan Sifat Magnet Seiring Waktu." },
  { "en": "Apa Faktor Utama Penyebab Penuaan Magnet?", "id": "Suhu Tinggi Dan Guncangan Mekanis." },
  { "en": "Apa Itu Permeabilitas Reversibel?", "id": "Permeabilitas Saat Perubahan Medan Kecil." },
  { "en": "Apa Itu Faktor Demagnetisasi?", "id": "Efek Bentuk Benda Terhadap Medan Internal." },
  { "en": "Bentuk Apa Yang Memiliki Faktor Demagnetisasi Nol?", "id": "Bentuk Cincin Atau Toroida Tertutup." },
  { "en": "Mengapa Magnet Batang Pendek Cepat Lemah?", "id": "Faktor Demagnetisasi Diri Yang Besar." },
  { "en": "Apa Itu Magnetic Chuck?", "id": "Alat Pemegang Benda Kerja Bermagnet." },
  { "en": "Apa Itu Magnetic Separator?", "id": "Pemisah Logam Dari Material Non Logam." },
  { "en": "Apa Prinsip Magnetic Separator?", "id": "Menarik Material Feromagnetik Dengan Magnet." },
  { "en": "Apa Itu Magnetic Clutch Atau Kopling Magnet?", "id": "Penghubung Poros Tanpa Kontak Fisik." },
  { "en": "Apa Keuntungan Kopling Magnet?", "id": "Mencegah Kerusakan Saat Beban Lebih." },
  { "en": "Apa Itu Magnetic Brake Atau Rem Magnet?", "id": "Pengereman Menggunakan Prinsip Arus Eddy." },
  { "en": "Dimana Rem Magnet Sering Digunakan?", "id": "Kereta Api Dan Alat Olahraga." },
  { "en": "Apa Itu Lifting Magnet?", "id": "Elektromagnet Besar Pengangkat Besi Tua." },
  { "en": "Apa Itu Solenoid Valve Normally Closed?", "id": "Katup Tertutup Saat Tidak Ada Arus." },
  { "en": "Apa Itu Solenoid Valve Normally Open?", "id": "Katup Terbuka Saat Tidak Ada Arus." },
  { "en": "Apa Itu Latching Relay?", "id": "Relay Yang Mengunci Posisi Terakhir." },
  { "en": "Bagaimana Cara Mereset Latching Relay?", "id": "Memberi Pulsa Arus Ke Kumparan Reset." },
  { "en": "Apa Itu Magnetic Blowout?", "id": "Memadamkan Busur Api Dengan Medan Magnet." },
  { "en": "Dimana Magnetic Blowout Digunakan?", "id": "Pada Kontaktor Dan Pemutus Sirkuit DC." },
  { "en": "Apa Itu Flux Focusing?", "id": "Mengarahkan Fluks Ke Area Sempit." },
  { "en": "Bagaimana Cara Melakukan Flux Focusing?", "id": "Menyusun Magnet Dengan Pola Tertentu." },
  { "en": "Apa Itu Flux Shunting?", "id": "Mengalihkan Fluks Ke Jalur Alternatif." },
  { "en": "Apa Fungsi Shunt Magnetik Pada Meteran?", "id": "Kalibrasi Dan Pengaturan Sensitivitas Alat." },
  { "en": "Apa Itu Magnetic Bridge?", "id": "Rangkaian Jembatan Mengukur Sifat Magnet." },
  { "en": "Apa Itu Maxwell Bridge?", "id": "Jembatan Ukur Induktansi Menggunakan Kapasitor." },
  { "en": "Apa Itu Hay Bridge?", "id": "Jembatan Ukur Induktansi Q Tinggi." },
  { "en": "Apa Itu Anderson Bridge?", "id": "Jembatan Ukur Induktansi Presisi Tinggi." },
  { "en": "Apa Itu Owen Bridge?", "id": "Jembatan Ukur Induktansi Rentang Luas." },
  { "en": "Apa Itu Q Factor Pada Induktor?", "id": "Rasio Reaktansi Terhadap Resistansi." },
  { "en": "Induktor Ideal Memiliki Q Factor Berapa?", "id": "Tak Terhingga." },
  { "en": "Apa Itu Core Loss Resistance?", "id": "Resistor Ekuivalen Mewakili Rugi Inti." },
  { "en": "Apa Itu Flux Density Saturation?", "id": "Batas Maksimum Kerapatan Fluks Bahan." },
  { "en": "Berapa Saturasi Besi Silikon Standar?", "id": "Sekitar Dua Tesla." },
  { "en": "Berapa Saturasi Bahan Ferrite?", "id": "Sekitar Nol Koma Tiga Tesla." },
  { "en": "Apa Itu High Flux Core?", "id": "Inti Serbuk Dengan Saturasi Tinggi." },
  { "en": "Apa Itu MPP Core (Molypermalloy Powder)?", "id": "Inti Serbuk Dengan Rugi Terendah." },
  { "en": "Apa Itu Kool Mu Core?", "id": "Inti Serbuk Biaya Rendah." },
  { "en": "Apa Warna Khas Inti Ferrite?", "id": "Abu Abu Gelap Atau Hitam." },
  { "en": "Apa Warna Khas Inti Besi Bubuk?", "id": "Sering Diberi Kode Warna Cat." },
  { "en": "Kuning Putih Adalah Kode Warna Untuk?", "id": "Inti Besi Bubuk Material 26." },
  { "en": "Apa Itu Magnetic Flowmeter?", "id": "Pengukur Aliran Cairan Konduktif." },
  { "en": "Prinsip Magnetic Flowmeter Adalah?", "id": "Hukum Induksi Faraday Pada Cairan." },
  { "en": "Apa Syarat Cairan Pada Magnetic Flowmeter?", "id": "Harus Bisa Menghantarkan Listrik." },
  { "en": "Apa Itu Flux Pen?", "id": "Alat Deteksi Medan Magnet Sederhana." },
  { "en": "Apa Itu Pole Piece?", "id": "Besi Pembentuk Distribusi Medan Magnet." },
  { "en": "Apa Itu Yoke Atau Gandar Magnet?", "id": "Kerangka Luar Penutup Rangkaian Magnet." },
  { "en": "Apa Fungsi Yoke Pada Mesin DC?", "id": "Jalan Balik Fluks Dan Pelindung." },
  { "en": "Apa Itu Stray Flux Pada Trafo?", "id": "Fluks Liar Yang Menimbulkan Gangguan." },
  { "en": "Apa Akibat Stray Flux Pada Tangki Trafo?", "id": "Pemanasan Lokal Pada Dinding Tangki." },
  { "en": "Apa Itu Inrush Current Pada Trafo?", "id": "Lonjakan Arus Saat Trafo Dinyalakan." },
  { "en": "Apa Penyebab Inrush Current?", "id": "Saturasi Inti Sesaat Saat Start." },
  { "en": "Kapan Inrush Current Terburuk Terjadi?", "id": "Saat Tegangan Nol Arus Nol." },
  { "en": "Apa Itu Remanence Flux Density?", "id": "Kerapatan Fluks Sisa Tanpa Arus." },
  { "en": "Apa Itu Recoil Permeability?", "id": "Permeabilitas Rata Rata Siklus Kecil." },
  { "en": "Apa Itu Single Sheet Tester?", "id": "Alat Uji Lembaran Baja Magnetik." },
  { "en": "Apa Itu Rogowski Chatter?", "id": "Bukan Istilah Umum Teknik Elektro." },
  { "en": "Apa Itu Magnetic Stirrer?", "id": "Pengaduk Cairan Menggunakan Medan Magnet." },
  { "en": "Bagaimana Cara Kerja Magnetic Stirrer?", "id": "Magnet Berputar Menggerakkan Batang Pengaduk." },
  { "en": "Apa Itu Flux Guide?", "id": "Bahan Penuntun Arah Fluks." },
  { "en": "Apa Itu Magnetic Core Memory?", "id": "Memori Komputer Kuno Cincin Ferit." },
  { "en": "Apa Prinsip Magnetic Core Memory?", "id": "Arah Magnetisasi Menyimpan Bit Data." },
  { "en": "Apa Itu Bubble Memory?", "id": "Memori Menggunakan Gelembung Magnetik." },
  { "en": "Apa Itu Spintronics?", "id": "Elektronika Berbasis Spin Elektron." },
  { "en": "Apa Itu Magnetoresistive RAM (MRAM)?", "id": "Memori Non Volatile Berbasis Magnet." },
  { "en": "Apa Kelebihan MRAM Dibanding RAM Biasa?", "id": "Data Tidak Hilang Saat Listrik Mati." },
  { "en": "Apa Itu Torsi Reluktansi?", "id": "Torsi Akibat Perbedaan Reluktansi Rotor." },
  { "en": "Apa Itu Alignment Torque?", "id": "Torsi Menyelaraskan Momen Magnetik." },
  { "en": "Apa Hubungan Arus Dan Medan H?", "id": "Medan H Hanya Bergantung Arus." },
  { "en": "Apa Hubungan Bahan Dan Medan B?", "id": "Medan B Sangat Bergantung Jenis Bahan." },
  { "en": "Apa Itu Ferrite Bead?", "id": "Komponen Pasif Peredam Frekuensi Tinggi." },
  { "en": "Apa Fungsi Ferrite Bead Pada Kabel?", "id": "Memblokir Interferensi Elektromagnetik Atau EMI." },
  { "en": "Ferrite Bead Bekerja Sebagai Apa?", "id": "Resistor Frekuensi Tinggi Disipatif." },
  { "en": "Apa Itu Common Mode Choke?", "id": "Induktor Ganda Meredam Noise Bersama." },
  { "en": "Dimana Common Mode Choke Dipasang?", "id": "Pada Input Daya Power Supply." },
  { "en": "Apa Itu Differential Mode Noise?", "id": "Gangguan Pada Satu Jalur Konduktor." },
  { "en": "Apa Itu Saturable Reactor?", "id": "Induktor Dengan Inti Mudah Jenuh." },
  { "en": "Apa Fungsi Saturable Reactor?", "id": "Mengontrol Arus AC Dengan Arus DC." },
  { "en": "Apa Itu Ferroresonant Transformer?", "id": "Trafo Tegangan Konstan Berbasis Saturasi." },
  { "en": "Apa Kelebihan Ferroresonant Transformer?", "id": "Output Stabil Walau Input Berfluktuasi." },
  { "en": "Apa Itu Magnetic Shunt Reactor?", "id": "Reaktor Dengan Celah Udara Magnetik." },
  { "en": "Apa Itu Burr Pada Laminasi Inti?", "id": "Sisa Potongan Tajam Di Pinggir Pelat." },
  { "en": "Mengapa Burr Harus Dihilangkan?", "id": "Mencegah Hubung Singkat Antar Laminasi." },
  { "en": "Apa Itu Proses Annealing Pada Inti?", "id": "Pemanasan Untuk Mengembalikan Sifat Magnetik." },
  { "en": "Mengapa Annealing Diperlukan Setelah Pemotongan?", "id": "Menghilangkan Tegangan Mekanis Akibat Potongan." },
  { "en": "Apa Itu Stacking Factor?", "id": "Persentase Besi Murni Dalam Tumpukan Inti." },
  { "en": "Apa Penyebab Stacking Factor Rendah?", "id": "Isolasi Terlalu Tebal Atau Pelat Bengkok." },
  { "en": "Apa Itu Stepped Core Pada Trafo?", "id": "Tumpukan Inti Membentuk Penampang Lingkaran." },
  { "en": "Apa Tujuan Membuat Stepped Core?", "id": "Menghemat Panjang Kawat Tembaga Kumparan." },
  { "en": "Apa Itu Cooling Duct Pada Inti?", "id": "Celah Ventilasi Pendingin Di Dalam Inti." },
  { "en": "Apa Itu Magnetic Slot Wedge?", "id": "Penutup Alur Stator Berbahan Magnetik." },
  { "en": "Apa Fungsi Magnetic Slot Wedge?", "id": "Mengurangi Harmonisa Dan Rugi Permukaan." },
  { "en": "Apa Itu Carter Coefficient?", "id": "Faktor Koreksi Untuk Celah Alur." },
  { "en": "Apa Kegunaan Carter Coefficient?", "id": "Menghitung Reluktansi Efektif Celah Udara." },
  { "en": "Apa Itu Fringing Coefficient?", "id": "Rasio Fluks Celah Total Dan Geometris." },
  { "en": "Apa Itu Magnetic Pull?", "id": "Gaya Tarik Menarik Kutub Magnet." },
  { "en": "Apa Itu Maxwell Stress Tensor?", "id": "Metode Menghitung Gaya Medan Elektromagnetik." },
  { "en": "Apa Itu Virtual Work Method?", "id": "Metode Energi Menghitung Gaya Magnet." },
  { "en": "Apa Itu Coenergy Dalam Rangkaian Magnet?", "id": "Area Di Bawah Kurva Magnetisasi." },
  { "en": "Apa Guna Coenergy?", "id": "Mempermudah Perhitungan Gaya Mekanis Magnet." },
  { "en": "Apa Itu Permanent Magnet Moving Coil?", "id": "Mekanisme Dasar Alat Ukur Analog." },
  { "en": "Apa Singkatan PMMC?", "id": "Permanent Magnet Moving Coil." },
  { "en": "Apa Sifat Skala PMMC?", "id": "Linear Terhadap Arus Yang Diukur." },
  { "en": "Apa Itu Moving Iron Instrument?", "id": "Alat Ukur Besi Putar." },
  { "en": "Apa Kelebihan Moving Iron Instrument?", "id": "Bisa Mengukur AC Dan DC." },
  { "en": "Apa Itu Repulsion Type Moving Iron?", "id": "Jarum Bergerak Karena Tolakan Magnet." },
  { "en": "Apa Itu Attraction Type Moving Iron?", "id": "Jarum Bergerak Karena Tarikan Magnet." },
  { "en": "Apa Itu Wiegand Sensor?", "id": "Sensor Pulsa Magnetik Tanpa Daya Luar." },
  { "en": "Apa Itu Kawat Wiegand?", "id": "Kawat Komposit Dengan Histeresis Unik." },
  { "en": "Apa Itu Anisotropic Magnetoresistance (AMR)?", "id": "Resistansi Berubah Sesuai Sudut Medan." },
  { "en": "Apa Itu Tunnel Magnetoresistance (TMR)?", "id": "Efek Kuantum Pada Sambungan Terowongan Magnet." },
  { "en": "Dimana Sensor TMR Digunakan?", "id": "Sensor Sudut Kemudi Mobil Modern." },
  { "en": "Apa Itu Fluxgate Compass?", "id": "Kompas Elektronik Berbasis Saturasi Inti." },
  { "en": "Apa Itu Proton Precession Magnetometer?", "id": "Alat Ukur Medan Magnet Bumi Presisi." },
  { "en": "Apa Itu Overbeck Effect?", "id": "Variasi Efek Peltier Dalam Medan Magnet." },
  { "en": "Apa Itu Nernst Effect?", "id": "Tegangan Silang Akibat Gradien Suhu." },
  { "en": "Apa Itu Ettingshausen Effect?", "id": "Beda Suhu Akibat Arus Dan Magnet." },
  { "en": "Apa Itu Righi Leduc Effect?", "id": "Analogi Hall Effect Untuk Aliran Panas." },
  { "en": "Apa Itu Magnetic Monopole Problem?", "id": "Persoalan Tidak Adanya Kutub Tunggal." },
  { "en": "Apa Itu Tesla Coil?", "id": "Trafo Resonansi Tegangan Sangat Tinggi." },
  { "en": "Apakah Tesla Coil Menggunakan Inti Besi?", "id": "Tidak, Menggunakan Inti Udara." },
  { "en": "Apa Itu Coupling Coefficient K?", "id": "Ukuran Efisiensi Transfer Fluks Trafo." },
  { "en": "Berapa Nilai K Trafo Ideal?", "id": "Satu." },
  { "en": "Berapa Nilai K Trafo Inti Udara?", "id": "Sangat Rendah, Biasanya Nol Koma Satu." },
  { "en": "Apa Itu Leakage Inductance?", "id": "Induktansi Akibat Fluks Yang Bocor." },
  { "en": "Apa Itu Magnetizing Inductance?", "id": "Induktansi Utama Pembentuk Fluks Bersama." },
  { "en": "Apa Hubungan Reluktansi Dan Panjang Jalur?", "id": "Berbanding Lurus Dengan Panjang Jalur." },
  { "en": "Apa Hubungan Reluktansi Dan Luas Penampang?", "id": "Berbanding Terbalik Dengan Luas Penampang." },
  { "en": "Apa Itu Solenoida Bistabil?", "id": "Solenoida Dengan Posisi Terkunci Magnet Permanen." },
  { "en": "Apa Itu Rotary Solenoid?", "id": "Solenoida Gerakan Putar Terbatas." },
  { "en": "Bagaimana Cara Kerja Rotary Solenoid?", "id": "Bola Baja Pada Alur Miring." },
  { "en": "Apa Itu Proportional Solenoid?", "id": "Posisi Plunger Sebanding Dengan Arus." },
  { "en": "Dimana Proportional Solenoid Digunakan?", "id": "Katup Kontrol Hidrolik Presisi." },
  { "en": "Apa Itu Voice Coil Actuator?", "id": "Penggerak Geser Sangat Cepat." },
  { "en": "Apa Itu Magnetic Suspension?", "id": "Menahan Benda Melayang Dengan Magnet." },
  { "en": "Apa Itu Electrodynamic Suspension (EDS)?", "id": "Levitasi Maglev Menggunakan Tolakan Induksi." },
  { "en": "Apa Itu Electromagnetic Suspension (EMS)?", "id": "Levitasi Maglev Menggunakan Tarikan Magnet." },
  { "en": "Apa Itu Halbach Cylinder?", "id": "Silinder Magnet Dengan Medan Terpusat." },
  { "en": "Apa Kegunaan Halbach Cylinder?", "id": "Motor Brushless Efisiensi Tinggi." },
  { "en": "Apa Itu Soft Magnetic Composite (SMC)?", "id": "Serbuk Besi Terisolasi Yang Ditekan." },
  { "en": "Apa Kelebihan Material SMC?", "id": "Bentuk 3D Kompleks Dan Isotropik." },
  { "en": "Apa Itu Metglas?", "id": "Merek Dagang Logam Amorf Pita." },
  { "en": "Apa Itu Permendur?", "id": "Paduan Kobalt Besi Saturasi Tertinggi." },
  { "en": "Berapa Saturasi Fluks Permendur?", "id": "Sekitar Dua Koma Empat Tesla." },
  { "en": "Dimana Permendur Digunakan?", "id": "Generator Pesawat Dan Kutub Magnet." },
  { "en": "Apa Itu Mumetal?", "id": "Paduan Nikel Tinggi Permeabilitas Ekstrem." },
  { "en": "Apa Kelemahan Mumetal?", "id": "Sangat Sensitif Terhadap Guncangan Mekanis." },
  { "en": "Apa Itu Sendust?", "id": "Paduan Besi Silikon Aluminium." },
  { "en": "Apa Kelebihan Sendust?", "id": "Keras Dan Tahan Aus." },
  { "en": "Dimana Sendust Digunakan?", "id": "Head Perekam Audio Video." },
  { "en": "Apa Itu Magnetic Tape?", "id": "Pita Plastik Berlapis Partikel Magnet." },
  { "en": "Apa Bahan Magnetik Pada Kartu Kredit?", "id": "Oksida Besi Atau Barium Ferrite." },
  { "en": "Apa Itu Jalur High Coercivity (HiCo)?", "id": "Strip Magnet Hitam Kartu Kredit." },
  { "en": "Apa Itu Jalur Low Coercivity (LoCo)?", "id": "Strip Magnet Coklat Tiket Parkir." },
  { "en": "Mana Lebih Awet HiCo Atau LoCo?", "id": "HiCo Lebih Tahan Lama." },
  { "en": "Apa Itu Magnetic Ink Character Recognition?", "id": "Teknologi Baca Teks Tinta Magnetik." },
  { "en": "Apa Singkatan MICR?", "id": "Magnetic Ink Character Recognition." },
  { "en": "Dimana MICR Sering Digunakan?", "id": "Pada Bagian Bawah Cek Bank." },
  { "en": "Apa Itu Geomagnetisme?", "id": "Studi Tentang Medan Magnet Bumi." },
  { "en": "Apa Itu Paleomagnetisme?", "id": "Rekaman Magnetik Pada Batuan Purba." },
  { "en": "Apa Itu Magnetic Reversal?", "id": "Pembalikan Kutub Utara Selatan Bumi." },
  { "en": "Berapa Periode Pembalikan Kutub Bumi?", "id": "Ratusan Ribu Tahun Sekali." },
  { "en": "Apa Itu Sabuk Van Allen?", "id": "Jebakan Partikel Bermuatan Oleh Bumi." },
  { "en": "Apa Peran Magnetosfer Bumi?", "id": "Melindungi Bumi Dari Angin Matahari." },
  { "en": "Apa Itu Aurora Borealis?", "id": "Cahaya Kutub Utara Akibat Magnetosfer." },
  { "en": "Apa Itu Aurora Australis?", "id": "Cahaya Kutub Selatan Akibat Magnetosfer." },
  { "en": "Apa Itu Badai Magnetik?", "id": "Gangguan Magnetosfer Akibat Matahari." },
  { "en": "Apa Dampak Badai Magnetik?", "id": "Gangguan Komunikasi Radio Dan GPS." },
  { "en": "Apa Itu Aturan Dot Convention?", "id": "Menandai Polaritas Relatif Kumparan Trafo." },
  { "en": "Apa Arti Dot Pada Terminal Kumparan?", "id": "Arus Masuk Menghasilkan Fluks Positif." },
  { "en": "Apa Itu Trafo Tipe Cangkang?", "id": "Inti Besi Mengelilingi Kumparan Tembaga." },
  { "en": "Apa Itu Trafo Tipe Inti?", "id": "Kumparan Tembaga Mengelilingi Inti Besi." },
  { "en": "Apa Kelebihan Trafo Tipe Cangkang?", "id": "Perlindungan Mekanis Kumparan Lebih Baik." },
  { "en": "Apa Itu Sambungan Miter Pada Inti?", "id": "Potongan Sudut Empat Puluh Lima Derajat." },
  { "en": "Apa Tujuan Sambungan Miter?", "id": "Mengurangi Reluktansi Pada Sudut Inti." },
  { "en": "Apa Itu Sambungan Tumpu Atau Butt Joint?", "id": "Sambungan Lurus Antar Plat Inti." },
  { "en": "Apa Itu Step Lap Joint?", "id": "Sambungan Bertangga Untuk Mengurangi Kebisingan." },
  { "en": "Apa Itu Limb Atau Leg Trafo?", "id": "Bagian Vertikal Inti Tempat Kumparan." },
  { "en": "Apa Itu Yoke Pada Trafo?", "id": "Bagian Horizontal Penutup Rangkaian Magnet." },
  { "en": "Apa Itu Window Space Factor?", "id": "Rasio Luas Tembaga Terhadap Jendela." },
  { "en": "Harmonisa Apa Yang Dominan Di Trafo?", "id": "Harmonisa Ketiga Akibat Saturasi." },
  { "en": "Apa Dampak Harmonisa Ketiga?", "id": "Arus Netral Menjadi Sangat Besar." },
  { "en": "Apa Itu Zero Sequence Flux?", "id": "Fluks Yang Sefasa Di Ketiga Kaki." },
  { "en": "Apa Itu Fluks Residual?", "id": "Sisa Magnetisme Saat Arus Terputus." },
  { "en": "Bagaimana Cara Menghilangkan Fluks Residual?", "id": "Melakukan Proses Degaussing." },
  { "en": "Apa Itu Potensial Vektor Magnetik?", "id": "Alat Matematis Bantuan Menghitung Medan." },
  { "en": "Apa Simbol Potensial Vektor Magnetik?", "id": "A." },
  { "en": "Apa Nilai Divergensi Medan Magnet?", "id": "Selalu Bernilai Nol." },
  { "en": "Apa Arti Divergensi Nol?", "id": "Tidak Ada Kutub Magnet Tunggal." },
  { "en": "Apa Itu Jari Jari Larmor?", "id": "Radius Putaran Partikel Di Medan Magnet." },
  { "en": "Apa Itu Siklotron?", "id": "Akselerator Partikel Menggunakan Medan Magnet." },
  { "en": "Apa Itu Synchrotron?", "id": "Siklotron Dengan Medan Magnet Berubah." },
  { "en": "Apa Itu Efek Zeeman?", "id": "Pemisahan Garis Spektrum Oleh Magnet." },
  { "en": "Apa Kegunaan Efek Zeeman?", "id": "Mengukur Medan Magnet Bintang." },
  { "en": "Apa Itu Magnetite?", "id": "Mineral Besi Oksida Magnetik Alami." },
  { "en": "Apa Rumus Kimia Magnetite?", "id": "Fe Tiga O Empat." },
  { "en": "Apa Itu Hematite?", "id": "Bijih Besi Yang Bersifat Paramagnetik." },
  { "en": "Apa Itu Hukum Curie?", "id": "Suseptibilitas Berbanding Terbalik Dengan Suhu." },
  { "en": "Apa Itu Hukum Curie Weiss?", "id": "Hukum Curie Untuk Bahan Feromagnetik." },
  { "en": "Apa Itu Titik Neel?", "id": "Suhu Transisi Bahan Antiferromagnetik." },
  { "en": "Apa Itu Bahan Ferrimagnetik?", "id": "Momen Magnetik Berlawanan Tidak Seimbang." },
  { "en": "Apa Itu Kumparan Brooks?", "id": "Dimensi Kumparan Untuk Induktansi Maksimum." },
  { "en": "Apa Itu Variometer?", "id": "Induktor Variabel Dua Kumparan Seri." },
  { "en": "Apa Itu Transductor?", "id": "Istilah Lain Untuk Magnetic Amplifier." },
  { "en": "Bagaimana Prinsip Kerja Transductor?", "id": "Mengontrol Saturasi Inti Dengan DC." },
  { "en": "Apa Itu Magnetic Particle Inspection?", "id": "Metode Deteksi Retak Permukaan Logam." },
  { "en": "Apa Singkatan MPI Dalam Pengujian?", "id": "Magnetic Particle Inspection." },
  { "en": "Prinsip Utama MPI Adalah?", "id": "Kebocoran Fluks Pada Celah Retakan." },
  { "en": "Apa Itu Magnetic Flux Leakage Testing?", "id": "Pengujian Korosi Pipa Tanpa Merusak." },
  { "en": "Apa Itu Intelligent Pig?", "id": "Robot Inspeksi Pipa Berbasis Magnet." },
  { "en": "Apa Itu T1 Relaxation Di MRI?", "id": "Waktu Pemulihan Magnetisasi Longitudinal." },
  { "en": "Apa Itu T2 Relaxation Di MRI?", "id": "Waktu Hilangnya Magnetisasi Transversal." },
  { "en": "Apa Fungsi Gradient Coil Di MRI?", "id": "Menentukan Lokasi Asal Sinyal Gambar." },
  { "en": "Apa Fungsi Shim Coil Di MRI?", "id": "Meratakan Medan Magnet Utama." },
  { "en": "Apa Itu Quench Pada Mesin MRI?", "id": "Hilangnya Sifat Superkonduktor Tiba Tiba." },
  { "en": "Apa Akibat Quench Pada MRI?", "id": "Helium Cair Menguap Sangat Cepat." },
  { "en": "Apa Itu Cryostat?", "id": "Wadah Vakum Penjaga Suhu Dingin." },
  { "en": "Apa Itu Tokamak?", "id": "Reaktor Fusi Bentuk Donat Magnetik." },
  { "en": "Apa Fungsi Medan Magnet Di Tokamak?", "id": "Mengurung Plasma Panas Agar Melayang." },
  { "en": "Apa Itu Stellarator?", "id": "Reaktor Fusi Dengan Kumparan Kompleks." },
  { "en": "Apa Itu Magnetohidrodinamika?", "id": "Studi Fluida Konduktif Di Medan Magnet." },
  { "en": "Apa Singkatan MHD?", "id": "Magnetohidrodinamika." },
  { "en": "Apa Itu Generator MHD?", "id": "Pembangkit Listrik Gas Plasma Panas." },
  { "en": "Apa Itu Flux Pinning?", "id": "Superkonduktor Terkunci Di Ruang Magnet." },
  { "en": "Apa Istilah Lain Flux Pinning?", "id": "Quantum Locking." },
  { "en": "Apa Itu Pasangan Cooper?", "id": "Pasangan Elektron Dalam Superkonduktor." },
  { "en": "Apa Itu Superkonduktor Tipe Satu?", "id": "Menolak Fluks Total Hingga Batas." },
  { "en": "Apa Itu Superkonduktor Tipe Dua?", "id": "Mengizinkan Fluks Menembus Sebagian." },
  { "en": "Apa Itu Keadaan Vortex?", "id": "Fluks Masuk Superkonduktor Lewat Tabung." },
  { "en": "Apa Itu Medan Kritis?", "id": "Batas Medan Merusak Sifat Superkonduktor." },
  { "en": "Apa Itu YBCO?", "id": "Bahan Superkonduktor Suhu Tinggi." },
  { "en": "YBCO Adalah Singkatan Dari?", "id": "Yttrium Barium Copper Oxide." },
  { "en": "Apa Itu Bias Frekuensi Tinggi?", "id": "Sinyal Tambahan Pada Perekaman Pita." },
  { "en": "Apa Fungsi Bias Pada Tape Recorder?", "id": "Melinearkan Kurva Magnetisasi Pita." },
  { "en": "Apa Itu Erase Head?", "id": "Kepala Penghapus Data Pita Magnetik." },
  { "en": "Bagaimana Erase Head Bekerja?", "id": "Mengacak Domain Magnetik Dengan Frekuensi." },
  { "en": "Apa Itu Celah Head Atau Gap?", "id": "Pemisah Mikron Di Ujung Head." },
  { "en": "Mengapa Celah Head Sangat Kecil?", "id": "Agar Mampu Membaca Frekuensi Tinggi." },
  { "en": "Apa Itu Flying Height Hard Disk?", "id": "Jarak Head Di Atas Piringan." },
  { "en": "Apa Itu Head Crash?", "id": "Head Menyentuh Piringan Saat Berputar." },
  { "en": "Piringan Hard Disk Terbuat Dari?", "id": "Aluminium Atau Kaca Berlapis Magnet." },
  { "en": "Apa Itu Garis Isoklin?", "id": "Garis Dengan Inklinasi Magnet Sama." },
  { "en": "Apa Itu Garis Isogonik?", "id": "Garis Dengan Deklinasi Magnet Sama." },
  { "en": "Apa Itu Garis Aklinik?", "id": "Ekuator Magnetik Dengan Inklinasi Nol." },
  { "en": "Apa Itu Garis Agonik?", "id": "Garis Dengan Deklinasi Nol." },
  { "en": "Apa Itu Kutub Selatan Magnet Bumi?", "id": "Secara Fisika Adalah Kutub Utara." },
  { "en": "Dimana Lokasi Kutub Magnet Bumi?", "id": "Selalu Bergeser Setiap Tahun." },
  { "en": "Apa Itu Induksi Saling?", "id": "GGL Pada Kumparan Kedua Akibat Pertama." },
  { "en": "Apa Itu Tight Coupling?", "id": "Hampir Seluruh Fluks Terkait Bersama." },
  { "en": "Apa Itu Loose Coupling?", "id": "Sedikit Fluks Yang Terkait Bersama." },
  { "en": "Apa Itu Bifilar Winding?", "id": "Lilitan Non Induktif Kawat Ganda." },
  { "en": "Apa Itu Ayrton Perry Winding?", "id": "Lilitan Resistor Daya Non Induktif." },
  { "en": "Apa Itu Quadrature Axis?", "id": "Sumbu Antar Kutub Pada Mesin." },
  { "en": "Apa Itu Direct Axis?", "id": "Sumbu Tepat Di Bawah Kutub." },
  { "en": "Apa Singkatan Sumbu D Dan Q?", "id": "Direct Axis Dan Quadrature Axis." },
  { "en": "Reaksi Jangkar Terjadi Di Sumbu Mana?", "id": "Terutama Di Sumbu Quadrature." },
  { "en": "Apa Itu Salient Pole?", "id": "Kutub Menonjol Pada Rotor Generator." },
  { "en": "Apa Itu Cylindrical Rotor?", "id": "Rotor Silinder Tanpa Kutub Menonjol." },
  { "en": "Rotor Silinder Dipakai Untuk Apa?", "id": "Generator Kecepatan Tinggi Atau Turbo." },
  { "en": "Rotor Salient Dipakai Untuk Apa?", "id": "Generator Kecepatan Rendah Atau Hidro." },
  { "en": "Apa Itu Damper Winding?", "id": "Batang Tembaga Peredam Osilasi Rotor." },
  { "en": "Fungsi Damper Winding Mirip Dengan?", "id": "Rotor Sangkar Tupai Motor Induksi." },
  { "en": "Apa Itu Magnetic Hysteresis Motor?", "id": "Motor Sinkron Dengan Rotor Baja." },
  { "en": "Apa Kelebihan Hysteresis Motor?", "id": "Sangat Halus Dan Tidak Bising." },
  { "en": "Apa Bunyi Hukum Gauss Untuk Magnetisme?", "id": "Fluks Magnetik Total Tertutup Nol." },
  { "en": "Apa Makna Fisik Hukum Gauss Magnetisme?", "id": "Tidak Ada Kutub Magnet Tunggal." },
  { "en": "Apa Itu Persamaan Maxwell Ketiga?", "id": "Hukum Induksi Faraday." },
  { "en": "Apa Itu Persamaan Maxwell Keempat?", "id": "Hukum Ampere Dengan Koreksi Maxwell." },
  { "en": "Apa Itu Arus Pergeseran Atau Displacement Current?", "id": "Perubahan Medan Listrik Menghasilkan Magnet." },
  { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Osilasi Medan Listrik Dan Magnet." },
  { "en": "Bagaimana Arah Medan Listrik Dan Magnet?", "id": "Saling Tegak Lurus Satu Sama Lain." },
  { "en": "Apa Itu Impedansi Gelombang Ruang Hampa?", "id": "Sekitar Tiga Ratus Tujuh Puluh Tujuh Ohm." },
  { "en": "Apa Itu Poynting Vector?", "id": "Arah Aliran Energi Elektromagnetik." },
  { "en": "Apa Itu Near Field Communication (NFC)?", "id": "Komunikasi Jarak Dekat Induksi Magnetik." },
  { "en": "Apa Prinsip Dasar Kartu RFID?", "id": "Kopling Induktif Antara Kartu Pembaca." },
  { "en": "Apa Singkatan RFID?", "id": "Radio Frequency Identification." },
  { "en": "Apa Itu Tag RFID Pasif?", "id": "Tag Tanpa Baterai Sumber Daya." },
  { "en": "Dari Mana Tag Pasif Dapat Energi?", "id": "Dari Medan Magnet Alat Pembaca." },
  { "en": "Apa Itu Wireless Power Transfer?", "id": "Pengiriman Daya Tanpa Kabel Fisik." },
  { "en": "Apa Itu Inductive Coupling Resonan?", "id": "Transfer Daya Pada Frekuensi Sama." },
  { "en": "Apa Keuntungan Kopling Resonan?", "id": "Jarak Transfer Bisa Lebih Jauh." },
  { "en": "Apa Itu Standar Qi Wireless Charging?", "id": "Standar Pengisian Daya Induksi Magnetik." },
  { "en": "Apa Fungsi Coil Alignment?", "id": "Menyejajarkan Kumparan Agar Efisiensi Maksimal." },
  { "en": "Apa Itu Foreign Object Detection?", "id": "Mendeteksi Logam Asing Di Charger." },
  { "en": "Mengapa Logam Asing Berbahaya Di Charger?", "id": "Bisa Panas Akibat Arus Eddy." },
  { "en": "Apa Itu Variable Reluctance Sensor?", "id": "Sensor Kecepatan Berbasis Gigi Logam." },
  { "en": "Apa Output Variable Reluctance Sensor?", "id": "Tegangan AC Sinusoidal." },
  { "en": "Apa Kelemahan Variable Reluctance Sensor?", "id": "Sinyal Lemah Pada Kecepatan Rendah." },
  { "en": "Apa Itu Switched Reluctance Motor (SRM)?", "id": "Motor Tanpa Magnet Permanen Rotor." },
  { "en": "Apa Prinsip Kerja Switched Reluctance Motor?", "id": "Rotor Bergerak Meminimalkan Reluktansi." },
  { "en": "Apa Keuntungan Motor SRM?", "id": "Konstruksi Rotor Sangat Sederhana Kuat." },
  { "en": "Apa Kelemahan Utama Motor SRM?", "id": "Suara Bising Dan Torsi Berdenyut." },
  { "en": "Apa Itu Permanent Magnet Synchronous Motor (PMSM)?", "id": "Motor Sinkron Dengan Rotor Magnet." },
  { "en": "Apa Beda BLDC Dan PMSM?", "id": "BLDC Trapesium, PMSM Sinusoidal." },
  { "en": "Apa Itu Interior Permanent Magnet (IPM)?", "id": "Magnet Ditanam Di Dalam Rotor." },
  { "en": "Apa Itu Surface Permanent Magnet (SPM)?", "id": "Magnet Ditempel Di Permukaan Rotor." },
  { "en": "Apa Kelebihan Motor IPM?", "id": "Tahan Kecepatan Tinggi Tanpa Lepas." },
  { "en": "Apa Itu Field Weakening Control?", "id": "Mengurangi Fluks Untuk Menambah Kecepatan." },
  { "en": "Apa Itu Reluctance Torque Pada PMSM?", "id": "Torsi Tambahan Akibat Bentuk Rotor." },
  { "en": "Apa Itu Magnetic Gear?", "id": "Roda Gigi Tanpa Kontak Fisik." },
  { "en": "Apa Prinsip Magnetic Gear?", "id": "Modulasi Fluks Magnetik Antar Rotor." },
  { "en": "Apa Kelebihan Magnetic Gear?", "id": "Tidak Ada Gesekan Dan Pelumasan." },
  { "en": "Apa Itu Magnetic Coupling Pump?", "id": "Pompa Dengan Penggerak Magnet Terpisah." },
  { "en": "Apa Keuntungan Pompa Kopling Magnet?", "id": "Cairan Terisolasi Total Tanpa Bocor." },
  { "en": "Apa Itu Linear Induction Motor (LIM)?", "id": "Motor Induksi Yang Dibentangkan Lurus." },
  { "en": "Apa Itu End Effect Pada LIM?", "id": "Distorsi Medan Di Ujung Motor." },
  { "en": "Apa Aplikasi Linear Induction Motor?", "id": "Kereta Maglev Dan Peluncur Rollercoaster." },
  { "en": "Apa Itu Homopolar Motor?", "id": "Motor DC Sederhana Satu Kutub." },
  { "en": "Apa Itu Faraday Disk Generator?", "id": "Generator Disk Homopolar Pertama." },
  { "en": "Apa Kelemahan Generator Homopolar?", "id": "Tegangan Sangat Rendah Arus Tinggi." },
  { "en": "Apa Itu Barlow Wheel?", "id": "Demonstrasi Awal Motor Homopolar." },
  { "en": "Apa Itu Magnetic Reconnection?", "id": "Garis Medan Putus Dan Sambung." },
  { "en": "Dimana Magnetic Reconnection Terjadi?", "id": "Di Matahari Dan Magnetosfer Bumi." },
  { "en": "Apa Itu Solar Flare?", "id": "Ledakan Energi Akibat Rekoneksi Magnetik." },
  { "en": "Apa Itu Coronal Mass Ejection?", "id": "Lontaran Plasma Matahari Ke Ruang." },
  { "en": "Apa Itu Flux Rope?", "id": "Berkas Garis Fluks Terpilin." },
  { "en": "Apa Itu Magnetic Bottle?", "id": "Konfigurasi Medan Mengurung Plasma." },
  { "en": "Apa Itu Cusp Trap?", "id": "Perangkap Magnet Dengan Titik Nol." },
  { "en": "Apa Itu Penning Trap?", "id": "Perangkap Ion Medan Listrik Magnet." },
  { "en": "Apa Itu Geometri Inti RM?", "id": "Inti Persegi Dengan Sudut Terpotong." },
  { "en": "Apa Singkatan Inti RM?", "id": "Rectangular Modulus Core." },
  { "en": "Apa Kelebihan Inti RM?", "id": "Pemanfaatan Ruang PCB Sangat Efisien." },
  { "en": "Apa Itu Inti PQ?", "id": "Inti Daya Rendah Untuk Switching." },
  { "en": "Apa Kelebihan Inti PQ?", "id": "Rasio Volume Dan Permukaan Optimal." },
  { "en": "Apa Itu Inti EP?", "id": "Inti Bulat Dengan Bentuk Kubus." },
  { "en": "Apa Itu Bobbin Atau Koker?", "id": "Wadah Plastik Tempat Menggulung Kawat." },
  { "en": "Apa Itu Creepage Distance?", "id": "Jarak Rambat Isolasi Permukaan." },
  { "en": "Apa Itu Clearance Distance?", "id": "Jarak Bebas Isolasi Udara." },
  { "en": "Apa Itu Triple Insulated Wire?", "id": "Kawat Tiga Lapis Isolasi." },
  { "en": "Apa Fungsi Triple Insulated Wire?", "id": "Menghilangkan Kebutuhan Pita Isolasi Antar." },
  { "en": "Apa Itu Margin Tape?", "id": "Pita Penjaga Jarak Aman Sisi." },
  { "en": "Apa Itu Magnetic Amplification?", "id": "Penguatan Sinyal Dengan Saturasi Inti." },
  { "en": "Apa Itu Flux Squeezing?", "id": "Kompresi Fluks Dengan Konduktor Bergerak." },
  { "en": "Apa Itu Explosively Pumped Flux Compression?", "id": "Pembangkit Pulsa Magnetik Tenaga Ledakan." },
  { "en": "Apa Itu Helical Flux Compression?", "id": "Kompresi Fluks Menggunakan Kumparan Heliks." },
  { "en": "Apa Singkatan EMP?", "id": "Electromagnetic Pulse." },
  { "en": "Apa Efek EMP Terhadap Elektronik?", "id": "Merusak Sirkuit Dengan Tegangan Induksi." },
  { "en": "Apa Itu Faraday Cage?", "id": "Sangkar Logam Penahan Medan Elektromagnetik." },
  { "en": "Apakah Faraday Cage Memblokir Magnet Statis?", "id": "Tidak, Hanya Memblokir Gelombang Dinamis." },
  { "en": "Apa Itu Magnetic Deviation?", "id": "Penyimpangan Kompas Akibat Logam Lokal." },
  { "en": "Apa Beda Variasi Dan Deviasi?", "id": "Variasi Alami Bumi, Deviasi Lokal." },
  { "en": "Apa Itu Soft Iron Sphere?", "id": "Bola Besi Koreksi Kompas Kapal." },
  { "en": "Apa Itu Quadrantal Spheres?", "id": "Bola Besi Di Kanan Kiri Kompas." },
  { "en": "Apa Itu Flinders Bar?", "id": "Batang Besi Vertikal Koreksi Kompas." },
  { "en": "Apa Itu Inductive Proximity Sensor?", "id": "Sensor Jarak Logam Tanpa Sentuh." },
  { "en": "Bagaimana Inductive Proximity Sensor Bekerja?", "id": "Osilator Diredam Oleh Logam Target." },
  { "en": "Apa Itu Eddy Current Brake Dynamometer?", "id": "Alat Ukur Torsi Rem Magnetik." },
  { "en": "Apa Itu Magnetic Fluid Seal?", "id": "Segel Poros Menggunakan Ferrofluid." },
  { "en": "Dimana Magnetic Seal Digunakan?", "id": "Hard Disk Drive Dan Vakum." },
  { "en": "Apa Itu Magnetostrictive Transducer?", "id": "Pengubah Energi Magnet Ke Mekanik." },
  { "en": "Aplikasi Magnetostrictive Transducer Adalah?", "id": "Pembersih Ultrasonik Dan Sonar." },
  { "en": "Apa Itu Terfenol-D?", "id": "Bahan Magnetostriksi Paling Tinggi." },
  { "en": "Apa Itu Galfenol?", "id": "Paduan Besi Gallium Magnetostriktif." },
  { "en": "Apa Itu Villari Effect?", "id": "Kebalikan Magnetostriksi, Tekanan Ubah Magnet." },
  { "en": "Apa Itu Matteucci Effect?", "id": "Puntiran Batang Mengubah Magnetisasi." },
  { "en": "Apa Itu Wiedemann Effect?", "id": "Puntiran Akibat Medan Magnet Heliks." },
  { "en": "Apa Itu Magnetic Barkhausen Noise?", "id": "Noise Akibat Pergerakan Dinding Domain." },
  { "en": "Apa Guna Analisa Barkhausen Noise?", "id": "Mengukur Tegangan Sisa Pada Logam." },
  { "en": "Apa Itu Flux Leakage Field?", "id": "Medan Bocor Di Atas Cacat." },
  { "en": "Apa Itu Vector Network Analyzer?", "id": "Alat Ukur Parameter Frekuensi Tinggi." },
  { "en": "Apa Itu Smith Chart?", "id": "Grafik Impedansi Saluran Transmisi." },
  { "en": "Apa Itu Current Transformer Atau CT?", "id": "Trafo Instrumen Pengukur Arus Besar." },
  { "en": "Apa Bahaya Jika Sekunder CT Terbuka?", "id": "Tegangan Tinggi Berbahaya Dan Ledakan." },
  { "en": "Apa Itu Potential Transformer Atau PT?", "id": "Trafo Instrumen Pengukur Tegangan Tinggi." },
  { "en": "Apa Itu Burden Pada Trafo Instrumen?", "id": "Beban Impedansi Pada Sisi Sekunder." },
  { "en": "Apa Itu Knee Point Voltage Pada CT?", "id": "Titik Dimana CT Mulai Jenuh." },
  { "en": "Apa Itu Accuracy Class Pada Trafo?", "id": "Batas Kesalahan Maksimum Yang Diizinkan." },
  { "en": "Apa Itu Polarity Test Pada Trafo?", "id": "Menentukan Arah Lilitan Primer Sekunder." },
  { "en": "Apa Itu Vector Group Trafo?", "id": "Hubungan Fasa Primer Dan Sekunder." },
  { "en": "Apa Itu Hubungan Scott Atau Scott Connection?", "id": "Mengubah Tiga Fasa Jadi Dua Fasa." },
  { "en": "Apa Itu Zigzag Transformer?", "id": "Trafo Pembumian Titik Netral." },
  { "en": "Apa Itu Tertiary Winding Atau Lilitan Tertier?", "id": "Lilitan Ketiga Untuk Kompensasi Harmonisa." },
  { "en": "Apa Itu Tap Changer Pada Trafo?", "id": "Pengubah Rasio Lilitan Untuk Atur Tegangan." },
  { "en": "Apa Itu On Load Tap Changer?", "id": "Mengubah Tap Saat Trafo Berbeban." },
  { "en": "Apa Itu Off Circuit Tap Changer?", "id": "Mengubah Tap Saat Trafo Mati." },
  { "en": "Apa Itu Buchholz Relay?", "id": "Pengaman Trafo Deteksi Gas Internal." },
  { "en": "Apa Itu Conservator Tank?", "id": "Tangki Pemuaian Minyak Trafo." },
  { "en": "Apa Itu Breather Pada Trafo?", "id": "Alat Penyerap Kelembaban Udara Masuk." },
  { "en": "Apa Itu Silica Gel Pada Trafo?", "id": "Bahan Penyerap Air Di Breather." },
  { "en": "Apa Warna Silica Gel Saat Kering?", "id": "Biasanya Biru Atau Oranye." },
  { "en": "Apa Warna Silica Gel Saat Basah?", "id": "Berubah Menjadi Merah Muda Atau Hijau." },
  { "en": "Apa Itu Transformer Oil Atau Minyak Trafo?", "id": "Isolator Cair Dan Pendingin Trafo." },
  { "en": "Apa Fungsi Utama Sirip Radiator Trafo?", "id": "Memperluas Permukaan Pendinginan Minyak." },
  { "en": "Apa Itu Dry Type Transformer?", "id": "Trafo Tanpa Minyak Pendingin." },
  { "en": "Apa Itu Cast Resin Transformer?", "id": "Kumparan Dicor Dengan Resin Epoksi." },
  { "en": "Apa Kelebihan Cast Resin Transformer?", "id": "Tahan Api Dan Bebas Perawatan." },
  { "en": "Apa Itu Isolation Transformer?", "id": "Trafo Dengan Rasio Satu Banding Satu." },
  { "en": "Apa Fungsi Isolation Transformer?", "id": "Memisahkan Grounding Sumber Dan Beban." },
  { "en": "Apa Itu Variac Atau Autotransformer Variabel?", "id": "Autotrafo Dengan Kontak Geser Arang." },
  { "en": "Apa Bahaya Menggunakan Autotransformer?", "id": "Tidak Ada Isolasi Galvanis Dari Sumber." },
  { "en": "Apa Itu Pulse Transformer?", "id": "Trafo Pengirim Sinyal Kotak Cepat." },
  { "en": "Apa Syarat Inti Pulse Transformer?", "id": "Induktansi Bocor Dan Kapasitansi Rendah." },
  { "en": "Apa Itu Audio Transformer?", "id": "Trafo Penyesuai Impedansi Sinyal Suara." },
  { "en": "Apa Itu Impedance Matching?", "id": "Menyamakan Resistansi Sumber Dan Beban." },
  { "en": "Apa Itu Center Tap Transformer?", "id": "Trafo Dengan Titik Tengah Sekunder." },
  { "en": "Apa Itu Balun Transformer?", "id": "Pengubah Sinyal Balanced Ke Unbalanced." },
  { "en": "Apa Singkatan Balun?", "id": "Balanced Unbalanced." },
  { "en": "Apa Itu Flyback Transformer?", "id": "Trafo Pembangkit Tegangan Tinggi TV." },
  { "en": "Apa Itu Split Winding?", "id": "Membagi Lilitan Untuk Mengurangi Kapasitansi." },
  { "en": "Apa Itu Layer Insulation?", "id": "Isolasi Kertas Antara Lapisan Lilitan." },
  { "en": "Apa Itu Interleave Winding?", "id": "Teknik Lilitan Selang Seling Primer Sekunder." },
  { "en": "Apa Tujuan Interleave Winding?", "id": "Mengurangi Induktansi Bocor Trafo." },
  { "en": "Apa Itu Toroidal Winding Machine?", "id": "Mesin Penggulung Inti Bentuk Cincin." },
  { "en": "Apa Itu Skein Winding?", "id": "Teknik Menggulung Kawat Halus." },
  { "en": "Apa Itu Orthocyclic Winding?", "id": "Susunan Kawat Sangat Rapi Padat." },
  { "en": "Apa Itu Random Winding?", "id": "Susunan Kawat Acak Dalam Koker." },
  { "en": "Apa Kelemahan Random Winding?", "id": "Fill Factor Rendah Dan Konsistensi Buruk." },
  { "en": "Apa Itu Perfect Layer Winding?", "id": "Setiap Kawat Jatuh Di Celah Bawahnya." },
  { "en": "Apa Itu Bonded Magnet?", "id": "Serbuk Magnet Diikat Resin Polimer." },
  { "en": "Apa Itu Sintered Magnet?", "id": "Serbuk Magnet Dipadatkan Dengan Panas." },
  { "en": "Mana Lebih Kuat Bonded Atau Sintered?", "id": "Magnet Sintered Jauh Lebih Kuat." },
  { "en": "Apa Kelebihan Bonded Magnet?", "id": "Bisa Dibentuk Rumit Dan Presisi." },
  { "en": "Apa Itu Injection Molded Magnet?", "id": "Magnet Plastik Cetak Injeksi." },
  { "en": "Apa Itu Compression Bonded Magnet?", "id": "Magnet Campuran Epoksi Tekanan Tinggi." },
  { "en": "Apa Itu Radial Magnetization?", "id": "Kutub Magnet Berada Di Lingkar Luar." },
  { "en": "Apa Itu Axial Magnetization?", "id": "Kutub Magnet Pada Permukaan Datar." },
  { "en": "Apa Itu Diametrical Magnetization?", "id": "Kutub Magnet Membelah Diameter Silinder." },
  { "en": "Apa Itu Multipole Magnetization?", "id": "Banyak Kutub Dalam Satu Benda Magnet." },
  { "en": "Apa Itu Magnetic Viewing Film?", "id": "Plastik Hijau Melihat Pola Kutub." },
  { "en": "Apa Itu Helmholtz Coil?", "id": "Dua Kumparan Hasilkan Medan Seragam." },
  { "en": "Apa Fungsi Helmholtz Coil?", "id": "Kalibrasi Sensor Dan Eksperimen Fisika." },
  { "en": "Apa Itu Maxwell Coil?", "id": "Tiga Kumparan Hasilkan Medan Lebih Seragam." },
  { "en": "Apa Itu Bitter Solenoid?", "id": "Elektromagnet Kuat Dari Pelat Tembaga." },
  { "en": "Apa Itu Superconducting Magnet Quench Protection?", "id": "Sistem Buang Energi Saat Quench." },
  { "en": "Apa Itu Magnetic Flux Diverter?", "id": "Bahan Mengalihkan Fluks Dari Area Sensitif." },
  { "en": "Apa Itu Magnetic Pole Shoe?", "id": "Besi Pembentuk Wajah Kutub Magnet." },
  { "en": "Apa Itu Chamfer Pada Kutub Motor?", "id": "Potongan Miring Ujung Kutub Stator." },
  { "en": "Apa Fungsi Chamfer Kutub?", "id": "Memperhalus Transisi Fluks Celah Udara." },
  { "en": "Apa Itu Magnetic Slot Wedge Material?", "id": "Bahan Komposit Besi Penutup Slot." },
  { "en": "Apa Itu Magnetic Buoyancy?", "id": "Gaya Apung Akibat Tekanan Magnetik." },
  { "en": "Apa Itu Magnetoelasticity?", "id": "Perubahan Elastisitas Material Dalam Medan Magnet." },
  { "en": "Apa Itu Giant Magnetoimpedance (GMI)?", "id": "Perubahan Impedansi Besar Pada Kawat Amorf." },
  { "en": "Aplikasi Sensor GMI Adalah?", "id": "Kompas Digital Sensitivitas Tinggi." },
  { "en": "Apa Itu Spin Valve?", "id": "Katup Arus Berbasis Arah Spin Elektron." },
  { "en": "Apa Itu Magnetic Tunnel Junction (MTJ)?", "id": "Dasar Memori MRAM Dan Sensor TMR." },
  { "en": "Apa Itu Perpendicular Magnetic Recording?", "id": "Bit Magnetik Tegak Lurus Permukaan Disk." },
  { "en": "Apa Kelebihan Perpendicular Recording?", "id": "Kepadatan Data Jauh Lebih Tinggi." },
  { "en": "Apa Itu Longitudinal Magnetic Recording?", "id": "Bit Magnetik Sejajar Permukaan Disk." },
  { "en": "Apa Itu Heat Assisted Magnetic Recording?", "id": "Memanaskan Piringan Saat Menulis Data." },
  { "en": "Apa Singkatan HAMR Pada Harddisk?", "id": "Heat Assisted Magnetic Recording." },
  { "en": "Apa Itu Shingled Magnetic Recording (SMR)?", "id": "Trek Data Saling Tumpang Tindih." },
  { "en": "Apa Itu Conventional Magnetic Recording (CMR)?", "id": "Trek Data Terpisah Tanpa Tumpukan." },
  { "en": "Apa Itu Magnetic Domain Wall?", "id": "Batas Antara Dua Domain Magnetik." },
  { "en": "Apa Itu Bloch Wall?", "id": "Dinding Domain Dengan Rotasi Spiral." },
  { "en": "Apa Itu Neel Wall?", "id": "Dinding Domain Pada Lapisan Tipis." },
  { "en": "Apa Itu Magnetic Skyrmion?", "id": "Pusaran Magnetik Stabil Ukuran Nano." },
  { "en": "Apa Potensi Teknologi Skyrmion?", "id": "Penyimpanan Data Kepadatan Ultra Tinggi." },
  { "en": "Apa Itu Magnetic Logic?", "id": "Gerbang Logika Menggunakan Medan Magnet." },
  { "en": "Apa Itu All Spin Logic?", "id": "Komputasi Menggunakan Murni Spin Elektron." },
  { "en": "Apa Itu Magnon?", "id": "Kuasipartikel Gelombang Spin Magnetik." },
  { "en": "Apa Itu Spintronic Emitter?", "id": "Sumber Gelombang Terahertz Berbasis Magnet." },
  { "en": "Apa Itu Magnetic Refrigeration?", "id": "Pendinginan Berbasis Efek Magnetokalorik." },
  { "en": "Apa Material Magnetokalorik Paling Umum?", "id": "Gadolinium Dan Paduannya." },
  { "en": "Apa Itu Adiabatic Demagnetization?", "id": "Teknik Pendinginan Suhu Sangat Rendah." },
  { "en": "Apa Itu Paramagnetic Salt?", "id": "Garam Logam Untuk Pendingin Kriogenik." },
  { "en": "Apa Itu Magnetic Nozzle?", "id": "Medan Magnet Pengarah Semburan Plasma." },
  { "en": "Dimana Magnetic Nozzle Digunakan?", "id": "Mesin Roket Pendorong Plasma Angkasa." },
  { "en": "Apa Itu VASIMR Engine?", "id": "Roket Plasma Variable Specific Impulse." },
  { "en": "Apa Peran Magnet Pada VASIMR?", "id": "Mengisolasi Plasma Panas Dari Dinding." },
  { "en": "Apa Itu Transverse Probe Gaussmeter?", "id": "Probe Pengukur Tegak Lurus Medan." },
  { "en": "Apa Itu Axial Probe Gaussmeter?", "id": "Probe Pengukur Sejajar Arah Medan." },
  { "en": "Apa Fungsi Zero Gauss Chamber?", "id": "Kalibrasi Titik Nol Alat Ukur." },
  { "en": "Apa Itu Remanence Ratio?", "id": "Rasio Remanence Terhadap Saturasi." },
  { "en": "Apa Itu Squareness Ratio?", "id": "Ukuran Bentuk Kotak Loop Histeresis." },
  { "en": "Apa Itu BH Max Product?", "id": "Energi Maksimum Magnet Permanen." },
  { "en": "Apa Satuan CGS Untuk Produk Energi?", "id": "Mega Gauss Oersteds." },
  { "en": "Apa Itu Irreversible Loss Magnet?", "id": "Kehilangan Kekuatan Permanen Akibat Suhu." },
  { "en": "Apa Itu Reversible Temperature Coefficient?", "id": "Perubahan Kekuatan Yang Bisa Kembali." },
  { "en": "Apa Itu Flux Density B Standar?", "id": "Tesla Atau Gauss." },
  { "en": "Apa Itu Magnetic Field Strength H?", "id": "Ampere Per Meter." },
  { "en": "Apa Hubungan B Dan H Di Vakum?", "id": "Linear Sempurna." },
  { "en": "Apa Itu Load Line Slope?", "id": "Kemiringan Garis Beban Magnet." },
  { "en": "Bagaimana Menentukan Titik Operasi Magnet?", "id": "Perpotongan Kurva Demagnetisasi Dan Garis Beban." },
  { "en": "Apa Itu Recoil Line?", "id": "Garis Operasi Dinamis Magnet." },
  { "en": "Apa Itu Magnetic Shielding Effectiveness?", "id": "Rasio Medan Tanpa Dan Dengan Shield." },
  { "en": "Apa Satuan Shielding Effectiveness?", "id": "Decibel." },
  { "en": "Apa Itu Saturation Induction?", "id": "Nilai B Maksimum Bahan." },
  { "en": "Apa Itu Curie Temperature Neodymium?", "id": "Sekitar Tiga Ratus Derajat Celcius." },
  { "en": "Apa Itu Curie Temperature Ferrite?", "id": "Sekitar Empat Ratus Derajat Celcius." },
  { "en": "Apa Itu Curie Temperature Alnico?", "id": "Sekitar Delapan Ratus Derajat Celcius." },
  { "en": "Apa Itu Temperature Stability Magnet?", "id": "Kemampuan Menahan Perubahan Suhu." },
  { "en": "Magnet Apa Paling Stabil Suhu?", "id": "Alnico." },
  { "en": "Magnet Apa Paling Tidak Stabil Suhu?", "id": "Ferrite Keramik." },
  { "en": "Apa Itu Magnetic Pull Force Formula?", "id": "B Kuadrat A Bagi Dua Mu Nol." },
  { "en": "Apa Efek Karat Pada Kutub Magnet?", "id": "Menambah Celah Udara Efektif." },
  { "en": "Apa Itu Keepers Pada Magnet U?", "id": "Besi Penutup Kutub Saat Disimpan." },
  { "en": "Apa Fungsi Keeper Magnet?", "id": "Mencegah Demagnetisasi Diri." },
  { "en": "Apa Itu Magnetic Circuit Efficiency?", "id": "Rasio Energi Celah Dan Total." },
  { "en": "Apa Itu Reluctance Torque Motor?", "id": "Torsi Akibat Rotor Mencari Posisi." },
  { "en": "Apa Itu Hybrid Stepper Motor?", "id": "Gabungan Variable Reluctance Dan Magnet." },
  { "en": "Apa Kelebihan Hybrid Stepper Motor?", "id": "Resolusi Langkah Lebih Halus." },
  { "en": "Apa Itu Microstepping Pada Motor?", "id": "Membagi Langkah Penuh Jadi Kecil." },
  { "en": "Apa Peran Magnet Pada Microstepping?", "id": "Menahan Rotor Di Antara Kutub." },
  { "en": "Apa Itu Detent Torque Stepper?", "id": "Torsi Tahan Saat Motor Mati." },
  { "en": "Apa Itu Holding Torque Stepper?", "id": "Torsi Tahan Maksimum Saat Diam." },
  { "en": "Apa Itu Pull In Torque?", "id": "Torsi Maksimum Untuk Start Sinkron." },
  { "en": "Apa Itu Pull Out Torque?", "id": "Torsi Maksimum Sebelum Kehilangan Sinkronisasi." },
  { "en": "Apa Itu Slewing Region Motor?", "id": "Daerah Operasi Kecepatan Tinggi." },
  { "en": "Apa Itu Magnetic Encoder?", "id": "Sensor Posisi Berbasis Pola Magnet." },
  { "en": "Apa Kelebihan Magnetic Encoder?", "id": "Tahan Debu Dan Minyak." },
  { "en": "Apa Itu Multipole Ring Magnet?", "id": "Cincin Magnet Dengan Banyak Kutub." },
  { "en": "Apa Itu Halbach Array Cylinder?", "id": "Silinder Medan Internal Kuat Eksternal Nol." },
  { "en": "Apa Itu Magnetic Spring?", "id": "Pegas Menggunakan Tolakan Magnet." },
  { "en": "Apa Kelebihan Magnetic Spring?", "id": "Bebas Gesekan Dan Keausan." },
  { "en": "Apa Itu Magnetic Damper?", "id": "Peredam Getaran Berbasis Arus Eddy." },
  { "en": "Apa Itu Magnetic Coupling Torque?", "id": "Torsi Maksimum Sebelum Slip." },
  { "en": "Apa Itu Slip Pada Magnetic Coupling?", "id": "Putaran Tidak Sinkron Akibat Overload." },
  { "en": "Apa Itu Magnetic Gear Ratio?", "id": "Perbandingan Kutub Rotor Luar Dalam." },
  { "en": "Apa Itu Magnetic Fluid Seal?", "id": "Segel Cairan Feromagnetik." },
  { "en": "Apa Itu Ferrofluid Spike?", "id": "Duri Cairan Saat Ada Magnet." },
  { "en": "Mengapa Ferrofluid Membentuk Duri?", "id": "Menyeimbangkan Gaya Magnet Dan Gravitasi." },
  { "en": "Apa Itu Magnetorheological Fluid?", "id": "Cairan Mengeras Saat Ada Magnet." },
  { "en": "Apa Aplikasi Magnetorheological Fluid?", "id": "Suspensi Mobil Cerdas." },
  { "en": "Apa Singkatan MR Fluid?", "id": "Magnetorheological Fluid." },
  { "en": "Apa Beda Ferrofluid Dan MR Fluid?", "id": "Ukuran Partikel MR Lebih Besar." },
  { "en": "Apa Itu Electrorheological Fluid?", "id": "Cairan Berubah Viskositas Oleh Listrik." },
  { "en": "Apa Itu Magnetic Flaw Detection?", "id": "Deteksi Cacat Logam Magnetik." },
  { "en": "Apa Itu Yoke Method NDT?", "id": "Metode Yoke Untuk Inspeksi Las." },
  { "en": "Apa Itu Prod Method NDT?", "id": "Metode Batang Tembaga Inspeksi Las." },
  { "en": "Apa Itu Coil Shot NDT?", "id": "Magnetisasi Benda Dalam Kumparan." },
  { "en": "Apa Itu Central Conductor NDT?", "id": "Batang Tembaga Tengah Benda Berlubang." },
  { "en": "Apa Itu Wet Method MPI?", "id": "Partikel Magnet Suspensi Cair." },
  { "en": "Apa Itu Dry Method MPI?", "id": "Partikel Magnet Serbuk Kering." },
  { "en": "Apa Itu Fluorescent Magnetic Particle?", "id": "Partikel Menyala Bawah Sinar UV." },
  { "en": "Apa Itu Demagnetization Coil?", "id": "Kumparan AC Untuk Hilangkan Magnet." },
  { "en": "Cara Demagnetisasi Dengan Kumparan?", "id": "Tarik Benda Perlahan Menjauh." },
  { "en": "Apa Itu Residual Magnetism Limit?", "id": "Batas Sisa Magnet Yang Diizinkan." },
  { "en": "Apa Itu Gauss Meter Zeroing?", "id": "Mengatur Nol Sebelum Pengukuran." },
  { "en": "Apa Itu Calibration Magnet?", "id": "Magnet Standar Nilai Pasti." },
  { "en": "Apa Itu Search Coil Magnetometer?", "id": "Kumparan Ukur Perubahan Medan." },
  { "en": "Apa Itu Rotating Coil Magnetometer?", "id": "Kumparan Berputar Ukur Medan DC." },
  { "en": "Apa Itu NMR Magnetometer?", "id": "Alat Ukur Medan Paling Akurat." },
  { "en": "Apa Singkatan NMR?", "id": "Nuclear Magnetic Resonance." },
  { "en": "Apa Itu ESR Magnetometer?", "id": "Electron Spin Resonance Magnetometer." },
  { "en": "Apa Itu Scalar Magnetometer?", "id": "Mengukur Besaran Tanpa Arah." },
  { "en": "Apa Itu Vector Magnetometer?", "id": "Mengukur Besaran Dan Arah." },
  { "en": "Apa Itu Proton Magnetometer?", "id": "Scalar Magnetometer Presisi Tinggi." },
  { "en": "Apa Itu Overhauser Magnetometer?", "id": "Proton Magnetometer Yang Ditingkatkan." },
  { "en": "Apa Itu Optically Pumped Magnetometer?", "id": "Sensor Magnet Kuantum Sangat Sensitif." },
  { "en": "Apa Itu SERF Magnetometer?", "id": "Magnetometer Atom Tanpa Relaksasi Spin." },
  { "en": "Apa Singkatan SERF?", "id": "Spin Exchange Relaxation Free." },
  { "en": "Apa Itu Magnetocardiography?", "id": "Rekam Jantung Sinyal Magnetik." },
  { "en": "Apa Itu Magnetoencephalography?", "id": "Rekam Otak Sinyal Magnetik." },
  { "en": "Apa Singkatan MEG?", "id": "Magnetoencephalography." },
  { "en": "Apa Kelebihan MEG Dibanding EEG?", "id": "Sinyal Tidak Terdistorsi Tengkorak." },
  { "en": "Apa Itu Biomagnetisme?", "id": "Studi Medan Magnet Makhluk Hidup." },
  { "en": "Apa Itu Magnetotactic Bacteria?", "id": "Bakteri Punya Kompas Internal." },
  { "en": "Apa Itu Magnetosome?", "id": "Kristal Magnetik Dalam Bakteri." },
  { "en": "Apa Itu Animal Magnetoreception?", "id": "Kemampuan Hewan Deteksi Magnet Bumi." },
  { "en": "Apa Itu Cryptochromes?", "id": "Protein Mata Deteksi Magnet." },
  { "en": "Apa Itu Magnetic Therapy?", "id": "Pengobatan Alternatif Medan Magnet." },
  { "en": "Apakah Magnetic Therapy Terbukti Ilmiah?", "id": "Belum Ada Bukti Medis Kuat." },
  { "en": "Apa Itu Safety Limit Medan Magnet?", "id": "Batas Aman Paparan Manusia." },
  { "en": "Berapa Batas Aman Medan Lima Puluh Hertz?", "id": "Sekitar Seratus Mikrotesla Untuk Umum." },
  { "en": "Apa Itu Pacemaker Interference?", "id": "Gangguan Pacu Jantung Oleh Magnet." },
  { "en": "Apa Jarak Aman Pacemaker?", "id": "Jauhi Magnet Kuat Enam Inci." },
  { "en": "Apa Itu ICNIRP Guidelines?", "id": "Panduan Internasional Radiasi Non Ionisasi." },
  { "en": "Apa Itu Magnetic Warning Sign?", "id": "Tanda Bahaya Medan Magnet Kuat." },
  { "en": "Apa Warna Standar Tanda Magnet?", "id": "Kuning Dengan Segitiga Hitam." },
  { "en": "Apa Itu Bohr Magneton?", "id": "Satuan Alami Untuk Momen Magnetik Atom." },
  { "en": "Berapa Nilai Bohr Magneton?", "id": "Sembilan Koma Dua Tujuh Kali Sepuluh Pangkat Minus Dua Puluh Empat." },
  { "en": "Apa Itu Refraksi Garis Gaya Magnet?", "id": "Pembelokan Garis Gaya Di Antara Dua Bahan." },
  { "en": "Apa Hukum Refraksi Magnetik?", "id": "Tangen Sudut Sebanding Dengan Rasio Permeabilitas." },
  { "en": "Bagaimana Garis Gaya Masuk Bahan Permeabilitas Tinggi?", "id": "Hampir Tegak Lurus Terhadap Permukaan." },
  { "en": "Apa Syarat Batas Untuk Komponen Normal B?", "id": "Komponen Normal B Selalu Kontinu." },
  { "en": "Apa Syarat Batas Untuk Komponen Tangensial H?", "id": "Kontinu Jika Tidak Ada Arus Permukaan." },
  { "en": "Apa Itu Potensial Skalar Magnetik?", "id": "Potensial Di Daerah Tanpa Arus Listrik." },
  { "en": "Apa Satuan Potensial Skalar Magnetik?", "id": "Ampere." },
  { "en": "Apa Persamaan Laplace Untuk Magnetisme?", "id": "Divergensi Gradien Potensial Skalar Nol." },
  { "en": "Apa Itu Persamaan Poisson Magnetik?", "id": "Hubungan Potensial Vektor Dan Rapat Arus." },
  { "en": "Apa Itu Coulomb Gauge?", "id": "Kondisi Divergensi Potensial Vektor Nol." },
  { "en": "Apa Itu Medan Magnet Solenoidal?", "id": "Medan Dengan Divergensi Nol." },
  { "en": "Apa Itu Medan Magnet Irrotational?", "id": "Medan Dengan Curl Nol Di Ruang Hampa." },
  { "en": "Apa Itu Magnetic Moment Of Coil?", "id": "Arus Dikali Luas Penampang Loop." },
  { "en": "Apa Arah Momen Magnetik Kumparan?", "id": "Tegak Lurus Bidang Kumparan." },
  { "en": "Apa Itu Magnetic Torque Formula?", "id": "Momen Magnetik Cross Product Medan B." },
  { "en": "Apa Itu Energi Potensial Dipol Magnet?", "id": "Minus Dot Product Momen Dan Medan." },
  { "en": "Apa Itu Magnetic Shell?", "id": "Lembaran Tipis Dipol Magnetik." },
  { "en": "Apa Itu Solid Angle Dalam Magnetisme?", "id": "Sudut Ruang Yang Dibentuk Oleh Loop." },
  { "en": "Apa Itu Inductosyn?", "id": "Sensor Posisi Linear Presisi Tinggi." },
  { "en": "Apa Prinsip Kerja Inductosyn?", "id": "Kopling Induktif Pola Tembaga Sisir." },
  { "en": "Apa Itu Synchro Transmitter?", "id": "Rotor Terhubung Ke Input Mekanis." },
  { "en": "Apa Itu Synchro Receiver?", "id": "Rotor Mengikuti Posisi Transmitter." },
  { "en": "Apa Itu Control Transformer Synchro?", "id": "Menghasilkan Tegangan Error Sesuai Posisi." },
  { "en": "Apa Beda Resolver Dan Synchro?", "id": "Resolver Dua Fasa, Synchro Tiga Fasa." },
  { "en": "Apa Itu Magnesyn?", "id": "Sistem Indikator Jarak Jauh Magnetik." },
  { "en": "Apa Itu Magnetic Drum Memory?", "id": "Silinder Berputar Berlapis Bahan Magnet." },
  { "en": "Apa Itu Core Rope Memory?", "id": "ROM Menggunakan Inti Ferit Dijahit." },
  { "en": "Apa Aplikasi Core Rope Memory?", "id": "Komputer Navigasi Misi Apollo." },
  { "en": "Apa Itu Twistor Memory?", "id": "Kawat Magnetik Terpilin Untuk Penyimpanan." },
  { "en": "Apa Itu Plated Wire Memory?", "id": "Kawat Berlapis Film Magnetik Tipis." },
  { "en": "Apa Kelebihan Plated Wire Memory?", "id": "Non Destructive Readout." },
  { "en": "Apa Itu Magnetic Shift Register?", "id": "Memindahkan Domain Magnetik Sepanjang Jalur." },
  { "en": "Apa Itu Domain Tip Memory?", "id": "Memori Berbasis Gerakan Ujung Domain." },
  { "en": "Apa Itu Parametric Transformer?", "id": "Trafo Transfer Energi Lewat Parameter L." },
  { "en": "Apa Itu Paraformer?", "id": "Trafo Parametrik Tanpa Fluks Bersama." },
  { "en": "Apa Keuntungan Paraformer?", "id": "Isolasi Noise Sangat Baik." },
  { "en": "Apa Itu Magnetic Multivibrator?", "id": "Osilator Menggunakan Saturasi Inti." },
  { "en": "Apa Itu Royer Converter?", "id": "Inverter Self Oscillating Push Pull." },
  { "en": "Komponen Utama Royer Converter Adalah?", "id": "Trafo Dengan Inti Mudah Jenuh." },
  { "en": "Apa Itu Jensen Converter?", "id": "Inverter Dengan Trafo Saturasi Terpisah." },
  { "en": "Apa Itu Flux Walking?", "id": "Ketidakseimbangan Fluks Akumulatif Di Trafo." },
  { "en": "Apa Akibat Flux Walking?", "id": "Saturasi Inti Salah Satu Sisi." },
  { "en": "Bagaimana Mencegah Flux Walking?", "id": "Gunakan Kapasitor Seri Atau Kontrol Arus." },
  { "en": "Apa Itu Staircase Saturation?", "id": "Istilah Lain Untuk Flux Walking." },
  { "en": "Apa Itu Volt Second Balance?", "id": "Integral Tegangan Positif Sama Dengan Negatif." },
  { "en": "Apa Syarat Operasi Trafo Stabil?", "id": "Keseimbangan Volt Second Harus Terpenuhi." },
  { "en": "Apa Itu Unbalanced Magnetic Pull?", "id": "Gaya Tarik Rotor Tidak Simetris." },
  { "en": "Apa Penyebab Unbalanced Magnetic Pull?", "id": "Eksentrisitas Rotor Terhadap Stator." },
  { "en": "Apa Itu Gamma Ferric Oxide?", "id": "Bahan Standar Pita Kaset Audio." },
  { "en": "Apa Itu Chromium Dioxide Tape?", "id": "Pita Kaset Kualitas Tinggi Tipe Dua." },
  { "en": "Apa Itu Metal Particle Tape?", "id": "Pita Kaset Kualitas Tertinggi Tipe Empat." },
  { "en": "Apa Itu Print Through Pada Pita?", "id": "Sinyal Pindah Ke Lapisan Pita Sebelahnya." },
  { "en": "Bagaimana Mencegah Print Through?", "id": "Simpan Pita Dalam Kondisi Tails Out." },
  { "en": "Apa Itu Drop Out Pada Pita Magnetik?", "id": "Hilangnya Sinyal Akibat Debu Atau Cacat." },
  { "en": "Apa Itu Azimuth Error?", "id": "Sudut Head Tidak Tegak Lurus Pita." },
  { "en": "Apa Efek Azimuth Error?", "id": "Kehilangan Respon Frekuensi Tinggi." },
  { "en": "Apa Itu Track Width?", "id": "Lebar Jalur Magnetik Pada Media." },
  { "en": "Apa Itu Guard Band?", "id": "Jarak Kosong Antara Dua Track." },
  { "en": "Apa Itu Inter Symbol Interference (ISI)?", "id": "Gangguan Antar Bit Data Berdekatan." },
  { "en": "Apa Itu Peak Shift?", "id": "Pergeseran Posisi Puncak Sinyal Baca." },
  { "en": "Apa Itu Bit Shift?", "id": "Kesalahan Waktu Deteksi Data Digital." },
  { "en": "Apa Itu Precompensation?", "id": "Menggeser Waktu Tulis Untuk Kompensasi." },
  { "en": "Apa Itu Modified Frequency Modulation (MFM)?", "id": "Metode Pengkodean Data Hard Disk Lama." },
  { "en": "Apa Itu Run Length Limited (RLL)?", "id": "Metode Pengkodean Data Efisiensi Tinggi." },
  { "en": "Apa Itu Partial Response Maximum Likelihood?", "id": "Teknik Deteksi Sinyal Digital Modern." },
  { "en": "Apa Singkatan PRML?", "id": "Partial Response Maximum Likelihood." },
  { "en": "Apa Itu Magnetic Force Microscopy (MFM)?", "id": "Mikroskop Pemetaan Struktur Domain Magnet." },
  { "en": "Apa Prinsip Kerja Magnetic Force Microscopy?", "id": "Interaksi Tip Magnetik Dengan Sampel." },
  { "en": "Apa Itu Scanning SQUID Microscopy?", "id": "Mikroskop Medan Magnet Sangat Sensitif." },
  { "en": "Apa Itu Lorentz Transmission Electron Microscopy?", "id": "Melihat Domain Magnet Dengan Elektron." },
  { "en": "Apa Itu Bitter Method?", "id": "Visualisasi Domain Dengan Cairan Magnetik." },
  { "en": "Apa Itu Kerr Effect Microscopy?", "id": "Visualisasi Domain Dengan Pantulan Cahaya." },
  { "en": "Apa Itu Magneto Optic Kerr Effect?", "id": "Perubahan Polarisasi Cahaya Pantul." },
  { "en": "Apa Singkatan MOKE?", "id": "Magneto Optic Kerr Effect." },
  { "en": "Apa Itu Faraday Rotation Isolator?", "id": "Komponen Gelombang Mikro Satu Arah." },
  { "en": "Apa Itu YIG Sphere?", "id": "Bola Yttrium Iron Garnet Resonator." },
  { "en": "YIG Adalah Singkatan Dari?", "id": "Yttrium Iron Garnet." },
  { "en": "Apa Kegunaan YIG Oscillator?", "id": "Sumber Frekuensi Gelombang Mikro Tunable." },
  { "en": "Apa Itu YIG Filter?", "id": "Filter Frekuensi Yang Bisa Diatur Magnet." },
  { "en": "Apa Itu Circulator Magnetik?", "id": "Mengarahkan Sinyal Ke Port Berikutnya." },
  { "en": "Apa Itu Gyrator?", "id": "Elemen Pasif Pembalik Fasa Non Resiprokal." },
  { "en": "Apa Prinsip Gyrator?", "id": "Menggunakan Efek Faraday Pada Ferrite." },
  { "en": "Apa Itu Magnetic Viscosity Coefficient?", "id": "Parameter Keterlambatan Magnetisasi Waktu." },
  { "en": "Apa Itu Magnetic Disaccommodation?", "id": "Penurunan Permeabilitas Seiring Waktu." },
  { "en": "Apa Penyebab Disaccommodation?", "id": "Difusi Kekosongan Dalam Kisi Kristal." },
  { "en": "Apa Itu Snoek Limit?", "id": "Batas Frekuensi Tinggi Permeabilitas Bahan." },
  { "en": "Apa Hubungan Permeabilitas Dan Frekuensi Resonansi?", "id": "Berbanding Terbalik Sesuai Hukum Snoek." },
  { "en": "Apa Itu Cutoff Frequency Bahan Magnet?", "id": "Frekuensi Dimana Rugi Meningkat Tajam." },
  { "en": "Apa Itu Loss Tangent Magnetik?", "id": "Rasio Bagian Imajiner Dan Real Permeabilitas." },
  { "en": "Apa Itu Quality Factor Q Magnetik?", "id": "Kebalikan Dari Loss Tangent." },
  { "en": "Berapa Nilai Permeabilitas Relatif Air?", "id": "Sangat Dekat Dengan Satu." },
  { "en": "Berapa Nilai Permeabilitas Bismuth?", "id": "Kurang Dari Satu (Diamagnetik Kuat)." },
  { "en": "Apa Itu Pyrolytic Carbon?", "id": "Bahan Diamagnetik Paling Kuat." },
  { "en": "Apa Efek Pyrolytic Carbon Di Magnet?", "id": "Bisa Melayang Stabil Di Atas Magnet." },
  { "en": "Apa Itu Single Molecule Magnet?", "id": "Molekul Tunggal Berperilaku Seperti Magnet." },
  { "en": "Apa Aplikasi Single Molecule Magnet?", "id": "Penyimpanan Data Kuantum Masa Depan." },
  { "en": "Apa Itu Finite Element Method Magnetics?", "id": "Metode Simulasi Komputer Distribusi Medan." },
  { "en": "Apa Singkatan Dari FEMM?", "id": "Finite Element Method Magnetics." },
  { "en": "Apa Itu Mesh Dalam Simulasi Magnet?", "id": "Jaring Segitiga Kecil Pembentuk Objek." },
  { "en": "Apa Itu Earnshaw Theorem?", "id": "Levitasi Statis Stabil Itu Mustahil." },
  { "en": "Bagaimana Cara Mengakali Teorema Earnshaw?", "id": "Menggunakan Bahan Diamagnetik Atau Sistem Aktif." },
  { "en": "Apa Itu Levitation Melting?", "id": "Melelehkan Logam Sambil Melayang Magnetis." },
  { "en": "Apa Itu Cold Crucible?", "id": "Wadah Tembaga Berpendingin Untuk Levitasi." },
  { "en": "Apa Itu Slotless Motor?", "id": "Motor Tanpa Gigi Besi Stator." },
  { "en": "Apa Keuntungan Slotless Motor?", "id": "Tidak Ada Torsi Cogging Sama Sekali." },
  { "en": "Apa Itu Ironless Rotor?", "id": "Rotor Hanya Kumparan Tanpa Besi." },
  { "en": "Apa Keuntungan Ironless Rotor?", "id": "Inersia Sangat Rendah Akselerasi Cepat." },
  { "en": "Apa Itu Coreless DC Motor?", "id": "Motor DC Tanpa Inti Besi Rotor." },
  { "en": "Apa Itu Printed Circuit Motor?", "id": "Motor Dengan Rotor Piringan PCB." },
  { "en": "Apa Itu Axial Flux Motor?", "id": "Fluks Mengalir Sejajar Poros Motor." },
  { "en": "Apa Itu Radial Flux Motor?", "id": "Fluks Mengalir Tegak Lurus Poros." },
  { "en": "Apa Itu Transverse Flux Motor?", "id": "Fluks Mengalir Melintang Arah Putaran." },
  { "en": "Apa Keunggulan Transverse Flux Motor?", "id": "Torsi Sangat Tinggi Kecepatan Rendah." },
  { "en": "Apa Itu Vernier Motor?", "id": "Motor Menggunakan Efek Roda Gigi Magnet." },
  { "en": "Apa Itu Magnetic Gearing Effect?", "id": "Modulasi Kecepatan Melalui Modulasi Fluks." },
  { "en": "Apa Itu Flux Switching Motor?", "id": "Fluks Berpindah Antar Kutub Stator." },
  { "en": "Apa Itu Doubly Salient Machine?", "id": "Stator Dan Rotor Memiliki Kutub Menonjol." },
  { "en": "Apa Itu Magnetic Saturation Point?", "id": "Titik Dimana Permeabilitas Menjadi Satu." },
  { "en": "Apa Efek Saturasi Pada Induktansi?", "id": "Nilai Induktansi Akan Turun Drastis." },
  { "en": "Apa Itu Cross Magnetization?", "id": "Medan Jangkar Tegak Lurus Medan Utama." },
  { "en": "Apa Itu Demagnetization Effect?", "id": "Medan Jangkar Melawan Medan Utama." },
  { "en": "Apa Itu Pole Face Loss?", "id": "Rugi Arus Eddy Di Wajah Kutub." },
  { "en": "Apa Penyebab Pole Face Loss?", "id": "Fluks Berdenyut Akibat Celah Alur." },
  { "en": "Apa Itu Magnetic Drag Cup?", "id": "Cangkang Logam Pada Tachometer Induksi." },
  { "en": "Apa Itu Drag Cup Motor?", "id": "Motor Servo AC Dua Fasa." },
  { "en": "Apa Itu Hysteresis Clutch?", "id": "Kopling Torsi Konstan Berbasis Histeresis." },
  { "en": "Apa Itu Eddy Current Clutch?", "id": "Kopling Torsi Tergantung Kecepatan Slip." },
  { "en": "Apa Beda Hysteresis Dan Eddy Clutch?", "id": "Hysteresis Tidak Butuh Slip Untuk Torsi." },
  { "en": "Apa Itu Magnetic Particle Clutch?", "id": "Kopling Menggunakan Serbuk Besi Magnetik." },
  { "en": "Apa Keuntungan Magnetic Particle Clutch?", "id": "Torsi Terkontrol Sangat Presisi Linear." },
  { "en": "Apa Itu Flux Reset Pada Magamp?", "id": "Mengembalikan Inti Ke Kondisi Belum Jenuh." },
  { "en": "Apa Itu Reset Current?", "id": "Arus Untuk Mendorong Fluks Kembali." },
  { "en": "Apa Itu Volt Second Constant?", "id": "Kapasitas Maksimum Inti Menahan Tegangan." },
  { "en": "Apa Rumus Volt Second?", "id": "N Kali B Maks Kali Luas." },
  { "en": "Apa Itu Transformer Utilization Factor?", "id": "Ukuran Efisiensi Penggunaan Daya Trafo." },
  { "en": "Apa Itu Window Utilization Factor?", "id": "Persentase Luas Jendela Terisi Tembaga." },
  { "en": "Apa Itu Area Product Ap?", "id": "Perkalian Luas Inti Dan Luas Jendela." },
  { "en": "Apa Kegunaan Area Product?", "id": "Menentukan Ukuran Inti Trafo Daya." },
  { "en": "Apa Itu Kg Method?", "id": "Metode Desain Induktor Berbasis Geometri." },
  { "en": "Apa Itu Mean Magnetic Path Length?", "id": "Panjang Rata Rata Jalur Fluks." },
  { "en": "Menghitung Mean Path Length Toroid Adalah?", "id": "Keliling Lingkaran Rata Rata Toroida." },
  { "en": "Apa Itu Effective Area Ae?", "id": "Luas Penampang Magnetik Efektif Inti." },
  { "en": "Apa Itu Effective Volume Ve?", "id": "Volume Magnetik Efektif Seluruh Inti." },
  { "en": "Apa Itu Core Constants?", "id": "Parameter Geometri Inti Untuk Perhitungan." },
  { "en": "Apa Itu AL Value Pada Inti?", "id": "Induktansi Per Lilitan Kuadrat." },
  { "en": "Satuan AL Value Biasanya Adalah?", "id": "Nanohenry Per Turn Kuadrat." },
  { "en": "Apa Rumus Induktansi Pakai AL Value?", "id": "AL Dikali Jumlah Lilitan Kuadrat." },
  { "en": "Apa Itu Gapped Ferrite Core?", "id": "Inti Ferrite Dengan Celah Udara Presisi." },
  { "en": "Mengapa Menggunakan Center Post Gap?", "id": "Mengurangi Radiasi Medan Magnet Keluar." },
  { "en": "Apa Itu Spacer Gap?", "id": "Celah Dibuat Dengan Ganjal Kertas." },
  { "en": "Apa Itu Grinding Gap?", "id": "Celah Dibuat Dengan Menggerinda Kaki Inti." },
  { "en": "Apa Itu Flux Fringing Factor?", "id": "Faktor Koreksi Akibat Fluks Mengembung." },
  { "en": "Kapan Flux Fringing Signifikan?", "id": "Saat Celah Udara Cukup Besar." },
  { "en": "Apa Efek Fringing Pada Kawat?", "id": "Pemanasan Berlebih Akibat Arus Eddy." },
  { "en": "Bagaimana Menghindari Gap Loss?", "id": "Jauhkan Lilitan Dari Celah Udara." },
  { "en": "Apa Itu Common Mode Material?", "id": "Biasanya Permeabilitas Tinggi Seperti MnZn." },
  { "en": "Apa Itu Differential Mode Material?", "id": "Biasanya Serbuk Besi Atau Sendust." },
  { "en": "Mengapa Serbuk Besi Bagus Untuk Choke?", "id": "Memiliki Celah Udara Terdistribusi Alami." },
  { "en": "Apa Itu Distributed Air Gap?", "id": "Celah Udara Mikroskopis Antar Partikel." },
  { "en": "Apa Itu Thermal Aging Magnetic?", "id": "Kerusakan Isolasi Partikel Akibat Panas." },
  { "en": "Apa Akibat Thermal Aging Inti Bubuk?", "id": "Rugi Inti Meningkat Secara Permanen." },
  { "en": "Apa Itu Disaccommodation Factor?", "id": "Faktor Penurunan Permeabilitas Terhadap Waktu." },
  { "en": "Apa Itu Magnetic Field Probe?", "id": "Alat Deteksi Sumber Gangguan Magnetik." },
  { "en": "Apa Itu H Field Probe?", "id": "Loop Kecil Pendeteksi Arus AC." },
  { "en": "Apa Itu Magnetic Resonance Coupling?", "id": "Transfer Daya Nirkabel Jarak Menengah." },
  { "en": "Apa Itu Quality Factor Wireless Power?", "id": "Penentu Efisiensi Transfer Daya Nirkabel." },
  { "en": "Apa Itu Pancake Coil?", "id": "Kumparan Spiral Datar Tipis." },
  { "en": "Apa Kelebihan Pancake Coil?", "id": "Profil Tipis Dan Kopling Bagus." },
  { "en": "Apa Itu Basket Winding?", "id": "Lilitan Seperti Anyaman Keranjang." },
  { "en": "Apa Keuntungan Basket Winding?", "id": "Kapasitansi Antar Lilitan Sangat Rendah." },
  { "en": "Apa Itu Honeycomb Winding?", "id": "Pola Lilitan Sarang Lebah." },
  { "en": "Apa Itu Bank Winding?", "id": "Teknik Lilitan Bertumpuk Mengurangi Kapasitansi." },
  { "en": "Apa Itu Universal Winding?", "id": "Lilitan Silang Mesin Otomatis." },
  { "en": "Apa Itu Pi Winding?", "id": "Lilitan Dibagi Menjadi Beberapa Seksi." },
  { "en": "Apa Tujuan Pi Winding?", "id": "Mengurangi Kapasitansi Parasitik Total." },
  { "en": "Apa Itu Progressive Winding?", "id": "Lilitan Maju Sepanjang Koker." },
  { "en": "Apa Itu Retrogressive Winding?", "id": "Lilitan Mundur Melawan Arah." },
  { "en": "Apa Itu Frog Leg Winding?", "id": "Gabungan Lap Dan Wave Winding." },
  { "en": "Dimana Frog Leg Winding Dipakai?", "id": "Jangkar Mesin Arus Searah Besar." },
  { "en": "Apa Itu Equalizer Ring?", "id": "Cincin Penyeimbang Tegangan Pada Jangkar." },
  { "en": "Apa Itu Dummy Coil?", "id": "Kumparan Palsu Untuk Keseimbangan Mekanis." },
  { "en": "Apakah Dummy Coil Terhubung Listrik?", "id": "Tidak, Hanya Sebagai Penyeimbang Berat." },
  { "en": "Apa Itu Dead Coil?", "id": "Kumparan Yang Tidak Menghasilkan Tegangan." },
  { "en": "Apa Itu Search Coil?", "id": "Kumparan Deteksi Perubahan Fluks." },
  { "en": "Apa Itu Exploring Coil?", "id": "Nama Lain Dari Search Coil." },
  { "en": "Apa Itu Flip Coil?", "id": "Kumparan Dibalik Untuk Ukur Medan." },
  { "en": "Apa Itu Magnetic Potting Compound?", "id": "Resin Campuran Serbuk Magnetik." },
  { "en": "Apa Gunanya Magnetic Potting?", "id": "Meningkatkan Transfer Panas Dan Induktansi." },
  { "en": "Apa Itu Open Slot Stator?", "id": "Bukaan Slot Sama Lebar Slot." },
  { "en": "Apa Itu Semi Closed Slot?", "id": "Bukaan Slot Lebih Kecil." },
  { "en": "Apa Kelebihan Semi Closed Slot?", "id": "Mengurangi Reluktansi Celah Udara." },
  { "en": "Apa Kelebihan Open Slot?", "id": "Memudahkan Pemasangan Kumparan Form Coil." },
  { "en": "Apa Itu Form Wound Coil?", "id": "Kumparan Dibentuk Sebelum Dimasukkan Slot." },
  { "en": "Apa Itu Mush Wound Coil?", "id": "Kawat Dimasukkan Acak Ke Slot." },
  { "en": "Apa Itu Hairpin Winding?", "id": "Kawat Batangan Persegi Bentuk Jepit." },
  { "en": "Apa Kelebihan Hairpin Winding?", "id": "Kepadatan Arus Dan Pendinginan Tinggi." },
  { "en": "Apa Itu Active Magnetic Bearing?", "id": "Bantalan Gantung Elektromagnetik Terkendali." },
  { "en": "Apa Singkatan AMB Pada Bantalan?", "id": "Active Magnetic Bearing." },
  { "en": "Apa Itu Passive Magnetic Bearing?", "id": "Levitasi Menggunakan Magnet Permanen Saja." },
  { "en": "Apa Kelemahan Passive Magnetic Bearing?", "id": "Stabilitas Rendah Sesuai Teorema Earnshaw." },
  { "en": "Apa Itu Backup Bearing?", "id": "Bantalan Mekanis Darurat Saat Listrik Mati." },
  { "en": "Apa Itu Touchdown Bearing?", "id": "Istilah Lain Untuk Backup Bearing." },
  { "en": "Apa Itu Bias Current Pada AMB?", "id": "Arus Dasar Untuk Melinearkan Gaya." },
  { "en": "Apa Itu Radial Magnetic Bearing?", "id": "Menahan Poros Arah Tegak Lurus." },
  { "en": "Apa Itu Axial Magnetic Bearing?", "id": "Menahan Poros Arah Memanjang." },
  { "en": "Apa Itu Conical Magnetic Bearing?", "id": "Menahan Beban Radial Dan Aksial Sekaligus." },
  { "en": "Apa Itu Vacuum Pressure Impregnation?", "id": "Teknik Isolasi Trafo Tekanan Vakum." },
  { "en": "Apa Singkatan VPI Dalam Trafo?", "id": "Vacuum Pressure Impregnation." },
  { "en": "Apa Tujuan Utama Proses VPI?", "id": "Menghilangkan Gelembung Udara Dalam Isolasi." },
  { "en": "Apa Itu Trickle Impregnation?", "id": "Meneteskan Resin Pada Kumparan Berputar." },
  { "en": "Apa Itu Dip And Bake?", "id": "Celup Pernis Lalu Oven Sampai Kering." },
  { "en": "Apa Itu Encapsulation?", "id": "Menutup Total Komponen Dengan Resin Tebal." },
  { "en": "Apa Itu Potting Cup?", "id": "Wadah Plastik Cetakan Enkapsulasi." },
  { "en": "Apa Itu Force Stroke Curve?", "id": "Grafik Hubungan Gaya Dan Jarak Plunger." },
  { "en": "Kapan Gaya Solenoida Paling Lemah?", "id": "Saat Plunger Terbuka Penuh Maksimum." },
  { "en": "Apa Itu Duty Cycle Solenoida?", "id": "Persentase Waktu Nyala Banding Total." },
  { "en": "Apa Itu Continuous Duty Solenoid?", "id": "Bisa Menyala Terus Tanpa Overheat." },
  { "en": "Apa Itu Intermittent Duty Solenoid?", "id": "Hanya Boleh Menyala Sebentar Saja." },
  { "en": "Apa Akibat Solenoida Intermittent Dinyalakan Terus?", "id": "Kumparan Terbakar Karena Panas Berlebih." },
  { "en": "Apa Itu Tubular Solenoid?", "id": "Solenoida Dengan Casing Besi Tabung." },
  { "en": "Apa Kelebihan Tubular Solenoid?", "id": "Efisiensi Fluks Tinggi Kebocoran Rendah." },
  { "en": "Apa Itu Open Frame Solenoid?", "id": "Rangka Besi Terbuka Bentuk C." },
  { "en": "Apa Itu Clapper Solenoid?", "id": "Armature Bergerak Engsel Seperti Tepukan." },
  { "en": "Apa Itu Vibrating Sample Magnetometer?", "id": "Alat Ukur Momen Magnetik Sampel Kecil." },
  { "en": "Apa Singkatan VSM Di Laboratorium?", "id": "Vibrating Sample Magnetometer." },
  { "en": "Bagaimana Prinsip Kerja VSM?", "id": "Sampel Bergetar Menginduksi Tegangan Deteksi." },
  { "en": "Apa Itu Pickup Coil Pada VSM?", "id": "Kumparan Penerima Sinyal Getaran Sampel." },
  { "en": "Apa Itu SQUID Magnetometer Sensitivity?", "id": "Mampu Deteksi Satu Kuanta Fluks." },
  { "en": "Apa Itu Faraday Balance?", "id": "Timbangan Ukur Suseptibilitas Magnetik." },
  { "en": "Apa Itu Gouy Balance?", "id": "Timbangan Ukur Benda Paramagnetik Panjang." },
  { "en": "Apa Beda Faraday Dan Gouy Balance?", "id": "Faraday Sampel Kecil, Gouy Sampel Panjang." },
  { "en": "Apa Itu Magnetic Force Microscopy Tip?", "id": "Jarum Magnetik Sangat Lancip." },
  { "en": "Apa Itu Lift Mode Pada MFM?", "id": "Scan Kedua Di Atas Permukaan Sampel." },
  { "en": "Apa Itu Back Iron Pada Motor?", "id": "Cincin Besi Penutup Jalur Fluks Stator." },
  { "en": "Apa Fungsi Back Iron?", "id": "Mencegah Kebocoran Fluks Ke Casing." },
  { "en": "Apa Itu Magnet Overhang?", "id": "Magnet Lebih Panjang Daripada Inti Rotor." },
  { "en": "Mengapa Magnet Dibuat Overhang?", "id": "Menangkap Fluks Fringing Ujung Rotor." },
  { "en": "Apa Itu Herringbone Skew?", "id": "Pola Miring Ganda Seperti Tulang Ikan." },
  { "en": "Apa Fungsi Herringbone Skew?", "id": "Menyeimbangkan Gaya Aksial Rotor." },
  { "en": "Apa Itu Magnetic Centering Force?", "id": "Gaya Alami Rotor Ke Tengah Stator." },
  { "en": "Apa Itu Magnetic End Effect?", "id": "Distorsi Medan Di Ujung Motor Linear." },
  { "en": "Apa Itu Cobalt Steel?", "id": "Baja Magnetik Dengan Koersivitas Sedang." },
  { "en": "Apa Itu Tungsten Steel?", "id": "Bahan Magnet Permanen Zaman Dulu." },
  { "en": "Apa Itu Vicalloy?", "id": "Paduan Vanadium Besi Dan Kobalt." },
  { "en": "Apa Keunikan Vicalloy?", "id": "Bisa Ditempa Menjadi Kawat Tipis." },
  { "en": "Apa Itu Cunife?", "id": "Paduan Tembaga Nikel Dan Besi." },
  { "en": "Apa Kelebihan Cunife?", "id": "Ulet Dan Bisa Dibubut Mesin." },
  { "en": "Apa Itu Platinum Cobalt?", "id": "Magnet Sangat Kuat Tapi Sangat Mahal." },
  { "en": "Dimana Platinum Cobalt Pernah Dipakai?", "id": "Jam Tangan Mewah Dan Medis." },
  { "en": "Apa Itu Magnetic Aftereffect?", "id": "Perubahan Magnetisasi Lambat Setelah Medan Tetap." },
  { "en": "Apa Istilah Lain Magnetic Aftereffect?", "id": "Magnetic Viscosity." },
  { "en": "Apa Itu Hopkinson Effect?", "id": "Puncak Suseptibilitas Dekat Titik Curie." },
  { "en": "Apa Itu Barret Effect?", "id": "Perubahan Volume Akibat Magnetostriksi." },
  { "en": "Apa Itu Nagaoka Coefficient?", "id": "Faktor Koreksi Induktansi Solenoida Pendek." },
  { "en": "Apa Itu Brooks Coil?", "id": "Bentuk Kumparan Induktansi Maksimum Per Kawat." },
  { "en": "Apa Rasio Dimensi Brooks Coil?", "id": "Diameter Sama Dengan Tinggi Dan Tebal." },
  { "en": "Apa Itu Toroid Mount?", "id": "Dudukan Plastik Isolator Untuk Toroida." },
  { "en": "Apa Itu Header Pin Trafo?", "id": "Terminal Kaki Trafo Untuk Solder PCB." },
  { "en": "Apa Itu Flying Lead?", "id": "Kabel Keluar Langsung Dari Kumparan." },
  { "en": "Apa Itu Center Leg Gap?", "id": "Celah Udara Hanya Di Kaki Tengah." },
  { "en": "Apa Itu E Core Gapping?", "id": "Mengasah Kaki Tengah Inti E." },
  { "en": "Apa Itu Tape Wound Core?", "id": "Inti Dari Pita Tipis Digulung." },
  { "en": "Apa Bentuk Tape Wound Core?", "id": "Biasanya Toroida Atau Bentuk C." },
  { "en": "Apa Itu Cut Core?", "id": "Inti Gulungan Pita Yang Dipotong." },
  { "en": "Apa Itu Uncut Core?", "id": "Inti Toroida Utuh Tanpa Potongan." },
  { "en": "Apa Itu Mag Amp Control Winding?", "id": "Kumparan Pengendali Saturasi Inti." },
  { "en": "Apa Itu Gate Winding?", "id": "Kumparan Utama Pada Magnetic Amplifier." },
  { "en": "Apa Itu Minor Hysteresis Loop?", "id": "Loop Kecil Di Dalam Loop Utama." },
  { "en": "Kapan Terjadi Minor Loop?", "id": "Saat Medan Berubah Tanpa Mencapai Jenuh." },
  { "en": "Apa Itu Virgin Curve Magnet?", "id": "Kurva Magnetisasi Dari Kondisi Demagnetisasi." },
  { "en": "Apa Itu Commutation Curve?", "id": "Garis Penghubung Puncak Loop Histeresis." },
  { "en": "Apa Itu Bulk Eraser?", "id": "Alat Penghapus Pita Kaset Sekaligus." },
  { "en": "Bagaimana Cara Kerja Bulk Eraser?", "id": "Elektromagnet Kuat Medan AC." },
  { "en": "Apa Itu Degausser Wand?", "id": "Tongkat Penghapus Magnet Monitor CRT." },
  { "en": "Apa Itu Magnetic Stripe Reader?", "id": "Kepala Pembaca Kartu Gesek." },
  { "en": "Apa Itu Two Frequency Recording?", "id": "Metode Rekam Kartu Identitas F2F." },
  { "en": "Apa Itu Magnetic Water Treatment?", "id": "Mencegah Kerak Pipa Dengan Magnet." },
  { "en": "Apakah Water Treatment Magnet Efektif?", "id": "Masih Menjadi Perdebatan Ilmiah." },
  { "en": "Apa Itu Magnetic Fuel Saver?", "id": "Klaim Hemat BBM Dengan Magnet." },
  { "en": "Apakah Magnetic Fuel Saver Terbukti?", "id": "Tidak Terbukti Secara Ilmiah." },
  { "en": "Apa Itu Magnetic Sweeper?", "id": "Sapu Magnet Pungut Paku Jalanan." },
  { "en": "Apa Itu Plate Magnet?", "id": "Magnet Lempeng Untuk Industri Makanan." },
  { "en": "Apa Itu Grate Magnet?", "id": "Magnet Kisi Kisi Dalam Corong." },
  { "en": "Apa Fungsi Grate Magnet?", "id": "Menangkap Logam Di Aliran Tepung." },
  { "en": "Apa Itu Magnetic Drum Separator?", "id": "Drum Berputar Memisahkan Pasir Besi." },
  { "en": "Apa Itu Magnetic Pulley?", "id": "Katrol Conveyor Berisi Magnet Permanen." },
  { "en": "Apa Itu Eddy Current Separator?", "id": "Memisahkan Logam Non Ferrous (Aluminium)." },
  { "en": "Bagaimana Eddy Current Separator Bekerja?", "id": "Logam Aluminium Terlempar Jauh Akibat Tolakan." },
  { "en": "Apa Itu Magnetic Field Viewing Film?", "id": "Lembaran Deteksi Pola Kutub Magnet." },
  { "en": "Apa Itu Ferrocell?", "id": "Penampil Medan Magnet Estetik 3D." },
  { "en": "Apa Prinsip Ferrocell?", "id": "Hamburan Cahaya Oleh Partikel Nano." },
  { "en": "Apa Itu Inti Bentuk E I?", "id": "Kombinasi Laminasi Huruf E Dan I." },
  { "en": "Apa Itu Inti Bentuk U I?", "id": "Kombinasi Laminasi Huruf U Dan I." },
  { "en": "Apa Itu Inti Bentuk U U?", "id": "Dua Bagian Huruf U Disatukan." },
  { "en": "Apa Kelebihan Inti Toroida?", "id": "Fluks Bocor Paling Rendah." },
  { "en": "Apa Kelemahan Inti Toroida?", "id": "Sulit Digulung Secara Otomatis." },
  { "en": "Apa Itu Inti Planar?", "id": "Inti Pipih Untuk PCB Datar." },
  { "en": "Apa Itu Planar Transformer Winding?", "id": "Jalur Tembaga PCB Sebagai Lilitan." },
  { "en": "Apa Kelebihan Trafo Planar?", "id": "Profil Sangat Tipis Dan Konsisten." },
  { "en": "Apa Itu Bobbinless Coil?", "id": "Kumparan Tanpa Koker Plastik." },
  { "en": "Bagaimana Bobbinless Coil Dibuat?", "id": "Kawat Bondable Dipanaskan Agar Lengket." },
  { "en": "Apa Itu Self Bonding Wire?", "id": "Kawat Magnet Dengan Lapisan Perekat." },
  { "en": "Apa Itu Solvent Bonding?", "id": "Merekam Kumparan Dengan Cairan Kimia." },
  { "en": "Apa Itu Heat Bonding?", "id": "Merekatkan Kumparan Dengan Udara Panas." },
  { "en": "Apa Itu Orthocyclic Winding Technique?", "id": "Penyusunan Kawat Sangat Rapi Padat." },
  { "en": "Apa Itu Perfect Layer Coil?", "id": "Kumparan Tanpa Celah Antar Lilitan." },
  { "en": "Apa Itu Scramble Winding?", "id": "Penggulungan Acak Yang Cepat." },
  { "en": "Apa Itu Wild Winding?", "id": "Istilah Lain Untuk Random Winding." },
  { "en": "Apa Itu Space Factor Kawat?", "id": "Rasio Tembaga Terhadap Total Penampang." },
  { "en": "Apa Itu Interlayer Dielectric?", "id": "Isolator Antara Lapisan Kumparan." },
  { "en": "Apa Itu Magnetic Shielding Foil?", "id": "Lembaran Logam Tipis Peredam Magnet." },
  { "en": "Apa Itu Netic Material?", "id": "Bahan Shielding Untuk Medan Kuat." },
  { "en": "Apa Itu Co Netic Material?", "id": "Bahan Shielding Untuk Medan Lemah." },
  { "en": "Apa Beda Netic Dan Co Netic?", "id": "Netic Anti Saturasi, Co Netic Permeabilitas Tinggi." },
  { "en": "Apa Itu Magnetic Continuity?", "id": "Jalur Fluks Tanpa Celah Udara." },
  { "en": "Apa Itu Reluctance Motor Rotor?", "id": "Rotor Besi Bergerigi Tanpa Magnet." },
  { "en": "Apa Itu Salient Pole Rotor?", "id": "Rotor Dengan Kutub Menonjol Keluar." },
  { "en": "Apa Itu Non Salient Pole Rotor?", "id": "Rotor Silinder Mulus Tanpa Tonjolan." },
  { "en": "Apa Itu Cylindrical Rotor Generator?", "id": "Generator Putaran Tinggi Rotor Silinder." },
  { "en": "Apa Itu Turbo Generator?", "id": "Generator Uap Rotor Silinder Panjang." },
  { "en": "Apa Itu Hydro Generator?", "id": "Generator Air Rotor Kutub Tonjol." },
  { "en": "Apa Itu Magnetic Arc Blow?", "id": "Busur Api Membelok Akibat Magnet." },
  { "en": "Apa Itu Arc Chute?", "id": "Ruang Pemadam Busur Api Magnetik." },
  { "en": "Apa Itu Blowout Coil?", "id": "Kumparan Pembangkit Medan Pemadam Api." },
  { "en": "Dimana Blowout Coil Dipasang?", "id": "Seri Dengan Kontak Utama Kontaktor." },
  { "en": "Apa Itu Magnetic Latching Relay?", "id": "Relay Hemat Energi Dua Posisi Stabil." },
  { "en": "Bagaimana Cara Memindah Latching Relay?", "id": "Memberi Pulsa Tegangan Sesaat." },
  { "en": "Apa Itu Remanence Relay?", "id": "Relay Menahan Kontak Dengan Magnetisme Sisa." },
  { "en": "Apa Itu Zero Crossing Relay?", "id": "Relay Aktif Saat Gelombang Nol." },
  { "en": "Apa Itu Reed Relay?", "id": "Relay Kecil Berbasis Tabung Kaca." },
  { "en": "Apa Itu Mercury Wetted Relay?", "id": "Relay Dengan Kontak Basah Merkuri." },
  { "en": "Apa Kelebihan Mercury Relay?", "id": "Tidak Ada Kontak Memantul (Bounce)." },
  { "en": "Apa Itu Eddy Current Sensor?", "id": "Sensor Jarak Logam Non Kontak." },
  { "en": "Apa Target Eddy Current Sensor?", "id": "Harus Logam Konduktif Listrik." },
  { "en": "Apa Itu Lift Off Effect?", "id": "Pengaruh Jarak Probe Ke Benda Uji." },
  { "en": "Apa Itu Conductivity Measurement?", "id": "Mengukur Konduktivitas Dengan Arus Eddy." },
  { "en": "Apa Satuan IACS?", "id": "Persen Konduktivitas Terhadap Tembaga Murni." },
  { "en": "Apa Singkatan IACS?", "id": "International Annealed Copper Standard." },
  { "en": "Apa Itu Depth Of Penetration?", "id": "Kedalaman Arus Eddy Masuk Logam." },
  { "en": "Apa Itu Skin Depth Magnetik?", "id": "Kedalaman Medan Magnet Menembus Konduktor." },
  { "en": "Rumus Skin Depth Bergantung Apa?", "id": "Frekuensi, Permeabilitas, Dan Konduktivitas." },
  { "en": "Frekuensi Tinggi Skin Depth Bagaimana?", "id": "Skin Depth Semakin Tipis Dangkal." },
  { "en": "Apa Itu Induction Hardening?", "id": "Mengeraskan Permukaan Baja Dengan Induksi." },
  { "en": "Mengapa Induction Hardening Efisien?", "id": "Panas Hanya Di Permukaan Luar." },
  { "en": "Apa Itu Induction Melting?", "id": "Melebur Logam Dalam Tungku Induksi." },
  { "en": "Apa Kelebihan Induction Melting?", "id": "Adukan Logam Cair Terjadi Alami." },
  { "en": "Apa Itu Stirring Effect?", "id": "Gerakan Logam Cair Akibat Lorentz." },
  { "en": "Apa Itu Coreless Induction Furnace?", "id": "Tungku Lebur Tanpa Inti Besi." },
  { "en": "Apa Itu Channel Induction Furnace?", "id": "Tungku Dengan Saluran Logam Cair." },
  { "en": "Apa Itu Magnetic Levitation Train?", "id": "Kereta Melayang Tanpa Roda." },
  { "en": "Apa Sistem Maglev Jerman?", "id": "Transrapid Menggunakan Tarikan Magnet (EMS)." },
  { "en": "Apa Sistem Maglev Jepang?", "id": "SCMaglev Menggunakan Tolakan Superkonduktor (EDS)." },
  { "en": "Apa Itu Guideway Maglev?", "id": "Jalur Rel Khusus Kereta Magnet." },
  { "en": "Apa Itu Propulsion Coil?", "id": "Kumparan Pendorong Kereta Maju." },
  { "en": "Apa Itu Levitation Coil?", "id": "Kumparan Pengangkat Kereta Melayang." },
  { "en": "Apa Itu Guidance Coil?", "id": "Kumparan Penjaga Posisi Tengah Kereta." },
  { "en": "Apa Itu Null Flux Coil?", "id": "Kumparan Delapan Angka Untuk Stabilitas." },
  { "en": "Apa Itu Linear Generator?", "id": "Pembangkit Listrik Gerakan Maju Mundur." },
  { "en": "Apa Itu Free Piston Generator?", "id": "Mesin Piston Tanpa Engkol Magnetik." },
  { "en": "Apa Itu Shake Flashlight?", "id": "Senter Diisi Dengan Mengocok Magnet." },
  { "en": "Apa Prinsip Shake Flashlight?", "id": "Magnet Bergerak Melewati Kumparan Solenoida." },
  { "en": "Apa Itu Joule Thief Circuit?", "id": "Pencuri Energi Baterai Hampir Habis." },
  { "en": "Komponen Utama Joule Thief Adalah?", "id": "Toroida Dengan Lilitan Ganda." },
  { "en": "Apa Itu Blocking Oscillator?", "id": "Osilator Putus Nyambung Berbasis Trafo." },
  { "en": "Apa Itu Magnetic Buzzer?", "id": "Penghasil Suara Mekanis Elektromagnetik." },
  { "en": "Apa Beda Magnetic Dan Piezo Buzzer?", "id": "Magnetic Pakai Kumparan, Piezo Kristal." },
  { "en": "Apa Itu Speaker Voice Coil?", "id": "Kumparan Penggerak Membran Speaker." },
  { "en": "Dimana Posisi Voice Coil?", "id": "Di Celah Sempit Magnet Permanen." },
  { "en": "Apa Itu Spider Pada Speaker?", "id": "Pegas Penahan Posisi Voice Coil." },
  { "en": "Apa Itu Magnetic Fluid Speaker?", "id": "Ferrofluid Di Celah Voice Coil." },
  { "en": "Apa Fungsi Ferrofluid Di Speaker?", "id": "Mendinginkan Kumparan Dan Meredam Resonansi." },
  { "en": "Apa Itu Dynamic Microphone?", "id": "Mikrofon Menggunakan Prinsip Induksi Magnet." },
  { "en": "Apa Itu Ribbon Microphone?", "id": "Mikrofon Pita Aluminium Di Medan Magnet." },
  { "en": "Apa Itu Moving Coil Meter?", "id": "Alat Ukur Jarum Kumparan Putar." },
  { "en": "Apa Itu Taut Band Suspension?", "id": "Penggantung Kumparan Pita Logam Tegang." },
  { "en": "Apa Kelebihan Taut Band?", "id": "Tidak Ada Gesekan Bantalan Poros." },
  { "en": "Apa Itu Pivot And Jewel?", "id": "Bantalan Poros Jarum Meter Konvensional." },
  { "en": "Apa Itu Damping Torque?", "id": "Torsi Peredam Agar Jarum Tenang." },
  { "en": "Bagaimana Cara Damping Magnetik?", "id": "Bingkai Aluminium Kumparan Arus Eddy." },
  { "en": "Apa Itu Magnetic Shunt Instrument?", "id": "Pengatur Sensitivitas Alat Ukur Magnet." },
  { "en": "Apa Itu Magnetic Vane?", "id": "Daun Besi Pada Alat Ukur." },
  { "en": "Apa Itu Tangent Galvanometer?", "id": "Alat Ukur Arus Menggunakan Kompas." },
  { "en": "Apa Prinsip Tangent Galvanometer?", "id": "Medan Kumparan Tegak Lurus Bumi." },
  { "en": "Apa Itu Astatic Galvanometer?", "id": "Galvanometer Dua Jarum Saling Menetralkan." },
  { "en": "Apa Tujuan Astatic Galvanometer?", "id": "Menghilangkan Pengaruh Medan Magnet Bumi." },
  { "en": "Apa Itu Flux Quantum?", "id": "Unit Terkecil Fluks Magnetik." },
  { "en": "Simbol Flux Quantum Adalah?", "id": "Phi Nol." },
  { "en": "Berapa Nilai Flux Quantum?", "id": "Dua Kali Sepuluh Pangkat Minus Lima Belas." },
  { "en": "Apa Itu Josephson Junction?", "id": "Sambungan Superkonduktor Penerowongan Kuantum." },
  { "en": "Apa Itu Magnetic Monopole Theory?", "id": "Teori Partikel Kutub Tunggal." },
  { "en": "Siapa Pencetus Monopole Magnet?", "id": "Paul Dirac." },
  { "en": "Apa Itu Magnetic Anisotropy?", "id": "Sifat Magnetik Berbeda Tergantung Arah." },
  { "en": "Apa Itu Easy Axis Magnetization?", "id": "Arah Paling Mudah Untuk Memagnetisasi." },
  { "en": "Apa Itu Hard Axis Magnetization?", "id": "Arah Paling Sulit Untuk Memagnetisasi." },
  { "en": "Apa Itu Shape Anisotropy?", "id": "Anisotropi Akibat Bentuk Fisik Benda." },
  { "en": "Apa Itu Magnetocrystalline Anisotropy?", "id": "Anisotropi Akibat Struktur Kristal Internal." },
  { "en": "Apa Itu Induced Anisotropy?", "id": "Anisotropi Akibat Perlakuan Panas Atau Mekanik." },
  { "en": "Apa Itu Stress Anisotropy?", "id": "Anisotropi Akibat Tegangan Tarik Atau Tekan." },
  { "en": "Apa Itu Isotropic Material?", "id": "Sifat Magnetik Sama Ke Segala Arah." },
  { "en": "Apa Itu Reflection Loss Shielding?", "id": "Rugi Energi Akibat Pantulan Gelombang." },
  { "en": "Apa Itu Absorption Loss Shielding?", "id": "Rugi Energi Diserap Tebal Bahan." },
  { "en": "Apa Itu Multiple Reflection Loss?", "id": "Pantulan Berulang Di Dalam Dinding Shield." },
  { "en": "Kapan Absorption Loss Dominan?", "id": "Pada Frekuensi Tinggi Dan Shield Tebal." },
  { "en": "Kapan Reflection Loss Dominan?", "id": "Pada Frekuensi Rendah Dan Impedansi Beda." },
  { "en": "Apa Itu Skin Depth Shielding?", "id": "Ketebalan Efektif Menahan Gelombang Elektromagnetik." },
  { "en": "Apa Itu Conducted Emission?", "id": "Gangguan Elektromagnetik Merambat Lewat Kabel." },
  { "en": "Apa Itu Radiated Emission?", "id": "Gangguan Elektromagnetik Merambat Lewat Udara." },
  { "en": "Apa Itu Electromagnetic Compatibility (EMC)?", "id": "Kemampuan Alat Bekerja Tanpa Gangguan Magnetik." },
  { "en": "Apa Itu Electromagnetic Interference (EMI)?", "id": "Gangguan Sinyal Akibat Medan Luar." },
  { "en": "Apa Itu Susceptibility Test?", "id": "Uji Ketahanan Alat Terhadap Gangguan Luar." },
  { "en": "Apa Itu Emission Test?", "id": "Uji Seberapa Besar Alat Mengganggu Lingkungan." },
  { "en": "Apa Itu LISN Dalam Pengujian EMI?", "id": "Jaringan Stabilisasi Impedansi Saluran." },
  { "en": "Apa Singkatan LISN?", "id": "Line Impedance Stabilization Network." },
  { "en": "Apa Itu Swinging Choke?", "id": "Induktor Dengan Induktansi Berubah Sesuai Arus." },
  { "en": "Apa Kegunaan Swinging Choke?", "id": "Filter Power Supply Beban Bervariasi." },
  { "en": "Apa Itu Bleeder Resistor Magnetik?", "id": "Beban Minimum Mencegah Lonjakan Tegangan." },
  { "en": "Apa Itu Saturable Core Reactor?", "id": "Reaktor Inti Jenuh Pengendali Arus." },
  { "en": "Apa Itu Control Winding Magamp?", "id": "Lilitan DC Pengatur Titik Saturasi." },
  { "en": "Apa Keuntungan Magnetic Amplifier?", "id": "Tahan Radiasi Dan Overload Tinggi." },
  { "en": "Apa Itu Self Saturation Magamp?", "id": "Magamp Menggunakan Dioda Untuk Umpan Balik." },
  { "en": "Apa Itu Flux Reset Control?", "id": "Mengembalikan Fluks Ke Posisi Awal." },
  { "en": "Apa Itu Bifilar Winding Ratio?", "id": "Satu Banding Satu Antar Lilitan." },
  { "en": "Apa Itu Trifilar Winding?", "id": "Tiga Kawat Digulung Secara Bersamaan." },
  { "en": "Apa Itu Quadrifilar Winding?", "id": "Empat Kawat Digulung Secara Bersamaan." },
  { "en": "Apa Tujuan Multifilar Winding?", "id": "Kopling Sangat Erat Dan Resistansi Seimbang." },
  { "en": "Apa Itu Tape Head Azimuth?", "id": "Sudut Celah Head Terhadap Pita." },
  { "en": "Apa Itu Zenith Alignment?", "id": "Kemiringan Head Terhadap Permukaan Pita." },
  { "en": "Apa Itu Track Height?", "id": "Posisi Vertikal Head Terhadap Pita." },
  { "en": "Apa Itu AC Bias Recording?", "id": "Sinyal Frekuensi Tinggi Linierkan Rekaman." },
  { "en": "Apa Itu DC Bias Recording?", "id": "Metode Lama Bising Tinggi Distorsi Tinggi." },
  { "en": "Apa Itu Bias Oscillator?", "id": "Pembangkit Gelombang Sinus Frekuensi Tinggi." },
  { "en": "Apa Itu Print Through Effect?", "id": "Magnetisasi Pindah Ke Lapisan Pita Tetangga." },
  { "en": "Apa Itu Pre Echo?", "id": "Suara Terdengar Sebelum Lagu Mulai." },
  { "en": "Apa Itu Post Echo?", "id": "Suara Terdengar Setelah Lagu Selesai." },
  { "en": "Apa Itu Cassette Tape Housing?", "id": "Cangkang Plastik Pelindung Pita Magnetik." },
  { "en": "Apa Itu Pressure Pad Tape?", "id": "Busa Penekan Pita Ke Head." },
  { "en": "Apa Itu Capstan Shaft?", "id": "Poros Logam Pemutar Pita Presisi." },
  { "en": "Apa Itu Pinch Roller?", "id": "Roda Karet Penjepit Pita Ke Capstan." },
  { "en": "Apa Itu Wow And Flutter?", "id": "Variasi Kecepatan Pita Menyebabkan Nada Goyang." },
  { "en": "Apa Itu Perminvar Material?", "id": "Paduan Permeabilitas Konstan Medan Rendah." },
  { "en": "Apa Itu Isoperm Material?", "id": "Paduan Dengan Presipitasi Kristal Terarah." },
  { "en": "Apa Itu Sinimax Material?", "id": "Paduan Besi Silikon Nikel." },
  { "en": "Apa Itu Monimax Material?", "id": "Paduan Molybdenum Nikel Besi." },
  { "en": "Apa Itu Deltamax Material?", "id": "Bahan Loop Histeresis Sangat Kotak." },
  { "en": "Apa Itu Square Loop Ferrite?", "id": "Ferrite Khusus Untuk Memori Dan Switching." },
  { "en": "Apa Itu Soft Ferrite Applications?", "id": "Trafo, Induktor, Dan Antena." },
  { "en": "Apa Itu Hard Ferrite Applications?", "id": "Magnet Speaker Dan Motor DC." },
  { "en": "Apa Itu Plastiform Magnet?", "id": "Magnet Karet Fleksibel Bonded." },
  { "en": "Apa Itu Magnetic Rubber?", "id": "Serbuk Barium Ferrite Dalam Karet Sintetis." },
  { "en": "Apa Itu Halbach Array Sphere?", "id": "Bola Magnet Medan Internal Seragam." },
  { "en": "Apa Itu Magnetic Lens?", "id": "Medan Magnet Pemfokus Berkas Elektron." },
  { "en": "Dimana Magnetic Lens Digunakan?", "id": "Mikroskop Elektron Dan Tabung CRT." },
  { "en": "Apa Itu Quadrupole Magnet?", "id": "Magnet Empat Kutub Pemfokus Partikel." },
  { "en": "Apa Itu Sextupole Magnet?", "id": "Magnet Enam Kutub Koreksi Aberasi." },
  { "en": "Apa Itu Octupole Magnet?", "id": "Magnet Delapan Kutub Koreksi Lanjut." },
  { "en": "Apa Itu Kicker Magnet?", "id": "Magnet Cepat Pembelok Berkas Partikel." },
  { "en": "Apa Itu Septum Magnet?", "id": "Pemisah Ruang Medan Dan Tanpa Medan." },
  { "en": "Apa Itu Undulator?", "id": "Susunan Magnet Periodik Pembangkit Sinar X." },
  { "en": "Apa Itu Wiggler Magnet?", "id": "Undulator Dengan Medan Lebih Kuat." },
  { "en": "Apa Itu Synchrotron Radiation?", "id": "Cahaya Akibat Elektron Dibelokkan Magnet." },
  { "en": "Apa Itu Free Electron Laser?", "id": "Laser Menggunakan Undulator Magnetik." },
  { "en": "Apa Itu Magnetic Confinement Fusion?", "id": "Fusi Nuklir Mengurung Plasma Dengan Magnet." },
  { "en": "Apa Itu Z Pinch Effect?", "id": "Kompresi Plasma Oleh Arus Sendiri." },
  { "en": "Apa Itu Theta Pinch?", "id": "Kompresi Plasma Oleh Medan Magnet Luar." },
  { "en": "Apa Itu Reversed Field Pinch?", "id": "Konfigurasi Toroida Plasma Stabil." },
  { "en": "Apa Itu Spheromak?", "id": "Konfigurasi Plasma Toroida Tanpa Inti." },
  { "en": "Apa Itu Field Reversed Configuration?", "id": "Plasma Tanpa Toroida Pusat." },
  { "en": "Apa Itu Magnetic Mirror Effect?", "id": "Partikel Terpantul Di Medan Kuat." },
  { "en": "Apa Itu Loss Cone?", "id": "Sudut Dimana Partikel Lolos Dari Cermin." },
  { "en": "Apa Itu Landau Quantization?", "id": "Kuantisasi Orbit Elektron Di Medan Magnet." },
  { "en": "Apa Itu De Haas Van Alphen?", "id": "Osilasi Magnetisasi Pada Suhu Rendah." },
  { "en": "Apa Itu Shubnikov De Haas?", "id": "Osilasi Resistansi Dalam Medan Magnet." },
  { "en": "Apa Itu Quantum Hall Effect?", "id": "Konduktansi Terkuantisasi Di Medan Kuat." },
  { "en": "Apa Itu Fractional Quantum Hall?", "id": "Efek Hall Kuantum Pecahan Bilangan." },
  { "en": "Apa Itu Magnetic Flux Tube?", "id": "Tabung Imajiner Berisi Garis Gaya." },
  { "en": "Apa Itu Flux Transfer Event?", "id": "Transfer Energi Magnetik Matahari Bumi." },
  { "en": "Apa Itu Magnetopause?", "id": "Batas Luar Magnetosfer Bumi." },
  { "en": "Apa Itu Magnetosheath?", "id": "Daerah Turbulen Di Luar Magnetopause." },
  { "en": "Apa Itu Bow Shock?", "id": "Gelombang Kejut Angin Matahari Depan Bumi." },
  { "en": "Apa Itu Magnetotail?", "id": "Ekor Magnetosfer Menjauhi Matahari." },
  { "en": "Apa Itu Plasma Sheet?", "id": "Lapisan Plasma Di Tengah Magnetotail." },
  { "en": "Apa Itu Ring Current Earth?", "id": "Arus Ion Mengelilingi Ekuator Bumi." },
  { "en": "Apa Itu Birkeland Current?", "id": "Arus Listrik Mengalir Sepanjang Garis Medan." },
  { "en": "Apa Itu Geomagnetic Storm Index?", "id": "Ukuran Kekuatan Badai Magnetik Global." },
  { "en": "Apa Itu K Index?", "id": "Indeks Lokal Gangguan Magnetik." },
  { "en": "Apa Itu Planetary K Index (Kp)?", "id": "Rata Rata K Index Global." },
  { "en": "Apa Itu Disturbance Storm Time (Dst)?", "id": "Ukuran Kekuatan Ring Current." },
  { "en": "Apa Itu Initial Permeability?", "id": "Permeabilitas Pada Medan Magnet Sangat Lemah." },
  { "en": "Apa Simbol Initial Permeability?", "id": "Mu I Atau Mu Awal." },
  { "en": "Apa Itu Maximum Permeability?", "id": "Puncak Tertinggi Kurva Permeabilitas." },
  { "en": "Apa Itu Amplitude Permeability?", "id": "Permeabilitas Pada Amplitudo AC Tertentu." },
  { "en": "Apa Itu Effective Permeability?", "id": "Permeabilitas Inti Dengan Celah Udara." },
  { "en": "Apa Rumus Effective Permeability?", "id": "Bergantung Geometri Inti Dan Celah." },
  { "en": "Apa Itu Apparent Permeability?", "id": "Permeabilitas Terukur Pada Batang Magnet." },
  { "en": "Apa Itu Inductance Factor AL?", "id": "Induktansi Per Satu Lilitan Kuadrat." },
  { "en": "Apa Satuan Inductance Factor?", "id": "Nanohenry Per Turn Kuadrat." },
  { "en": "Apa Itu Loss Factor Magnetik?", "id": "Rasio Tan Delta Terhadap Permeabilitas." },
  { "en": "Apa Itu Hysteresis Material Constant?", "id": "Konstanta Bahan Ukur Rugi Histeresis." },
  { "en": "Apa Itu Jordan Analysis?", "id": "Pemisahan Rugi Histeresis, Eddy, Sisa." },
  { "en": "Apa Itu Residual Loss?", "id": "Rugi Magnetik Selain Histeresis Eddy." },
  { "en": "Apa Penyebab Residual Loss?", "id": "Relaksasi Magnetik Dan Resonansi Dimensional." },
  { "en": "Apa Itu Accommodation Permeability?", "id": "Permeabilitas Setelah Demagnetisasi Siklus Kecil." },
  { "en": "Apa Itu Magnetic Aging Factor?", "id": "Persen Perubahan Permeabilitas Akibat Waktu." },
  { "en": "Apa Itu Curie Point Writer?", "id": "Menulis Data Dengan Memanaskan Magnet." },
  { "en": "Apa Itu Thermomagnetic Recording?", "id": "Perekaman Magnetik Bantuan Panas Laser." },
  { "en": "Apa Itu Magnetic Bubble Material?", "id": "Garnet Film Tipis Untuk Memori." },
  { "en": "Apa Itu Stripe Domain?", "id": "Domain Magnetik Berbentuk Garis Garis." },
  { "en": "Apa Itu Maze Domain?", "id": "Domain Magnetik Berbentuk Labirin Acak." },
  { "en": "Apa Itu Closure Domain?", "id": "Domain Penutup Di Permukaan Kristal." },
  { "en": "Apa Fungsi Closure Domain?", "id": "Meminimalkan Energi Medan Magnet Luar." },
  { "en": "Apa Itu Bitter Pattern Technique?", "id": "Melihat Domain Dengan Serbuk Magnetik." },
  { "en": "Apa Itu Magneto Resistance Ratio?", "id": "Persentase Perubahan Resistansi Dalam Medan." },
  { "en": "Apa Itu Colossal Magnetoresistance?", "id": "Perubahan Resistansi Ekstrem Bahan Mangan." },
  { "en": "Apa Singkatan CMR Dalam Material?", "id": "Colossal Magnetoresistance." },
  { "en": "Apa Itu Ballistic Demagnetization Factor?", "id": "Faktor Demagnetisasi Pengukuran Galvanometer Balistik." },
  { "en": "Apa Itu Magnetic Pole Strength?", "id": "Kekuatan Kutub Dalam Satuan Ampere Meter." },
  { "en": "Apa Simbol Kekuatan Kutub?", "id": "M Kecil Atau Qm." },
  { "en": "Apa Itu Magnetic Dipole Moment?", "id": "Perkalian Kekuatan Kutub Dan Jarak." },
  { "en": "Apa Itu Magnetic Shell Strength?", "id": "Momen Magnetik Per Satuan Luas." },
  { "en": "Apa Itu Magnetic Double Layer?", "id": "Distribusi Dipol Magnetik Pada Permukaan." },
  { "en": "Apa Itu Push Pull Solenoid?", "id": "Solenoida Bisa Dorong Dan Tarik." },
  { "en": "Apa Itu Keep Solenoid?", "id": "Solenoida Dengan Magnet Penahan Permanen." },
  { "en": "Apa Itu Rotary Actuator Magnetik?", "id": "Penggerak Putar Terbatas Sudut Tertentu." },
  { "en": "Apa Itu Torque Motor Actuator?", "id": "Motor Torsi Tinggi Putaran Terbatas." },
  { "en": "Apa Itu Moving Magnet Actuator?", "id": "Magnet Bergerak Kumparan Diam." },
  { "en": "Apa Itu Moving Coil Actuator?", "id": "Kumparan Bergerak Magnet Diam." },
  { "en": "Apa Kelebihan Moving Coil Actuator?", "id": "Massa Bergerak Ringan Respon Cepat." },
  { "en": "Apa Itu Force Constant Actuator?", "id": "Gaya Per Ampere Arus Masuk." },
  { "en": "Apa Satuan Force Constant?", "id": "Newton Per Ampere." },
  { "en": "Apa Itu Back EMF Constant?", "id": "Tegangan Per Kecepatan Sudut." },
  { "en": "Apa Satuan Back EMF Constant?", "id": "Volt Detik Per Radian." },
  { "en": "Apa Hubungan Force Dan EMF Constant?", "id": "Nilainya Sama Dalam Satuan SI." },
  { "en": "Apa Itu Magnetic Spring Rate?", "id": "Kekakuan Pegas Magnetik Non Linear." },
  { "en": "Apa Itu Magnetic Damping Coefficient?", "id": "Gaya Hambat Per Satuan Kecepatan." },
  { "en": "Apa Itu Magnetic Stiffness?", "id": "Perubahan Gaya Terhadap Perubahan Posisi." },
  { "en": "Apa Itu Negative Magnetic Stiffness?", "id": "Gaya Bertambah Saat Jarak Menjauh." },
  { "en": "Apa Itu Magnetic Suspension System?", "id": "Sistem Levitasi Pasif Atau Aktif." },
  { "en": "Apa Itu Diamagnetic Suspension?", "id": "Levitasi Stabil Menggunakan Bahan Diamagnetik." },
  { "en": "Apa Itu Superconducting Suspension?", "id": "Levitasi Stabil Menggunakan Efek Meissner." },
  { "en": "Apa Itu Flux Pinning Suspension?", "id": "Levitasi Terkunci Superkonduktor Tipe Dua." },
  { "en": "Apa Itu Magnetic Bearing Stiffness?", "id": "Kemampuan Bantalan Menahan Beban Luar." },
  { "en": "Apa Itu Cross Coupling Stiffness?", "id": "Gaya Arah X Akibat Gerakan Y." },
  { "en": "Apa Itu Magnetic Unbalance Force?", "id": "Gaya Samping Akibat Rotor Tidak Tengah." },
  { "en": "Apa Itu Magnetic Centerline?", "id": "Garis Tengah Efektif Medan Magnet." },
  { "en": "Apa Itu Magnetic Neutral Plane?", "id": "Bidang Dimana Tegangan Induksi Nol." },
  { "en": "Apa Itu Geomagnetic Equator?", "id": "Garis Lingkar Bumi Inklinasi Nol." },
  { "en": "Apa Itu Geomagnetic Poles?", "id": "Titik Potong Sumbu Dipol Bumi." },
  { "en": "Apa Beda Kutub Magnet Dan Geomagnet?", "id": "Geomagnet Model Dipol, Magnet Riil." },
  { "en": "Apa Itu South Atlantic Anomaly?", "id": "Daerah Medan Magnet Bumi Terlemah." },
  { "en": "Apa Dampak South Atlantic Anomaly?", "id": "Radiasi Tinggi Bagi Satelit Melintas." },
  { "en": "Apa Itu Wandering Pole?", "id": "Pergerakan Alami Kutub Magnet Bumi." },
  { "en": "Apa Itu Secular Variation?", "id": "Perubahan Medan Bumi Jangka Panjang." },
  { "en": "Apa Itu Diurnal Variation?", "id": "Perubahan Medan Bumi Harian Siang Malam." },
  { "en": "Apa Penyebab Diurnal Variation?", "id": "Arus Ionosfer Akibat Sinar Matahari." },
  { "en": "Apa Itu Micropulsations?", "id": "Fluktuasi Cepat Medan Magnet Bumi." },
  { "en": "Apa Itu Magnetotellurics?", "id": "Pencitraan Bumi Menggunakan Medan Alami." },
  { "en": "Apa Itu Aeromagnetic Survey?", "id": "Pemetaan Magnet Dari Pesawat Terbang." },
  { "en": "Apa Guna Aeromagnetic Survey?", "id": "Mencari Deposit Mineral Dan Minyak." },
  { "en": "Apa Itu Marine Magnetometer?", "id": "Sensor Magnet Ditarik Kapal Laut." },
  { "en": "Apa Itu Gradiometer Magnetik?", "id": "Mengukur Perbedaan Medan Dua Titik." },
  { "en": "Apa Kelebihan Gradiometer?", "id": "Menghilangkan Noise Medan Jarak Jauh." },
  { "en": "Apa Itu Axial Gradiometer?", "id": "Sensor Disusun Sepanjang Satu Sumbu." },
  { "en": "Apa Itu Planar Gradiometer?", "id": "Sensor Disusun Pada Bidang Datar." },
  { "en": "Apa Itu Magnetic Signature?", "id": "Pola Medan Unik Suatu Objek." },
  { "en": "Apa Itu Degaussing Station?", "id": "Fasilitas Penghapus Magnet Kapal Laut." },
  { "en": "Apa Itu Flash Magnetization?", "id": "Magnetisasi Cepat Dengan Kapasitor Bank." },
  { "en": "Apa Itu Continuous Magnetization?", "id": "Magnetisasi Dengan Arus DC Stabil." },
  { "en": "Apa Itu Anisotropic Magnet?", "id": "Magnet Punya Arah Kuat Tertentu." },
  { "en": "Apa Itu Isotropic Magnet?", "id": "Kekuatan Magnet Sama Segala Arah." },
  { "en": "Apa Itu Oriented Magnet?", "id": "Magnet Yang Partikelnya Sudah Disearahkan." },
  { "en": "Apa Itu Unoriented Magnet?", "id": "Magnet Dengan Partikel Acak." },
  { "en": "Apa Itu Calendar Process Magnet?", "id": "Magnet Karet Dibuat Dengan Gilas." },
  { "en": "Apa Itu Extrusion Process Magnet?", "id": "Magnet Karet Dibuat Dengan Semprot." },
  { "en": "Apa Itu Injection Molded Ferrite?", "id": "Ferrite Campur Plastik Cetak Injeksi." },
  { "en": "Apa Keuntungan Injection Molded Magnet?", "id": "Bentuk Rumit Dan Presisi Tinggi." },
  { "en": "Apa Itu Compression Bonded Neodymium?", "id": "Serbuk Neodymium Diikat Epoksi Tekan." },
  { "en": "Apa Itu Sintered Neodymium?", "id": "Serbuk Neodymium Dipanaskan Hingga Padat." },
  { "en": "Mana Lebih Kuat Sintered Atau Bonded?", "id": "Sintered Jauh Lebih Kuat." },
  { "en": "Apa Itu Coating Magnet Neodymium?", "id": "Lapisan Nikel Tembaga Anti Karat." },
  { "en": "Mengapa Neodymium Butuh Coating?", "id": "Karena Sangat Mudah Berkarat (Oksidasi)." },
  { "en": "Apa Itu Samarium Cobalt Grade?", "id": "Tipe Satu Lima Dan Dua Tujuh." },
  { "en": "Apa Beda SmCo 1:5 Dan 2:17?", "id": "Dua Tujuh Lebih Kuat Tahan Panas." },
  { "en": "Apa Itu Ceramic Magnet Grade?", "id": "C1, C5, C8 Adalah Kualitas Ferrite." },
  { "en": "Grade Ferrite Paling Umum Adalah?", "id": "C5 Dan C8." },
  { "en": "Apa Itu N35 N52 Magnet?", "id": "Kode Kualitas Kekuatan Magnet Neodymium." },
  { "en": "Apa Arti Angka Pada N52?", "id": "Produk Energi Maksimum Mega Gauss Oersted." },
  { "en": "Apa Arti Huruf M H SH?", "id": "Kode Ketahanan Suhu Magnet Neodymium." },
  { "en": "Kode N Tanpa Huruf Artinya?", "id": "Suhu Kerja Maksimal Delapan Puluh Derajat." },
  { "en": "Apa Itu Efek Einstein De Haas?", "id": "Rotasi Benda Akibat Perubahan Magnetisasi." },
  { "en": "Apa Itu Efek Barnett?", "id": "Benda Berputar Menjadi Bersifat Magnet." },
  { "en": "Apa Itu Efek Voigt?", "id": "Bias Cahaya Gas Dalam Magnet." },
  { "en": "Apa Itu Efek Cotton Mouton?", "id": "Bias Cahaya Cairan Dalam Magnet." },
  { "en": "Apa Itu Efek Inverse Faraday?", "id": "Cahaya Sirkular Menginduksi Medan Magnet." },
  { "en": "Apa Itu Model Gyrator Capacitor?", "id": "Analogi Rangkaian Magnetik Paling Akurat." },
  { "en": "Dalam Model Gyrator Kapasitor Mewakili Apa?", "id": "Permeance Dari Elemen Magnetik." },
  { "en": "Apa Kelemahan Analogi Reluktansi Resistansi?", "id": "Tidak Memodelkan Penyimpanan Energi Magnetik." },
  { "en": "Apa Itu Magnetic Dual Circuit?", "id": "Metode Konversi Rangkaian Listrik Magnet." },
  { "en": "Apa Itu Inti Bentuk E T D?", "id": "Economic Transformer Design Core." },
  { "en": "Apa Kelebihan Inti E T D?", "id": "Diameter Kawat Bisa Lebih Besar." },
  { "en": "Apa Itu Inti Bentuk E C?", "id": "E Core Dengan Kaki Bulat." },
  { "en": "Apa Itu Inti Bentuk E R?", "id": "E Core Planar Profil Rendah." },
  { "en": "Apa Itu Carbonyl Iron Powder?", "id": "Serbuk Besi Murni Proses Kimia." },
  { "en": "Apa Kelebihan Carbonyl Iron Powder?", "id": "Stabilitas Suhu Sangat Baik." },
  { "en": "Apa Itu Atomization Process Magnet?", "id": "Pembuatan Serbuk Logam Semprotan Gas." },
  { "en": "Apa Itu Green Compact Magnet?", "id": "Bentuk Magnet Padat Sebelum Dibakar." },
  { "en": "Apa Itu Sintering Atmosphere?", "id": "Gas Pelindung Saat Pembakaran Magnet." },
  { "en": "Apa Itu Isostatic Pressing?", "id": "Menekan Serbuk Magnet Dari Segala Arah." },
  { "en": "Apa Itu Die Pressing?", "id": "Menekan Serbuk Dalam Cetakan Besi." },
  { "en": "Apa Itu Wet Pressing Magnet?", "id": "Menekan Serbuk Dalam Medan Magnet." },
  { "en": "Apa Itu Dry Pressing Magnet?", "id": "Menekan Serbuk Kering Tanpa Medan." },
  { "en": "Apa Itu Magnetic Domain Nucleation?", "id": "Awal Pembentukan Domain Magnet Baru." },
  { "en": "Apa Itu Domain Wall Pinning?", "id": "Gerakan Dinding Domain Terhalang Cacat." },
  { "en": "Apa Efek Pinning Pada Koersivitas?", "id": "Meningkatkan Nilai Koersivitas Bahan." },
  { "en": "Apa Itu Exchange Coupling?", "id": "Interaksi Kuantum Antar Momen Magnet." },
  { "en": "Apa Itu Exchange Bias?", "id": "Geseran Loop Histeresis Akibat Antiferromagnetik." },
  { "en": "Apa Itu Superparamagnetisme?", "id": "Fluktuasi Termal Mengacak Arah Magnet." },
  { "en": "Kapan Superparamagnetisme Terjadi?", "id": "Pada Nanopartikel Ukuran Sangat Kecil." },
  { "en": "Apa Itu Blocking Temperature?", "id": "Suhu Dimana Superparamagnetisme Menjadi Stabil." },
  { "en": "Apa Itu Magnetic Viscosity Parameter?", "id": "Konstanta Waktu Relaksasi Magnetik." },
  { "en": "Apa Itu Dowell Curve?", "id": "Grafik Faktor Resistansi AC Kumparan." },
  { "en": "Apa Kegunaan Dowell Curve?", "id": "Menghitung Rugi Proximity Effect." },
  { "en": "Apa Itu Layer Porosity?", "id": "Faktor Kepadatan Lilitan Kumparan." },
  { "en": "Apa Itu Optimum Foil Thickness?", "id": "Tebal Tembaga Ideal Minimalkan Rugi." },
  { "en": "Apa Itu Rogowski Profile?", "id": "Bentuk Elektroda Minimalkan Medan Pinggir." },
  { "en": "Apa Itu Magnetic Pole Tip Saturation?", "id": "Ujung Kutub Jenuh Lebih Dulu." },
  { "en": "Apa Itu Magnetic Shunt Path?", "id": "Jalur Paralel Pengalih Fluks Utama." },
  { "en": "Apa Itu Magnetic Flux Concentrator?", "id": "Bahan Permeabilitas Tinggi Pemusat Fluks." },
  { "en": "Dimana Flux Concentrator Dipakai?", "id": "Pemanas Induksi Dan Sensor Hall." },
  { "en": "Apa Itu Magnetic Field Grading?", "id": "Distribusi Medan Agar Tidak Loncat." },
  { "en": "Apa Itu Magnetic Isolator Chip?", "id": "Pemisah Sinyal Menggunakan Kopling Magnet." },
  { "en": "Apa Singkatan G M R Isolator?", "id": "Giant Magnetoresistance Isolator." },
  { "en": "Apa Kelebihan Magnetic Isolator?", "id": "Lebih Cepat Dari Optocoupler." },
  { "en": "Apa Itu Planar Hall Effect?", "id": "Tegangan Hall Pada Bidang Sama." },
  { "en": "Apa Itu Anomalous Hall Effect?", "id": "Efek Hall Pada Bahan Feromagnetik." },
  { "en": "Apa Itu Spin Hall Effect?", "id": "Akumulasi Spin Pada Sisi Konduktor." },
  { "en": "Apa Itu Inverse Spin Hall Effect?", "id": "Konversi Arus Spin Jadi Listrik." },
  { "en": "Apa Itu Magnetic Tunnel Junction Barrier?", "id": "Isolator Tipis Di Antara Magnet." },
  { "en": "Bahan Barrier Paling Umum Adalah?", "id": "Magnesium Oksida." },
  { "en": "Apa Itu Spin Transfer Torque?", "id": "Mengubah Magnetisasi Dengan Arus Terpolarisasi." },
  { "en": "Apa Singkatan S T T R A M?", "id": "Spin Transfer Torque Random Access Memory." },
  { "en": "Apa Kelebihan S T T R A M?", "id": "Hemat Energi Dan Skalabilitas Tinggi." },
  { "en": "Apa Itu Race Track Memory?", "id": "Memori Domain Bergerak Di Kawat." },
  { "en": "Apa Itu Magnetic Logic Unit?", "id": "Komputasi Logika Dalam Memori Magnet." },
  { "en": "Apa Itu Adiabatic Demagnetization Refrigerator?", "id": "Pendingin Suhu Hampir Nol Mutlak." },
  { "en": "Apa Singkatan A D R Refrigerator?", "id": "Adiabatic Demagnetization Refrigerator." },
  { "en": "Apa Itu Magnetic Valve Control?", "id": "Mengatur Aliran Fluida Dengan Solenoida." },
  { "en": "Apa Itu Direct Acting Solenoid?", "id": "Plunger Langsung Buka Tutup Katup." },
  { "en": "Apa Itu Pilot Operated Solenoid?", "id": "Solenoida Menggerakkan Katup Pilot Kecil." },
  { "en": "Apa Kelebihan Pilot Operated?", "id": "Bisa Mengontrol Tekanan Sangat Tinggi." },
  { "en": "Apa Itu Bistable Solenoid Valve?", "id": "Katup Dua Posisi Hemat Energi." },
  { "en": "Apa Itu Magnetic Pickup Sensor?", "id": "Sensor Pasif Putaran Roda Gigi." },
  { "en": "Apakah Magnetic Pickup Butuh Daya?", "id": "Tidak Butuh Sumber Daya Eksternal." },
  { "en": "Apa Itu Hall Effect Vane Sensor?", "id": "Sensor Celah Terpotong Daun Logam." },
  { "en": "Apa Itu Gear Tooth Sensor?", "id": "Sensor Hall Khusus Deteksi Gigi." },
  { "en": "Apa Itu Zero Speed Sensor?", "id": "Sensor Deteksi Gerakan Sangat Lambat." },
  { "en": "Apa Itu Magnetic Scale?", "id": "Pita Magnetik Dengan Garis Kode." },
  { "en": "Apa Itu Readhead Magnetic Scale?", "id": "Sensor Pembaca Posisi Pita Magnet." },
  { "en": "Apa Itu Magnetic Tape Data Cartridge?", "id": "Kaset Data Kapasitas Sangat Besar." },
  { "en": "Apa Singkatan L T O Tape?", "id": "Linear Tape Open." },
  { "en": "Apa Itu Servo Track Pada Tape?", "id": "Jalur Pemandu Posisi Head Tulis." },
  { "en": "Apa Itu Helical Scan Recording?", "id": "Head Miring Berputar Terhadap Pita." },
  { "en": "Dimana Helical Scan Digunakan?", "id": "Video VHS Dan Dat Tape." },
  { "en": "Apa Itu Longitudinal Recording?", "id": "Head Diam Pita Bergerak Linear." },
  { "en": "Apa Itu Erasure Rate?", "id": "Efisiensi Penghapusan Data Magnetik." },
  { "en": "Apa Itu Magnetic Particle Clutch Brake?", "id": "Rem Kopling Serbuk Magnetik Presisi." },
  { "en": "Apa Itu Magnetic Hysteresis Brake?", "id": "Rem Torsi Konstan Bebas Gesekan." },
  { "en": "Apa Aplikasi Hysteresis Brake?", "id": "Pengatur Tegangan Benang Tekstil." },
  { "en": "Apa Itu Deperming?", "id": "Proses Demagnetisasi Kapal Selam." },
  { "en": "Apa Itu Coils Deperming Station?", "id": "Stasiun Besar Kumparan Penghapus Magnet." },
  { "en": "Apa Itu Magnetic Silencing?", "id": "Teknik Mengurangi Tanda Tangan Magnetik." },
  { "en": "Apa Itu Stray Field Interference?", "id": "Gangguan Akibat Medan Liar." },
  { "en": "Apa Itu Compensating Coil?", "id": "Kumparan Lawan Untuk Hapus Gangguan." },
  { "en": "Apa Itu Magnetic Shield Room?", "id": "Ruangan Kedap Medan Elektromagnetik." },
  { "en": "Apa Itu Faraday Cage Mesh?", "id": "Jaring Kawat Pelindung Gelombang." },
  { "en": "Apa Itu Waveguide Beyond Cutoff?", "id": "Lubang Pipa Penahan Gelombang Masuk." },
  { "en": "Apa Itu Fingerstock Gasket?", "id": "Logam Lentur Penutup Celah Pintu." },
  { "en": "Apa Itu Conductive Elastomer?", "id": "Karet Konduktif Untuk Gasket EMI." },
  { "en": "Apa Itu Magnetic Absorption Tile?", "id": "Ubin Penyerap Gelombang Radar." },
  { "en": "Apa Itu Stealth Technology Magnetics?", "id": "Material Penyerap Radar Pesawat Tempur." },
  { "en": "Apa Itu Radar Cross Section?", "id": "Ukuran Pantulan Gelombang Radar." },
  { "en": "Apa Itu Metamaterial Absorber?", "id": "Struktur Buatan Penyerap Gelombang Sempurna." },
  { "en": "Apa Itu Negative Permeability?", "id": "Sifat Metamaterial Pada Frekuensi Tertentu." },
  { "en": "Apa Itu Split Ring Resonator?", "id": "Struktur Cincin Ganda Metamaterial." },
  { "en": "Apa Itu Magnetic Cloaking?", "id": "Menyembunyikan Benda Dari Medan Magnet." },
  { "en": "Apa Itu Magnetic Wormhole?", "id": "Terowongan Fluks Magnetik Jarak Jauh." },
  { "en": "Apa Itu Rotational Hysteresis Loss?", "id": "Rugi Energi Saat Medan Berputar." },
  { "en": "Apa Beda Histeresis Alternating Dan Rotational?", "id": "Rotational Menjadi Nol Saat Saturasi." },
  { "en": "Apa Itu Rayleigh Region Magnetik?", "id": "Daerah Medan Lemah Permeabilitas Konstan." },
  { "en": "Apa Itu Hukum Rayleigh Magnet?", "id": "Hubungan Kuadratik Loop Histeresis Kecil." },
  { "en": "Apa Itu Steinmetz Coefficient?", "id": "Konstanta Material Untuk Rumus Histeresis." },
  { "en": "Apa Itu Magnetic Disaccommodation Coefficient?", "id": "Laju Penurunan Permeabilitas Terhadap Waktu." },
  { "en": "Apa Itu Hopkinson Peak?", "id": "Lonjakan Permeabilitas Dekat Suhu Curie." },
  { "en": "Apa Itu Magnetic Thermal Noise?", "id": "Fluktuasi Magnetisasi Akibat Suhu." },
  { "en": "Apa Itu Magnetization Creep?", "id": "Perubahan Lambat Magnetisasi Jangka Panjang." },
  { "en": "Apa Itu Magnetic Fatigue?", "id": "Perubahan Sifat Akibat Siklus Berulang." },
  { "en": "Apa Itu Burrows Permeameter?", "id": "Alat Ukur Magnetik Batang Ganda." },
  { "en": "Apa Itu Fahy Simplex Permeameter?", "id": "Alat Ukur Magnetik Batang Tunggal." },
  { "en": "Apa Itu Iliovici Permeameter?", "id": "Alat Ukur Potensial Magnetik Nol." },
  { "en": "Apa Itu Ewing Double Bar Method?", "id": "Metode Uji Histeresis Dua Batang." },
  { "en": "Apa Itu Campbell Bridge Magnetic?", "id": "Jembatan Ukur Induktansi Saling." },
  { "en": "Apa Itu Hartshorn Bridge?", "id": "Jembatan Ukur Suseptibilitas AC." },
  { "en": "Apa Itu Chattock Potentiometer?", "id": "Alat Ukur Beda Potensial Magnetik." },
  { "en": "Apa Fungsi Chattock Coil?", "id": "Mengukur M M F Antara Dua Titik." },
  { "en": "Apa Itu Rogowski Belt?", "id": "Kumparan Fleksibel Ukur Arus Besar." },
  { "en": "Apa Itu Magnetic Balance?", "id": "Alat Ukur Gaya Tarik Magnet." },
  { "en": "Apa Itu Quincke Method?", "id": "Metode Ukur Suseptibilitas Cairan." },
  { "en": "Apa Itu Gouy Method?", "id": "Metode Ukur Suseptibilitas Sampel Batang." },
  { "en": "Apa Itu Torque Magnetometer?", "id": "Alat Ukur Anisotropi Magnetik." },
  { "en": "Apa Itu Fluxmeter Ballistic?", "id": "Galvanometer Ukur Muatan Fluks Sesaat." },
  { "en": "Apa Itu Grassot Fluxmeter?", "id": "Fluxmeter Jarum Tanpa Torsi Pengendali." },
  { "en": "Apa Itu Digital Fluxmeter?", "id": "Integrator Elektronik Tegangan Induksi." },
  { "en": "Apa Itu Drift Pada Fluxmeter?", "id": "Perubahan Pembacaan Nol Terhadap Waktu." },
  { "en": "Apa Itu Weber Meter?", "id": "Nama Lain Dari Fluxmeter." },
  { "en": "Apa Itu Magnetic Standard?", "id": "Magnet Referensi Nilai Stabil." },
  { "en": "Apa Itu Hibbert Magnetic Standard?", "id": "Standar Fluks Menggunakan Gravitasi." },
  { "en": "Apa Itu Solenoid Standard?", "id": "Kumparan Udara Presisi Nilai Terhitung." },
  { "en": "Apa Itu Magnetic Phase Transition?", "id": "Perubahan Wujud Sifat Magnetik." },
  { "en": "Apa Itu First Order Transition?", "id": "Perubahan Magnetisasi Mendadak Tidak Kontinu." },
  { "en": "Apa Itu Second Order Transition?", "id": "Perubahan Suseptibilitas Pada Titik Curie." },
  { "en": "Apa Itu Critical Exponent Magnet?", "id": "Parameter Perilaku Dekat Titik Kritis." },
  { "en": "Apa Itu Mean Field Theory?", "id": "Teori Pendekatan Medan Rata Rata." },
  { "en": "Apa Itu Ising Model?", "id": "Model Matematika Spin Diskrit." },
  { "en": "Apa Itu Heisenberg Model?", "id": "Model Matematika Spin Vektor Kontinu." },
  { "en": "Apa Itu Spin Glass?", "id": "Sistem Magnetik Dengan Interaksi Acak." },
  { "en": "Apa Itu Frustrated Magnetism?", "id": "Spin Tidak Bisa Stabil Bersamaan." },
  { "en": "Apa Itu Geomagnetic Reversal Scale?", "id": "Jadwal Pembalikan Kutub Bumi." },
  { "en": "Apa Itu Magnetic Stratigraphy?", "id": "Penanggalan Batuan Berdasarkan Pola Magnet." },
  { "en": "Apa Itu Depositional Remanent Magnetization?", "id": "Magnetisasi Sedimen Saat Mengendap." },
  { "en": "Apa Itu Chemical Remanent Magnetization?", "id": "Magnetisasi Akibat Perubahan Kimia Batuan." },
  { "en": "Apa Itu Thermoremanent Magnetization?", "id": "Magnetisasi Batuan Beku Saat Mendingin." },
  { "en": "Apa Itu Viscous Remanent Magnetization?", "id": "Magnetisasi Lemah Yang Mudah Hilang." },
  { "en": "Apa Itu Anhysteretic Remanent Magnetization?", "id": "Magnetisasi Tanpa Histeresis Medan AC." },
  { "en": "Apa Itu Saturation Isothermal Remanence?", "id": "Magnetisasi Sisa Tertinggi Suatu Bahan." },
  { "en": "Apa Itu Coercivity Of Remanence?", "id": "Medan Balik Untuk Nolkan Sisa." },
  { "en": "Apa Itu Magnetic Susceptibility Meter?", "id": "Alat Ukur Suseptibilitas Batuan." },
  { "en": "Apa Itu Kappa Bridge?", "id": "Jembatan Ukur Suseptibilitas Presisi." },
  { "en": "Apa Itu Magnetic Gradiometry Survey?", "id": "Survei Arkeologi Deteksi Benda Terkubur." },
  { "en": "Apa Itu Proton Precession Frequency?", "id": "Frekuensi Putar Proton Medan Bumi." },
  { "en": "Apa Itu Larmor Frequency Formula?", "id": "Gamma Dikali Besar Medan Magnet." },
  { "en": "Apa Itu Gyromagnetic Ratio Proton?", "id": "Dua Koma Enam Tujuh Lima." },
  { "en": "Apa Itu Overhauser Effect?", "id": "Transfer Polarisasi Elektron Ke Inti." },
  { "en": "Apa Itu Dynamic Nuclear Polarization?", "id": "Meningkatkan Sinyal Resonansi Inti." },
  { "en": "Apa Itu Magnetic Resonance Elastography?", "id": "Pencitraan Kekakuan Jaringan Tubuh." },
  { "en": "Apa Itu Diffusion Tensor Imaging?", "id": "Melacak Serabut Saraf Otak." },
  { "en": "Apa Singkatan D T I Imaging?", "id": "Diffusion Tensor Imaging." },
  { "en": "Apa Itu Functional M R I?", "id": "Mendeteksi Aktivitas Otak Lewat Darah." },
  { "en": "Apa Singkatan F M R I?", "id": "Functional Magnetic Resonance Imaging." },
  { "en": "Apa Itu B O L D Signal?", "id": "Blood Oxygen Level Dependent." },
  { "en": "Apa Hubungan Oksigen Dan Magnet?", "id": "Darah Beroksigen Beda Sifat Magnetik." },
  { "en": "Apa Itu Deoxyhemoglobin?", "id": "Hemoglobin Tanpa Oksigen Bersifat Paramagnetik." },
  { "en": "Apa Itu Oxyhemoglobin?", "id": "Hemoglobin Beroksigen Bersifat Diamagnetik." },
  { "en": "Apa Itu Magnetic Hyperthermia?", "id": "Terapi Kanker Memanaskan Nanopartikel Magnet." },
  { "en": "Apa Itu Specific Absorption Rate?", "id": "Laju Penyerapan Energi Panas Jaringan." },
  { "en": "Apa Itu Neel Relaxation Time?", "id": "Waktu Pembalikan Spin Nanopartikel." },
  { "en": "Apa Itu Brownian Relaxation?", "id": "Rotasi Fisik Partikel Dalam Cairan." },
  { "en": "Apa Itu Magnetic Drug Targeting?", "id": "Mengarahkan Obat Dengan Magnet Luar." },
  { "en": "Apa Itu Magnetic Separation Cell?", "id": "Memisahkan Sel Darah Dengan Magnet." },
  { "en": "Apa Itu Immunomagnetic Separation?", "id": "Pemisahan Menggunakan Antibodi Berlabel Magnet." },
  { "en": "Apa Itu Magnetic Tweezers?", "id": "Memanipulasi Molekul D N A Tunggal." },
  { "en": "Apa Itu Magnetic Twist?", "id": "Memuntir Molekul Menggunakan Manik Magnet." },
  { "en": "Apa Itu Hall Effect Thruster?", "id": "Pendorong Ion Pesawat Antariksa." },
  { "en": "Apa Peran Magnet Di Thruster?", "id": "Memerangkap Elektron Untuk Ionisasi Gas." },
  { "en": "Apa Itu ExB Drift?", "id": "Gerakan Partikel Tegak Lurus Medan." },
  { "en": "Apa Itu Magnetic Nozzle Physics?", "id": "Ekspansi Plasma Supersonik Terkendali." },
  { "en": "Apa Itu Magneto Plasma Dynamic?", "id": "Pendorong Plasma Daya Sangat Besar." },
  { "en": "Apa Singkatan M P D Thruster?", "id": "Magneto Plasma Dynamic Thruster." },
  { "en": "Apa Itu Lorentz Force Accelerator?", "id": "Akselerator Plasma Gaya Lorentz." },
  { "en": "Apa Itu Pulsed Plasma Thruster?", "id": "Pendorong Plasma Pulsa Elektromagnetik." },
  { "en": "Apa Itu Magnetic Sail?", "id": "Layar Magnetik Menangkap Angin Matahari." },
  { "en": "Apa Itu Mini Magnetosphere?", "id": "Perlindungan Buatan Untuk Pesawat Antariksa." },
  { "en": "Apa Itu Electrodynamic Tether?", "id": "Kabel Konduktif Panjang Di Orbit." },
  { "en": "Apa Fungsi Electrodynamic Tether?", "id": "Menghasilkan Listrik Atau Gaya Drag." },
  { "en": "Apa Itu Magnetic Torquer?", "id": "Kumparan Pengendali Sikap Satelit." },
  { "en": "Bagaimana Magnetic Torquer Bekerja?", "id": "Berinteraksi Dengan Medan Magnet Bumi." },
  { "en": "Apa Itu Reaction Wheel Unloading?", "id": "Membuang Momentum Roda Dengan Magnet." },
  { "en": "Apa Itu Magnetometer Boom?", "id": "Tiang Panjang Jauhkan Sensor Magnet." },
  { "en": "Mengapa Magnetometer Ditaruh Di Boom?", "id": "Menghindari Gangguan Magnetik Badan Pesawat." },
  { "en": "Apa Itu Spacecraft Cleanliness Magnetic?", "id": "Standar Rendah Magnetik Komponen Satelit." },
  { "en": "Apa Itu Non Magnetic Tool?", "id": "Alat Kerja Berbahan Titanium Beryllium." },
  { "en": "Apa Itu Zero Field Cooling?", "id": "Mendinginkan Sampel Tanpa Medan Magnet." },
  { "en": "Apa Itu Field Cooled Magnetization?", "id": "Mendinginkan Sampel Dalam Medan Magnet." },
  { "en": "Apa Beda Z F C Dan F C?", "id": "Membedakan Sifat Blokir Superparamagnetik." },
  { "en": "Apa Itu Core Geometry Constant Kg?", "id": "Parameter Desain Ukuran Daya Inti." },
  { "en": "Apa Fungsi Konstanta Kg?", "id": "Memilih Inti Berdasarkan Spesifikasi Daya." },
  { "en": "Apa Itu Winding Area Aw?", "id": "Luas Jendela Tersedia Untuk Kawat." },
  { "en": "Apa Itu Surface Area At?", "id": "Total Luas Permukaan Pendinginan Inti." },
  { "en": "Apa Itu Mean Turn Length Mlt?", "id": "Panjang Rata Rata Satu Lilitan." },
  { "en": "Apa Hubungan Tahanan Kawat Dan Mlt?", "id": "Tahanan Sebanding Dengan Panjang Lilitan." },
  { "en": "Apa Itu Temperature Rise Tr?", "id": "Kenaikan Suhu Inti Dari Ambien." },
  { "en": "Apa Rumus Kenaikan Suhu Trafo?", "id": "Daya Hilang Dibagi Luas Permukaan." },
  { "en": "Apa Itu Regulation Alpha Pada Trafo?", "id": "Persentase Penurunan Tegangan Berbeban." },
  { "en": "Apa Itu Skin Effect Factor F?", "id": "Rasio Tahanan AC Dan DC." },
  { "en": "Apa Itu Proximity Effect Factor?", "id": "Faktor Tambahan Rugi Arus Eddy." },
  { "en": "Apa Itu Layer Copper Factor?", "id": "Rasio Tembaga Murni Per Lapisan." },
  { "en": "Apa Itu Total Gap Length?", "id": "Jumlah Panjang Semua Celah Udara." },
  { "en": "Apa Itu Fringing Flux Factor?", "id": "Faktor Koreksi Fluks Celah Udara." },
  { "en": "Apa Itu Lamination Stacking Factor?", "id": "Efisiensi Tumpukan Besi Terhadap Volume." },
  { "en": "Nilai Stacking Factor Ideal Adalah?", "id": "Mendekati Satu Atau Seratus Persen." },
  { "en": "Apa Itu Core Weight Wfe?", "id": "Berat Total Material Inti Magnetik." },
  { "en": "Apa Itu Copper Weight Wcu?", "id": "Berat Total Kawat Tembaga Kumparan." },
  { "en": "Apa Itu Gap Loss Pg?", "id": "Daya Hilang Di Celah Udara." },
  { "en": "Apa Itu Winding Loss Pcu?", "id": "Daya Hilang Pada Kawat Tembaga." },
  { "en": "Apa Itu Core Loss Pfe?", "id": "Daya Hilang Pada Inti Besi." },
  { "en": "Apa Itu Total Power Loss?", "id": "Jumlah Rugi Inti Dan Tembaga." },
  { "en": "Apa Itu Thermal Resistance Rth?", "id": "Hambatan Aliran Panas Ke Udara." },
  { "en": "Apa Satuan Thermal Resistance?", "id": "Derajat Celcius Per Watt." },
  { "en": "Apa Itu Dysprosium Dalam Magnet?", "id": "Unsur Peningkat Ketahanan Panas Neodymium." },
  { "en": "Apa Itu Praseodymium Dalam Magnet?", "id": "Unsur Campuran Pengganti Neodymium." },
  { "en": "Apa Itu Terbium Dalam Magnet?", "id": "Unsur Penstabil Suhu Magnet Permanen." },
  { "en": "Apa Itu Samarium Dalam Magnet?", "id": "Bahan Dasar Magnet Tahan Panas." },
  { "en": "Apa Itu Cobalt Dalam Magnet?", "id": "Bahan Penambah Titik Curie Magnet." },
  { "en": "Apa Itu Rare Earth Magnet?", "id": "Magnet Dari Logam Tanah Jarang." },
  { "en": "Apa Itu Heavy Rare Earth?", "id": "Kelompok Unsur Berat Mahal Langka." },
  { "en": "Apa Itu Light Rare Earth?", "id": "Kelompok Unsur Ringan Lebih Umum." },
  { "en": "Neodymium Termasuk Kelompok Apa?", "id": "Light Rare Earth Element." },
  { "en": "Dysprosium Termasuk Kelompok Apa?", "id": "Heavy Rare Earth Element." },
  { "en": "Apa Itu Strip Casting?", "id": "Teknik Pendinginan Cepat Logam Cair." },
  { "en": "Apa Itu Hydrogen Decrepitation?", "id": "Menghancurkan Magnet Menggunakan Gas Hidrogen." },
  { "en": "Apa Itu Jet Milling?", "id": "Menggiling Serbuk Magnet Dengan Angin." },
  { "en": "Apa Itu Grain Boundary Diffusion?", "id": "Menyusupkan Dysprosium Ke Batas Butir." },
  { "en": "Apa Keuntungan Grain Boundary Diffusion?", "id": "Hemat Bahan Mahal Performa Tinggi." },
  { "en": "Apa Itu Recycled Magnet?", "id": "Magnet Bekas Yang Diolah Kembali." },
  { "en": "Apa Itu Urban Mining Magnet?", "id": "Menambang Magnet Dari Sampah Elektronik." },
  { "en": "Siapa Penemu Elektromagnet?", "id": "William Sturgeon." },
  { "en": "Siapa Penemu Motor Listrik DC?", "id": "William Sturgeon Dan Thomas Davenport." },
  { "en": "Siapa Penemu Induksi Elektromagnetik?", "id": "Michael Faraday Dan Joseph Henry." },
  { "en": "Siapa Penemu Hukum Sirkuit Magnet?", "id": "John Hopkinson." },
  { "en": "Siapa Penemu Teori Medan Maxwell?", "id": "James Clerk Maxwell." },
  { "en": "Siapa Penemu Satuan Tesla?", "id": "Nikola Tesla." },
  { "en": "Siapa Penemu Satuan Weber?", "id": "Wilhelm Eduard Weber." },
  { "en": "Siapa Penemu Satuan Gauss?", "id": "Carl Friedrich Gauss." },
  { "en": "Siapa Penemu Satuan Oersted?", "id": "Hans Christian Oersted." },
  { "en": "Siapa Penemu Satuan Gilbert?", "id": "William Gilbert." },
  { "en": "Siapa Penemu Domain Magnet?", "id": "Pierre Weiss." },
  { "en": "Siapa Penemu Fenomena Histeresis?", "id": "James Alfred Ewing." },
  { "en": "Siapa Penemu Efek Hall?", "id": "Edwin Hall." },
  { "en": "Siapa Penemu Superkonduktivitas?", "id": "Heike Kamerlingh Onnes." },
  { "en": "Siapa Penemu Efek Meissner?", "id": "Walther Meissner." },
  { "en": "Siapa Penemu Magnet Neodymium?", "id": "Masato Sagawa Dan John Croat." },
  { "en": "Apa Itu Lodestone Compass?", "id": "Kompas Magnetik Alam Pertama." },
  { "en": "Apa Itu De Magnete?", "id": "Buku William Gilbert Tentang Magnet." },
  { "en": "Tahun Berapa Oersted Menemukan Elektromagnetisme?", "id": "Tahun Seribu Delapan Ratus Dua Puluh." },
  { "en": "Apa Itu Right Hand Grip Rule?", "id": "Menentukan Arah Medan Kawat Lurus." },
  { "en": "Apa Itu Solenoid Rule?", "id": "Menentukan Kutub Utara Pada Kumparan." },
  { "en": "Apa Itu End Rule?", "id": "Melihat Arah Arus Ujung Kumparan." },
  { "en": "Jika Arus Searah Jarum Jam?", "id": "Ujung Tersebut Adalah Kutub Selatan." },
  { "en": "Jika Arus Berlawanan Jarum Jam?", "id": "Ujung Tersebut Adalah Kutub Utara." },
  { "en": "Apa Itu Screw Rule?", "id": "Arah Putar Sekrup Menentukan Medan." },
  { "en": "Apa Itu Magnetic Shielding Material?", "id": "Logam Mu Metal Atau Baja." },
  { "en": "Apa Itu Magnetic Reluctance Motor?", "id": "Motor Tanpa Magnet Permanen." },
  { "en": "Apa Itu Reluctance Synchronous Motor?", "id": "Motor Sinkron Berbasis Reluktansi." },
  { "en": "Apa Singkatan Syn R M?", "id": "Synchronous Reluctance Motor." },
  { "en": "Apa Kelebihan Syn R M?", "id": "Efisien Dan Tanpa Magnet Mahal." },
  { "en": "Apa Itu Magnetic Assisted Synrm?", "id": "Synrm Ditambah Sedikit Magnet Ferit." },
  { "en": "Apa Itu Flux Barrier Rotor?", "id": "Rotor Dengan Celah Udara Penghalang." },
  { "en": "Apa Fungsi Flux Barrier?", "id": "Mengarahkan Fluks Ke Jalur D." },
  { "en": "Apa Itu Machaon Curve?", "id": "Bentuk Barrier Rotor Seperti Sayap." },
  { "en": "Apa Itu Magneto Acoustic Emission?", "id": "Bunyi Akibat Pergerakan Dinding Domain." },
  { "en": "Apa Itu Magneto Ionic Theory?", "id": "Gelombang Radio Dalam Plasma Magnet." },
  { "en": "Apa Itu Magnetic Monopole Search?", "id": "Pencarian Partikel Kutub Tunggal." },
  { "en": "Apa Itu Dirac String?", "id": "Tali Fluks Teoritis Monopole." },
  { "en": "Apa Itu Spin Ice?", "id": "Material Dengan Frustrasi Magnetik." },
  { "en": "Apa Itu Quantum Spin Liquid?", "id": "Keadaan Materi Spin Tidak Beku." },
  { "en": "Apa Itu Magnonics?", "id": "Elektronika Berbasis Gelombang Spin." },
  { "en": "Apa Itu Spin Wave?", "id": "Rambatan Gangguan Orientasi Spin." },
  { "en": "Apa Itu YIG Resonator?", "id": "Bola Kristal Resonansi Gelombang Mikro." },
  { "en": "Apa Itu Magnetic Impurity?", "id": "Atom Asing Mengganggu Tatanan Magnet." },
  { "en": "Apa Itu Kondo Effect?", "id": "Hamburan Elektron Oleh Impurity Magnet." },
  { "en": "Apa Itu RKKY Interaction?", "id": "Interaksi Momen Magnet Jarak Jauh." },
  { "en": "Apa Singkatan RKKY?", "id": "Ruderman Kittel Kasuya Yosida." },
  { "en": "Apa Itu Stoner Criterion?", "id": "Syarat Terjadinya Ferromagnetisme Logam." },
  { "en": "Apa Itu Slater Pauling Curve?", "id": "Grafik Momen Magnetik Paduan Logam." },
  { "en": "Apa Itu Magnetic Point Group?", "id": "Klasifikasi Simetri Kristal Magnetik." },
  { "en": "Apa Itu Time Reversal Symmetry?", "id": "Simetri Pembalikan Waktu Fisika." },
  { "en": "Apa Hubungan Magnet Dan Waktu?", "id": "Medan Magnet Melanggar Simetri Waktu." },
  { "en": "Apa Itu Magnetization Vector M?", "id": "Momen Dipol Per Volume." },
  { "en": "Apa Hubungan B, H, Dan M?", "id": "B Sama Dengan Mu Nol H Tambah M." },
  { "en": "Apa Satuan Magnetization M?", "id": "Ampere Per Meter." },
  { "en": "Apa Itu Demagnetizing Field Hd?", "id": "Medan Internal Melawan Arah Magnetisasi." },
  { "en": "Apa Faktor Demagnetisasi Bola?", "id": "Sepertiga." },
  { "en": "Apa Faktor Demagnetisasi Jarum Panjang?", "id": "Nol." },
  { "en": "Apa Faktor Demagnetisasi Pelat Datar?", "id": "Satu." }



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
