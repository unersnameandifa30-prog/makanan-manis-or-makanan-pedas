# makanan-manis-or-makanan-pedas
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manis vs Pedas</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            background-color: #f4f4f9;
        }

        .container {
            text-align: center;
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        #text-manis {
            font-size: 24px;
            color: #e91e63;
            font-weight: bold;
            transition: font-size 0.3s ease;
            display: block;
            margin-bottom: 20px;
        }

        .buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
        }

        button {
            padding: 10px 25px;
            font-size: 16px;
            cursor: pointer;
            border: none;
            border-radius: 8px;
            transition: transform 0.2s;
        }

        .btn-manis {
            background-color: #ff85a2;
            color: white;
        }

        .btn-pedas {
            background-color: #ff4d4d;
            color: white;
        }

        button:active {
            transform: scale(0.95);
        }
    </style>
</head>
<body>

    <div class="container">
        <div id="text-manis">Manis 🍭</div>
        
        <p>Pilih selera kamu:</p>
        
        <div class="buttons">
            <button class="btn-manis" onclick="pesanManis()">Makanan Manis</button>
            
            <button class="btn-pedas" onclick="perbesarManis()">Makanan Pedas</button>
        </div>
    </div>

    <script>
        let fontSize = 24;

        // Logika fungsi tetap sama sesuai permintaan
        function perbesarManis() {
            fontSize += 10; 
            const manis = document.getElementById('text-manis');
            manis.style.fontSize = fontSize + "px";
            
            manis.style.color = "#d32f2f"; 
            setTimeout(() => { manis.style.color = "#e91e63"; }, 200);
        }

        function pesanManis() {
            alert("Pilihan yang lembut! ✨");
        }
    </script>

</body>
</html>
