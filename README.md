<!DOCTYPE html>
<html lang="hr">
<head>
    <meta charset="UTF-8">
    <title>ALKAZ</title>
    <style>
        body {
            margin: 0;
            font-family: "Times New Roman", serif;
            background-color: black;
            color: white;
        }

        header {
            text-align: center;
            padding: 20px;
        }

        header img {
            width: 300px;
            margin-bottom: 10px;
        }

        nav {
            background: #111;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 20px;
            text-decoration: none;
            font-size: 18px;
        }

        nav a:hover {
            color: gold;
        }

        section {
            padding: 50px;
            max-width: 800px;
            margin: auto;
        }

        h2 {
            color: gold;
        }

        .ponuda-box {
            border: 1px solid gold;
            padding: 20px;
            margin: 15px 0;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #111;
            color: gray;
        }

        input, textarea, button {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            font-family: "Times New Roman";
        }

        button {
            background: gold;
            border: none;
            cursor: pointer;
        }
    </style>
</head>
<body>

<header>
    <img src="logo.png" alt="ALKAZ logo">
    <h1>ALKAZ</h1>
</header>

<nav>
    <a href="#ponuda">Ponuda</a>
    <a href="#cijene">Cijene</a>
    <a href="#kako">Kako do nas</a>
    <a href="#kontakt">Kontakti</a>
    <a href="#prijava">Prijavnica</a>
</nav>

<section id="ponuda">
    <h2>Ponuda</h2>

    <div class="ponuda-box">
        <h3>Noćno jahanje</h3>
        <p>Romantično jahanje pod zvijezdama uz stručno vodstvo.</p>
    </div>

    <div class="ponuda-box">
        <h3>Jahanje za početnike</h3>
        <p>Učenje osnova jahanja s iskusnim instruktorima.</p>
    </div>
</section>

<section id="cijene">
    <h2>Cijene</h2>
    <p>Noćno jahanje: 30€ / sat</p>
    <p>Početničko jahanje: 20€ / sat</p>
</section>

<section id="kako">
    <h2>Kako do nas</h2>
    <p>Nalazimo se 10km od centra grada. Besplatan parking.</p>
</section>

<section id="kontakt">
    <h2>Kontakti</h2>
    <p>Telefon: +385 99 123 4567</p>
    <p>Email: info@alkaz.hr</p>
</section>

<section id="prijava">
    <h2>Prijavnica</h2>
    <form>
        <input type="text" placeholder="Ime i prezime" required>
        <input type="email" placeholder="Email" required>
        <input type="text" placeholder="Odaberi uslugu">
        <textarea placeholder="Poruka"></textarea>
        <button type="submit">Pošalji</button>
    </form>
</section>

<footer>
    © 2026 ALKAZ - Sva prava pridržana
</footer>

</body>
</html>
