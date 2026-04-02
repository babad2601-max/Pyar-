<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For You</title>

    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: "Poppins", sans-serif;
            background: linear-gradient(135deg, #ffe6f2, #e3f3ff);
            color: #444;
        }

        .container {
            max-width: 650px;
            margin: auto;
            padding: 30px 20px;
            text-align: center;
        }

        h1 {
            font-size: 2.3rem;
            color: #ff4f8b;
            margin-bottom: 10px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 18px;
            box-shadow: 0 6px 20px rgba(0,0,0,0.1);
            margin-top: 25px;
        }

        .line {
            font-size: 1.2rem;
            margin: 15px 0;
            color: #333;
        }

        .heart {
            font-size: 45px;
            margin-top: 20px;
            animation: beat 1.5s infinite;
            color: #ff4f8b;
        }

        @keyframes beat {
            0% { transform: scale(1); }
            50% { transform: scale(1.2); }
            100% { transform: scale(1); }
        }

        .footer {
            margin-top: 35px;
            font-size: 0.9rem;
            opacity: 0.7;
        }
    </style>
</head>

<body>
    <div class="container">

        <h1>For You 💕</h1>

        <div class="card">
            <p class="line">Tumhari ek smile mere din ko beautiful bana deti hai.</p>
            <p class="line">Kabhi kabhi lagta hai Allah ne tumhe bohot pyaar se banaya hoga.</p>
            <p class="line">Tumse baat karke aisa feel hota hai jaise sab kuch theek ho jayega.</p>
            <p class="line">Agar tumhe pata hota tum mere liye kitni special ho…</p>
            <p class="line">Bas itna hi — mujhe tumhari vibes bohot pasand aati hain.</p>

            <div class="heart">❤</div>
        </div>

        <div class="footer">
            Made with care, just for you.
        </div>

    </div>
</body>
</html>
