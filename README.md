<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tumbuhkan Dandelion Kecil</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #e0f2fe, #fef08a);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            color: #334155;
        }

        .container {
            background: rgba(255, 255, 255, 0.85);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            backdrop-filter: blur(10px);
            text-align: center;
            max-width: 450px;
            width: 100%;
        }

        h1 {
            font-size: 1.5rem;
            margin-bottom: 10px;
            color: #0369a1;
        }

        p {
            font-size: 0.9rem;
            margin-bottom: 20px;
            color: #64748b;
        }

        /* --- VISUAL DANDELION --- */
        .dandelion-box {
            position: relative;
            width: 200px;
            height: 250px;
            margin: 0 auto 20px;
        }

        /* Batang Dandelion */
        .stem {
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 4px;
            height: 130px;
            background-color: #65a30d;
            border-radius: 2px;
        }

        /* Pusat/Penyangga Dandelion Botak */
        .center {
            position: absolute;
            bottom: 125px;
            left: 50%;
            transform: translateX(-50%);
            width: 30px;
            height: 30px;
            background-color: #854d0e;
            border-radius: 50%;
            z-index: 2;
        }

        /* Wadah Kelopak */
        .petals-container {
            position: absolute;
            bottom: 140px;
            left: 100px;
            width: 0;
            height: 0;
            z-index: 3;
        }

        /* Gaya Kelopak Individu */
        .petal {
            position: absolute;
            width: 2px;
            height: 50px;
            background-color: #f8fafc;
            transform-origin: bottom center;
            animation: grow 0.5s ease-out forwards;
        }

        /* Kepala kelopak (bulu halus) */
        .petal::before {
            content: '';
            position: absolute;
            top: 0;
            left: -4px;
            width: 10px;
            height: 10px;
            background-color: #ffffff;
            border-radius: 50%;
            box-shadow: 0 0 3px rgba(0,0,0,0.1);
        }

        @keyframes grow {
            0% { transform: scale(0) rotate(var(--angle)); }
            100% { transform: scale(1) rotate(var(--angle)); }
        }

        /* --- FORM & INPUT --- */
        form {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #cbd5e1;
            border-radius: 10px;
            resize: none;
            font-family: inherit;
            font-size: 0.9rem;
            outline: none;
            transition: border-color 0.3s;
        }

        textarea:focus {
            border-color: #38bdf8;
        }

        button {
            background-color: #0284c7;
            color: white;
            border: none;
            padding: 12px;
            border-radius: 10px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s;
        }

        button:hover {
            background-color: #0369a1;
        }

        .counter {
            margin-top: 15px;
            font-size: 0.85rem;
            font-weight: bold;
            color: #047857;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Dandelion Kecil</h1>
        <p id="instruction">Dandelion ini kesepian dan botak. Kirimkan sebuah pesan atau kalimat hangat untuk menumbuhkan kelopaknya kembali...</p>
        
        <!-- Area Visual Dandelion -->
        <div class="dandelion-box">
            <div class="petals-container" id="petalsContainer"></div>
            <div class="center"></div>
            <div class="stem"></div>
        </div>

        <!-- Form Input Pesan -->
        <form id="messageForm">
            <textarea id="messageInput" rows="3" placeholder="Tulis pesanmu di sini..." required></textarea>
            <button type="submit">Kirim Pesan & Tumbuhkan Kelopak</button>
        </form>

        <div class="counter" id="counterText">Kelopak saat ini: 0</div>
    </div>

    <script>
        const form = document.getElementById('messageForm');
        const input = document.getElementById('messageInput');
        const container = document.getElementById('petalsContainer');
        const counterText = document.getElementById('counterText');

        // Mengambil data pesan yang sudah disimpan sebelumnya (jika ada)
        let messages = JSON.parse(localStorage.getItem('dandelionMessages')) || [];

        // Fungsi untuk menggambar kelopak berdasarkan jumlah pesan
        function renderPetals() {
            container.innerHTML = '';
            const totalMessages = messages.length;
            counterText.innerText = `Kelopak saat ini: ${totalMessages}`;

            messages.forEach((msg, index) => {
                const petal = document.createElement('div');
                petal.classList.add('petal');
                
                // Menghitung sudut rotasi agar kelopak menyebar membentuk lingkaran penuh (360 derajat)
                // Jika pesan masih sedikit, mereka akan menyebar secara matematis melingkar
                const angle = (index * (360 / Math.max(totalMessages, 20))) + (index * 7); 
                
                petal.style.setProperty('--angle', `${angle}deg`);
                container.appendChild(petal);
            });
        }

        // Aksi ketika user mengirim pesan
        form.addEventListener('submit', (e) => {
            e.preventDefault();
            const text = input.value.trim();
            
            if(text) {
                messages.push(text);
                localStorage.setItem('dandelionMessages', JSON.stringify(messages)); // Simpan di browser
                renderPetals();
                input.value = ''; // Kosongkan form setelah kirim
                
                // Efek alert sederhana yang manis
                alert('Terima kasih! Pesanmu berhasil menumbuhkan 1 kelopak baru. ✨');
            }
        });

        // Gambar kelopak saat halaman pertama kali dibuka
        renderPetals();
    </script>
</body>
</html>
