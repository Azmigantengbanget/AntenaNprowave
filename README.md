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


  { "en": "Apa fungsi antena?", "id": "Mengubah sinyal listrik menjadi gelombang." },
  { "en": "Antena adalah transduser antara?", "id": "Sirkuit dan ruang bebas." },
  { "en": "Apa itu propagasi gelombang?", "id": "Cara gelombang merambat dari satu titik." },
  { "en": "Gelombang yang dipancarkan antena?", "id": "Gelombang elektromagnetik." },
  { "en": "Singkatan EM (Electromagnetic)?", "id": "Electromagnetic." },
  { "en": "Gelombang EM (Electromagnetic) terdiri dari?", "id": "Medan listrik dan medan magnet." },
  { "en": "Orientasi medan listrik dan magnet?", "id": "Saling tegak lurus." },
  { "en": "Arah rambat gelombang EM (Electromagnetic)?", "id": "Tegak lurus terhadap kedua medan." },
  { "en": "Kecepatan gelombang EM (Electromagnetic) di ruang hampa?", "id": "Kecepatan cahaya (c)." },
  { "en": "Nilai kecepatan cahaya (c)?", "id": "Sekitar 3 x 10⁸ m/s." },
  { "en": "Apa itu panjang gelombang (wavelength)?", "id": "Jarak satu siklus gelombang." },
  { "en": "Simbol panjang gelombang?", "id": "Lambda (λ)." },
  { "en": "Apa itu frekuensi?", "id": "Jumlah siklus gelombang per detik." },
  { "en": "Satuan frekuensi?", "id": "Hertz (Hz)." },
  { "en": "Hubungan frekuensi dan panjang gelombang?", "id": "Berbanding terbalik (c = λf)." },
  { "en": "Frekuensi lebih tinggi berarti panjang gelombang?", "id": "Lebih pendek." },
  { "en": "Apa itu polarisasi?", "id": "Orientasi medan listrik gelombang." },
  { "en": "Jenis polarisasi yang umum?", "id": "Linear, sirkular, eliptis." },
  { "en": "Jenis polarisasi linear?", "id": "Vertikal dan horizontal." },
  { "en": "Kapan terjadi polarisasi sirkular?", "id": "Dua komponen ortogonal beda fasa 90°." },
  { "en": "Antena pemancar dan penerima harus?", "id": "Memiliki polarisasi yang sama." },
  { "en": "Apa itu 'polarization mismatch'?", "id": "Ketidakcocokan polarisasi antena." },
  { "en": "Dua fungsi utama antena?", "id": "Transmisi dan penerimaan." },
  { "en": "Sifat resiprositas antena berarti?", "id": "Karakteristik sama saat transmit/receive." },
  { "en": "Apa itu antena isotropik?", "id": "Antena titik hipotetis." },
  { "en": "Pola radiasi antena isotropik?", "id": "Memancar sama rata ke segala arah." },
  { "en": "Apakah antena isotropik ada di dunia nyata?", "id": "Tidak, hanya sebagai referensi." },
  { "en": "Apa itu 'gain' antena?", "id": "Ukuran kemampuan antena memfokuskan daya." },
  { "en": "Satuan 'gain' antena?", "id": "dBi atau dBd." },
  { "en": "Satuan dBi merujuk pada?", "id": "Gain relatif terhadap antena isotropik." },
  { "en": "Satuan dBd merujuk pada?", "id": "Gain relatif terhadap antena dipol." },
  { "en": "Apa itu 'directivity' (keterarahan)?", "id": "Gain tanpa memperhitungkan efisiensi." },
  { "en": "Hubungan 'gain' dan 'directivity'?", "id": "Gain = Efisiensi x Directivity." },
  { "en": "Apa itu efisiensi antena?", "id": "Rasio daya teradiasi terhadap daya input." },
  { "en": "Apa itu pola radiasi?", "id": "Representasi grafis kekuatan radiasi antena." },
  { "en": "Pola radiasi digambar dalam koordinat?", "id": "Polar atau kartesian." },
  { "en": "Apa itu 'main lobe'?", "id": "Arah radiasi utama terkuat." },
  { "en": "Apa itu 'side lobe'?", "id": "Lobe radiasi minor yang tidak diinginkan." },
  { "en": "Apa itu 'back lobe'?", "id": "Lobe radiasi ke arah belakang." },
  { "en": "Apa itu 'beamwidth'?", "id": "Lebar sudut dari 'main lobe'." },
  { "en": "Ukuran 'beamwidth' yang umum?", "id": "Half-Power Beamwidth (HPBW)." },
  { "en": "Singkatan HPBW (Half-Power Beamwidth)?", "id": "Half-Power Beamwidth." },
  { "en": "'Beamwidth' sempit berarti 'gain'?", "id": "Tinggi." },
  { "en": "Apa itu 'front-to-back ratio'?", "id": "Rasio kekuatan 'main lobe' dan 'back lobe'." },
  { "en": "Apa itu impedansi input antena?", "id": "Impedansi di terminal input antena." },
  { "en": "Impedansi input antena harus 'match' dengan?", "id": "Impedansi saluran transmisi." },
  { "en": "Tujuan 'impedance matching'?", "id": "Transfer daya maksimum, mengurangi refleksi." },
  { "en": "Apa itu 'Voltage Standing Wave Ratio' (VSWR)?", "id": "Ukuran dari 'impedance mismatch'." },
  { "en": "Singkatan VSWR (Voltage Standing Wave Ratio)?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Nilai VSWR (Voltage Standing Wave Ratio) ideal?", "id": "1:1." },
  { "en": "Nilai VSWR (Voltage Standing Wave Ratio) yang buruk?", "id": "Sangat tinggi (di atas 2:1)." },
  { "en": "Apa itu 'return loss'?", "id": "Ukuran daya yang dipantulkan kembali." },
  { "en": "Return loss yang baik bernilai?", "id": "Sangat tinggi (dalam dB)." },
  { "en": "Apa itu antena dipol?", "id": "Antena sederhana dari dua konduktor." },
  { "en": "Jenis dipol paling dasar?", "id": "Half-wave dipole (dipol setengah gelombang)." },
  { "en": "Panjang total 'half-wave dipole'?", "id": "Setengah dari panjang gelombang." },
  { "en": "Impedansi 'half-wave dipole' di ruang bebas?", "id": "Sekitar 73 Ohm." },
  { "en": "Pola radiasi 'half-wave dipole'?", "id": "Berbentuk donat (toroidal)." },
  { "en": "Apa itu antena monopol?", "id": "Setengah dari antena dipol." },
  { "en": "Antena monopol membutuhkan?", "id": "Ground plane." },
  { "en": "Fungsi 'ground plane'?", "id": "Sebagai cermin untuk elemen kedua." },
  { "en": "Panjang antena monopol dasar?", "id": "Seperempat dari panjang gelombang." },
  { "en": "Impedansi 'quarter-wave monopole'?", "id": "Sekitar 36.5 Ohm." },
  { "en": "Contoh antena monopol?", "id": "Antena radio mobil." },
  { "en": "Apa itu 'near field' (medan dekat)?", "id": "Daerah di dekat antena." },
  { "en": "Apa itu 'far field' (medan jauh)?", "id": "Daerah jauh dari antena." },
  { "en": "Pola radiasi antena diukur di?", "id": "'Far field'." },
  { "en": "Apa itu 'line-of-sight' (LOS) propagation?", "id": "Gelombang merambat dalam garis lurus." },
  { "en": "Singkatan LOS (Line-of-Sight)?", "id": "Line-of-Sight." },
  { "en": "LOS (Line-of-Sight) adalah mode propagasi utama untuk?", "id": "Frekuensi sangat tinggi (VHF ke atas)." },
  { "en": "Contoh komunikasi LOS (Line-of-Sight)?", "id": "Radio FM, TV, microwave." },
  { "en": "Apa itu 'ground wave' propagation?", "id": "Gelombang yang mengikuti kelengkungan bumi." },
  { "en": "'Ground wave' efektif pada frekuensi?", "id": "Rendah (LF, MF)." },
  { "en": "Contoh komunikasi 'ground wave'?", "id": "Radio AM." },
  { "en": "Apa itu 'sky wave' propagation?", "id": "Gelombang yang dipantulkan oleh ionosfer." },
  { "en": "'Sky wave' efektif pada frekuensi?", "id": "Tinggi (HF)." },
  { "en": "Contoh komunikasi 'sky wave'?", "id": "Radio amatir, siaran internasional." },
  { "en": "Apa itu ionosfer?", "id": "Lapisan di atmosfer yang terionisasi." },
  { "en": "Penyebab ionisasi di ionosfer?", "id": "Radiasi matahari." },
  { "en": "Ionosfer lebih aktif saat?", "id": "Siang hari." },
  { "en": "Apa itu 'skip distance'?", "id": "Jarak minimum untuk komunikasi sky wave." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Penyebab 'fading'?", "id": "Multipath, refraksi, atenuasi." },
  { "en": "Apa itu 'multipath'?", "id": "Sinyal tiba melalui beberapa jalur." },
  { "en": "Efek 'multipath'?", "id": "Interferensi konstruktif dan destruktif." },
  { "en": "Apa itu refraksi?", "id": "Pembelokan gelombang saat melewati medium." },
  { "en": "Apa itu difraksi?", "id": "Penyebaran gelombang di sekitar penghalang." },
  { "en": "Difraksi memungkinkan sinyal radio?", "id": "Mencapai area di belakang bukit." },
  { "en": "Apa itu atenuasi?", "id": "Pelemahan sinyal seiring jarak." },
  { "en": "Penyebab atenuasi di atmosfer?", "id": "Penyerapan oleh gas dan hujan." },
  { "en": "Atenuasi hujan signifikan pada frekuensi?", "id": "Sangat tinggi (di atas 10 GHz)." },
  { "en": "Apa itu 'free-space path loss' (FSPL)?", "id": "Atenuasi di ruang bebas." },
  { "en": "Singkatan FSPL (Free-Space Path Loss)?", "id": "Free-Space Path Loss." },
  { "en": "FSPL (Free-Space Path Loss) bergantung pada?", "id": "Frekuensi dan jarak." },
  { "en": "Jika jarak dua kali lipat, loss?", "id": "Meningkat 6 dB." },
  { "en": "Jika frekuensi dua kali lipat, loss?", "id": "Juga meningkat 6 dB." },
  { "en": "Apa itu antena Yagi-Uda?", "id": "Antena direktif dengan beberapa elemen." },
  { "en": "Tiga elemen dasar Yagi-Uda?", "id": "Reflector, driven element, director." },
  { "en": "Elemen terpanjang pada Yagi-Uda?", "id": "Reflector (pemantul)." },
  { "en": "Elemen terpendek pada Yagi-Uda?", "id": "Director (pengarah)." },
  { "en": "Elemen yang terhubung ke kabel?", "id": "Driven element." },
  { "en": "Aplikasi antena Yagi-Uda?", "id": "Antena TV, radio amatir." },
  { "en": "Apa itu antena parabola?", "id": "Antena reflektor dengan gain sangat tinggi." },
  { "en": "Bagian utama antena parabola?", "id": "Reflektor parabola dan feed." },
  { "en": "Fungsi reflektor parabola?", "id": "Memfokuskan gelombang ke satu titik." },
  { "en": "Titik fokus antena parabola disebut?", "id": "Focal point." },
  { "en": "Apa itu 'feed horn'?", "id": "Antena kecil di titik fokus." },
  { "en": "Aplikasi antena parabola?", "id": "Satelit, radar, link microwave." },
  { "en": "Apa itu antena patch?", "id": "Antena planar yang dicetak di PCB." },
  { "en": "Nama lain antena patch?", "id": "Antena mikrostrip." },
  { "en": "Aplikasi antena patch?", "id": "Ponsel, GPS, Wi-Fi." },
  { "en": "Singkatan GPS (Global Positioning System)?", "id": "Global Positioning System." },
  { "en": "Apa itu antena horn?", "id": "Antena berbentuk corong." },
  { "en": "Aplikasi antena horn?", "id": "Feed parabola, pengukuran antena." },
  { "en": "Apa itu antena loop?", "id": "Antena dari loop kawat." },
  { "en": "Antena loop kecil sensitif terhadap?", "id": "Medan magnet." },
  { "en": "Aplikasi antena loop?", "id": "Radio AM, RFID, NFC." },
  { "en": "Singkatan RFID (Radio-Frequency Identification)?", "id": "Radio-Frequency Identification." },
  { "en": "Singkatan NFC (Near Field Communication)?", "id": "Near Field Communication." },
  { "en": "Apa itu 'antenna array'?", "id": "Kumpulan elemen antena yang bekerja sama." },
  { "en": "Tujuan 'antenna array'?", "id": "Meningkatkan gain dan mengarahkan beam." },
  { "en": "Apa itu 'phased array'?", "id": "Array yang arah beam-nya bisa diubah." },
  { "en": "Bagaimana 'phased array' bekerja?", "id": "Mengatur fasa sinyal tiap elemen." },
  { "en": "Aplikasi 'phased array'?", "id": "Radar militer, 5G." },
  { "en": "Apa itu 'broadside array'?", "id": "Radiasi utama tegak lurus sumbu array." },
  { "en": "Apa itu 'end-fire array'?", "id": "Radiasi utama searah dengan sumbu array." },
  { "en": "Apa itu 'collinear array'?", "id": "Array dari dipol yang disusun segaris." },
  { "en": "Apa itu 'transmission line' (saluran transmisi)?", "id": "Struktur pemandu gelombang EM." },
  { "en": "Fungsi 'transmission line'?", "id": "Menyalurkan energi RF secara efisien." },
  { "en": "Singkatan RF (Radio Frequency)?", "id": "Radio Frequency." },
  { "en": "Contoh 'transmission line'?", "id": "Kabel koaksial, waveguide, microstrip." },
  { "en": "Apa itu kabel koaksial?", "id": "Kabel dengan konduktor pusat dan perisai." },
  { "en": "Apa itu 'waveguide' (pemandu gelombang)?", "id": "Pipa logam berongga untuk gelombang mikro." },
  { "en": "'Waveguide' digunakan pada frekuensi?", "id": "Sangat tinggi (microwave)." },
  { "en": "Apa itu 'microstrip line'?", "id": "Saluran transmisi pada PCB." },
  { "en": "Apa itu impedansi karakteristik?", "id": "Impedansi yang dilihat gelombang merambat." },
  { "en": "Impedansi karakteristik kabel koaksial TV?", "id": "75 Ohm." },
  { "en": "Impedansi karakteristik peralatan tes RF?", "id": "50 Ohm." },
  { "en": "Apa itu 'balun'?", "id": "Sirkuit pengubah balanced ke unbalanced." },
  { "en": "Fungsi 'balun'?", "id": "Menghubungkan antena dipol ke kabel koaksial." },
  { "en": "Antena dipol adalah beban?", "id": "Balanced." },
  { "en": "Kabel koaksial adalah saluran?", "id": "Unbalanced." },
  { "en": "Apa itu 'tropospheric scatter'?", "id": "Hamburan sinyal oleh turbulensi troposfer." },
  { "en": "Apa itu 'ducting'?", "id": "Perambatan gelombang terjebak di lapisan atmosfer." },
  { "en": "'Ducting' memungkinkan sinyal merambat?", "id": "Jauh di luar horizon." },
  { "en": "Apa itu 'Faraday rotation'?", "id": "Rotasi polarisasi gelombang di ionosfer." },
  { "en": "Efek 'Faraday rotation' signifikan pada?", "id": "Frekuensi VHF dan UHF." },
  { "en": "Apa itu 'effective radiated power' (ERP)?", "id": "Daya efektif yang dipancarkan." },
  { "en": "Singkatan ERP (Effective Radiated Power)?", "id": "Effective Radiated Power." },
  { "en": "Apa itu 'equivalent isotropic radiated power' (EIRP)?", "id": "Daya efektif relatif terhadap isotropik." },
  { "en": "Singkatan EIRP (Equivalent Isotropic Radiated Power)?", "id": "Equivalent Isotropic Radiated Power." },
  { "en": "Apa itu 'antenna temperature'?", "id": "Representasi daya noise yang diterima." },
  { "en": "Apa itu 'Friis transmission equation'?", "id": "Formula menghitung daya terima." },
  { "en": "Apa itu 'radome'?", "id": "Selungkup pelindung antena." },
  { "en": "Bahan 'radome' harus?", "id": "Transparan terhadap gelombang radio." },
  { "en": "Apa itu 'antenna tuner'?", "id": "Sirkuit untuk 'impedance matching'." },
  { "en": "Nama lain 'antenna tuner'?", "id": "Matching network, transmatch." },
  { "en": "Apa itu 'dummy load'?", "id": "Beban non-radiasi untuk pengetesan." },
  { "en": "Bahan 'dummy load'?", "id": "Resistor daya tinggi." },
  { "en": "Apa itu 'aperture' antena?", "id": "Area efektif antena menerima daya." },
  { "en": "Antena dengan 'aperture' besar?", "id": "Antena parabola, horn." },
  { "en": "Apa itu 'antenna factor' (AF)?", "id": "Faktor kalibrasi antena penerima." },
  { "en": "Singkatan AF (Antenna Factor)?", "id": "Antenna Factor." },
  { "en": "Apa itu 'smart antenna'?", "id": "Antena yang bisa beradaptasi." },
  { "en": "Teknologi di balik 'smart antenna'?", "id": "Phased array dan pemrosesan sinyal." },
  { "en": "Apa itu 'beamforming'?", "id": "Teknik membentuk dan mengarahkan beam." },
  { "en": "Apa itu 'MIMO (Multiple-Input Multiple-Output)'?", "id": "Sistem dengan beberapa antena di Tx/Rx." },
  { "en": "Singkatan MIMO (Multiple-Input Multiple-Output)?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Tujuan MIMO (Multiple-Input Multiple-Output)?", "id": "Meningkatkan throughput dan keandalan." },
  { "en": "Aplikasi MIMO (Multiple-Input Multiple-Output)?", "id": "Wi-Fi modern, 4G, 5G." },
  { "en": "Apa itu 'diversity'?", "id": "Teknik melawan fading." },
  { "en": "Jenis 'diversity'?", "id": "Space, frequency, polarization, time." },
  { "en": "'Space diversity' menggunakan?", "id": "Beberapa antena yang terpisah." },
  { "en": "Apa itu 'Fresnel zone'?", "id": "Area elipsoid di sekitar jalur LOS." },
  { "en": "Jalur LOS (Line-of-Sight) harus bebas dari?", "id": "Penghalang di dalam Fresnel zone pertama." },
  { "en": "Apa itu 'link budget'?", "id": "Perhitungan semua gain dan loss." },
  { "en": "Tujuan 'link budget'?", "id": "Memastikan sinyal cukup kuat di penerima." },
  { "en": "Apa itu 'fade margin'?", "id": "Cadangan daya untuk mengatasi fading." },
  { "en": "Apa itu 'receiver sensitivity'?", "id": "Daya sinyal minimum yang bisa dideteksi." },
  { "en": "Apa itu 'signal-to-noise ratio' (SNR)?", "id": "Rasio daya sinyal terhadap daya noise." },
  { "en": "Singkatan SNR (Signal-to-Noise Ratio)?", "id": "Signal-to-Noise Ratio." },
  { "en": "SNR (Signal-to-Noise Ratio) yang baik bernilai?", "id": "Tinggi." },
  { "en": "Apa itu 'scattering'?", "id": "Hamburan gelombang oleh objek kecil." },
  { "en": "Apa itu 'reflection'?", "id": "Pantulan gelombang dari permukaan besar." },
  { "en": "Apa itu 'absorption'?", "id": "Penyerapan energi gelombang oleh medium." },
  { "en": "Apa itu 'velocity factor'?", "id": "Rasio kecepatan di kabel terhadap c." },
  { "en": "'Velocity factor' selalu?", "id": "Kurang dari satu." },
  { "en": "Apa itu 'skin effect'?", "id": "Arus RF mengalir di permukaan konduktor." },
  { "en": "Efek dari 'skin effect'?", "id": "Meningkatkan resistansi pada frekuensi tinggi." },
  { "en": "Apa itu 'isotropic radiator'?", "id": "Sinonim untuk antena isotropik." },
  { "en": "Antena 'omnidirectional' memancar ke?", "id": "Segala arah pada satu bidang." },
  { "en": "Pola radiasi antena 'omnidirectional'?", "id": "Berbentuk donat." },
  { "en": "Antena 'directional' memancar ke?", "id": "Satu arah tertentu." },
  { "en": "Contoh antena 'omnidirectional'?", "id": "Dipol vertikal." },
  { "en": "Contoh antena 'directional'?", "id": "Yagi-Uda, parabola." },
  { "en": "Apa itu antena log-periodic?", "id": "Antena broadband dengan struktur berulang." },
  { "en": "Struktur Yagi-Uda mirip dengan?", "id": "Antena log-periodic." },
  { "en": "Perbedaan utama Yagi dan log-periodic?", "id": "Bandwidth (sempit vs. lebar)." },
  { "en": "Apa itu antena heliks?", "id": "Antena berbentuk spiral (helix)." },
  { "en": "Mode radiasi antena heliks?", "id": "Normal (broadside) dan axial (end-fire)." },
  { "en": "Mode axial antena heliks menghasilkan?", "id": "Polarisasi sirkular." },
  { "en": "Aplikasi antena heliks?", "id": "Komunikasi satelit, GPS." },
  { "en": "Apa itu antena slot?", "id": "Slot yang dipotong di permukaan konduktif." },
  { "en": "Prinsip kerja antena slot?", "id": "Prinsip dualitas Babinet." },
  { "en": "Apa itu antena fractal?", "id": "Antena dengan pola geometris berulang." },
  { "en": "Keuntungan antena fractal?", "id": "Ukuran kecil dan multiband." },
  { "en": "Apa itu 'loaded antenna'?", "id": "Antena yang diperpendek secara elektrik." },
  { "en": "Cara 'loading' antena?", "id": "Menambahkan induktor (loading coil)." },
  { "en": "Apa itu 'inverted-F antenna' (IFA)?", "id": "Antena planar yang umum di ponsel." },
  { "en": "Singkatan IFA (Inverted-F Antenna)?", "id": "Inverted-F Antenna." },
  { "en": "Apa itu 'dielectric resonator antenna' (DRA)?", "id": "Antena dari material dielektrik." },
  { "en": "Singkatan DRA (Dielectric Resonator Antenna)?", "id": "Dielectric Resonator Antenna." },
  { "en": "Apa itu 'anechoic chamber'?", "id": "Ruangan bebas gema untuk tes antena." },
  { "en": "Dinding 'anechoic chamber' dilapisi?", "id": "Material penyerap gelombang radio (RAM)." },
  { "en": "Singkatan RAM (Radar-Absorbing Material)?", "id": "Radar-Absorbing Material." },
  { "en": "Bentuk material penyerap?", "id": "Piramida atau baji." },
  { "en": "Apa itu 'antenna range'?", "id": "Area terbuka untuk pengukuran antena." },
  { "en": "Apa itu Smith Chart?", "id": "Kalkulator grafis untuk saluran transmisi." },
  { "en": "Fungsi utama Smith Chart?", "id": "Analisis impedansi, VSWR, dan matching." },
  { "en": "Titik tengah Smith Chart?", "id": "Impedansi cocok (matched impedance)." },
  { "en": "Lingkaran luar Smith Chart?", "id": "Reaktansi murni." },
  { "en": "Garis horizontal Smith Chart?", "id": "Resistansi murni." },
  { "en": "Apa itu 'stub'?", "id": "Potongan saluran transmisi untuk matching." },
  { "en": "Jenis 'stub'?", "id": "Open-circuit dan short-circuit." },
  { "en": "Apa itu 'quarter-wave transformer'?", "id": "Saluran transmisi sepanjang λ/4." },
  { "en": "Fungsi 'quarter-wave transformer'?", "id": "Mencocokkan dua impedansi real berbeda." },
  { "en": "Siapa yang merumuskan persamaan dasar EM?", "id": "James Clerk Maxwell." },
  { "en": "Apa itu Persamaan Maxwell?", "id": "Empat persamaan fundamental elektromagnetisme." },
  { "en": "Hukum Gauss untuk listrik menyatakan?", "id": "Muatan listrik adalah sumber medan listrik." },
  { "en": "Hukum Gauss untuk magnetisme menyatakan?", "id": "Tidak ada monopol magnetik." },
  { "en": "Hukum Faraday tentang induksi?", "id": "Medan magnet berubah hasilkan medan listrik." },
  { "en": "Hukum Ampere-Maxwell?", "id": "Arus & medan listrik berubah hasilkan medan magnet." },
  { "en": "Apa itu Poynting vector?", "id": "Menunjukkan arah dan besaran aliran daya." },
  { "en": "Satuan Poynting vector?", "id": "Watt per meter persegi (W/m²)." },
  { "en": "Apa itu 'wave impedance' ruang hampa?", "id": "Rasio medan listrik terhadap magnet." },
  { "en": "Nilai 'wave impedance' ruang hampa?", "id": "Sekitar 377 Ohm." },
  { "en": "Apa itu 'plane wave'?", "id": "Gelombang dengan muka gelombang datar." },
  { "en": "Apa itu 'spherical wave'?", "id": "Gelombang yang memancar dari satu titik." },
  { "en": "Apa itu 'skin depth'?", "id": "Ukuran penetrasi gelombang ke konduktor." },
  { "en": "'Skin depth' lebih kecil pada frekuensi?", "id": "Lebih tinggi." },
  { "en": "Mengapa 'gain' dan 'beamwidth' berbanding terbalik?", "id": "Energi yang sama difokuskan lebih sempit." },
  { "en": "Mengapa antena membutuhkan 'ground plane'?", "id": "Sebagai cermin, menciptakan elemen virtual." },
  { "en": "Apa itu 'image theory'?", "id": "Teori yang menjelaskan efek ground plane." },
  { "en": "Pola radiasi gabungan monopol dan 'ground'?", "id": "Mirip dengan antena dipol." },
  { "en": "Apa itu 'counterpoise'?", "id": "Simulasi 'ground plane' jika tanah buruk." },
  { "en": "Apa itu 'radial' pada antena vertikal?", "id": "Kawat-kawat yang diletakkan di tanah." },
  { "en": "Fungsi 'radial'?", "id": "Menciptakan 'ground plane' buatan." },
  { "en": "Apa itu 'aperture efficiency'?", "id": "Efisiensi dari antena aperture." },
  { "en": "Apa itu 'spillover'?", "id": "Radiasi dari 'feed' yang meleset dari reflektor." },
  { "en": "Apa itu 'blockage'?", "id": "Halangan pada jalur gelombang." },
  { "en": "Contoh 'blockage' pada antena parabola?", "id": "'Feed' dan penyangganya." },
  { "en": "Apa itu 'Cassegrain antenna'?", "id": "Antena reflektor ganda." },
  { "en": "Reflektor kedua pada 'Cassegrain antenna'?", "id": "Sub-reflektor hiperbolik." },
  { "en": "Apa itu 'Gregorian antenna'?", "id": "Antena reflektor ganda lain." },
  { "en": "Reflektor kedua pada 'Gregorian antenna'?", "id": "Sub-reflektor elipsoidal." },
  { "en": "Apa itu 'feed'?", "id": "Komponen yang memancarkan/menerima sinyal." },
  { "en": "Apa itu 'phasing harness'?", "id": "Kabel untuk mengatur fasa pada array." },
  { "en": "Apa itu 'corporate feed network'?", "id": "Jaringan pencatu untuk array antena." },
  { "en": "Apa itu 'beam steering'?", "id": "Proses mengarahkan beam antena." },
  { "en": "Apa itu 'null steering'?", "id": "Mengarahkan 'null' untuk menolak interferensi." },
  { "en": "Apa itu 'adaptive antenna'?", "id": "Antena yang bisa beradaptasi dengan lingkungan." },
  { "en": "Apa itu 'radio horizon'?", "id": "Jarak maksimum untuk propagasi LOS." },
  { "en": "Jarak 'radio horizon' lebih jauh dari?", "id": "Horizon visual." },
  { "en": "Apa itu 'effective Earth radius'?", "id": "Model untuk menghitung refraksi atmosfer." },
  { "en": "Apa itu 'temperature inversion'?", "id": "Kondisi di mana suhu udara naik." },
  { "en": "'Temperature inversion' dapat menyebabkan?", "id": "Super-refraksi atau 'ducting'." },
  { "en": "Apa itu 'sub-refraction'?", "id": "Pembelokan gelombang menjauhi bumi." },
  { "en": "Apa itu 'super-refraction'?", "id": "Pembelokan gelombang menuju bumi." },
  { "en": "Apa itu 'plasma frequency'?", "id": "Frekuensi natural osilasi plasma." },
  { "en": "Gelombang di bawah 'plasma frequency' akan?", "id": "Dipantulkan oleh ionosfer." },
  { "en": "Gelombang di atas 'plasma frequency' akan?", "id": "Menembus ionosfer." },
  { "en": "Apa itu 'maximum usable frequency' (MUF)?", "id": "Frekuensi maksimum untuk komunikasi sky wave." },
  { "en": "Singkatan MUF (Maximum Usable Frequency)?", "id": "Maximum Usable Frequency." },
  { "en": "Apa itu 'lowest usable frequency' (LUF)?", "id": "Frekuensi terendah untuk komunikasi sky wave." },
  { "en": "Singkatan LUF (Lowest Usable Frequency)?", "id": "Lowest Usable Frequency." },
  { "en": "Apa itu 'critical frequency'?", "id": "Frekuensi maksimum yang dipantulkan vertikal." },
  { "en": "Apa itu 'virtual height'?", "id": "Tinggi semu dari lapisan ionosfer." },
  { "en": "Apa itu 'ionosonde'?", "id": "Radar untuk mengukur ketinggian ionosfer." },
  { "en": "Lapisan ionosfer pada malam hari?", "id": "Lapisan F." },
  { "en": "Lapisan ionosfer pada siang hari?", "id": "Lapisan D, E, dan F (F1, F2)." },
  { "en": "Lapisan D menyerap frekuensi?", "id": "MF dan HF rendah." },
  { "en": "Apa itu 'sudden ionospheric disturbance' (SID)?", "id": "Gangguan tiba-tiba di ionosfer." },
  { "en": "Singkatan SID (Sudden Ionospheric Disturbance)?", "id": "Sudden Ionospheric Disturbance." },
  { "en": "Penyebab SID (Sudden Ionospheric Disturbance)?", "id": "Solar flare (letusan matahari)." },
  { "en": "Apa itu 'polar cap absorption' (PCA)?", "id": "Fenomena absorpsi di daerah kutub." },
  { "en": "Singkatan PCA (Polar Cap Absorption)?", "id": "Polar Cap Absorption." },
  { "en": "Apa itu 'effective area' antena?", "id": "Sinonim untuk 'aperture' antena." },
  { "en": "Apa itu 'isotropic antenna'?", "id": "Sinonim untuk antena isotropik." },
  { "en": "Apa itu 'dipole antenna'?", "id": "Sinonim untuk antena dipol." },
  { "en": "Apa itu 'monopole antenna'?", "id": "Sinonim untuk antena monopol." },
  { "en": "Apa itu 'parabolic antenna'?", "id": "Sinonim untuk antena parabola." },
  { "en": "Apa itu 'radiation resistance'?", "id": "Resistansi ekuivalen dari daya teradiasi." },
  { "en": "Apa itu 'loss resistance'?", "id": "Resistansi dari rugi-rugi di antena." },
  { "en": "Impedansi input antena adalah jumlahan?", "id": "Radiation resistance dan loss resistance." },
  { "en": "Apa itu 'radiation intensity'?", "id": "Daya teradiasi per satuan sudut solid." },
  { "en": "Satuan 'radiation intensity'?", "id": "Watt per steradian (W/sr)." },
  { "en": "Apa itu 'beam area'?", "id": "Sudut solid dari 'main lobe'." },
  { "en": "Apa itu 'bandwidth' persentase?", "id": "Bandwidth fraksional dikali seratus." },
  { "en": "Apa itu 'quality factor' (Q) antena?", "id": "Ukuran reaktivitas atau 'sharpness' antena." },
  { "en": "Antena dengan Q tinggi memiliki bandwidth?", "id": "Sempit." },
  { "en": "Antena dengan Q rendah memiliki bandwidth?", "id": "Lebar." },
  { "en": "Apa itu 'stripline'?", "id": "Saluran transmisi di antara dua ground plane." },
  { "en": "Perbedaan 'stripline' dan 'microstrip'?", "id": "Stripline terlindung, microstrip terbuka." },
  { "en": "Apa itu 'coplanar waveguide' (CPW)?", "id": "Saluran transmisi dengan ground di sisinya." },
  { "en": "Singkatan CPW (Coplanar Waveguide)?", "id": "Coplanar Waveguide." },
  { "en": "Mode propagasi utama 'waveguide' rektangular?", "id": "Mode TE10." },
  { "en": "Singkatan TE (Transverse Electric)?", "id": "Transverse Electric." },
  { "en": "Apa itu mode 'Transverse Electric' (TE)?", "id": "Medan listrik tegak lurus arah rambat." },
  { "en": "Singkatan TM (Transverse Magnetic)?", "id": "Transverse Magnetic." },
  { "en": "Apa itu mode 'Transverse Magnetic' (TM)?", "id": "Medan magnet tegak lurus arah rambat." },
  { "en": "Singkatan TEM (Transverse Electro-Magnetic)?", "id": "Transverse Electro-Magnetic." },
  { "en": "Apa itu mode 'Transverse Electro-Magnetic' (TEM)?", "id": "Kedua medan tegak lurus arah rambat." },
  { "en": "Mode TEM (Transverse Electro-Magnetic) ada pada?", "id": "Kabel koaksial, stripline." },
  { "en": "'Waveguide' berongga tidak bisa mendukung mode?", "id": "TEM (Transverse Electro-Magnetic)." },
  { "en": "Apa itu 'cut-off frequency' waveguide?", "id": "Frekuensi minimum yang bisa merambat." },
  { "en": "Apa itu komunikasi 'simplex'?", "id": "Komunikasi satu arah." },
  { "en": "Contoh komunikasi 'simplex'?", "id": "Siaran radio atau TV." },
  { "en": "Apa itu komunikasi 'duplex'?", "id": "Komunikasi dua arah." },
  { "en": "Apa itu 'half-duplex'?", "id": "Dua arah secara bergantian." },
  { "en": "Contoh 'half-duplex'?", "id": "Walkie-talkie." },
  { "en": "Apa itu 'full-duplex'?", "id": "Dua arah secara bersamaan." },
  { "en": "Contoh 'full-duplex'?", "id": "Telepon." },
  { "en": "Apa itu FDD (Frequency Division Duplex)?", "id": "Duplex dengan frekuensi berbeda." },
  { "en": "Singkatan FDD (Frequency Division Duplex)?", "id": "Frequency Division Duplex." },
  { "en": "Apa itu TDD (Time Division Duplex)?", "id": "Duplex dengan slot waktu berbeda." },
  { "en": "Singkatan TDD (Time Division Duplex)?", "id": "Time Division Duplex." },
  { "en": "Nama pita frekuensi 3-30 kHz?", "id": "Very Low Frequency (VLF)." },
  { "en": "Nama pita frekuensi 30-300 kHz?", "id": "Low Frequency (LF)." },
  { "en": "Nama pita frekuensi 300 kHz - 3 MHz?", "id": "Medium Frequency (MF)." },
  { "en": "Nama pita frekuensi 3-30 MHz?", "id": "High Frequency (HF)." },
  { "en": "Nama pita frekuensi 30-300 MHz?", "id": "Very High Frequency (VHF)." },
  { "en": "Nama pita frekuensi 300 MHz - 3 GHz?", "id": "Ultra High Frequency (UHF)." },
  { "en": "Nama pita frekuensi 3-30 GHz?", "id": "Super High Frequency (SHF)." },
  { "en": "Nama pita frekuensi 30-300 GHz?", "id": "Extremely High Frequency (EHF)." },
  { "en": "Frekuensi microwave berada di pita?", "id": "UHF, SHF, EHF." },
  { "en": "Apa itu 'grounding' antena?", "id": "Menghubungkan struktur antena ke tanah." },
  { "en": "Tujuan utama 'grounding' antena?", "id": "Proteksi dari petir dan listrik statis." },
  { "en": "Apa itu 'RF safety'?", "id": "Keselamatan dari paparan radiasi frekuensi radio." },
  { "en": "Apa itu 'specific absorption rate' (SAR)?", "id": "Ukuran penyerapan energi RF oleh tubuh." },
  { "en": "Singkatan SAR (Specific Absorption Rate)?", "id": "Specific Absorption Rate." },
  { "en": "Apa itu 'polarization mismatch loss'?", "id": "Kehilangan daya akibat beda polarisasi." },
  { "en": "Berapa loss akibat 'cross-polarization'?", "id": "Sangat tinggi (bisa > 20 dB)." },
  { "en": "Apa itu 'axial ratio' (AR)?", "id": "Ukuran kualitas polarisasi sirkular." },
  { "en": "Singkatan AR (Axial Ratio)?", "id": "Axial Ratio." },
  { "en": "Nilai AR (Axial Ratio) ideal untuk polarisasi sirkular?", "id": "Satu (0 dB)." },
  { "en": "Polarisasi sirkular ada dua jenis?", "id": "Kanan (RHCP) dan kiri (LHCP)." },
  { "en": "Singkatan RHCP (Right-Hand Circular Polarization)?", "id": "Right-Hand Circular Polarization." },
  { "en": "Singkatan LHCP (Left-Hand Circular Polarization)?", "id": "Left-Hand Circular Polarization." },
  { "en": "Apa itu 'antenna element'?", "id": "Bagian dasar antena yang meradiasi." },
  { "en": "Apa itu 'driven element'?", "id": "Elemen yang terhubung ke transmitter." },
  { "en": "Apa itu 'parasitic element'?", "id": "Elemen yang tidak terhubung langsung." },
  { "en": "Contoh 'parasitic element'?", "id": "Reflector dan director." },
  { "en": "Apa itu 'antenna feed line'?", "id": "Saluran transmisi ke antena." },
  { "en": "Apa itu 'antenna feed point'?", "id": "Titik di mana 'feed line' terhubung." },
  { "en": "Apa itu 'balanced feed line'?", "id": "Saluran dengan dua konduktor simetris." },
  { "en": "Contoh 'balanced feed line'?", "id": "Twin-lead." },
  { "en": "Apa itu 'unbalanced feed line'?", "id": "Saluran dengan satu konduktor dan ground." },
  { "en": "Contoh 'unbalanced feed line'?", "id": "Kabel koaksial." },
  { "en": "Apa itu 'field region'?", "id": "Daerah medan di sekitar antena." },
  { "en": "Dua 'field region' utama?", "id": "'Near field' dan 'far field'." },
  { "en": "Medan reaktif dominan di?", "id": "'Near field'." },
  { "en": "Medan radiasi dominan di?", "id": "'Far field'." },
  { "en": "Batas antara 'near field' dan 'far field'?", "id": "Batas Fraunhofer." },
  { "en": "Apa itu 'troposphere'?", "id": "Lapisan atmosfer terendah." },
  { "en": "Cuaca terjadi di lapisan?", "id": "Troposfer." },
  { "en": "Apa itu 'stratosphere'?", "id": "Lapisan di atas troposfer." },
  { "en": "Apa itu 'mesosphere'?", "id": "Lapisan di atas stratosfer." },
  { "en": "Apa itu 'thermosphere'?", "id": "Lapisan terluar atmosfer." },
  { "en": "Lapisan ionosfer berada di?", "id": "Mesosfer dan termosfer." },
  { "en": "Apa itu 'space wave'?", "id": "Gabungan gelombang langsung dan pantulan tanah." },
  { "en": "Apa itu 'surface wave'?", "id": "Bagian dari 'ground wave' yang merambat di permukaan." },
  { "en": "Apa itu 'skip zone'?", "id": "Daerah di antara jangkauan 'ground' dan 'sky wave'." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal." },
  { "en": "Apa itu 'selective fading'?", "id": "Fading yang hanya mempengaruhi frekuensi tertentu." },
  { "en": "Apa itu 'flat fading'?", "id": "Fading yang mempengaruhi semua frekuensi." },
  { "en": "Apa itu 'shadowing'?", "id": "Atenuasi akibat halangan besar." },
  { "en": "Contoh 'shadowing'?", "id": "Sinyal lemah di belakang gedung." },
  { "en": "Apa itu 'reflection coefficient'?", "id": "Rasio gelombang pantul terhadap datang." },
  { "en": "Simbol 'reflection coefficient'?", "id": "Gamma (Γ)." },
  { "en": "Apa itu 'transmission coefficient'?", "id": "Rasio gelombang transmisi terhadap datang." },
  { "en": "Apa itu 'standing wave'?", "id": "Gelombang stasioner akibat interferensi." },
  { "en": "Puncak pada 'standing wave'?", "id": "Antinode." },
  { "en": "Lembah pada 'standing wave'?", "id": "Node." },
  { "en": "Apa itu 'reciprocity'?", "id": "Sifat timbal balik antena." },
  { "en": "Apa itu 'effective length'?", "id": "Ukuran efektivitas antena sebagai penerima." },
  { "en": "Apa itu 'radiation pattern'?", "id": "Sinonim untuk pola radiasi." },
  { "en": "Pola radiasi antena omnidirectional?", "id": "Donat." },
  { "en": "Pola radiasi antena directional?", "id": "Memiliki 'main lobe' yang jelas." },
  { "en": "Pola radiasi antena isotropik?", "id": "Bola sempurna." },
  { "en": "Apa itu 'beam' antena?", "id": "Arah pancaran utama energi." },
  { "en": "Gain antena parabola sebanding dengan?", "id": "Kuadrat dari frekuensi." },
  { "en": "Efisiensi antena menghubungkan apa?", "id": "Gain dan directivity." },
  { "en": "'Skin depth' menyebabkan resistansi kabel?", "id": "Meningkat seiring frekuensi." },
  { "en": "Apa itu 'near-vertical incidence skywave' (NVIS)?", "id": "Propagasi 'sky wave' jarak pendek." },
  { "en": "Singkatan NVIS (Near-Vertical Incidence Skywave)?", "id": "Near-Vertical Incidence Skywave." },
  { "en": "Aplikasi NVIS (Near-Vertical Incidence Skywave)?", "id": "Komunikasi militer dan darurat." },
  { "en": "Apa itu 'discone antenna'?", "id": "Antena omnidirectional broadband." },
  { "en": "Apa itu 'Beverage antenna'?", "id": "Antena penerima gelombang panjang." },
  { "en": "Apa itu 'diplexer'?", "id": "Menggabungkan/memisahkan sinyal frekuensi beda." },
  { "en": "Apa itu 'duplexer'?", "id": "Memungkinkan transmit/receive di satu antena." },
  { "en": "Perbedaan 'diplexer' dan 'duplexer'?", "id": "Frekuensi vs. fungsi Tx/Rx." },
  { "en": "Apa itu 'triplexer'?", "id": "Menggabungkan/memisahkan tiga pita frekuensi." },
  { "en": "Apa itu 'gain transfer method'?", "id": "Metode pengukuran gain antena." },
  { "en": "Apa itu 'reverberation chamber'?", "id": "Ruangan dengan gema terkontrol untuk tes." },
  { "en": "Apa itu 'satellite footprint'?", "id": "Area di bumi yang dijangkau satelit." },
  { "en": "Apa itu 'uplink'?", "id": "Sinyal dari stasiun bumi ke satelit." },
  { "en": "Apa itu 'downlink'?", "id": "Sinyal dari satelit ke stasiun bumi." },
  { "en": "Apa itu 'transponder' satelit?", "id": "Penerima dan pemancar di satelit." },
  { "en": "Apa itu 'geostationary orbit' (GEO)?", "id": "Orbit di atas ekuator, periode 24 jam." },
  { "en": "Singkatan GEO (Geostationary Orbit)?", "id": "Geostationary Orbit." },
  { "en": "Satelit GEO (Geostationary Orbit) tampak diam dari bumi?", "id": "Ya, benar." },
  { "en": "Apa itu 'low Earth orbit' (LEO)?", "id": "Orbit rendah di sekitar bumi." },
  { "en": "Singkatan LEO (Low Earth Orbit)?", "id": "Low Earth Orbit." },
  { "en": "Satelit LEO (Low Earth Orbit) bergerak cepat?", "id": "Ya, sangat cepat." },
  { "en": "Contoh sistem satelit LEO (Low Earth Orbit)?", "id": "Starlink, Iridium." },
  { "en": "Apa itu 'medium Earth orbit' (MEO)?", "id": "Orbit di antara LEO dan GEO." },
  { "en": "Singkatan MEO (Medium Earth Orbit)?", "id": "Medium Earth Orbit." },
  { "en": "Sistem GPS (Global Positioning System) menggunakan orbit?", "id": "MEO (Medium Earth Orbit)." },
  { "en": "Apa itu 'cell' dalam komunikasi seluler?", "id": "Area geografis yang dilayani BTS." },
  { "en": "Singkatan BTS (Base Transceiver Station)?", "id": "Base Transceiver Station." },
  { "en": "Bentuk sel ideal?", "id": "Heksagonal." },
  { "en": "Apa itu 'handoff' atau 'handover'?", "id": "Proses perpindahan antar sel." },
  { "en": "Apa itu 'frequency reuse'?", "id": "Menggunakan frekuensi yang sama di sel non-berdekatan." },
  { "en": "Apa itu 'sectoring'?", "id": "Membagi sel menjadi beberapa sektor." },
  { "en": "Tujuan 'sectoring'?", "id": "Meningkatkan kapasitas dan mengurangi interferensi." },
  { "en": "Antena yang digunakan untuk 'sectoring'?", "id": "Antena directional." },
  { "en": "Apa itu 'mobile switching center' (MSC)?", "id": "Pusat penyambungan di jaringan seluler." },
  { "en": "Singkatan MSC (Mobile Switching Center)?", "id": "Mobile Switching Center." },
  { "en": "Apa itu 'electromagnetic compatibility' (EMC)?", "id": "Kemampuan perangkat berfungsi tanpa gangguan." },
  { "en": "Singkatan EMC (Electromagnetic Compatibility)?", "id": "Electromagnetic Compatibility." },
  { "en": "Apa itu 'electromagnetic interference' (EMI)?", "id": "Gangguan akibat radiasi elektromagnetik." },
  { "en": "Singkatan EMI (Electromagnetic Interference)?", "id": "Electromagnetic Interference." },
  { "en": "Apa itu 'shielding'?", "id": "Menggunakan selungkup konduktif untuk memblokir EMI." },
  { "en": "Efektivitas 'shielding' diukur dalam?", "id": "Decibel (dB)." },
  { "en": "Apa itu 'grounding'?", "id": "Menyediakan jalur referensi tegangan nol." },
  { "en": "Apa itu 'ferrite bead'?", "id": "Komponen untuk menekan noise frekuensi tinggi." },
  { "en": "Apa itu 'slot antenna'?", "id": "Sinonim untuk antena slot." },
  { "en": "Apa itu 'patch antenna'?", "id": "Sinonim untuk antena patch." },
  { "en": "Apa itu 'horn antenna'?", "id": "Sinonim untuk antena horn." },
  { "en": "Apa itu 'helical antenna'?", "id": "Sinonim untuk antena heliks." },
  { "en": "Apa itu 'log-periodic antenna'?", "id": "Sinonim untuk antena log-periodic." },
  { "en": "Apa itu 'parabolic antenna'?", "id": "Sinonim untuk antena parabola." },
  { "en": "Apa itu 'Yagi antenna'?", "id": "Sinonim untuk antena Yagi-Uda." },
  { "en": "Apa itu 'dipole antenna'?", "id": "Sinonim untuk antena dipol." },
  { "en": "Apa itu 'monopole antenna'?", "id": "Sinonim untuk antena monopol." },
  { "en": "Apa itu 'isotropic antenna'?", "id": "Sinonim untuk antena isotropik." },
  { "en": "Apa itu 'gain'?", "id": "Sinonim untuk 'gain' antena." },
  { "en": "Apa itu 'directivity'?", "id": "Sinonim untuk 'directivity'." },
  { "en": "Apa itu 'beamwidth'?", "id": "Sinonim untuk 'beamwidth'." },
  { "en": "Apa itu 'polarization'?", "id": "Sinonim untuk polarisasi." },
  { "en": "Apa itu 'impedance'?", "id": "Sinonim untuk impedansi." },
  { "en": "Apa itu 'VSWR'?", "id": "Sinonim untuk VSWR." },
  { "en": "Apa itu 'return loss'?", "id": "Sinonim untuk 'return loss'." },
  { "en": "Apa itu 'radiation pattern'?", "id": "Sinonim untuk pola radiasi." },
  { "en": "Apa itu 'main lobe'?", "id": "Sinonim untuk 'main lobe'." },
  { "en": "Apa itu 'side lobe'?", "id": "Sinonim untuk 'side lobe'." },
  { "en": "Apa itu 'back lobe'?", "id": "Sinonim untuk 'back lobe'." },
  { "en": "Apa itu 'ground wave'?", "id": "Sinonim untuk 'ground wave'." },
  { "en": "Apa itu 'sky wave'?", "id": "Sinonim untuk 'sky wave'." },
  { "en": "Apa itu 'line-of-sight'?", "id": "Sinonim untuk LOS." },
  { "en": "Apa itu 'multipath'?", "id": "Sinonim untuk 'multipath'." },
  { "en": "Apa itu 'fading'?", "id": "Sinonim untuk 'fading'." },
  { "en": "Apa itu 'diffraction'?", "id": "Sinonim untuk difraksi." },
  { "en": "Apa itu 'refraction'?", "id": "Sinonim untuk refraksi." },
  { "en": "Apa itu 'reflection'?", "id": "Sinonim untuk refleksi." },
  { "en": "Apa itu 'absorption'?", "id": "Sinonim untuk absorpsi." },
  { "en": "Apa itu 'scattering'?", "id": "Sinonim untuk 'scattering'." },
  { "en": "Apa itu 'path loss'?", "id": "Sinonim untuk 'path loss'." },
  { "en": "Apa itu 'coaxial cable'?", "id": "Sinonim untuk kabel koaksial." },
  { "en": "Apa itu 'waveguide'?", "id": "Sinonim untuk 'waveguide'." },
  { "en": "Apa itu 'transmission line'?", "id": "Sinonim untuk saluran transmisi." },
  { "en": "Apa itu 'Maxwell's Equations'?", "id": "Sinonim untuk Persamaan Maxwell." },
  { "en": "Apa itu 'Poynting vector'?", "id": "Sinonim untuk Poynting vector." },
  { "en": "Apa itu 'anechoic chamber'?", "id": "Sinonim untuk 'anechoic chamber'." },
  { "en": "Apa itu 'Smith Chart'?", "id": "Sinonim untuk Smith Chart." },
  { "en": "Apa itu 'balun'?", "id": "Sinonim untuk 'balun'." },
  { "en": "Apa itu 'troposphere'?", "id": "Sinonim untuk troposfer." },
  { "en": "Apa itu 'ionosphere'?", "id": "Sinonim untuk ionosfer." },
  { "en": "Apa itu 'near field'?", "id": "Sinonim untuk medan dekat." },
  { "en": "Apa itu 'far field'?", "id": "Sinonim untuk medan jauh." },
  { "en": "Apa itu 'linear polarization'?", "id": "Polarisasi linear." },
  { "en": "Apa itu 'circular polarization'?", "id": "Polarisasi sirkular." },
  { "en": "Apa itu 'vertical polarization'?", "id": "Polarisasi vertikal." },
  { "en": "Apa itu 'horizontal polarization'?", "id": "Polarisasi horizontal." },
  { "en": "Apa itu 'quarter-wave monopole'?", "id": "Monopol seperempat gelombang." },
  { "en": "Apa itu 'half-wave dipole'?", "id": "Dipol setengah gelombang." },
  { "en": "Apa itu 'phased array'?", "id": "Sinonim untuk 'phased array'." },
  { "en": "Apa itu 'phase velocity'?", "id": "Kecepatan perambatan fasa gelombang." },
  { "en": "Apa itu 'group velocity'?", "id": "Kecepatan perambatan amplop/pulsa gelombang." },
  { "en": "Dalam transmisi data, mana yang relevan?", "id": "Group velocity." },
  { "en": "Apa itu 'group velocity dispersion' (GVD)?", "id": "Penyebab utama pelebaran pulsa." },
  { "en": "Singkatan GVD (Group Velocity Dispersion)?", "id": "Group Velocity Dispersion." },
  { "en": "GVD (Group Velocity Dispersion) positif berarti?", "id": "Frekuensi tinggi lebih lambat." },
  { "en": "GVD (Group Velocity Dispersion) negatif berarti?", "id": "Frekuensi rendah lebih lambat." },
  { "en": "Apa itu 'quantum communication'?", "id": "Komunikasi menggunakan prinsip mekanika kuantum." },
  { "en": "Apa itu 'quantum key distribution' (QKD)?", "id": "Metode aman berbagi kunci enkripsi." },
  { "en": "Singkatan QKD (Quantum Key Distribution)?", "id": "Quantum Key Distribution." },
  { "en": "Prinsip dasar QKD (Quantum Key Distribution)?", "id": "Pengamatan mengubah keadaan kuantum." },
  { "en": "Apa itu 'single-photon source'?", "id": "Sumber yang memancarkan satu foton." },
  { "en": "Apa itu 'single-photon detector'?", "id": "Detektor yang bisa mendeteksi satu foton." },
  { "en": "Apa itu 'quantum entanglement'?", "id": "Keterikatan antara dua partikel kuantum." },
  { "en": "Apa itu 'network topology'?", "id": "Peta logis atau fisik dari jaringan." },
  { "en": "Contoh 'network topology'?", "id": "Star, bus, ring, mesh." },
  { "en": "Topologi paling andal?", "id": "Mesh." },
  { "en": "Apa itu 'latency'?", "id": "Waktu tunda transmisi sinyal." },
  { "en": "Penyebab utama 'latency'?", "id": "Kecepatan cahaya dan jarak." },
  { "en": "Apa itu 'jitter'?", "id": "Variasi pada waktu tunda sinyal." },
  { "en": "Apa itu 'last mile' telekomunikasi?", "id": "Segmen akhir jaringan ke pelanggan." },
  { "en": "FTTH (Fiber to the Home) adalah solusi untuk?", "id": "Masalah 'last mile'." },
  { "en": "Apa itu 'backbone network'?", "id": "Jaringan inti berkecepatan sangat tinggi." },
  { "en": "Kabel 'backbone network' biasanya?", "id": "Serat optik bawah laut atau darat." },
  { "en": "Siapa yang mengatur standar internet?", "id": "IETF (Internet Engineering Task Force)." },
  { "en": "Singkatan IETF (Internet Engineering Task Force)?", "id": "Internet Engineering Task Force." },
  { "en": "Apa itu 'Request for Comments' (RFC)?", "id": "Publikasi dari IETF." },
  { "en": "Singkatan RFC (Request for Comments)?", "id": "Request for Comments." },
  { "en": "Apa itu 'optical fiber connector'?", "id": "Sinonim konektor serat optik." },
  { "en": "Apa itu 'optical fiber splice'?", "id": "Sinonim sambungan serat optik." },
  { "en": "Apa itu 'optical fiber cable'?", "id": "Sinonim kabel serat optik." },
  { "en": "Apa itu 'optical amplifier'?", "id": "Sinonim penguat optik." },
  { "en": "Apa itu 'optical receiver'?", "id": "Sinonim penerima optik." },
  { "en": "Apa itu 'optical transmitter'?", "id": "Sinonim pemancar optik." },
  { "en": "Apa itu 'photodetector'?", "id": "Sinonim fotodetektor." },
  { "en": "Apa itu 'light source'?", "id": "Sinonim sumber cahaya." },
  { "en": "Apa itu 'laser diode'?", "id": "Sinonim dioda laser." },
  { "en": "Material serat optik plastik?", "id": "PMMA." },
  { "en": "Singkatan PMMA (Poly(methyl methacrylate))?", "id": "Poly(methyl methacrylate)." },
  { "en": "Kelebihan serat plastik?", "id": "Fleksibel dan murah." },
  { "en": "Kelemahan serat plastik?", "id": "Atenuasi sangat tinggi." },
  { "en": "Aplikasi serat plastik?", "id": "Jarak sangat pendek (audio mobil)." },
  { "en": "Apa itu 'mode stripper'?", "id": "Menghilangkan 'cladding mode'." },
  { "en": "Apa itu 'cladding mode'?", "id": "Cahaya yang merambat di dalam 'cladding'." },
  { "en": "Apa itu 'acceptance cone'?", "id": "Kerucut imajiner sudut penerimaan." },
  { "en": "Apa itu 'numerical aperture'?", "id": "Sinonim untuk 'numerical aperture' (NA)." },
  { "en": "NA (Numerical Aperture) serat 'single-mode'?", "id": "Sangat kecil (sekitar 0.14)." },
  { "en": "NA (Numerical Aperture) serat 'multi-mode'?", "id": "Lebih besar (di atas 0.20)." },
  { "en": "Apa itu 'bandwidth-limited' link?", "id": "Link yang dibatasi oleh dispersi." },
  { "en": "Apa itu 'power-limited' link?", "id": "Link yang dibatasi oleh atenuasi." },
  { "en": "Apa itu 'end face' konektor?", "id": "Permukaan ujung dari ferrule." },
  { "en": "Kualitas 'end face' penting untuk?", "id": "Mengurangi loss dan refleksi." },
  { "en": "Inspeksi 'end face' menggunakan?", "id": "Fiber microscope." },
  { "en": "Apa itu 'connector key'?", "id": "Tonjolan untuk memastikan orientasi benar." },
  { "en": "Apa itu 'adapter' atau 'coupler'?", "id": "Menghubungkan dua konektor." },
  { "en": "Apa itu 'hybrid adapter'?", "id": "Menghubungkan dua tipe konektor berbeda." },
  { "en": "Apa itu 'attenuator'?", "id": "Sinonim untuk 'optical attenuator'." },
  { "en": "Jenis 'attenuator'?", "id": "Tetap dan variabel." },
  { "en": "Tujuan menggunakan 'attenuator'?", "id": "Mencegah 'overload' pada penerima." },
  { "en": "Apa itu 'optical overload'?", "id": "Daya optik terlalu tinggi untuk penerima." },
  { "en": "Apa itu 'dynamic range' penerima?", "id": "Rentang daya antara sensitivitas dan overload." },
  { "en": "Apa itu 'receiver sensitivity'?", "id": "Daya optik minimum untuk BER tertentu." },
  { "en": "Apa itu 'transimpedance amplifier' (TIA)?", "id": "Penguat depan pada penerima optik." },
  { "en": "Singkatan TIA (Transimpedance Amplifier)?", "id": "Transimpedance Amplifier." },
  { "en": "Fungsi TIA (Transimpedance Amplifier)?", "id": "Mengubah arus fotodioda menjadi tegangan." },
  { "en": "Apa itu 'limiting amplifier'?", "id": "Penguat yang menghasilkan level logika tetap." },
  { "en": "Apa itu 'clock and data recovery' (CDR)?", "id": "Sirkuit untuk mengekstrak data dan clock." },
  { "en": "Singkatan CDR (Clock and Data Recovery)?", "id": "Clock and Data Recovery." },
  { "en": "Apa itu 'fiber optic cable plant'?", "id": "Infrastruktur fisik kabel optik." },
  { "en": "Apa itu 'optical link'?", "id": "Jalur transmisi optik dari Tx ke Rx." },
  { "en": "Singkatan Tx (Transmitter)?", "id": "Transmitter." },
  { "en": "Singkatan Rx (Receiver)?", "id": "Receiver." },
  { "en": "Apa itu 'simplex'?", "id": "Komunikasi satu arah." },
  { "en": "Apa itu 'duplex'?", "id": "Komunikasi dua arah." },
  { "en": "Apa itu 'half-duplex'?", "id": "Dua arah secara bergantian." },
  { "en": "Apa itu 'full-duplex'?", "id": "Dua arah secara bersamaan." },
  { "en": "Komunikasi serat optik biasanya?", "id": "Full-duplex (menggunakan dua serat)." },
  { "en": "Apa itu 'bidirectional' (BiDi) transceiver?", "id": "Transceiver yang menggunakan satu serat." },
  { "en": "Bagaimana 'BiDi' transceiver bekerja?", "id": "Menggunakan dua panjang gelombang berbeda." },
  { "en": "Apa itu 'aerial drop cable'?", "id": "Kabel terakhir dari tiang ke rumah." },
  { "en": "Apa itu 'splice tray'?", "id": "Wadah untuk menata sambungan serat." },
  { "en": "Apa itu 'fiber distribution hub' (FDH)?", "id": "Titik distribusi di jaringan akses." },
  { "en": "Singkatan FDH (Fiber Distribution Hub)?", "id": "Fiber Distribution Hub." },
  { "en": "Apa itu 'optical network'?", "id": "Jaringan yang menggunakan serat optik." },
  { "en": "Apa itu 'photonic'?", "id": "Berkaitan dengan foton atau cahaya." },
  { "en": "Apa itu 'electro-optic'?", "id": "Berkaitan dengan interaksi listrik-cahaya." },
  { "en": "Apa itu 'acousto-optic'?", "id": "Berkaitan dengan interaksi suara-cahaya." },
  { "en": "Apa itu 'magneto-optic'?", "id": "Berkaitan dengan interaksi magnet-cahaya." },
  { "en": "Apa itu 'nonlinear optics'?", "id": "Studi tentang interaksi cahaya intens." },
  { "en": "Apa itu 'laser noise'?", "id": "Fluktuasi pada output laser." },
  { "en": "Apa itu 'mode hopping'?", "id": "Laser melompat antar mode longitudinal." },
  { "en": "Apa itu 'mode partition noise'?", "id": "Noise pada laser Fabry-Perot." },
  { "en": "Apa itu 'detector noise'?", "id": "Noise yang dihasilkan oleh fotodetektor." },
  { "en": "Apa itu 'amplifier noise'?", "id": "Noise yang ditambahkan oleh penguat listrik." },
  { "en": "Apa itu 'Rayleigh scattering'?", "id": "Sinonim untuk hamburan Rayleigh." },
  { "en": "Apa itu 'Mie scattering'?", "id": "Hamburan oleh partikel seukuran panjang gelombang." },
  { "en": "Apa itu 'Poynting theorem'?", "id": "Teorema tentang konservasi energi elektromagnetik." },
  { "en": "Vektor Poynting rerata waktu menunjukkan?", "id": "Intensitas daya rata-rata." },
  { "en": "'Antenna factor' (AF) menghubungkan medan listrik dengan?", "id": "Tegangan yang diterima di terminal." },
  { "en": "Gain antena sebanding dengan 'aperture' efektif dibagi?", "id": "Kuadrat dari panjang gelombang." },
  { "en": "Singkatan RADAR (Radio Detection and Ranging)?", "id": "Radio Detection and Ranging." },
  { "en": "Prinsip dasar RADAR (Radio Detection and Ranging)?", "id": "Memancarkan pulsa dan mendeteksi gema." },
  { "en": "Apa itu 'radar cross-section' (RCS)?", "id": "Ukuran seberapa 'terlihat' target oleh radar." },
  { "en": "Singkatan RCS (Radar Cross-Section)?", "id": "Radar Cross-Section." },
  { "en": "Satuan RCS (Radar Cross-Section)?", "id": "Meter persegi (m²)." },
  { "en": "Apa itu 'Doppler radar'?", "id": "Radar yang bisa mengukur kecepatan target." },
  { "en": "Prinsip 'Doppler radar'?", "id": "Pergeseran frekuensi Doppler." },
  { "en": "Apa itu 'pulse-Doppler radar'?", "id": "Mengukur jarak dan kecepatan." },
  { "en": "Apa itu 'continuous-wave' (CW) radar?", "id": "Radar yang memancarkan sinyal kontinu." },
  { "en": "Singkatan CW (Continuous-Wave)?", "id": "Continuous-Wave." },
  { "en": "Radar CW (Continuous-Wave) hanya bisa mengukur?", "id": "Kecepatan (bukan jarak)." },
  { "en": "Apa itu 'frequency-modulated continuous-wave' (FMCW) radar?", "id": "Radar CW yang bisa mengukur jarak." },
  { "en": "Singkatan FMCW (Frequency-Modulated Continuous-Wave)?", "id": "Frequency-Modulated Continuous-Wave." },
  { "en": "Apa itu 'synthetic aperture radar' (SAR)?", "id": "Radar untuk pemetaan permukaan resolusi tinggi." },
  { "en": "Singkatan SAR (Synthetic Aperture Radar)?", "id": "Synthetic Aperture Radar." },
  { "en": "Apa itu 'radio telescope'?", "id": "Antena sangat besar untuk astronomi radio." },
  { "en": "Apa itu 'very large array' (VLA)?", "id": "Contoh radio teleskop array." },
  { "en": "Singkatan VLA (Very Large Array)?", "id": "Very Large Array." },
  { "en": "Apa itu 'method of moments' (MoM)?", "id": "Metode numerik untuk analisis antena." },
  { "en": "Singkatan MoM (Method of Moments)?", "id": "Method of Moments." },
  { "en": "Apa itu 'finite-difference time-domain' (FDTD)?", "id": "Metode simulasi EM di domain waktu." },
  { "en": "Singkatan FDTD (Finite-Difference Time-Domain)?", "id": "Finite-Difference Time-Domain." },
  { "en": "Apa itu 'finite element method' (FEM)?", "id": "Metode numerik lain untuk simulasi EM." },
  { "en": "Singkatan FEM (Finite Element Method)?", "id": "Finite Element Method." },
  { "en": "Software simulasi EM yang populer?", "id": "CST, HFSS, FEKO." },
  { "en": "Siapa yang mengatur alokasi frekuensi internasional?", "id": "ITU (International Telecommunication Union)." },
  { "en": "Badan ITU (International Telecommunication Union) untuk radio?", "id": "ITU-R." },
  { "en": "Apa itu 'band plan'?", "id": "Alokasi frekuensi untuk layanan berbeda." },
  { "en": "Apa itu 'spectrum management'?", "id": "Proses mengelola penggunaan spektrum frekuensi." },
  { "en": "Apa itu 'cognitive radio'?", "id": "Radio cerdas yang bisa mencari spektrum kosong." },
  { "en": "Apa itu 'software-defined radio' (SDR)?", "id": "Radio yang fungsinya didefinisikan oleh software." },
  { "en": "Singkatan SDR (Software-Defined Radio)?", "id": "Software-Defined Radio." },
  { "en": "Apa itu 'wave propagation'?", "id": "Sinonim untuk propagasi gelombang." },
  { "en": "Apa itu 'electromagnetic wave'?", "id": "Sinonim untuk gelombang elektromagnetik." },
  { "en": "Apa itu 'frequency'?", "id": "Sinonim untuk frekuensi." },
  { "en": "Apa itu 'wavelength'?", "id": "Sinonim untuk panjang gelombang." },
  { "en": "Apa itu 'polarization'?", "id": "Sinonim untuk polarisasi." },
  { "en": "Apa itu 'gain'?", "id": "Sinonim untuk 'gain' antena." },
  { "en": "Apa itu 'directivity'?", "id": "Sinonim untuk 'directivity'." },
  { "en": "Apa itu 'beamwidth'?", "id": "Sinonim untuk 'beamwidth'." },
  { "en": "Apa itu 'impedance'?", "id": "Sinonim untuk impedansi." },
  { "en": "Apa itu 'VSWR'?", "id": "Sinonim untuk VSWR." },
  { "en": "Apa itu 'return loss'?", "id": "Sinonim untuk 'return loss'." },
  { "en": "Apa itu 'radiation pattern'?", "id": "Sinonim untuk pola radiasi." },
  { "en": "Apa itu 'main lobe'?", "id": "Sinonim untuk 'main lobe'." },
  { "en": "Apa itu 'side lobe'?", "id": "Sinonim untuk 'side lobe'." },
  { "en": "Apa itu 'back lobe'?", "id": "Sinonim untuk 'back lobe'." },
  { "en": "Apa itu 'ground wave'?", "id": "Sinonim untuk 'ground wave'." },
  { "en": "Apa itu 'sky wave'?", "id": "Sinonim untuk 'sky wave'." },
  { "en": "Apa itu 'line-of-sight'?", "id": "Sinonim untuk LOS." },
  { "en": "Apa itu 'multipath'?", "id": "Sinonim untuk 'multipath'." },
  { "en": "Apa itu 'fading'?", "id": "Sinonim untuk 'fading'." },
  { "en": "Apa itu 'diffraction'?", "id": "Sinonim untuk difraksi." },
  { "en": "Apa itu 'refraction'?", "id": "Sinonim untuk refraksi." },
  { "en": "Apa itu 'reflection'?", "id": "Sinonim untuk refleksi." },
  { "en": "Apa itu 'absorption'?", "id": "Sinonim untuk absorpsi." },
  { "en": "Apa itu 'scattering'?", "id": "Sinonim untuk 'scattering'." },
  { "en": "Apa itu 'path loss'?", "id": "Sinonim untuk 'path loss'." },
  { "en": "Apa itu 'coaxial cable'?", "id": "Sinonim untuk kabel koaksial." },
  { "en": "Apa itu 'waveguide'?", "id": "Sinonim untuk 'waveguide'." },
  { "en": "Apa itu 'transmission line'?", "id": "Sinonim untuk saluran transmisi." },
  { "en": "Apa itu 'Maxwell's Equations'?", "id": "Sinonim untuk Persamaan Maxwell." },
  { "en": "Apa itu 'Poynting vector'?", "id": "Sinonim untuk Poynting vector." },
  { "en": "Apa itu 'anechoic chamber'?", "id": "Sinonim untuk 'anechoic chamber'." },
  { "en": "Apa itu 'Smith Chart'?", "id": "Sinonim untuk Smith Chart." },
  { "en": "Apa itu 'balun'?", "id": "Sinonim untuk 'balun'." },
  { "en": "Apa itu 'troposphere'?", "id": "Sinonim untuk troposfer." },
  { "en": "Apa itu 'ionosphere'?", "id": "Sinonim untuk ionosfer." },
  { "en": "Apa itu 'near field'?", "id": "Sinonim untuk medan dekat." },
  { "en": "Apa itu 'far field'?", "id": "Sinonim untuk medan jauh." },
  { "en": "Apa itu 'linear polarization'?", "id": "Polarisasi linear." },
  { "en": "Apa itu 'circular polarization'?", "id": "Polarisasi sirkular." },
  { "en": "Apa itu 'vertical polarization'?", "id": "Polarisasi vertikal." },
  { "en": "Apa itu 'horizontal polarization'?", "id": "Polarisasi horizontal." },
  { "en": "Apa itu 'quarter-wave monopole'?", "id": "Monopol seperempat gelombang." },
  { "en": "Apa itu 'half-wave dipole'?", "id": "Dipol setengah gelombang." },
  { "en": "Apa itu 'phased array'?", "id": "Sinonim untuk 'phased array'." },
  { "en": "Apa itu 'antenna array'?", "id": "Sinonim untuk 'antenna array'." },
  { "en": "Apa itu 'MIMO'?", "id": "Sinonim untuk MIMO." },
  { "en": "Apa itu 'diversity'?", "id": "Sinonim untuk 'diversity'." },
  { "en": "Apa itu 'link budget'?", "id": "Sinonim untuk 'link budget'." },
  { "en": "Apa itu 'SNR'?", "id": "Sinonim untuk SNR." },
  { "en": "Apa itu 'Yagi antenna'?", "id": "Sinonim untuk antena Yagi-Uda." },
  { "en": "Apa itu 'parabolic antenna'?", "id": "Sinonim untuk antena parabola." },
  { "en": "Apa itu 'patch antenna'?", "id": "Sinonim untuk antena patch." },
  { "en": "Apa itu 'horn antenna'?", "id": "Sinonim untuk antena horn." },
  { "en": "Apa itu 'loop antenna'?", "id": "Sinonim untuk antena loop." },
  { "en": "Apa itu 'log-periodic antenna'?", "id": "Sinonim untuk antena log-periodic." },
  { "en": "Apa itu 'helical antenna'?", "id": "Sinonim untuk antena heliks." },
  { "en": "Apa itu 'antenna cross-polarization'?", "id": "Komponen polarisasi ortogonal yang tak diinginkan." },
  { "en": "Penyebab 'cross-polarization'?", "id": "Ketidaksempurnaan antena atau propagasi." },
  { "en": "Apa itu 'polarization diversity'?", "id": "Menggunakan dua antena polarisasi ortogonal." },
  { "en": "Tujuan 'polarization diversity'?", "id": "Melawan 'polarization-dependent fading'." },
  { "en": "Apa itu 'boresight' antena?", "id": "Arah dengan gain maksimum." },
  { "en": "Apa itu 'sidelobe level' (SLL)?", "id": "Rasio antara 'main lobe' dan 'sidelobe' tertinggi." },
  { "en": "Singkatan SLL (Sidelobe Level)?", "id": "Sidelobe Level." },
  { "en": "SLL (Sidelobe Level) yang baik bernilai?", "id": "Sangat rendah (misal: -20 dB)." },
  { "en": "Apa itu 'grating lobes'?", "id": "'Main lobe' palsu pada antenna array." },
  { "en": "Penyebab 'grating lobes'?", "id": "Jarak antar elemen terlalu besar." },
  { "en": "Syarat menghindari 'grating lobes'?", "id": "Jarak elemen kurang dari panjang gelombang." },
  { "en": "Apa itu 'active electronically scanned array' (AESA)?", "id": "Jenis 'phased array' canggih." },
  { "en": "Singkatan AESA (Active Electronically Scanned Array)?", "id": "Active Electronically Scanned Array." },
  { "en": "Keuntungan AESA (Active Electronically Scanned Array)?", "id": "Sangat cepat, andal, multifungsi." },
  { "en": "Aplikasi AESA (Active Electronically Scanned Array)?", "id": "Radar pesawat tempur modern." },
  { "en": "Apa itu 'passive electronically scanned array' (PESA)?", "id": "Versi lebih sederhana dari AESA." },
  { "en": "Singkatan PESA (Passive Electronically Scanned Array)?", "id": "Passive Electronically Scanned Array." },
  { "en": "Perbedaan PESA dan AESA?", "id": "Satu sumber RF vs. banyak modul Tx/Rx." },
  { "en": "Apa itu 'transmit/receive' (T/R) module?", "id": "Komponen inti AESA." },
  { "en": "Singkatan T/R (Transmit/Receive)?", "id": "Transmit/Receive." },
  { "en": "Apa itu 'wavefront' (muka gelombang)?", "id": "Permukaan dengan fasa gelombang konstan." },
  { "en": "Apa itu 'Huygens' principle'?", "id": "Setiap titik di muka gelombang adalah sumber baru." },
  { "en": "Prinsip Huygens menjelaskan fenomena?", "id": "Difraksi." },
  { "en": "Apa itu 'Babinet's principle'?", "id": "Hubungan antara difraksi celah dan penghalang." },
  { "en": "Apa itu 'Brewster's angle'?", "id": "Sudut pantul tanpa refleksi untuk satu polarisasi." },
  { "en": "Apa itu 'Snell's law'?", "id": "Hukum yang mengatur pembiasan (refraksi)." },
  { "en": "Apa itu 'index of refraction'?", "id": "Sinonim untuk indeks bias." },
  { "en": "Apa itu 'permittivity'?", "id": "Ukuran respon material terhadap medan listrik." },
  { "en": "Simbol 'permittivity'?", "id": "Epsilon (ε)." },
  { "en": "Apa itu 'permeability'?", "id": "Ukuran respon material terhadap medan magnet." },
  { "en": "Simbol 'permeability'?", "id": "Mu (μ)." },
  { "en": "Kecepatan cahaya dalam medium?", "id": "c dibagi akar (με)." },
  { "en": "Apa itu 'dielectric constant'?", "id": "Permitivitas relatif suatu material." },
  { "en": "Apa itu 'loss tangent'?", "id": "Ukuran kehilangan energi dielektrik." },
  { "en": "Medium 'lossless' memiliki 'loss tangent'?", "id": "Nol." },
  { "en": "Apa itu 'metamaterial'?", "id": "Material buatan dengan properti tak lazim." },
  { "en": "Contoh properti 'metamaterial'?", "id": "Indeks bias negatif." },
  { "en": "Aplikasi potensial 'metamaterial'?", "id": "Jubah tembus pandang, antena super." },
  { "en": "Apa itu 'frequency selective surface' (FSS)?", "id": "Permukaan yang bersifat seperti filter frekuensi." },
  { "en": "Singkatan FSS (Frequency Selective Surface)?", "id": "Frequency Selective Surface." },
  { "en": "Aplikasi FSS (Frequency Selective Surface)?", "id": "Radome, filter spasial." },
  { "en": "Apa itu 'antenna pointing loss'?", "id": "Kehilangan daya akibat antena tidak selaras." },
  { "en": "Apa itu 'atmospheric absorption'?", "id": "Pelemahan sinyal akibat gas di atmosfer." },
  { "en": "Gas utama penyebab 'atmospheric absorption'?", "id": "Uap air (H2O) dan oksigen (O2)." },
  { "en": "Apa itu 'rain attenuation'?", "id": "Pelemahan sinyal akibat hujan." },
  { "en": "Apa itu 'scintillation'?", "id": "Fluktuasi cepat akibat turbulensi atmosfer." },
  { "en": "Apa itu 'ducting'?", "id": "Sinonim untuk 'ducting'." },
  { "en": "Apa itu 'troposcatter'?", "id": "Sinonim untuk 'tropospheric scatter'." },
  { "en": "Apa itu 'ionospheric scintillation'?", "id": "Scintillation yang disebabkan oleh ionosfer." },
  { "en": "Apa itu 'total electron content' (TEC)?", "id": "Ukuran total elektron di ionosfer." },
  { "en": "Singkatan TEC (Total Electron Content)?", "id": "Total Electron Content." },
  { "en": "TEC (Total Electron Content) mempengaruhi?", "id": "Delay sinyal GPS." },
  { "en": "Apa itu 'space weather'?", "id": "Kondisi di luar angkasa (matahari, ionosfer)." },
  { "en": "Apa itu 'solar cycle'?", "id": "Siklus aktivitas matahari 11 tahunan." },
  { "en": "Apa itu 'sunspot'?", "id": "Bintik matahari." },
  { "en": "Apa itu 'solar flare'?", "id": "Letusan energi di permukaan matahari." },
  { "en": "Apa itu 'coronal mass ejection' (CME)?", "id": "Lontaran massa korona." },
  { "en": "Singkatan CME (Coronal Mass Ejection)?", "id": "Coronal Mass Ejection." },
  { "en": "Efek CME (Coronal Mass Ejection) di bumi?", "id": "Badai geomagnetik, aurora." },
  { "en": "Apa itu 'aurora'?", "id": "Cahaya di langit kutub." },
  { "en": "Apa itu 'magnetosphere'?", "id": "Medan magnet pelindung bumi." },
  { "en": "Apa itu 'Van Allen belts'?", "id": "Sabuk radiasi di sekitar bumi." },
  { "en": "Apa itu 'antenna noise'?", "id": "Sinonim untuk 'antenna temperature'." },
  { "en": "Apa itu 'system noise temperature'?", "id": "Temperatur noise total sistem penerima." },
  { "en": "Apa itu 'G/T' (G over T)?", "id": "Ukuran performa sistem penerima satelit." },
  { "en": "G pada 'G/T' adalah?", "id": "Gain antena." },
  { "en": "T pada 'G/T' adalah?", "id": "System noise temperature." },
  { "en": "Nilai G/T yang baik?", "id": "Setinggi mungkin." },
  { "en": "Apa itu 'chirp spread spectrum' (CSS)?", "id": "Teknik 'spread spectrum' menggunakan sinyal chirp." },
  { "en": "Singkatan CSS (Chirp Spread Spectrum)?", "id": "Chirp Spread Spectrum." },
  { "en": "Contoh teknologi yang menggunakan CSS?", "id": "LoRa." },
  { "en": "Singkatan LoRa (Long Range)?", "id": "Long Range." },
  { "en": "Apa itu 'orthogonal frequency-division multiplexing' (OFDM)?", "id": "Teknik modulasi multi-carrier." },
  { "en": "Singkatan OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Kelebihan OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Tahan terhadap multipath." },
  { "en": "Aplikasi OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Wi-Fi, 4G LTE, 5G." },
  { "en": "Apa itu 'cyclic prefix'?", "id": "Bagian data untuk melawan multipath." },
  { "en": "Apa itu 'channel estimation'?", "id": "Proses mengestimasi karakteristik kanal." },
  { "en": "Apa itu 'equalization'?", "id": "Proses mengkompensasi distorsi kanal." },
  { "en": "Apa itu 'bit loading'?", "id": "Mengalokasikan bit ke sub-carrier berbeda." },
  { "en": "Apa itu 'water-filling algorithm'?", "id": "Algoritma untuk alokasi daya." },
  { "en": "Apa itu 'dipole'?", "id": "Sinonim untuk antena dipol." },
  { "en": "Apa itu 'monopole'?", "id": "Sinonim untuk antena monopol." },
  { "en": "Apa itu 'horn'?", "id": "Sinonim untuk antena horn." },
  { "en": "Apa itu 'dish'?", "id": "Sinonim untuk antena parabola." },
  { "en": "Apa itu 'patch'?", "id": "Sinonim untuk antena patch." },
  { "en": "Apa itu 'slot'?", "id": "Sinonim untuk antena slot." },
  { "en": "Apa itu 'helix'?", "id": "Sinonim untuk antena heliks." },
  { "en": "Apa itu 'array'?", "id": "Sinonim untuk antenna array." },
  { "en": "Apa itu 'feed'?", "id": "Sinonim untuk antenna feed." },
  { "en": "Apa itu 'reflector'?", "id": "Sinonim untuk reflektor." },
  { "en": "Apa itu 'director'?", "id": "Sinonim untuk director." },
  { "en": "Apa itu 'radiator'?", "id": "Bagian antena yang meradiasi." },
  { "en": "Apa itu 'counterpoise'?", "id": "Sinonim untuk counterpoise." },
  { "en": "Apa itu 'radials'?", "id": "Sinonim untuk radial." },
  { "en": "Apa lawan dari 'near field'?", "id": "Far field (medan jauh)." },
  { "en": "Apa lawan dari 'main lobe'?", "id": "Null atau sidelobe." },
  { "en": "Efek utama 'impedance mismatch'?", "id": "Refleksi daya dan standing wave." },
  { "en": "Berapa gain antena dipol ideal (dBd)?", "id": "0 dBd." },
  { "en": "Berapa gain antena dipol ideal (dBi)?", "id": "2.15 dBi." },
  { "en": "Impedansi karakteristik ruang hampa?", "id": "Sekitar 377 Ohm." },
  { "en": "Apa itu 'wearable antenna'?", "id": "Antena yang terintegrasi di pakaian." },
  { "en": "Apa itu 'conformal antenna'?", "id": "Antena yang mengikuti bentuk permukaan." },
  { "en": "Aplikasi 'conformal antenna'?", "id": "Pesawat terbang, rudal." },
  { "en": "Apa itu 'reconfigurable antenna'?", "id": "Antena yang propertinya bisa diubah." },
  { "en": "Properti yang bisa diubah?", "id": "Frekuensi, pola radiasi, polarisasi." },
  { "en": "Apa itu 'phase shifter'?", "id": "Komponen untuk mengubah fasa sinyal." },
  { "en": "Komponen inti dalam 'phased array'?", "id": "Phase shifter." },
  { "en": "Untuk komunikasi antarbenua, mode propagasi apa?", "id": "Sky wave (gelombang langit)." },
  { "en": "Untuk siaran TV terestrial, mode propagasi apa?", "id": "Line-of-sight (LOS)." },
  { "en": "Untuk radio AM, mode propagasi apa?", "id": "Ground wave (gelombang tanah)." },
  { "en": "Untuk komunikasi satelit, mode propagasi apa?", "id": "Line-of-sight (LOS)." },
  { "en": "Apa itu 'vector network analyzer' (VNA)?", "id": "Alat ukur S-parameters." },
  { "en": "Singkatan VNA (Vector Network Analyzer)?", "id": "Vector Network Analyzer." },
  { "en": "Apa itu kalibrasi VNA (Vector Network Analyzer)?", "id": "Proses menghilangkan error sistemik." },
  { "en": "Kit kalibrasi VNA (Vector Network Analyzer) yang umum?", "id": "SOLT (Short-Open-Load-Thru)." },
  { "en": "Singkatan SOLT (Short-Open-Load-Thru)?", "id": "Short-Open-Load-Thru." },
  { "en": "Apa itu 'de-embedding'?", "id": "Menghilangkan efek dari test fixture." },
  { "en": "Apa itu 'aperture'?", "id": "Sinonim untuk 'aperture' antena." },
  { "en": "Apa itu 'effective aperture'?", "id": "Sinonim untuk 'aperture' efektif." },
  { "en": "Apa itu 'physical aperture'?", "id": "Area fisik dari antena." },
  { "en": "'Aperture efficiency' adalah rasio?", "id": "Aperture efektif dan fisik." },
  { "en": "Apa itu 'Brewster's angle'?", "id": "Sudut pantul tanpa refleksi." },
  { "en": "Apa itu 'Snell's Law'?", "id": "Sinonim untuk Hukum Snellius." },
  { "en": "Apa itu 'permittivity'?", "id": "Sinonim untuk permitivitas." },
  { "en": "Apa itu 'permeability'?", "id": "Sinonim untuk permeabilitas." },
  { "en": "Apa itu 'dielectric constant'?", "id": "Sinonim untuk konstanta dielektrik." },
  { "en": "Apa itu 'loss tangent'?", "id": "Sinonim untuk 'loss tangent'." },
  { "en": "Apa itu 'metamaterial'?", "id": "Sinonim untuk metamaterial." },
  { "en": "Apa itu 'frequency selective surface' (FSS)?", "id": "Sinonim untuk FSS." },
  { "en": "Apa itu 'antenna pointing loss'?", "id": "Sinonim untuk 'pointing loss'." },
  { "en": "Apa itu 'atmospheric absorption'?", "id": "Sinonim untuk absorpsi atmosfer." },
  { "en": "Apa itu 'rain attenuation'?", "id": "Sinonim untuk atenuasi hujan." },
  { "en": "Apa itu 'scintillation'?", "id": "Sinonim untuk 'scintillation'." },
  { "en": "Apa itu 'ducting'?", "id": "Sinonim untuk 'ducting'." },
  { "en": "Apa itu 'troposcatter'?", "id": "Sinonim untuk 'tropospheric scatter'." },
  { "en": "Apa itu 'ionospheric scintillation'?", "id": "Sinonim untuk 'ionospheric scintillation'." },
  { "en": "Apa itu 'total electron content' (TEC)?", "id": "Sinonim untuk TEC." },
  { "en": "Apa itu 'space weather'?", "id": "Sinonim untuk cuaca luar angkasa." },
  { "en": "Apa itu 'solar cycle'?", "id": "Sinonim untuk siklus matahari." },
  { "en": "Apa itu 'sunspot'?", "id": "Sinonim untuk bintik matahari." },
  { "en": "Apa itu 'solar flare'?", "id": "Sinonim untuk letusan matahari." },
  { "en": "Apa itu 'coronal mass ejection' (CME)?", "id": "Sinonim untuk CME." },
  { "en": "Apa itu 'aurora'?", "id": "Sinonim untuk aurora." },
  { "en": "Apa itu 'magnetosphere'?", "id": "Sinonim untuk magnetosfer." },
  { "en": "Apa itu 'Van Allen belts'?", "id": "Sinonim untuk sabuk Van Allen." },
  { "en": "Apa itu 'antenna noise'?", "id": "Sinonim untuk 'antenna temperature'." },
  { "en": "Apa itu 'system noise temperature'?", "id": "Sinonim untuk temperatur noise sistem." },
  { "en": "Apa itu 'G/T' (G over T)?", "id": "Sinonim untuk G/T." },
  { "en": "Apa itu 'chirp spread spectrum' (CSS)?", "id": "Sinonim untuk CSS." },
  { "en": "Apa itu 'orthogonal frequency-division multiplexing' (OFDM)?", "id": "Sinonim untuk OFDM." },
  { "en": "Apa itu 'cyclic prefix'?", "id": "Sinonim untuk 'cyclic prefix'." },
  { "en": "Apa itu 'channel estimation'?", "id": "Sinonim untuk estimasi kanal." },
  { "en": "Apa itu 'equalization'?", "id": "Sinonim untuk ekualisasi." },
  { "en": "Apa itu 'bit loading'?", "id": "Sinonim untuk 'bit loading'." },
  { "en": "Apa itu 'water-filling algorithm'?", "id": "Sinonim untuk algoritma 'water-filling'." },
  { "en": "Apa itu 'dipole'?", "id": "Sinonim untuk antena dipol." },
  { "en": "Apa itu 'monopole'?", "id": "Sinonim untuk antena monopol." },
  { "en": "Apa itu 'horn'?", "id": "Sinonim untuk antena horn." },
  { "en": "Apa itu 'dish'?", "id": "Sinonim untuk antena parabola." },
  { "en": "Apa itu 'patch'?", "id": "Sinonim untuk antena patch." },
  { "en": "Apa itu 'slot'?", "id": "Sinonim untuk antena slot." },
  { "en": "Apa itu 'helix'?", "id": "Sinonim untuk antena heliks." },
  { "en": "Apa itu 'array'?", "id": "Sinonim untuk antenna array." },
  { "en": "Apa itu 'feed'?", "id": "Sinonim untuk antenna feed." },
  { "en": "Apa itu 'reflector'?", "id": "Sinonim untuk reflektor." },
  { "en": "Apa itu 'director'?", "id": "Sinonim untuk director." },
  { "en": "Apa itu 'radiator'?", "id": "Sinonim untuk radiator." },
  { "en": "Apa itu 'counterpoise'?", "id": "Sinonim untuk counterpoise." },
  { "en": "Apa itu 'radials'?", "id": "Sinonim untuk radial." },
  { "en": "Apa itu 'boresight'?", "id": "Sinonim untuk 'boresight'." },
  { "en": "Apa itu 'sidelobe level' (SLL)?", "id": "Sinonim untuk SLL." },
  { "en": "Apa itu 'grating lobes'?", "id": "Sinonim untuk 'grating lobes'." },
  { "en": "Apa itu 'AESA'?", "id": "Sinonim untuk AESA." },
  { "en": "Apa itu 'PESA'?", "id": "Sinonim untuk PESA." },
  { "en": "Apa itu 'T/R module'?", "id": "Sinonim untuk T/R module." },
  { "en": "Apa itu 'wavefront'?", "id": "Sinonim untuk muka gelombang." },
  { "en": "Apa itu 'Huygens' principle'?", "id": "Sinonim untuk prinsip Huygens." },
  { "en": "Apa itu 'Babinet's principle'?", "id": "Sinonim untuk prinsip Babinet." },
  { "en": "Apa itu 'Brewster's angle'?", "id": "Sinonim untuk sudut Brewster." },
  { "en": "Apa itu 'Snell's law'?", "id": "Sinonim untuk Hukum Snellius." },
  { "en": "Apa itu 'index of refraction'?", "id": "Sinonim untuk indeks bias." },
  { "en": "Apa itu 'permittivity'?", "id": "Sinonim untuk permitivitas." },
  { "en": "Apa itu 'permeability'?", "id": "Sinonim untuk permeabilitas." },
  { "en": "Apa itu 'dielectric constant'?", "id": "Sinonim untuk konstanta dielektrik." },
  { "en": "Apa itu 'loss tangent'?", "id": "Sinonim untuk 'loss tangent'." },
  { "en": "Apa itu 'metamaterial'?", "id": "Sinonim untuk metamaterial." },
  { "en": "Apa itu 'frequency selective surface' (FSS)?", "id": "Sinonim untuk FSS." },
  { "en": "Apa itu 'antenna pointing loss'?", "id": "Sinonim untuk 'pointing loss'." },
  { "en": "Apa itu 'atmospheric absorption'?", "id": "Sinonim untuk absorpsi atmosfer." },
  { "en": "Apa itu 'rain attenuation'?", "id": "Sinonim untuk atenuasi hujan." },
  { "en": "Apa itu 'scintillation'?", "id": "Sinonim untuk 'scintillation'." },
  { "en": "Apa lawan dari 'uplink'?", "id": "Downlink." },
  { "en": "Apa lawan dari 'transmitter'?", "id": "Receiver." },
  { "en": "Efek utama dari 'ducting'?", "id": "Propagasi radio jarak sangat jauh." },
  { "en": "Berapa impedansi input monopol λ/4 ideal?", "id": "Sekitar 36.5 Ohm." },
  { "en": "Berapa impedansi input dipol λ/2 ideal?", "id": "Sekitar 73 Ohm." },
  { "en": "Apa itu 'leaky-wave antenna'?", "id": "Antena yang meradiasi energi di sepanjangnya." },
  { "en": "Apa itu 'surface wave antenna'?", "id": "Antena yang memandu gelombang di permukaan." },
  { "en": "Apa itu 'slotted waveguide antenna'?", "id": "Array slot pada sebuah waveguide." },
  { "en": "Apa itu 'orthomode transducer' (OMT)?", "id": "Memisah/menggabung dua polarisasi ortogonal." },
  { "en": "Singkatan OMT (Orthomode Transducer)?", "id": "Orthomode Transducer." },
  { "en": "Komunikasi di dalam terowongan menggunakan propagasi?", "id": "Efek pemandu gelombang (waveguide effect)." },
  { "en": "Antena untuk RFID (Radio-Frequency Identification) biasanya jenis apa?", "id": "Antena loop." },
  { "en": "Untuk komunikasi satelit bergerak, polarisasi apa lebih baik?", "id": "Sirkular." },
  { "en": "Mengapa polarisasi sirkular lebih baik?", "id": "Tidak perlu penyesuaian orientasi antena." },
  { "en": "Apa itu 'voltage reflection coefficient'?", "id": "Rasio tegangan pantul terhadap datang." },
  { "en": "Apa itu 'power reflection coefficient'?", "id": "Kuadrat dari magnitudo 'voltage reflection coefficient'." },
  { "en": "Apa itu 'mismatch loss'?", "id": "Kehilangan daya akibat ketidakcocokan impedansi." },
  { "en": "Apa itu 'polarizer'?", "id": "Komponen yang mengubah atau memilih polarisasi." },
  { "en": "Apa itu 'waveguide bend'?", "id": "Bagian bengkok dari sebuah waveguide." },
  { "en": "Apa itu 'waveguide twist'?", "id": "Memutar orientasi waveguide." },
  { "en": "Apa itu 'waveguide horn'?", "id": "Sinonim untuk antena horn." },
  { "en": "Apa itu 'circular waveguide'?", "id": "Waveguide dengan penampang lingkaran." },
  { "en": "Apa itu 'dielectric waveguide'?", "id": "Waveguide dari material dielektrik." },
  { "en": "Contoh 'dielectric waveguide'?", "id": "Serat optik." },
  { "en": "Apa itu 'radiation efficiency'?", "id": "Sinonim untuk efisiensi antena." },
  { "en": "Hubungan antara 'gain', 'directivity', 'efficiency'?", "id": "Gain = Directivity × Efficiency." },
  { "en": "Apa itu 'antenna bandwidth'?", "id": "Rentang frekuensi kerja antena." },
  { "en": "Apa itu 'multi-band antenna'?", "id": "Antena yang bekerja di beberapa pita." },
  { "en": "Apa itu 'wideband antenna'?", "id": "Antena dengan bandwidth sangat lebar." },
  { "en": "Apa itu 'ultra-wideband' (UWB)?", "id": "Teknologi komunikasi dengan bandwidth ekstrem." },
  { "en": "Singkatan UWB (Ultra-Wideband)?", "id": "Ultra-Wideband." },
  { "en": "Apa itu 'antenna noise temperature'?", "id": "Sinonim untuk temperatur noise antena." },
  { "en": "Sumber 'antenna noise'?", "id": "Latar belakang kosmik, bumi, matahari." },
  { "en": "Apa itu 'boresight error'?", "id": "Kesalahan penunjukan arah utama antena." },
  { "en": "Apa itu 'squint'?", "id": "Pergeseran arah beam akibat frekuensi." },
  { "en": "Apa itu 'radio frequency interference' (RFI)?", "id": "Interferensi pada frekuensi radio." },
  { "en": "Singkatan RFI (Radio Frequency Interference)?", "id": "Radio Frequency Interference." },
  { "en": "Apa itu 'co-channel interference'?", "id": "Interferensi dari sinyal di kanal sama." },
  { "en": "Apa itu 'adjacent channel interference'?", "id": "Interferensi dari sinyal di kanal sebelah." },
  { "en": "Apa itu 'inter-symbol interference' (ISI)?", "id": "Interferensi antar simbol." },
  { "en": "Singkatan ISI (Inter-Symbol Interference)?", "id": "Inter-Symbol Interference." },
  { "en": "Penyebab ISI (Inter-Symbol Interference)?", "id": "Efek multipath." },
  { "en": "Apa itu 'delay spread'?", "id": "Sebaran waktu tunda sinyal multipath." },
  { "en": "Apa itu 'coherence bandwidth'?", "id": "Ukuran rentang frekuensi kanal flat." },
  { "en": "Kanal 'flat fading' terjadi jika?", "id": "Bandwidth sinyal < coherence bandwidth." },
  { "en": "Kanal 'frequency selective fading' terjadi jika?", "id": "Bandwidth sinyal > coherence bandwidth." },
  { "en": "Apa itu 'Doppler spread'?", "id": "Pelebaran spektrum akibat pergerakan." },
  { "en": "Apa itu 'coherence time'?", "id": "Durasi waktu di mana kanal stabil." },
  { "en": "Kanal 'fast fading' terjadi jika?", "id": "Coherence time < durasi simbol." },
  { "en": "Kanal 'slow fading' terjadi jika?", "id": "Coherence time > durasi simbol." },
  { "en": "Apa itu 'Rayleigh fading'?", "id": "Model statistik untuk fading non-LOS." },
  { "en": "Apa itu 'Rician fading'?", "id": "Model statistik untuk fading dengan komponen LOS." },
  { "en": "Apa itu 'Line-of-Sight' (LOS)?", "id": "Sinonim untuk LOS." },
  { "en": "Apa itu 'Non-Line-of-Sight' (NLOS)?", "id": "Kondisi tanpa jalur lurus." },
  { "en": "Singkatan NLOS (Non-Line-of-Sight)?", "id": "Non-Line-of-Sight." },
  { "en": "Apa itu 'knife-edge diffraction'?", "id": "Model sederhana untuk difraksi." },
  { "en": "Apa itu 'Brewster angle'?", "id": "Sudut di mana refleksi terpolarisasi." },
  { "en": "Apa itu 'critical angle'?", "id": "Sudut awal terjadinya 'total internal reflection'." },
  { "en": "Apa itu 'total internal reflection'?", "id": "Pemantulan internal total." },
  { "en": "Apa itu 'ground plane'?", "id": "Permukaan konduktif di bawah monopol." },
  { "en": "Apa itu 'choke ring antenna'?", "id": "Antena untuk mengurangi efek multipath." },
  { "en": "Aplikasi 'choke ring antenna'?", "id": "Stasiun referensi GPS presisi tinggi." },
  { "en": "Apa itu 'turnstile antenna'?", "id": "Dua dipol bersilangan." },
  { "en": "Polarisasi 'turnstile antenna'?", "id": "Sirkular atau omnidirectional." },
  { "en": "Apa itu 'biconical antenna'?", "id": "Antena dari dua kerucut." },
  { "en": "Apa itu 'sleeve dipole'?", "id": "Dipol dengan 'sleeve' untuk matching." },
  { "en": "Apa itu 'folded dipole'?", "id": "Dipol yang dilipat." },
  { "en": "Impedansi 'folded dipole'?", "id": "Sekitar 300 Ohm." },
  { "en": "Apa itu 'twin-lead' cable?", "id": "Kabel balanced dua konduktor." },
  { "en": "Impedansi 'twin-lead' yang umum?", "id": "300 Ohm." },
  { "en": "Apa itu 'aperture coupled patch antenna'?", "id": "Jenis antena patch." },
  { "en": "Apa itu 'proximity coupled patch antenna'?", "id": "Jenis antena patch lain." },
  { "en": "Apa itu 'electrically small antenna'?", "id": "Antena yang ukurannya sangat kecil." },
  { "en": "Tantangan desain 'electrically small antenna'?", "id": "Efisiensi rendah dan bandwidth sempit." },
  { "en": "Apa itu 'antenna miniaturization'?", "id": "Proses mengecilkan ukuran antena." },
  { "en": "Apa itu 'meander line antenna'?", "id": "Antena yang dilipat-lipat (meander)." },
  { "en": "Apa itu 'PIFA (Planar Inverted-F Antenna)'?", "id": "Antena umum di ponsel." },
  { "en": "Singkatan PIFA (Planar Inverted-F Antenna)?", "id": "Planar Inverted-F Antenna." },
  { "en": "Apa itu 'plasma antenna'?", "id": "Antena yang menggunakan gas terionisasi." },
  { "en": "Apa itu 'liquid metal antenna'?", "id": "Antena rekonfigurabel menggunakan logam cair." },
  { "en": "Apa itu 'near-field communication' (NFC)?", "id": "Komunikasi jarak sangat pendek." },
  { "en": "Singkatan NFC (Near-Field Communication)?", "id": "Near-Field Communication." },
  { "en": "Prinsip kerja NFC (Near-Field Communication)?", "id": "Induksi magnetik." },
  { "en": "Frekuensi operasi NFC (Near-Field Communication)?", "id": "13.56 MHz." },
  { "en": "Apa itu 'isotropic radiator'?", "id": "Sinonim untuk antena isotropik." },
  { "en": "Apa itu 'direct radiator'?", "id": "Antena yang meradiasi langsung." },
  { "en": "Contoh 'direct radiator'?", "id": "Dipol, monopol." },
  { "en": "Apa itu 'indirect radiator'?", "id": "Antena yang menggunakan reflektor." },
  { "en": "Contoh 'indirect radiator'?", "id": "Antena parabola." },
  { "en": "Apa itu 'reciprocity theorem'?", "id": "Teorema yang mendasari sifat resiprositas." },
  { "en": "Apa itu 'power density'?", "id": "Daya per satuan luas." },
  { "en": "Apa itu 'E-plane'?", "id": "Bidang yang sejajar medan listrik." },
  { "en": "Apa itu 'H-plane'?", "id": "Bidang yang sejajar medan magnet." },
  { "en": "Pola radiasi 'E-plane' dan 'H-plane'?", "id": "Dua potongan utama pola radiasi." },
  { "en": "Apa lawan dari 'loss' (rugi)?", "id": "Gain (penguatan)." },
  { "en": "Apa lawan dari 'reflection' (pantulan)?", "id": "Transmisi atau absorpsi." },
  { "en": "Penyebab 'fading' yang paling umum?", "id": "Interferensi akibat multipath." },
  { "en": "Tujuan utama 'impedance matching'?", "id": "Meminimalkan refleksi daya." },
  { "en": "Apa itu 'ground screen'?", "id": "Jaringan kawat di bawah antena vertikal." },
  { "en": "Apa itu 'top-loading'?", "id": "Menambahkan kapasitansi di ujung atas antena." },
  { "en": "Tujuan 'top-loading'?", "id": "Memperpendek antena secara fisik." },
  { "en": "Contoh 'top-loading'?", "id": "Top hat kapasitif." },
  { "en": "Apa itu 'ground-plane antenna'?", "id": "Monopol dengan elemen radial horizontal." },
  { "en": "Apa itu 'TEM cell'?", "id": "Ruangan tes EMC kecil." },
  { "en": "Singkatan TEM (Transverse Electromagnetic)?", "id": "Transverse Electromagnetic." },
  { "en": "Antena untuk penyiaran radio FM?", "id": "Array dipol terpolarisasi sirkular." },
  { "en": "Komunikasi dari kapal selam ke permukaan?", "id": "Menggunakan frekuensi sangat rendah (VLF)." },
  { "en": "Apa itu 'vector potential'?", "id": "Konsep matematis dalam elektromagnetisme." },
  { "en": "Apa itu 'boundary conditions'?", "id": "Aturan medan di perbatasan medium." },
  { "en": "Apa itu 'Green's function'?", "id": "Metode matematis untuk solusi." },
  { "en": "Apa itu 'method of images'?", "id": "Sinonim untuk 'image theory'." },
  { "en": "Apa itu 'numerical dispersion'?", "id": "Error pada simulasi FDTD." },
  { "en": "Apa itu 'perfectly matched layer' (PML)?", "id": "Batas absorpsi pada simulasi EM." },
  { "en": "Singkatan PML (Perfectly Matched Layer)?", "id": "Perfectly Matched Layer." },
  { "en": "Apa itu 'radiation hazard' (RADHAZ)?", "id": "Bahaya radiasi elektromagnetik." },
  { "en": "Singkatan RADHAZ (Radiation Hazard)?", "id": "Radiation Hazard." },
  { "en": "Apa itu 'isotropic radiator'?", "id": "Sinonim untuk antena isotropik." },
  { "en": "Apa itu 'element factor'?", "id": "Pola radiasi satu elemen array." },
  { "en": "Apa itu 'array factor'?", "id": "Pola radiasi akibat susunan array." },
  { "en": "Pola radiasi total array adalah?", "id": "Perkalian 'element' dan 'array factor'." },
  { "en": "Apa itu 'mutual coupling'?", "id": "Interaksi antar elemen dalam array." },
  { "en": "Apa itu 'scattering parameters' (S-parameters)?", "id": "Parameter untuk menganalisis jaringan RF." },
  { "en": "S11 pada S-parameters adalah?", "id": "Koefisien pantulan input." },
  { "en": "S21 pada S-parameters adalah?", "id": "Gain transmisi maju." },
  { "en": "Apa itu 'vector voltmeter'?", "id": "Mengukur magnitudo dan fasa tegangan." },
  { "en": "Apa itu 'power meter'?", "id": "Instrumen untuk mengukur daya RF." },
  { "en": "Sensor pada 'power meter'?", "id": "Thermocouple, thermistor, atau dioda." },
  { "en": "Apa itu 'noise source'?", "id": "Sumber noise terkalibrasi." },
  { "en": "Aplikasi 'noise source'?", "id": "Pengukuran 'noise figure'." },
  { "en": "Apa itu 'boresight'?", "id": "Sumbu referensi antena." },
  { "en": "Apa itu 'boresight error'?", "id": "Kesalahan penunjukan arah utama." },
  { "en": "Apa itu 'squint'?", "id": "Pergeseran arah beam akibat frekuensi." },
  { "en": "Apa itu 'tracking' antena?", "id": "Menjaga antena tetap mengarah ke target." },
  { "en": "Apa itu 'monopulse radar'?", "id": "Radar untuk 'tracking' presisi." },
  { "en": "Apa itu 'azimuth'?", "id": "Sudut horizontal dalam sistem koordinat." },
  { "en": "Apa itu 'elevation'?", "id": "Sudut vertikal dalam sistem koordinat." },
  { "en": "Apa itu 'slant range'?", "id": "Jarak garis lurus ke satelit." },
  { "en": "Apa itu 'path diversity'?", "id": "Menggunakan dua jalur terpisah." },
  { "en": "Apa itu 'angle diversity'?", "id": "Menerima sinyal dari sudut sedikit berbeda." },
  { "en": "Apa itu 'receiver diversity'?", "id": "Menggunakan beberapa antena penerima." },
  { "en": "Teknik 'combining' pada 'diversity'?", "id": "Selection, equal-gain, maximal-ratio." },
  { "en": "Apa itu 'polarization-division multiplexing' (PDM)?", "id": "Mengirim sinyal di dua polarisasi." },
  { "en": "Singkatan PDM (Polarization-Division Multiplexing)?", "id": "Polarization-Division Multiplexing." },
  { "en": "Apa itu 'spatial multiplexing'?", "id": "Mengirim stream data berbeda via MIMO." },
  { "en": "Apa itu 'pre-coding'?", "id": "Pemrosesan sinyal di transmitter MIMO." },
  { "en": "Apa itu 'channel sounding'?", "id": "Proses mengukur karakteristik kanal." },
  { "en": "Apa itu 'pilot tone'?", "id": "Sinyal referensi untuk estimasi kanal." },
  { "en": "Apa itu 'carrier frequency'?", "id": "Frekuensi sinyal pembawa." },
  { "en": "Apa itu 'intermediate frequency' (IF)?", "id": "Frekuensi tengah pada receiver superheterodyne." },
  { "en": "Singkatan IF (Intermediate Frequency)?", "id": "Intermediate Frequency." },
  { "en": "Apa itu 'image frequency'?", "id": "Frekuensi tak diinginkan pada receiver." },
  { "en": "Apa itu 'upconverter'?", "id": "Mixer untuk menaikkan frekuensi." },
  { "en": "Apa itu 'downconverter'?", "id": "Mixer untuk menurunkan frekuensi." },
  { "en": "Apa itu 'local oscillator' (LO)?", "id": "Osilator lokal untuk mixer." },
  { "en": "Singkatan LO (Local Oscillator)?", "id": "Local Oscillator." },
  { "en": "Apa itu 'image-reject mixer'?", "id": "Mixer yang menekan frekuensi bayangan." },
  { "en": "Apa itu 'single-sideband' (SSB) modulation?", "id": "Modulasi AM yang efisien bandwidth." },
  { "en": "Singkatan SSB (Single-Sideband)?", "id": "Single-Sideband." },
  { "en": "Apa itu 'vestigial-sideband' (VSB) modulation?", "id": "Modulasi untuk siaran TV analog." },
  { "en": "Singkatan VSB (Vestigial-Sideband)?", "id": "Vestigial-Sideband." },
  { "en": "Apa itu 'quadrature amplitude modulation' (QAM)?", "id": "Modulasi digital yang efisien." },
  { "en": "Singkatan QAM (Quadrature Amplitude Modulation)?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Apa itu 'constellation diagram'?", "id": "Visualisasi sinyal modulasi digital." },
  { "en": "Apa itu 'bit error rate' (BER)?", "id": "Rasio bit error terhadap total bit." },
  { "en": "Singkatan BER (Bit Error Rate)?", "id": "Bit Error Rate." },
  { "en": "Apa itu 'symbol error rate' (SER)?", "id": "Rasio simbol error terhadap total simbol." },
  { "en": "Singkatan SER (Symbol Error Rate)?", "id": "Symbol Error Rate." },
  { "en": "Apa itu 'forward error correction' (FEC)?", "id": "Teknik untuk mengkoreksi error." },
  { "en": "Singkatan FEC (Forward Error Correction)?", "id": "Forward Error Correction." },
  { "en": "Apa itu 'coding gain'?", "id": "Peningkatan performa akibat FEC." },
  { "en": "Apa itu 'interleaving'?", "id": "Mengacak urutan bit untuk melawan burst error." },
  { "en": "Apa itu 'burst error'?", "id": "Error yang terjadi secara berkelompok." },
  { "en": "Apa itu 'random error'?", "id": "Error yang terjadi secara acak." },
  { "en": "Apa itu 'electromagnetic spectrum'?", "id": "Rentang semua frekuensi gelombang EM." },
  { "en": "Urutan spektrum EM dari frekuensi rendah?", "id": "Radio, microwave, inframerah, tampak, UV, X, gamma." },
  { "en": "Apa itu 'radio window'?", "id": "Bagian spektrum yang bisa menembus atmosfer." },
  { "en": "Apa itu 'optical window'?", "id": "Bagian spektrum optik yang bisa menembus." },
  { "en": "Apa itu 'cosmic microwave background' (CMB)?", "id": "Radiasi sisa dari Big Bang." },
  { "en": "Singkatan CMB (Cosmic Microwave Background)?", "id": "Cosmic Microwave Background." },
  { "en": "Apa itu 'radio astronomy'?", "id": "Astronomi menggunakan gelombang radio." },
  { "en": "Apa itu 'settling time'?", "id": "Waktu antena mencapai posisi stabil." },
  { "en": "Apa itu 'slewing'?", "id": "Gerakan cepat antena ke posisi baru." },
  { "en": "Apa itu 'boresight'?", "id": "Sumbu referensi mekanis antena." },
  { "en": "Apa itu 'radiation center'?", "id": "Titik efektif sumber radiasi." },
  { "en": "Apa itu 'phase center'?", "id": "Titik efektif sumber fasa." },
  { "en": "Phase center penting untuk antena?", "id": "Antena GPS dan 'feed horn'." },
  { "en": "Apa itu 'antenna noise figure'?", "id": "Noise figure dari sebuah antena." },
  { "en": "Nilai 'antenna noise figure' ideal?", "id": "Satu (0 dB)." },
  { "en": "Apa itu 'barrel shifter'?", "id": "Sirkuit untuk pergeseran bit variabel." },
  { "en": "Apa itu 'Wallace tree multiplier'?", "id": "Arsitektur multiplier digital kecepatan tinggi." },
  { "en": "Apa itu 'carry-select adder'?", "id": "Adder cepat yang menggunakan multiplexer." },
  { "en": "Apa itu 'carry-save adder'?", "id": "Adder yang menunda propagasi carry." },
  { "en": "Apa itu 'one-hot encoding'?", "id": "Representasi state dengan satu bit aktif." },
  { "en": "Keuntungan 'one-hot encoding'?", "id": "Logika dekode yang sederhana dan cepat." },
  { "en": "Apa itu 'gray code'?", "id": "Kode biner di mana transisi hanya mengubah satu bit." },
  { "en": "Tujuan 'gray code'?", "id": "Mengurangi error pada sistem sekuensial." },
  { "en": "Apa itu 'input offset voltage' op-amp?", "id": "Tegangan diferensial untuk membuat output nol." },
  { "en": "Penyebab 'input offset voltage'?", "id": "Mismatch pada pasangan transistor input." },
  { "en": "Apa itu 'input bias current' op-amp?", "id": "Arus DC kecil yang mengalir ke input." },
  { "en": "Apa itu 'input offset current'?", "id": "Selisih antara dua 'input bias current'." },
  { "en": "Singkatan PSRR (Power Supply Rejection Ratio)?", "id": "Power Supply Rejection Ratio." },
  { "en": "PSRR (Power Supply Rejection Ratio) mengukur?", "id": "Kemampuan menolak noise dari catu daya." },
  { "en": "Nilai PSRR (Power Supply Rejection Ratio) yang baik?", "id": "Sangat tinggi." },
  { "en": "Apa itu 'common-mode input range'?", "id": "Rentang tegangan input common-mode." },
  { "en": "Apa itu 'output voltage swing'?", "id": "Rentang tegangan output maksimum." },
  { "en": "Apa itu 'blind via' pada PCB?", "id": "Menghubungkan lapisan luar ke dalam." },
  { "en": "Apa itu 'buried via' pada PCB?", "id": "Menghubungkan dua lapisan dalam." },
  { "en": "Apa itu 'through-hole via'?", "id": "Via yang menembus semua lapisan." },
  { "en": "Apa itu 'backgrinding'?", "id": "Proses menipiskan wafer dari belakang." },
  { "en": "Tujuan 'backgrinding'?", "id": "Untuk aplikasi die stacking atau kemasan tipis." },
  { "en": "Garis resistansi konstan pada Smith Chart?", "id": "Berbentuk lingkaran." },
  { "en": "Garis reaktansi konstan pada Smith Chart?", "id": "Berbentuk busur lingkaran." },
  { "en": "Titik tengah Smith Chart merepresentasikan?", "id": "Impedansi yang cocok (matched)." },
  { "en": "Apa itu 'noise factor' (F)?", "id": "Rasio SNR input terhadap SNR output." },
  { "en": "Hubungan 'noise figure' (NF) dan 'noise factor' (F)?", "id": "NF adalah F dalam desibel (dB)." },
  { "en": "NF (Noise Figure) kaskade dipengaruhi paling besar oleh?", "id": "Stage pertama." },
  { "en": "Rumus ini dikenal sebagai?", "id": "Formula Friis." },
  { "en": "Apa itu 'phase margin'?", "id": "Ukuran stabilitas pada sistem umpan balik." },
  { "en": "Phase margin yang baik biasanya?", "id": "Di atas 45 derajat." },
  { "en": "Apa itu 'gain margin'?", "id": "Ukuran stabilitas lain pada sistem umpan balik." },
  { "en": "Apa itu 'serialization'?", "id": "Mengubah data paralel menjadi serial." },
  { "en": "Apa itu 'deserialization'?", "id": "Mengubah data serial menjadi paralel." },
  { "en": "Sirkuit untuk serialisasi/deserialisasi?", "id": "SerDes." },
  { "en": "Singkatan SerDes (Serializer/Deserializer)?", "id": "Serializer/Deserializer." },
  { "en": "Apa itu 'avalanche noise'?", "id": "Noise pada dioda avalanche." },
  { "en": "Apa itu 'burst noise' (popcorn noise)?", "id": "Transisi level DC yang acak dan tiba-tiba." },
  { "en": "Apa itu 'Barkhausen noise'?", "id": "Noise pada material feromagnetik." },
  { "en": "Apa itu 'Flicker noise'?", "id": "Sinonim untuk 1/f noise." },
  { "en": "Apa itu 'phase noise'?", "id": "Sinonim untuk noise fasa." },
  { "en": "Apa itu 'quantization noise'?", "id": "Sinonim untuk error kuantisasi." },
  { "en": "Apa itu 'aliasing noise'?", "id": "Noise akibat sampling di bawah laju Nyquist." },
  { "en": "Apa itu 'Miller capacitance'?", "id": "Kapasitansi efektif akibat Miller effect." },
  { "en": "Apa itu 'Gunn effect'?", "id": "Efek yang mendasari dioda Gunn." },
  { "en": "Apa itu 'Zener effect'?", "id": "Mekanisme breakdown pada dioda Zener." },
  { "en": "Apa itu 'avalanche effect'?", "id": "Mekanisme breakdown pada dioda avalanche." },
  { "en": "Apa itu 'photoconductive effect'?", "id": "Peningkatan konduktivitas akibat cahaya." },
  { "en": "Apa itu 'photovoltaic effect'?", "id": "Pembangkitan tegangan akibat cahaya." },
  { "en": "Apa itu 'photoelectric effect'?", "id": "Emisi elektron akibat foton." },
  { "en": "Apa itu 'Seebeck effect'?", "id": "Pembangkitan tegangan akibat perbedaan suhu." },
  { "en": "Prinsip dasar 'thermocouple'?", "id": "Seebeck effect." },
  { "en": "Apa itu 'Peltier effect'?", "id": "Pembangkitan perbedaan suhu akibat arus." },
  { "en": "Aplikasi 'Peltier effect'?", "id": "Pendingin termoelektrik." },
  { "en": "Apa itu 'Thomson effect'?", "id": "Efek termoelektrik lain." },
  { "en": "Apa itu 'piezoresistive effect'?", "id": "Perubahan resistivitas akibat stres mekanis." },
  { "en": "Prinsip dasar 'strain gauge' semikonduktor?", "id": "Piezoresistive effect." },
  { "en": "Apa itu 'integrated optics'?", "id": "Sinonim untuk 'photonic integrated circuit' (PIC)." },
  { "en": "Apa itu 'silicon photonics'?", "id": "Teknologi PIC berbasis silikon." },
  { "en": "Apa itu 'Mach-Zehnder modulator'?", "id": "Modulator optik kecepatan tinggi." },
  { "en": "Apa itu 'ring resonator'?", "id": "Komponen optik untuk filtering atau sensing." },
  { "en": "Apa itu 'vertical-cavity surface-emitting laser' (VCSEL)?", "id": "Jenis laser dioda semikonduktor." },
  { "en": "Singkatan VCSEL (Vertical-Cavity Surface-Emitting Laser)?", "id": "Vertical-Cavity Surface-Emitting Laser." },
  { "en": "Keuntungan VCSEL (Vertical-Cavity Surface-Emitting Laser)?", "id": "Mudah dites dan dibuat dalam array." },
  { "en": "Aplikasi VCSEL (Vertical-Cavity Surface-Emitting Laser)?", "id": "Komunikasi data, sensor 3D (Face ID)." },
  { "en": "Apa itu 'quantum dot'?", "id": "Partikel nano semikonduktor." },
  { "en": "Sifat 'quantum dot' ditentukan oleh?", "id": "Ukurannya." },
  { "en": "Aplikasi 'quantum dot'?", "id": "Layar QLED, pencitraan biomedis." },
  { "en": "Singkatan QLED (Quantum Dot Light Emitting Diode)?", "id": "Quantum Dot Light Emitting Diode." },
  { "en": "Apa itu 'graphene'?", "id": "Lapisan tunggal atom karbon." },
  { "en": "Struktur 'graphene'?", "id": "Kisi heksagonal (sarang lebah)." },
  { "en": "Potensi 'graphene' dalam elektronika?", "id": "Transistor ultra-cepat." },
  { "en": "Apa itu 'carbon nanotube' (CNT)?", "id": "Lembaran graphene yang digulung." },
  { "en": "Singkatan CNT (Carbon Nanotube)?", "id": "Carbon Nanotube." },
  { "en": "Apa itu 'memristor'?", "id": "Elemen sirkuit pasif keempat." },
  { "en": "Properti 'memristor'?", "id": "Resistansinya bergantung pada sejarah arus." },
  { "en": "Potensi aplikasi 'memristor'?", "id": "Memori non-volatile, komputasi neuromorfik." },
  { "en": "Apa itu 'neuromorphic computing'?", "id": "Komputasi yang meniru arsitektur otak." },
  { "en": "Apa itu 'gate-all-around' (GAA) FET?", "id": "Arsitektur transistor penerus FinFET." },
  { "en": "Singkatan GAA (Gate-All-Around)?", "id": "Gate-All-Around." },
  { "en": "Keuntungan GAA (Gate-All-Around) FET?", "id": "Kontrol gerbang yang lebih baik." },
  { "en": "Apa itu 'wafer fabrication'?", "id": "Sinonim untuk proses fabrikasi wafer." },
  { "en": "Apa itu 'front-end-of-line' (FEOL)?", "id": "Tahap awal fabrikasi (pembuatan transistor)." },
  { "en": "Singkatan FEOL (Front-End-of-Line)?", "id": "Front-End-of-Line." },
  { "en": "Apa itu 'back-end-of-line' (BEOL)?", "id": "Tahap akhir fabrikasi (interconnect)." },
  { "en": "Singkatan BEOL (Back-End-of-Line)?", "id": "Back-End-of-Line." },
  { "en": "Apa itu 'Moore's Law'?", "id": "Observasi tentang peningkatan kepadatan transistor." },
  { "en": "Apa itu 'Dennard scaling'?", "id": "Aturan scaling untuk transistor MOSFET." },
  { "en": "Apa itu 'Rent's rule'?", "id": "Hubungan antara jumlah pin dan gerbang." },
  { "en": "Apa itu 'Amdahl's law'?", "id": "Batas peningkatan kecepatan dari paralelisasi." },
  { "en": "Apa itu 'Gantt chart'?", "id": "Diagram untuk penjadwalan proyek." },
  { "en": "Apa itu 'critical path method' (CPM)?", "id": "Metode manajemen proyek." },
  { "en": "Singkatan CPM (Critical Path Method)?", "id": "Critical Path Method." },
  { "en": "Vektor Poynting adalah perkalian silang dari?", "id": "Medan listrik (E) dan magnet (H)." },
  { "en": "Apa itu 'wave number' (bilangan gelombang)?", "id": "2π dibagi panjang gelombang." },
  { "en": "Simbol 'wave number'?", "id": "k." },
  { "en": "Apa itu 'group delay'?", "id": "Turunan fasa terhadap frekuensi angular." },
  { "en": "Apa itu 'Vivaldi antenna'?", "id": "Antena broadband 'tapered slot'." },
  { "en": "Apa itu 'log-periodic dipole array' (LPDA)?", "id": "Nama lengkap antena log-periodic." },
  { "en": "Singkatan LPDA (Log-Periodic Dipole Array)?", "id": "Log-Periodic Dipole Array." },
  { "en": "Apa itu 'polarizer'?", "id": "Komponen untuk mengubah atau memilih polarisasi." },
  { "en": "Jenis 'polarizer'?", "id": "Linear dan sirkular." },
  { "en": "Apa itu 'Okumura-Hata model'?", "id": "Model propagasi empiris untuk area urban." },
  { "en": "Apa itu 'ray tracing'?", "id": "Metode memprediksi propagasi dengan menelusuri sinar." },
  { "en": "Apa itu 'parabolic equation model'?", "id": "Model propagasi untuk fenomena 'ducting'." },
  { "en": "Apa itu 'clutter' dalam radar?", "id": "Gema tak diinginkan dari lingkungan." },
  { "en": "Contoh 'clutter'?", "id": "Hujan, tanah, laut." },
  { "en": "Apa itu 'Doppler shift'?", "id": "Pergeseran frekuensi akibat kecepatan relatif." },
  { "en": "Apa itu 'susceptibility' (kerentanan) EMC?", "id": "Tingkat di mana perangkat terganggu EMI." },
  { "en": "Apa itu 'emission' (emisi) EMC?", "id": "Tingkat radiasi EMI yang dipancarkan perangkat." },
  { "en": "Dua jenis emisi?", "id": "Conducted dan radiated." },
  { "en": "Apa itu 'conducted emission'?", "id": "Noise yang merambat melalui kabel." },
  { "en": "Apa itu 'radiated emission'?", "id": "Noise yang merambat melalui udara." },
  { "en": "Apa itu 'TEMPEST'?", "id": "Standar keamanan untuk menekan emisi." },
  { "en": "Apa itu 'antenna isolation'?", "id": "Ukuran kebocoran sinyal antar antena." },
  { "en": "Apa itu 'effective isotropic radiated power' (EIRP)?", "id": "Sinonim untuk EIRP." },
  { "en": "Apa itu 'effective radiated power' (ERP)?", "id": "Sinonim untuk ERP." },
  { "en": "Perbedaan EIRP dan ERP?", "id": "Referensi (isotropik vs. dipol)." },
  { "en": "Apa itu 'capture area' antena?", "id": "Sinonim untuk 'effective aperture'." },
  { "en": "Apa itu 'circularly polarized' (CP) antenna?", "id": "Antena dengan polarisasi sirkular." },
  { "en": "Singkatan CP (Circularly Polarized)?", "id": "Circularly Polarized." },
  { "en": "Aplikasi CP (Circularly Polarized) antenna?", "id": "GPS, komunikasi satelit." },
  { "en": "Apa itu 'slot-balun'?", "id": "Jenis balun yang terintegrasi." },
  { "en": "Apa itu 'Guinier-Preston' (GP) zones?", "id": "Zona dalam material." },
  { "en": "Apa itu 'Brewster window'?", "id": "Jendela optik pada sudut Brewster." },
  { "en": "Apa itu 'gooseneck'?", "id": "Struktur penyangga fleksibel." },
  { "en": "Apa itu 'ground rod'?", "id": "Batang logam untuk grounding." },
  { "en": "Apa itu 'lightning arrester'?", "id": "Perangkat proteksi dari sambaran petir." },
  { "en": "Komponen utama 'lightning arrester'?", "id": "MOV atau gas discharge tube." },
  { "en": "Singkatan MOV (Metal Oxide Varistor)?", "id": "Metal Oxide Varistor." },
  { "en": "Apa itu 'isotropic source'?", "id": "Sumber yang memancar ke segala arah." },
  { "en": "Apa itu 'anisotropic medium'?", "id": "Medium yang propertinya bergantung arah." },
  { "en": "Apa itu 'birefringence'?", "id": "Fenomena pada medium anisotropik." },
  { "en": "Apa itu 'magnetron'?", "id": "Sumber gelombang mikro daya tinggi." },
  { "en": "Aplikasi 'magnetron'?", "id": "Oven microwave dan radar." },
  { "en": "Apa itu 'klystron'?", "id": "Tabung vakum penguat gelombang mikro." },
  { "en": "Apa itu 'traveling-wave tube' (TWT)?", "id": "Tabung vakum penguat broadband." },
  { "en": "Singkatan TWT (Traveling-Wave Tube)?", "id": "Traveling-Wave Tube." },
  { "en": "Aplikasi TWT (Traveling-Wave Tube)?", "id": "Transponder satelit." },
  { "en": "Apa itu 'solid-state power amplifier' (SSPA)?", "id": "Penguat daya berbasis semikonduktor." },
  { "en": "Singkatan SSPA (Solid-State Power Amplifier)?", "id": "Solid-State Power Amplifier." },
  { "en": "Bahan SSPA (Solid-State Power Amplifier) daya tinggi?", "id": "GaN atau GaAs." },
  { "en": "Singkatan GaN (Gallium Nitride)?", "id": "Gallium Nitride." },
  { "en": "Singkatan GaAs (Gallium Arsenide)?", "id": "Gallium Arsenide." },
  { "en": "Apa itu 'wave polarization'?", "id": "Sinonim untuk polarisasi gelombang." },
  { "en": "Apa itu 'cross-polarization discrimination' (XPD)?", "id": "Ukuran isolasi antara polarisasi." },
  { "en": "Singkatan XPD (Cross-Polarization Discrimination)?", "id": "Cross-Polarization Discrimination." },
  { "en": "Apa itu 'voltage-controlled oscillator' (VCO)?", "id": "Osilator yang frekuensinya dikontrol tegangan." },
  { "en": "Singkatan VCO (Voltage-Controlled Oscillator)?", "id": "Voltage-Controlled Oscillator." },
  { "en": "Apa itu 'phase-locked loop' (PLL)?", "id": "Sirkuit untuk sinkronisasi fasa." },
  { "en": "Singkatan PLL (Phase-Locked Loop)?", "id": "Phase-Locked Loop." },
  { "en": "Aplikasi PLL (Phase-Locked Loop)?", "id": "Frequency synthesizer." },
  { "en": "Apa itu 'superheterodyne receiver'?", "id": "Arsitektur penerima radio yang umum." },
  { "en": "Prinsip 'superheterodyne'?", "id": "Mengubah frekuensi RF ke frekuensi IF." },
  { "en": "Apa itu 'image frequency'?", "id": "Frekuensi tak diinginkan pada receiver." },
  { "en": "Apa itu 'direct-conversion receiver'?", "id": "Arsitektur penerima tanpa frekuensi IF." },
  { "en": "Nama lain 'direct-conversion receiver'?", "id": "Zero-IF atau homodyne." },
  { "en": "Apa itu 'low-noise amplifier' (LNA)?", "id": "Penguat pertama pada sistem penerima." },
  { "en": "Singkatan LNA (Low-Noise Amplifier)?", "id": "Low-Noise Amplifier." },
  { "en": "Karakteristik utama LNA (Low-Noise Amplifier)?", "id": "Noise figure sangat rendah." },
  { "en": "Apa itu 'power amplifier' (PA)?", "id": "Penguat terakhir pada sistem pemancar." },
  { "en": "Singkatan PA (Power Amplifier)?", "id": "Power Amplifier." },
  { "en": "Karakteristik utama PA (Power Amplifier)?", "id": "Daya output tinggi dan efisien." },
  { "en": "Apa itu 'linearity' penguat?", "id": "Kemampuan menguatkan tanpa distorsi." },
  { "en": "Apa itu '1 dB compression point' (P1dB)?", "id": "Ukuran linearitas penguat." },
  { "en": "Singkatan P1dB (1 dB compression point)?", "id": "1 dB compression point." },
  { "en": "Apa itu 'third-order intercept point' (IP3)?", "id": "Ukuran lain dari linearitas." },
  { "en": "Singkatan IP3 (Third-order intercept point)?", "id": "Third-order intercept point." },
  { "en": "Apa itu 'dynamic range'?", "id": "Rentang antara sinyal terlemah dan terkuat." },
  { "en": "Apa itu 'spurious-free dynamic range' (SFDR)?", "id": "Rentang dinamis bebas dari sinyal palsu." },
  { "en": "Singkatan SFDR (Spurious-Free Dynamic Range)?", "id": "Spurious-Free Dynamic Range." },
  { "en": "Apa itu 'noise figure'?", "id": "Ukuran noise yang ditambahkan sistem." },
  { "en": "Apa itu 'noise factor'?", "id": "Rasio SNR input terhadap SNR output." },
  { "en": "Hubungan 'noise figure' dan 'noise factor'?", "id": "'Noise figure' adalah 'noise factor' dalam dB." },
  { "en": "Apa itu 'absorption loss'?", "id": "Sinonim untuk 'absorption'." },
  { "en": "Apa itu 'diffraction loss'?", "id": "Kehilangan daya akibat difraksi." },
  { "en": "Apa itu 'reflection loss'?", "id": "Kehilangan daya saat refleksi." },
  { "en": "Apa itu 'free space loss'?", "id": "Sinonim untuk 'free-space path loss'." },
  { "en": "Apa itu 'fading'?", "id": "Sinonim untuk 'fading'." },
  { "en": "Apa itu 'multipath fading'?", "id": "Fading akibat interferensi multipath." },
  { "en": "Apa itu 'shadow fading'?", "id": "Fading akibat halangan besar." },
  { "en": "Apa itu 'rain fading'?", "id": "Fading akibat hujan." },
  { "en": "Apa itu 'Doppler fading'?", "id": "Fading akibat pergerakan." },
  { "en": "Apa itu 'Rician fading'?", "id": "Fading dengan komponen LOS." },
  { "en": "Apa itu 'Rayleigh fading'?", "id": "Fading tanpa komponen LOS." },
  { "en": "Apa itu 'beam'?", "id": "Sinonim untuk 'beam' antena." },
  { "en": "Apa itu 'beamforming'?", "id": "Sinonim untuk 'beamforming'." },
  { "en": "Apa itu 'beam steering'?", "id": "Sinonim untuk 'beam steering'." },
  { "en": "Hubungan directivity dan beam area?", "id": "Berbanding terbalik." },
  { "en": "Antena dengan directivity tinggi memiliki beam area?", "id": "Sangat kecil." },
  { "en": "Apa itu 'antenna gain'?", "id": "Sinonim untuk gain antena." },
  { "en": "Apa itu 'antenna efficiency'?", "id": "Rasio daya teradiasi terhadap daya input." },
  { "en": "Apa itu 'ohmic loss' pada antena?", "id": "Kehilangan daya akibat resistansi konduktor." },
  { "en": "Apa itu 'dielectric loss' pada antena?", "id": "Kehilangan daya pada material dielektrik." },
  { "en": "Efisiensi antena adalah 1 dikurangi?", "id": "Semua rugi-rugi (losses)." },
  { "en": "Apa itu 'loaded Q'?", "id": "Faktor Q sirkuit dengan beban." },
  { "en": "Apa itu 'unloaded Q'?", "id": "Faktor Q sirkuit tanpa beban." },
  { "en": "Apa itu 'external Q'?", "id": "Faktor Q yang berhubungan dengan coupling." },
  { "en": "Apa itu 'critical coupling'?", "id": "Coupling untuk transfer daya maksimum." },
  { "en": "Apa itu 'overcoupling'?", "id": "Coupling yang lebih kuat dari 'critical'." },
  { "en": "Apa itu 'undercoupling'?", "id": "Coupling yang lebih lemah dari 'critical'." },
  { "en": "Apa itu 'TEM mode'?", "id": "Sinonim untuk mode TEM." },
  { "en": "Apa itu 'TE mode'?", "id": "Sinonim untuk mode TE." },
  { "en": "Apa itu 'TM mode'?", "id": "Sinonim untuk mode TM." },
  { "en": "Apa itu 'dominant mode'?", "id": "Mode dengan frekuensi cut-off terendah." },
  { "en": "Apa itu 'evanescent mode'?", "id": "Mode di bawah frekuensi cut-off." },
  { "en": "Sifat 'evanescent mode'?", "id": "Meluruh secara eksponensial, tidak merambat." },
  { "en": "Apa itu 'characteristic impedance'?", "id": "Sinonim untuk impedansi karakteristik." },
  { "en": "Apa itu 'propagation constant'?", "id": "Konstanta propagasi gelombang." },
  { "en": "Bagian real 'propagation constant'?", "id": "Konstanta atenuasi (alpha)." },
  { "en": "Bagian imajiner 'propagation constant'?", "id": "Konstanta fasa (beta)." },
  { "en": "Apa itu 'phase velocity'?", "id": "Kecepatan fasa gelombang." },
  { "en": "Rumus 'phase velocity'?", "id": "Omega dibagi beta." },
  { "en": "Apa itu 'group velocity'?", "id": "Kecepatan rambat grup gelombang/pulsa." },
  { "en": "Apa itu 'dispersion'?", "id": "Fenomena di mana 'phase velocity' bergantung frekuensi." },
  { "en": "Apa itu 'normal dispersion'?", "id": "Kecepatan turun dengan kenaikan frekuensi." },
  { "en": "Apa itu 'anomalous dispersion'?", "id": "Kecepatan naik dengan kenaikan frekuensi." },
  { "en": "Penyebab 'multipath' di area urban?", "id": "Pantulan dari gedung-gedung." },
  { "en": "Penyebab 'fading' di komunikasi seluler?", "id": "Interferensi multipath destruktif." },
  { "en": "Tujuan utama 'diversity'?", "id": "Mengurangi efek 'fading'." },
  { "en": "Jenis 'diversity' yang paling umum?", "id": "Space diversity (menggunakan beberapa antena)." },
  { "en": "Apa itu 'polarimetric radar'?", "id": "Radar yang menggunakan polarisasi berbeda." },
  { "en": "Aplikasi 'polarimetric radar'?", "id": "Klasifikasi target, meteorologi." },
  { "en": "Apa itu 'bistatic radar'?", "id": "Radar dengan pemancar dan penerima terpisah." },
  { "en": "Apa itu 'monostatic radar'?", "id": "Radar dengan pemancar dan penerima di lokasi sama." },
  { "en": "Apa itu 'passive radar'?", "id": "Radar yang tidak memiliki pemancar sendiri." },
  { "en": "Sumber sinyal 'passive radar'?", "id": "Siaran TV, radio FM, sinyal seluler." },
  { "en": "Apa itu 'noise radar'?", "id": "Radar yang menggunakan sinyal acak." },
  { "en": "Apa itu 'ground-penetrating radar' (GPR)?", "id": "Radar untuk melihat objek di bawah tanah." },
  { "en": "Singkatan GPR (Ground-Penetrating Radar)?", "id": "Ground-Penetrating Radar." },
  { "en": "Aplikasi GPR (Ground-Penetrating Radar)?", "id": "Arkeologi, deteksi utilitas." },
  { "en": "Apa itu 'magnetron'?", "id": "Sumber gelombang mikro daya tinggi." },
  { "en": "Apa itu 'klystron'?", "id": "Tabung penguat gelombang mikro." },
  { "en": "Apa itu 'traveling-wave tube'?", "id": "Tabung penguat broadband." },
  { "en": "Apa itu 'solid-state amplifier'?", "id": "Penguat yang menggunakan semikonduktor." },
  { "en": "Apa itu 'low-noise block downconverter' (LNB)?", "id": "Penerima pada antena parabola satelit." },
  { "en": "Singkatan LNB (Low-Noise Block Downconverter)?", "id": "Low-Noise Block Downconverter." },
  { "en": "Fungsi LNB (Low-Noise Block Downconverter)?", "id": "Menguatkan dan menurunkan frekuensi sinyal." },
  { "en": "Apa itu 'feedhorn'?", "id": "Sinonim untuk 'feed horn'." },
  { "en": "Apa itu 'satellite dish'?", "id": "Sinonim untuk antena parabola." },
  { "en": "Apa itu 'geosynchronous orbit'?", "id": "Orbit dengan periode 24 jam." },
  { "en": "Perbedaan 'geosynchronous' dan 'geostationary'?", "id": "Geostasioner memiliki inklinasi nol." },
  { "en": "Apa itu 'polar orbit'?", "id": "Orbit yang melewati kutub bumi." },
  { "en": "Satelit cuaca sering menggunakan orbit?", "id": "Polar orbit." },
  { "en": "Apa itu 'sun-synchronous orbit'?", "id": "Orbit yang melewati ekuator di waktu sama." },
  { "en": "Apa itu 'orbital slot'?", "id": "Posisi spesifik di orbit geostasioner." },
  { "en": "Siapa yang mengatur 'orbital slot'?", "id": "ITU (International Telecommunication Union)." },
  { "en": "Apa itu 'station keeping'?", "id": "Proses menjaga satelit di posisinya." },
  { "en": "Apa itu 'satellite beacon'?", "id": "Sinyal penanda dari satelit." },
  { "en": "Apa itu 'earth station'?", "id": "Stasiun bumi untuk komunikasi satelit." },
  { "en": "Apa itu 'VSAT (Very Small Aperture Terminal)'?", "id": "Terminal satelit berukuran kecil." },
  { "en": "Singkatan VSAT (Very Small Aperture Terminal)?", "id": "Very Small Aperture Terminal." },
  { "en": "Topologi jaringan VSAT (Very Small Aperture Terminal)?", "id": "Bintang (star)." },
  { "en": "Apa itu 'hub' pada jaringan VSAT?", "id": "Stasiun bumi sentral yang besar." },
  { "en": "Apa itu 'propagation delay' satelit GEO?", "id": "Sangat besar (sekitar 250 milidetik)." },
  { "en": "Apa itu 'rain fade'?", "id": "Pelemahan sinyal akibat hujan." },
  { "en": "Frekuensi yang paling terpengaruh 'rain fade'?", "id": "Pita Ku dan Ka." },
  { "en": "Apa itu 'polarization rotator'?", "id": "Komponen untuk memutar polarisasi." },
  { "en": "Apa itu 'waveguide circulator'?", "id": "Sirkulator yang diimplementasikan di waveguide." },
  { "en": "Apa itu 'waveguide isolator'?", "id": "Isolator yang diimplementasikan di waveguide." },
  { "en": "Apa itu 'magic tee'?", "id": "Jenis 'hybrid coupler' pada waveguide." },
  { "en": "Apa itu 'rat-race coupler'?", "id": "Jenis 'hybrid coupler' lain." },
  { "en": "Apa itu 'Wilkinson power divider'?", "id": "Pembagi daya pada 'microstrip'." },
  { "en": "Apa itu 'lumped element'?", "id": "Komponen (R,L,C) yang ukurannya kecil." },
  { "en": "Apa itu 'distributed element'?", "id": "Sirkuit yang ukurannya sebanding panjang gelombang." },
  { "en": "Saluran transmisi adalah contoh?", "id": "'Distributed element'." },
  { "en": "Apa itu 'antenna array factor'?", "id": "Sinonim untuk 'array factor'." },
  { "en": "Apa itu 'antenna element pattern'?", "id": "Sinonim untuk 'element factor'." },
  { "en": "Pola total array adalah perkalian dari?", "id": "Element pattern dan array factor." },
  { "en": "Apa itu 'uniform linear array' (ULA)?", "id": "Array linear dengan jarak dan amplitudo sama." },
  { "en": "Singkatan ULA (Uniform Linear Array)?", "id": "Uniform Linear Array." },
  { "en": "Apa itu 'beamforming network' (BFN)?", "id": "Jaringan untuk membentuk beam." },
  { "en": "Singkatan BFN (Beamforming Network)?", "id": "Beamforming Network." },
  { "en": "Contoh 'beamforming network'?", "id": "Butler matrix, Blass matrix." },
  { "en": "Apa itu 'end effect' pada dipol?", "id": "Membuat panjang elektrik sedikit berbeda." },
  { "en": "Panjang fisik dipol λ/2 sebenarnya?", "id": "Sedikit lebih pendek dari λ/2." },
  { "en": "Apa itu 'capacitive hat'?", "id": "Bentuk 'top-loading' pada antena." },
  { "en": "Apa itu 'antenna ground'?", "id": "Sinonim untuk 'grounding' antena." },
  { "en": "Apa itu 'RF ground'?", "id": "Ground yang efektif pada frekuensi radio." },
  { "en": "Apa itu 'chassis ground'?", "id": "Ground yang terhubung ke sasis." },
  { "en": "Apa itu 'earth ground'?", "id": "Koneksi fisik ke bumi." },
  { "en": "Apa itu 'lightning protection'?", "id": "Proteksi dari sambaran petir." },
  { "en": "Apa itu 'static discharge'?", "id": "Pelepasan muatan listrik statis." },
  { "en": "Apa itu 'antenna mast'?", "id": "Tiang penyangga antena." },
  { "en": "Apa itu 'antenna feed network'?", "id": "Jaringan pencatu antena array." },
  { "en": "Apa itu 'phase center'?", "id": "Titik efektif sumber fasa antena." },
  { "en": "Phase center penting untuk antena?", "id": "GPS dan 'feed horn'." },
  { "en": "Apa itu 'radiation center'?", "id": "Titik efektif sumber radiasi." },
  { "en": "Perbedaan 'phase center' dan 'radiation center'?", "id": "Fasa vs. amplitudo." },
  { "en": "Apa itu 'antenna pointing'?", "id": "Proses mengarahkan antena ke target." },
  { "en": "Apa itu 'antenna tracking'?", "id": "Proses mengikuti target yang bergerak." },
  { "en": "Apa itu 'conical scan'?", "id": "Teknik 'tracking' radar." },
  { "en": "Apa itu 'monopulse'?", "id": "Teknik 'tracking' radar presisi." },
  { "en": "Apa itu 'null' pada pola radiasi?", "id": "Arah dengan radiasi nol (minimum)." },
  { "en": "Tujuan 'null steering'?", "id": "Mengarahkan 'null' untuk menolak interferensi." },
  { "en": "Apa itu 'beam shaping'?", "id": "Membentuk pola 'beam' sesuai keinginan." },
  { "en": "Contoh 'beam shaping'?", "id": "Cosecant-squared beam." },
  { "en": "Aplikasi 'cosecant-squared beam'?", "id": "Radar pengawas darat." },
  { "en": "Apa itu 'Hertzian dipole'?", "id": "Dipol sangat pendek teoretis." },
  { "en": "Nama lain 'Hertzian dipole'?", "id": "Infinitesimal dipole." },
  { "en": "Apa itu 'small loop antenna'?", "id": "Antena loop yang ukurannya kecil." },
  { "en": "Efisiensi 'small loop antenna'?", "id": "Sangat rendah." },
  { "en": "Apa itu 'magnetic loop antenna'?", "id": "Loop kecil yang sensitif medan magnet." },
  { "en": "Apa itu 'polarization loss factor' (PLF)?", "id": "Faktor rugi akibat 'polarization mismatch'." },
  { "en": "Singkatan PLF (Polarization Loss Factor)?", "id": "Polarization Loss Factor." },
  { "en": "Apa itu 'vector effective height'?", "id": "Parameter yang menghubungkan medan dan tegangan." },
  { "en": "Apa itu 'Pockels effect'?", "id": "Efek elektro-optik linear." },
  { "en": "Apa itu 'Kerr effect'?", "id": "Efek elektro-optik kuadratik." },
  { "en": "Apa itu 'Faraday effect'?", "id": "Rotasi polarisasi akibat medan magnet." },
  { "en": "Apa itu 'radio wave'?", "id": "Gelombang elektromagnetik di pita radio." },
  { "en": "Apa itu 'microwave'?", "id": "Gelombang radio frekuensi sangat tinggi." },
  { "en": "Apa itu 'millimeter wave' (mmWave)?", "id": "Gelombang di pita EHF." },
  { "en": "Singkatan mmWave (millimeter wave)?", "id": "millimeter wave." },
  { "en": "Aplikasi mmWave (millimeter wave)?", "id": "5G, radar mobil." },
  { "en": "Apa itu 'terahertz' (THz) radiation?", "id": "Radiasi di antara microwave dan inframerah." },
  { "en": "Nama lain radiasi terahertz?", "id": "T-rays." },
  { "en": "Apa itu 'infrared' (IR)?", "id": "Radiasi elektromagnetik di bawah cahaya merah." },
  { "en": "Singkatan IR (Infrared)?", "id": "Infrared." },
  { "en": "Apa itu 'ultraviolet' (UV)?", "id": "Radiasi di atas cahaya ungu." },
  { "en": "Singkatan UV (Ultraviolet)?", "id": "Ultraviolet." },
  { "en": "Apa itu 'X-ray'?", "id": "Radiasi EM energi sangat tinggi." },
  { "en": "Apa itu 'gamma ray'?", "id": "Radiasi EM energi paling tinggi." },
  { "en": "Apa itu 'ionizing radiation'?", "id": "Radiasi yang bisa mengionisasi atom." },
  { "en": "Contoh 'ionizing radiation'?", "id": "UV, Sinar-X, Sinar Gamma." },
  { "en": "Apa itu 'non-ionizing radiation'?", "id": "Radiasi yang tidak bisa mengionisasi atom." },
  { "en": "Contoh 'non-ionizing radiation'?", "id": "Gelombang radio, cahaya tampak." },
  { "en": "Apa itu 'blackbody radiation'?", "id": "Radiasi termal dari benda hitam." },
  { "en": "Spektrum 'blackbody radiation' bergantung pada?", "id": "Hanya pada temperaturnya." },
  { "en": "Hukum yang menjelaskan 'blackbody radiation'?", "id": "Hukum Planck." },
  { "en": "Apa itu 'Wien's displacement law'?", "id": "Hubungan puncak spektrum dan temperatur." },
  { "en": "Apa itu 'Stefan-Boltzmann law'?", "id": "Hubungan total daya radiasi dan temperatur." },
  { "en": "Apa itu 'albedo'?", "id": "Ukuran daya refleksi sebuah permukaan." },
  { "en": "Albedo tinggi berarti permukaan?", "id": "Sangat reflektif." },
  { "en": "Contoh permukaan albedo tinggi?", "id": "Salju segar." },
  { "en": "Apa itu 'emissivity'?", "id": "Ukuran kemampuan benda memancarkan radiasi." },
  { "en": "Benda hitam ideal memiliki emisivitas?", "id": "Satu." },
  { "en": "Benda reflektif sempurna memiliki emisivitas?", "id": "Nol." },
  { "en": "Apa itu 'Kirchhoff's law of thermal radiation'?", "id": "Emisivitas sama dengan absorptivitas." },
  { "en": "Apa itu 'radiometry'?", "id": "Ilmu pengukuran radiasi elektromagnetik." },
  { "en": "Apa itu 'photometry'?", "id": "Ilmu pengukuran cahaya yang terlihat." },
  { "en": "Satuan fluks radian?", "id": "Watt." },
  { "en": "Satuan fluks luminus?", "id": "Lumen." },
  { "en": "Apa itu 'luminous efficacy'?", "id": "Rasio lumen per Watt." },
  { "en": "Apa itu 'candela'?", "id": "Satuan dasar SI untuk intensitas luminus." },
  { "en": "Apa itu 'lux'?", "id": "Satuan untuk iluminansi (lumen/m²)." },
  { "en": "Apa itu 'luminance'?", "id": "Ukuran kecerahan permukaan." },
  { "en": "Satuan 'luminance'?", "id": "Candela per meter persegi (cd/m²)." },
  { "en": "Apa itu 'radiance'?", "id": "Ukuran radiometrik yang setara dengan 'luminance'." },
  { "en": "Apa itu 'irradiance'?", "id": "Ukuran radiometrik yang setara dengan 'illuminance'." },
  { "en": "Apa itu 'Brewster window'?", "id": "Jendela optik yang dipasang pada sudut Brewster." },
  { "en": "Fungsi 'Brewster window'?", "id": "Melewatkan satu polarisasi tanpa refleksi." },
  { "en": "Apa itu 'scattering matrix'?", "id": "Sinonim untuk S-parameters." },
  { "en": "Apa itu 'transmission matrix' (ABCD matrix)?", "id": "Representasi lain dari jaringan dua port." },
  { "en": "Singkatan ABCD (Transmission Matrix Parameters)?", "id": "Transmission Matrix Parameters." },
  { "en": "Apa itu 'gain-transfer method'?", "id": "Sinonim untuk 'gain transfer method'." },
  { "en": "Apa itu 'three-antenna method'?", "id": "Metode pengukuran gain absolut." },
  { "en": "Apa itu 'gain compression'?", "id": "Penurunan gain pada daya input tinggi." },
  { "en": "Titik 1dB kompresi (P1dB) adalah?", "id": "Daya input saat gain turun 1 dB." },
  { "en": "Apa itu 'dynamic range'?", "id": "Rentang antara sinyal terlemah dan terkuat." },
  { "en": "Apa itu 'spurious-free dynamic range'?", "id": "Rentang dinamis bebas dari sinyal palsu." },
  { "en": "Apa itu 'intermodulation products'?", "id": "Produk distorsi non-linear." },
  { "en": "Contoh 'intermodulation products'?", "id": "IMD3, IMD5." },
  { "en": "Apa itu 'noise floor'?", "id": "Level noise dasar dari sistem." },
  { "en": "SNR (Signal-to-Noise Ratio) didefinisikan sebagai?", "id": "Rasio daya sinyal terhadap daya noise." },
  { "en": "Apa itu 'carrier-to-noise ratio' (C/N)?", "id": "Rasio daya carrier terhadap daya noise." },
  { "en": "Singkatan C/N (Carrier-to-Noise Ratio)?", "id": "Carrier-to-Noise Ratio." },
  { "en": "Apa itu 'noise figure'?", "id": "Sinonim untuk 'noise figure'." },
  { "en": "Apa itu 'noise temperature'?", "id": "Sinonim untuk 'noise temperature'." },
  { "en": "Hubungan antara 'noise figure' (NF) dan 'noise temperature' (Te)?", "id": "NF = 1 + Te/T0." },
  { "en": "Nilai T0 (temperatur referensi)?", "id": "290 Kelvin." },
  { "en": "Apa itu 'Friis formula'?", "id": "Formula untuk 'noise figure' kaskade." },
  { "en": "Noise figure kaskade ditentukan oleh?", "id": "Stage pertama." },
  { "en": "Apa itu 'phase array'?", "id": "Sinonim untuk 'phased array'." },
  { "en": "Apa itu 'beam forming'?", "id": "Sinonim untuk 'beamforming'." },
  { "en": "Apa itu 'beam steering'?", "id": "Sinonim untuk 'beam steering'." },
  { "en": "Apa itu 'null steering'?", "id": "Sinonim untuk 'null steering'." },
  { "en": "Apa itu 'antenna temperature'?", "id": "Sinonim untuk 'antenna temperature'." },
  { "en": "Apa itu 'system temperature'?", "id": "Sinonim untuk 'system noise temperature'." },
  { "en": "Hubungan 'gain' dan 'effective aperture'?", "id": "Berbanding lurus secara langsung." },
  { "en": "Apa itu 'duality principle' antena?", "id": "Hubungan komplementer antara antena slot dan dipol." },
  { "en": "Software populer untuk simulasi antena?", "id": "CST, HFSS, FEKO." },
  { "en": "Apa itu 'genetic algorithm' dalam desain?", "id": "Algoritma optimisasi untuk menemukan desain." },
  { "en": "Siapa yang pertama kali membuktikan gelombang radio?", "id": "Heinrich Hertz." },
  { "en": "Siapa yang mengembangkan sistem radio praktis?", "id": "Guglielmo Marconi." },
  { "en": "Apa itu 'Hertz' (Hz)?", "id": "Satuan frekuensi (siklus per detik)." },
  { "en": "Apa itu 'dummy load'?", "id": "Beban non-radiasi untuk pengetesan." },
  { "en": "Apa itu 'antenna feed'?", "id": "Struktur yang menyalurkan daya ke elemen." },
  { "en": "Apa itu 'polarization mismatch'?", "id": "Ketidakcocokan polarisasi." },
  { "en": "Apa itu 'radiation hazard'?", "id": "Bahaya paparan radiasi RF." },
  { "en": "Medan dekat antena menyimpan energi?", "id": "Energi reaktif." },
  { "en": "Medan jauh antena membawa energi?", "id": "Energi teradiasi." },
  { "en": "Apa itu 'wave impedance'?", "id": "Rasio E-field terhadap H-field." },
  { "en": "Mode propagasi dalam kabel koaksial?", "id": "Mode TEM." },
  { "en": "Mode propagasi dalam waveguide berongga?", "id": "Mode TE atau TM." },
  { "en": "Refleksi total terjadi jika sudut datang?", "id": "Lebih besar dari sudut kritis." },
  { "en": "Apa itu 'bremsstrahlung' radiation?", "id": "Radiasi akibat perlambatan partikel bermuatan." },
  { "en": "Apa itu 'synchrotron radiation'?", "id": "Radiasi dari partikel bermuatan dipercepat." },
  { "en": "Apa itu 'Cherenkov radiation'?", "id": "Radiasi saat partikel melebihi kecepatan cahaya." },
  { "en": "Apa itu 'near-field scanner'?", "id": "Mengukur medan dekat untuk menghitung medan jauh." },
  { "en": "Keuntungan 'near-field scanning'?", "id": "Tidak butuh 'far-field range' yang jauh." },
  { "en": "Apa itu 'compact antenna test range' (CATR)?", "id": "Ruang tes yang mensimulasikan 'far-field'." },
  { "en": "Singkatan CATR (Compact Antenna Test Range)?", "id": "Compact Antenna Test Range." },
  { "en": "Apa itu 'quiet zone'?", "id": "Area dengan gelombang planar di CATR." },
  { "en": "Apa itu 'tapered anechoic chamber'?", "id": "Chamber untuk frekuensi rendah." },
  { "en": "Apa itu 'mode-stirred chamber'?", "id": "Sinonim untuk 'reverberation chamber'." },
  { "en": "Apa itu 'antenna positioner'?", "id": "Mekanisme untuk memutar antena saat tes." },
  { "en": "Dua sumbu pada 'antenna positioner'?", "id": "Azimuth dan elevasi." },
  { "en": "Apa itu 'gain standard antenna'?", "id": "Antena dengan gain yang diketahui." },
  { "en": "Contoh 'gain standard antenna'?", "id": "Antena horn standar." },
  { "en": "Apa itu 'body-worn antenna'?", "id": "Sinonim untuk 'wearable antenna'." },
  { "en": "Apa itu 'implantable antenna'?", "id": "Antena yang ditanam di dalam tubuh." },
  { "en": "Aplikasi 'implantable antenna'?", "id": "Peralatan medis, monitoring." },
  { "en": "Apa itu 'radio propagation model'?", "id": "Model matematis untuk memprediksi propagasi." },
  { "en": "Apa itu 'empirical model'?", "id": "Model berdasarkan data pengukuran." },
  { "en": "Contoh 'empirical model'?", "id": "Okumura-Hata." },
  { "en": "Apa itu 'deterministic model'?", "id": "Model berdasarkan prinsip fisika." },
  { "en": "Contoh 'deterministic model'?", "id": "Ray tracing." },
  { "en": "Apa itu 'stochastic model'?", "id": "Model berdasarkan statistik." },
  { "en": "Contoh 'stochastic model'?", "id": "Model fading Rayleigh." },
  { "en": "Apa itu 'site-specific model'?", "id": "Model propagasi untuk lokasi spesifik." },
  { "en": "Apa itu 'link margin'?", "id": "Sinonim untuk 'fade margin'." },
  { "en": "Apa itu 'tropospheric refraction'?", "id": "Refraksi yang terjadi di troposfer." },
  { "en": "Apa itu 'ionospheric refraction'?", "id": "Refraksi yang terjadi di ionosfer." },
  { "en": "Ionosfer memantulkan gelombang?", "id": "HF (High Frequency)." },
  { "en": "Ionosfer menembuskan gelombang?", "id": "VHF (Very High Frequency) dan di atasnya." },
  { "en": "Apa itu 'sporadic E'?", "id": "Lapisan E ionosfer yang tak terduga." },
  { "en": "Efek 'sporadic E'?", "id": "Memungkinkan propagasi VHF jarak jauh." },
  { "en": "Apa itu 'transequatorial propagation'?", "id": "Propagasi yang melintasi ekuator." },
  { "en": "Apa itu 'gray-line propagation'?", "id": "Propagasi di sepanjang terminator." },
  { "en": "Apa itu 'terminator'?", "id": "Garis antara siang dan malam." },
  { "en": "Apa itu 'wave tilt'?", "id": "Kemiringan medan listrik pada 'ground wave'." },
  { "en": "Apa itu 'polar mesospheric summer echoes' (PMSE)?", "id": "Gema radar dari mesosfer." },
  { "en": "Singkatan PMSE (Polar Mesospheric Summer Echoes)?", "id": "Polar Mesospheric Summer Echoes." },
  { "en": "Apa itu 'whistler'?", "id": "Sinyal radio frekuensi sangat rendah." },
  { "en": "Sumber 'whistler'?", "id": "Petir." },
  { "en": "Apa itu 'sferics'?", "id": "Gangguan radio akibat badai petir." },
  { "en": "Apa itu 'auroral backscatter'?", "id": "Hamburan-balik sinyal radio oleh aurora." },
  { "en": "Apa itu 'meteor scatter'?", "id": "Komunikasi menggunakan jejak ionisasi meteor." },
  { "en": "Apa itu 'earth-moon-earth' (EME) communication?", "id": "Komunikasi dengan memantulkan sinyal dari bulan." },
  { "en": "Singkatan EME (Earth-Moon-Earth)?", "id": "Earth-Moon-Earth." },
  { "en": "Tantangan EME (Earth-Moon-Earth)?", "id": "Path loss yang sangat besar." },
  { "en": "Apa itu 'antenna array'?", "id": "Sinonim untuk 'antenna array'." },
  { "en": "Apa itu 'binomial array'?", "id": "Array dengan amplitudo mengikuti koefisien binomial." },
  { "en": "Kelebihan 'binomial array'?", "id": "Tidak memiliki 'sidelobe'." },
  { "en": "Apa itu 'Dolph-Chebyshev array'?", "id": "Array dengan 'sidelobe level' terkontrol." },
  { "en": "Apa itu 'adaptive nulling'?", "id": "Secara adaptif mengarahkan 'null' ke interferensi." },
  { "en": "Apa itu 'space-time adaptive processing' (STAP)?", "id": "Teknik pemrosesan sinyal untuk radar." },
  { "en": "Singkatan STAP (Space-Time Adaptive Processing)?", "id": "Space-Time Adaptive Processing." },
  { "en": "Tujuan STAP (Space-Time Adaptive Processing)?", "id": "Menekan 'clutter' dan 'jamming'." },
  { "en": "Apa itu 'jamming'?", "id": "Interferensi yang disengaja." },
  { "en": "Apa itu 'spoofing'?", "id": "Mengirim sinyal palsu untuk menipu." },
  { "en": "GPS (Global Positioning System) rentan terhadap?", "id": "Jamming dan spoofing." },
  { "en": "Apa itu 'antenna factor'?", "id": "Sinonim untuk 'antenna factor'." },
  { "en": "Apa itu 'antenna gain'?", "id": "Sinonim untuk 'gain' antena." },
  { "en": "Apa itu 'antenna impedance'?", "id": "Sinonim untuk impedansi antena." },
  { "en": "Apa itu 'antenna pattern'?", "id": "Sinonim untuk pola radiasi." },
  { "en": "Apa itu 'antenna polarization'?", "id": "Sinonim untuk polarisasi antena." },
  { "en": "Apa itu 'co-polarization'?", "id": "Polarisasi yang diinginkan." },
  { "en": "Apa itu 'cross-polarization'?", "id": "Polarisasi ortogonal yang tak diinginkan." },
  { "en": "Apa itu 'electromagnetic field' (EMF)?", "id": "Medan elektromagnetik." },
  { "en": "Singkatan EMF (Electromagnetic Field)?", "id": "Electromagnetic Field." },
  { "en": "Apa itu 'electromagnetic radiation' (EMR)?", "id": "Radiasi elektromagnetik." },
  { "en": "Singkatan EMR (Electromagnetic Radiation)?", "id": "Electromagnetic Radiation." },
  { "en": "Apa itu 'electromagnetic wave'?", "id": "Gelombang elektromagnetik." },
  { "en": "Apa itu 'radio frequency' (RF)?", "id": "Frekuensi radio." },
  { "en": "Singkatan RF (Radio Frequency)?", "id": "Radio Frequency." },
  { "en": "Apa itu 'microwave frequency'?", "id": "Frekuensi gelombang mikro." },
  { "en": "Apa itu 'wireless communication'?", "id": "Komunikasi nirkabel." },
  { "en": "Apa itu 'radio communication'?", "id": "Komunikasi radio." },
  { "en": "Apa itu 'satellite communication'?", "id": "Komunikasi satelit." },
  { "en": "Apa itu 'mobile communication'?", "id": "Komunikasi seluler." },
  { "en": "Apa itu 'terrestrial communication'?", "id": "Komunikasi darat." },
  { "en": "Apa itu 'line-of-sight propagation'?", "id": "Propagasi garis pandang." },
  { "en": "Apa itu 'ground wave propagation'?", "id": "Propagasi gelombang tanah." },
  { "en": "Apa itu 'sky wave propagation'?", "id": "Propagasi gelombang langit." }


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
