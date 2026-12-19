
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Update Test</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #0f172a, #2563eb);
            padding: 20px;
        }

        .container {
            background: white;
            padding: 45px 25px;
            border-radius: 20px;
            text-align: center;
            max-width: 500px;
            width: 100%;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
        }

        h1 {
            color: #2563eb;
            font-size: 30px;
        }

        p {
            color: #475569;
            font-size: 17px;
        }

        button {
            background: #2563eb;
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background: #1e40af;
        }
    </style>
</head>

<body>

    <div class="container">

        <h1>SUCCESS!</h1>

        <h2>My Website Is Updated</h2>

        <p>Welcome to my new website.</p>

        <p>GitHub Pages Update Test 2026</p>

        <button onclick="alert('Congratulations! Your website is working!')">
            Test Website
        </button>

    </div>

</body>
</html>
