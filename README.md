<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>İyi ki Doğdun Sevgilim!</title>
    <style>
        body { background-color: #fdf5f5; color: #5a5a5a; font-family: 'Arial', sans-serif; text-align: center; margin: 0; padding: 20px; }
        .hero { padding: 40px; background: linear-gradient(135deg, #ffccd5, #fff0f5); border-radius: 20px; }
        #counter { font-size: 1.5rem; font-weight: bold; color: #d63384; margin: 20px 0; }
        .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-top: 30px; }
        .photo { width: 100%; border-radius: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
        .message-box { padding: 30px; background: white; margin: 30px auto; width: 90%; border-radius: 20px; box-shadow: 0 5px 15px rgba(0,0,0,0.05); }
    </style>
</head>
<body>

    <div class="hero">
        <h1>İyi ki Doğdun Sevgilim! 🎉</h1>
        <div id="counter">Tanışmamızın üzerinden: <span id="days">0</span> gün geçti.</div>
    </div>

    <div class="gallery">
        <img src="fotograf1.jpg" class="photo" alt="Anı">
        <img src="fotograf2.jpg" class="photo" alt="Anı">
    </div>

    <div class="message-box">
        <p>"Seninle geçen her an, hayatımın en güzel hediyesi. Yeni yaşında tüm güzellikler seni bulsun..."</p>
    </div>

    <audio autoplay loop>
        <source src="sarkimiz.mp3" type="audio/mpeg">
    </audio>

    <script>
        const tanismaTarihi = new Date(2023, 0, 1); // Burayı kendi tarihinle güncelle!
        const bugun = new Date();
        const fark = bugun - tanismaTarihi;
        document.getElementById("days").innerText = Math.floor(fark / (1000 * 60 * 60 * 24));
    </script>
</body>
</html>
