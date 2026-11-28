
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>18th Birthday | Ningrum Ayu Lestari</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Great+Vibes&family=Playfair+Display:wght@500;600;700&display=swap" rel="stylesheet">

<style>
:root {
    --pink: #f49ac2;
    --pink-light: #ffe5f1;
    --blue: #9fc5ff;
    --purple: #c5a8ff;
    --dark: #594a6b;
    --white: #ffffff;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'DM Sans', sans-serif;
    color: var(--dark);
    background:
        linear-gradient(135deg, #fff0f7 0%, #eaf4ff 45%, #f4eaff 100%);
    overflow-x: hidden;
}

body.locked {
    overflow: hidden;
}

a {
    text-decoration: none;
    color: inherit;
}

button {
    font-family: inherit;
    cursor: pointer;
}

/* BACKGROUND DECOR */

.background {
    position: fixed;
    inset: 0;
    pointer-events: none;
    overflow: hidden;
    z-index: -1;
}

.blob {
    position: absolute;
    width: 350px;
    height: 350px;
    border-radius: 50%;
    filter: blur(90px);
    opacity: .5;
}

.blob.one {
    background: #ffb8dc;
    top: -100px;
    left: -100px;
}

.blob.two {
    background: #a8d2ff;
    right: -100px;
    top: 35%;
}

.blob.three {
    background: #d7b8ff;
    bottom: -100px;
    left: 20%;
}

/* OPENING SCREEN */

.opening {
    position: fixed;
    inset: 0;
    z-index: 999;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 25px;
    background: linear-gradient(135deg, #ffe3f0, #dceeff, #f1e3ff);
    transition: .9s ease;
}

.opening.hide {
    opacity: 0;
    visibility: hidden;
    transform: scale(1.1);
}

.opening-card {
    max-width: 500px;
    width: 100%;
    padding: 45px 25px;
    background: #ffffff96;
    border: 1px solid white;
    backdrop-filter: blur(20px);
    border-radius: 35px;
    box-shadow: 0 25px 70px #c4a5d633;
}

.opening-icon {
    font-size: 65px;
    animation: floating 3s infinite;
}

.opening-card h1 {
    font-family: 'Great Vibes', cursive;
    font-size: 65px;
    color: #df83b2;
    margin: 15px 0;
}

.opening-card p {
    color: #887995;
    line-height: 1.8;
    margin-bottom: 25px;
}

.gradient-btn {
    border: none;
    color: white;
    font-weight: 700;
    padding: 15px 28px;
    border-radius: 50px;
    background: linear-gradient(100deg, #ee8cba, #8bb7f7);
    box-shadow: 0 8px 25px #dba4d644;
    transition: .3s;
}

.gradient-btn:hover {
    transform: translateY(-4px);
    box-shadow: 0 15px 30px #dba4d666;
}

/* NAVBAR */

.navbar {
    position: fixed;
    top: 18px;
    left: 50%;
    transform: translateX(-50%);
    width: min(92%, 1000px);
    z-index: 50;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 22px;
    background: #ffffff9c;
    border: 1px solid white;
    backdrop-filter: blur(18px);
    border-radius: 50px;
    box-shadow: 0 10px 30px #c6a6d422;
}

.logo {
    font-weight: 700;
    color: #d97fac;
    letter-spacing: 1px;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 22px;
    font-size: 13px;
    font-weight: 600;
    color: #756684;
}

.nav-links a:hover {
    color: #df82b4;
}

.music-button {
    border: 1px solid #f0cce0;
    background: #fff3fa;
    color: #d77eaa;
    border-radius: 50px;
    padding: 9px 14px;
    font-size: 13px;
}

/* HERO */

.hero {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 120px 20px 60px;
}

.hero-content {
    max-width: 900px;
    animation: fadeUp 1.2s ease;
}

.badge {
    display: inline-block;
    padding: 10px 18px;
    border: 1px solid white;
    background: #ffffff8e;
    border-radius: 50px;
    font-size: 12px;
    color: #cc77a5;
    letter-spacing: 2px;
    margin-bottom: 30px;
}

.hero h1 {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(65px, 12vw, 125px);
    line-height: 1.1;
    background: linear-gradient(90deg, #e77eb3, #92baf7, #b796ef);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.hero h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(19px, 4vw, 35px);
    color: #706084;
    margin-top: 10px;
}

.big-number {
    font-family: 'Playfair Display', serif;
    font-size: clamp(100px, 20vw, 210px);
    line-height: .95;
    background: linear-gradient(180deg, #f5a1c8, #94bdf8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    filter: drop-shadow(0 10px 10px #d9b0dc44);
}

.hero-text {
    max-width: 550px;
    margin: 25px auto;
    color: #887b97;
    line-height: 1.9;
}

.hero-buttons {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 30px;
}

.secondary-btn {
    border: 1px solid white;
    background: #ffffffa3;
    color: #8c7a9e;
    padding: 14px 25px;
    border-radius: 50px;
    font-weight: 600;
}

/* SECTIONS */

section.content-section {
    padding: 100px 20px;
}

.container {
    max-width: 1050px;
    margin: auto;
}

.section-heading {
    text-align: center;
    margin-bottom: 50px;
}

.section-heading .small {
    color: #d77eaa;
    letter-spacing: 3px;
    font-size: 12px;
    font-weight: 700;
}

.section-heading h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(35px, 5vw, 55px);
    color: #77618c;
    margin: 15px 0;
}

.section-heading p {
    color: #9386a1;
    line-height: 1.8;
}

/* BIRTHDAY LETTER */

.letter {
    max-width: 750px;
    margin: auto;
    background: #ffffff9e;
    border: 1px solid white;
    backdrop-filter: blur(15px);
    border-radius: 35px;
    padding: 50px;
    box-shadow: 0 20px 60px #c6a6d422;
    text-align: center;
    line-height: 2;
}

.letter-icon {
    font-size: 40px;
    margin-bottom: 20px;
}

.letter h3 {
    font-family: 'Great Vibes', cursive;
    font-size: 45px;
    color: #dc84b2;
    margin-bottom: 20px;
}

.letter p {
    color: #786b8a;
    margin: 15px 0;
}

.signature {
    font-family: 'Great Vibes', cursive;
    color: #df86b5;
    font-size: 35px;
    margin-top: 25px;
}

/* 18 WISH CARDS */

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.wish-card {
    padding: 28px;
    background: #ffffff91;
    border: 1px solid white;
    border-radius: 25px;
    transition: .3s;
}

.wish-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 15px 35px #c5a6dc33;
}

.wish-card .emoji {
    font-size: 35px;
}

.wish-card h3 {
    color: #d47da8;
    margin: 15px 0;
}

.wish-card p {
    color: #887a98;
    line-height: 1.8;
    font-size: 14px;
}

/* MESSAGE FORM */

.message-box {
    max-width: 750px;
    margin: auto;
    padding: 35px;
    border-radius: 35px;
    background: #ffffffa8;
    backdrop-filter: blur(15px);
    border: 1px solid white;
    box-shadow: 0 20px 50px #c5a6dc22;
}

.message-box input,
.message-box textarea {
    display: block;
    width: 100%;
    padding: 16px;
    margin: 14px 0;
    border-radius: 17px;
    border: 1px solid #efd9ec;
    background: #fffafd;
    font-family: inherit;
    font-size: 15px;
    outline: none;
    color: #665777;
}

.message-box input:focus,
.message-box textarea:focus {
    border-color: #dc91be;
    box-shadow: 0 0 0 4px #fce4f1;
}

.message-box textarea {
    min-height: 140px;
    resize: vertical;
}

.message-box button {
    width: 100%;
}

.status {
    text-align: center;
    color: #d17ba9;
    margin-top: 15px;
}

/* MUSIC */

.music-card {
    max-width: 650px;
    margin: auto;
    text-align: center;
    padding: 40px 25px;
    background: #ffffffa8;
    border: 1px solid white;
    border-radius: 30px;
}

.disc {
    width: 130px;
    height: 130px;
    border-radius: 50%;
    margin: 0 auto 25px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 40px;
    background: conic-gradient(#f2a4c9, #a5c8ff, #c8a7f4, #f2a4c9);
    box-shadow: 0 10px 30px #c5a6dc55;
}

.disc.playing {
    animation: spin 5s linear infinite;
}

.music-card h3 {
    color: #d47ca9;
    margin-bottom: 10px;
}

.music-card p {
    color: #9385a0;
    margin-bottom: 20px;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 50px 20px;
    color: #92819f;
}

footer .heart {
    color: #ed8ebc;
}

/* FLOATING HEARTS */

.float-heart {
    position: fixed;
    bottom: -30px;
    z-index: 2;
    pointer-events: none;
    animation: floatUp 7s linear forwards;
    opacity: .65;
}

@keyframes floatUp {
    from {
        transform: translateY(0) rotate(0);
        opacity: 0;
    }
    15% {
        opacity: .7;
    }
    to {
        transform: translateY(-110vh) rotate(35deg);
        opacity: 0;
    }
}

@keyframes floating {
    50% { transform: translateY(-12px) rotate(5deg); }
}

@keyframes fadeUp {
    from {
        opacity: 0;
        transform: translateY(35px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

/* RESPONSIVE */

@media(max-width: 750px) {

    .navbar {
        padding: 12px 16px;
    }

    .nav-links {
        display: none;
    }

    .cards {
        grid-template-columns: 1fr;
    }

    .letter {
        padding: 30px 22px;
    }

    section.content-section {
        padding: 75px 18px;
    }

    .message-box {
        padding: 23px;
    }

    .opening-card h1 {
        font-size: 55px;
    }
}
.birthday-photo {
    width: 180px;
    height: 220px;
    margin: 0 auto 25px;
    padding: 7px;
    border-radius: 25px;
    background: linear-gradient(135deg, #ff8ec7, #8bbdff);
    box-shadow: 0 10px 30px rgba(180, 120, 220, 0.25);
    overflow: hidden;
}

.birthday-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 20px;
    display: block;
}
/* ANIMASI FOTO */
.birthday-photo {
    animation: photoFloat 4s ease-in-out infinite;
    transition: .4s;
}

.birthday-photo:hover {
    transform: scale(1.08) rotate(3deg);
}

@keyframes photoFloat {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-15px);
    }
}
/* ANIMASI TEKS */
.hero h1 {
    animation: glowText 3s ease-in-out infinite alternate;
}

@keyframes glowText {
    from {
        filter: drop-shadow(0 0 5px #f49ac2);
    }
    to {
        filter: drop-shadow(0 0 20px #9fc5ff);
    }
}

/* ANIMASI KARTU */
.wish-card {
    animation: cardFloat 4s ease-in-out infinite;
}

.wish-card:nth-child(even) {
    animation-delay: 1s;
}

@keyframes cardFloat {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-8px);
    }
}

/* BALON ULANG TAHUN */
.balloon {
    position: fixed;
    bottom: -180px;
    width: 55px;
    height: 70px;
    border-radius: 50% 50% 45% 45%;
    z-index: 4;
    pointer-events: none;
    animation: balloonFly linear forwards;
    box-shadow: inset -8px -8px 15px rgba(0,0,0,.08);
}

.balloon::before {
    content: "";
    position: absolute;
    width: 10px;
    height: 10px;
    background: inherit;
    bottom: -4px;
    left: 50%;
    transform: translateX(-50%) rotate(45deg);
}

.balloon::after {
    content: "";
    position: absolute;
    height: 65px;
    width: 1px;
    background: #aaa;
    top: 75px;
    left: 50%;
}

@keyframes balloonFly {
    0% {
        transform: translateY(0) rotate(-8deg);
    }
    50% {
        transform: translateY(-55vh) rotate(8deg);
    }
    100% {
        transform: translateY(-125vh) rotate(-8deg);
    }
}

</style>
</head>

<body class="locked">

<div class="background">
    <div class="blob one"></div>
    <div class="blob two"></div>
    <div class="blob three"></div>
</div>

<!-- OPENING -->

<div class="opening" id="opening">
    <div class="opening-card">
        <div class="opening-icon">🎁</div>

        <h1>For Ningrum</h1>

        <p>
            A little surprise has been made especially
            for your special day...
        </p>

        <button class="gradient-btn" onclick="openSurprise()">
            Open Your Surprise ✨
        </button>
    </div>
</div>

<!-- NAVBAR -->

<nav class="navbar">

    <div class="logo">
        ARUMM ♡ 18
    </div>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#letter">Letter</a>
        <a href="#wishes">Wishes</a>
        <a href="#messages">Messages</a>
    </div>

    <button class="music-button" onclick="toggleMusic()">
        ♫ Music
    </button>

</nav>

<!-- HERO -->

<section class="hero" id="home">

    <div class="hero-content">

        <div class="badge">
            ✦ THE MOST SPECIAL DAY ✦
        </div>

        <h1>Happy Birthday</h1>

        <h2>Ningrum Ayu Lestari</h2>

        <div class="big-number">18</div>

        <p class="hero-text">
            Delapan belas tahun penuh kisah indah. 
            Babak baru dimulai hari ini, dipenuhi 
            dengan impian, petualangan baru, kemungkinan 
            tak terbatas, dan ribuan alasan untuk tersenyum.
        </p>

        <div class="hero-buttons">
            <a href="#letter" class="gradient-btn">
                Read Your Letter 💌
            </a>

            <a href="#messages" class="secondary-btn">
                Leave a Wish ♡
            </a>
        </div>

    </div>

</section>

<!-- LETTER -->

<section class="content-section" id="letter">

    <div class="container">

        <div class="section-heading">
            <div class="small">A LETTER FOR YOU</div>
            <h2>Dear Ningrum...</h2>
            <p>beberapa kata-kata untuk ulang tahun kedelapan belasmu yang spesial.</p>
        </div>

        <div class="letter">

            <div class="letter-icon">💌</div>

            <div class="birthday-photo">
                <img src="foto2.jpeg" alt="Foto diriku">
            </div>

            <h3>Happy 18th Birthday, Me! 🎂</h3>

                <p>
                    Selamat ulang tahun untuk diriku sendiri.
                    Terima kasih sudah bertahan, tumbuh, dan melewati
                    banyak hal sampai hari ini.
                </p>

                <p>
                    Di usia 18 tahun ini, semoga aku semakin kuat,
                    berani mengejar mimpi, dan tidak lupa membahagiakan
                    diriku sendiri. Semoga hal-hal baik datang,
                    dan semoga aku selalu punya alasan untuk tersenyum.
                </p>

                <p>
                    I’m proud of myself for making it this far.
                    Here’s to a new chapter, new dreams,
                    and a happier me. ✨
                </p>
            <div class="signature">
                With love ♡
            </div>

        </div>

    </div>

</section>

<!-- WISH CARDS -->

<section class="content-section" id="wishes">

    <div class="container">

        <div class="section-heading">
            <div class="small">18 YEARS • NEW BEGINNING</div>
            <h2>18 Wishes for You ✨</h2>
            <p>
                A little collection of hopes for your new chapter.
            </p>
        </div>

        <div class="cards">

            <div class="wish-card">
                <div class="emoji">🌷</div>
                <h3>Happiness</h3>
                <p>
                    Semoga hari-harimu dipenuhi kebahagiaan
                    dan hal-hal kecil yang membuatmu tersenyum.
                </p>
            </div>

            <div class="wish-card">
                <div class="emoji">🦋</div>
                <h3>Growth</h3>
                <p>
                    Semoga kamu terus bertumbuh, belajar,
                    dan menjadi versi dirimu yang semakin kuat.
                </p>
            </div>

            <div class="wish-card">
                <div class="emoji">💫</div>
                <h3>Dreams</h3>
                <p>
                    Semoga impian yang kamu simpan
                    perlahan menjadi kenyataan.
                </p>
            </div>

            <div class="wish-card">
                <div class="emoji">💗</div>
                <h3>Love</h3>
                <p>
                    Semoga kamu dikelilingi orang-orang
                    yang tulus menghargai dan mendukungmu.
                </p>
            </div>

            <div class="wish-card">
                <div class="emoji">🌈</div>
                <h3>New Adventures</h3>
                <p>
                    Semoga babak baru ini membawa
                    pengalaman indah dan kesempatan baru.
                </p>
            </div>

            <div class="wish-card">
                <div class="emoji">☁️</div>
                <h3>Peace</h3>
                <p>
                    Semoga hatimu selalu punya tempat
                    untuk beristirahat dan merasa tenang.
                </p>
            </div>

        </div>

    </div>

</section>

<!-- MESSAGE FORM -->

<section class="content-section" id="messages">

    <div class="container">

        <div class="section-heading">
            <div class="small">MAKE HER DAY EXTRA SPECIAL</div>
            <h2>Leave a Birthday Wish 💌</h2>
            <p>
                Kirim pesan, doa, atau kata-kata manis
                untuk Ningrum di hari spesialnya.
            </p>
        </div>

        <div class="message-box">

            <form id="wishForm">

                <input
                    type="text"
                    name="nama"
                    placeholder="Nama kamu..."
                    maxlength="40"
                    required
                >

                <textarea
                    name="pesan"
                    placeholder="Tulis ucapan terbaikmu di sini..."
                    maxlength="500"
                    required
                ></textarea>

                <input
                    type="hidden"
                    name="_subject"
                    value="Birthday Wish - Ningrum 18"
                >

                <button type="submit" class="gradient-btn" id="sendBtn">
                    Send Your Wish 💗
                </button>

            </form>

            <div class="status" id="status"></div>

        </div>

    </div>

</section>

<!-- MUSIC -->

<section class="content-section">

    <div class="container">

        <div class="section-heading">
            <div class="small">A SOUNDTRACK FOR TODAY</div>
            <h2>Birthday Mood 🎧</h2>
            <p>Putar musik dan nikmati momen spesial ini.</p>
        </div>

        <div class="music-card">

            <div class="disc" id="disc">
                🎵
            </div>

            <h3>Special Birthday Playlist</h3>

            <p>
                A little melody for a beautiful day.
            </p>

            <button class="gradient-btn" onclick="toggleMusic()" id="musicBtn">
                ▶ Play Music
            </button>

            <audio id="music" loop>
                <source src="musik.mp3" type="audio/mpeg">
            </audio>

        </div>

    </div>

</section>

<footer>
    Created with <span class="heart">♥</span> for
    <br>
    <strong>Ningrum Ayu Lestari</strong>
    <br><br>
    28 November • Chapter 18 ✨
</footer>

<script>

//FUNGSI BUKA SURPRISE
function openSurprise() {

    const opening = document.getElementById("opening");

    opening.classList.add("hide");
    document.body.classList.remove("locked");

    createConfetti();
    createHeart();

    const music = document.getElementById("music");
    const btn = document.getElementById("musicBtn");
    const disc = document.getElementById("disc");

    music.src = "https://arummm100-cell.github.io/birthday-18/musik.mp3";
    music.play().then(() => {
        btn.textContent = "❚❚ Pause Music";
        disc.classList.add("playing");
    }).catch(error => {
        console.log("Musik gagal diputar:", error);
    });

}

/* CONFETTI */

function createConfetti() {

    const colors = [
        "#f49ac2",
        "#9fc5ff",
        "#c5a8ff",
        "#ffffff",
        "#ffcfdf"
    ];

    for (let i = 0; i < 100; i++) {

        const confetti = document.createElement("div");

        confetti.style.position = "fixed";
        confetti.style.top = "-20px";
        confetti.style.left = Math.random() * 100 + "vw";
        confetti.style.width = "8px";
        confetti.style.height = "12px";
        confetti.style.background =
            colors[Math.floor(Math.random() * colors.length)];

        confetti.style.borderRadius = "3px";
        confetti.style.zIndex = "1000";
        confetti.style.pointerEvents = "none";

        document.body.appendChild(confetti);

        const duration = 2500 + Math.random() * 3000;

        confetti.animate(
            [
                { transform: "translateY(0) rotate(0deg)", opacity: 1 },
                {
                    transform:
                    `translateY(110vh) rotate(${Math.random() * 900}deg)`,
                    opacity: 0
                }
            ],
            {
                duration: duration,
                easing: "ease-out"
            }
        );

        setTimeout(() => confetti.remove(), duration);
    }

}

/* FLOATING HEARTS */

function createHeart() {

    const hearts = ["💗", "💕", "🩷", "💙", "✨", "🦋"];

    setInterval(() => {

        const heart = document.createElement("div");

        heart.className = "float-heart";
        heart.innerHTML = hearts[
            Math.floor(Math.random() * hearts.length)
        ];

        heart.style.left = Math.random() * 100 + "vw";
        heart.style.fontSize = (15 + Math.random() * 25) + "px";

        document.body.appendChild(heart);

        setTimeout(() => heart.remove(), 7000);

    }, 800);

}

/* MUSIC */

function toggleMusic() {

    const music = document.getElementById("music");
    const btn = document.getElementById("musicBtn");
    const disc = document.getElementById("disc");

    if (music.paused) {

        music.play()
            .then(() => {

                btn.textContent = "❚❚ Pause Music";
                disc.classList.add("playing");

            })
            .catch(() => {

                alert("Pastikan file musik.mp3 sudah tersedia.");

            });

    } else {

        music.pause();

        btn.textContent = "▶ Play Music";
        disc.classList.remove("playing");

    }

}

// ===== BUKU TAMU ULANG TAHUN =====

const WISH_URL = "https://script.google.com/macros/s/AKfycbwTAURhPdyUV_935gesJmR1MQs-MowSPF_a5XMzF8w2VVuVj_iItapPkSOUadNqUiRG/exec";

const wishForm = document.getElementById("wishForm");
const wishStatus = document.getElementById("status");

// Buat tempat menampilkan pesan secara otomatis
const wishList = document.createElement("div");
wishList.id = "wishMessages";
wishList.style.cssText = `
    display: grid;
    gap: 15px;
    margin: 20px 0;
`;

if (wishForm) {
    wishForm.parentElement.insertBefore(wishList, wishForm);
}

// Fungsi menampilkan pesan dari Google Sheets
function loadBirthdayWishes() {
    const callbackName = "birthdayWishCallback";

    window[callbackName] = function(messages) {
        wishList.innerHTML = "";

        if (!messages || messages.length === 0) {
            wishList.textContent = "Belum ada ucapan. Jadilah yang pertama!";
            return;
        }

        messages.forEach(function(item) {
            const card = document.createElement("div");

            card.style.cssText = `
                background: rgba(255,255,255,0.75);
                border: 1px solid rgba(255,150,200,0.4);
                border-radius: 18px;
                padding: 18px;
                box-shadow: 0 5px 15px rgba(100,100,150,0.08);
                overflow-wrap: anywhere;
            `;

            const nama = document.createElement("h4");
            nama.textContent = "💌 " + (item.nama || "Anonim");
            nama.style.cssText = `
                margin: 0 0 10px;
                color: #d94f91;
            `;

            const pesan = document.createElement("p");
            pesan.textContent = item.pesan || "";
            pesan.style.cssText = `
                margin: 0;
                color: #555;
                white-space: pre-wrap;
            `;

            card.appendChild(nama);
            card.appendChild(pesan);
            wishList.appendChild(card);
        });
    };

    const oldScript = document.getElementById("wishLoader");
    if (oldScript) oldScript.remove();

    const script = document.createElement("script");
    script.id = "wishLoader";
    script.src = WISH_URL + "?callback=" + callbackName + "&t=" + Date.now();

    script.onerror = function() {
        wishList.textContent = "Ucapan belum dapat dimuat. Coba refresh halaman.";
    };

    document.body.appendChild(script);
}

// Fungsi mengirim pesan
if (wishForm) {
    wishForm.addEventListener("submit", function(event) {
        event.preventDefault();

        const namaInput =
            wishForm.querySelector('input[name="nama"]') ||
            wishForm.querySelector('input[type="text"]');

        const pesanInput = wishForm.querySelector('[name="pesan"]');

        const nama = namaInput ? namaInput.value.trim() : "Anonim";
        const pesan = pesanInput ? pesanInput.value.trim() : "";

        if (!pesan) {
            wishStatus.textContent = "Tulis ucapan terlebih dahulu ya ❤️";
            return;
        }

        wishStatus.textContent = "Mengirim ucapan... 💌";

        const sendBtn = document.getElementById("sendBtn");
        if (sendBtn) sendBtn.disabled = true;

        const data = new URLSearchParams();
        data.append("nama", nama || "Anonim");
        data.append("pesan", pesan);

        fetch(WISH_URL, {
            method: "POST",
            mode: "no-cors",
            body: data
        })
        .then(function() {
            wishStatus.textContent = "Ucapan terkirim! ❤️ Terima kasih!";
            wishForm.reset();

            setTimeout(function() {
                loadBirthdayWishes();
            }, 1500);
        })
        .catch(function() {
            wishStatus.textContent =
                "Pengiriman gagal. Coba periksa koneksi internet.";
        })
        .finally(function() {
            if (sendBtn) sendBtn.disabled = false;
        });
    });
}

// Tampilkan ucapan saat web dibuka
loadBirthdayWishes();

/* BINTANG BERKILAU */
function createStars() {
    const stars = ["✨", "⭐", "💗", "🦋", "💙"];

    setInterval(() => {
        const star = document.createElement("div");

        star.innerHTML =
            stars[Math.floor(Math.random() * stars.length)];

        star.style.position = "fixed";
        star.style.top = "-30px";
        star.style.left = Math.random() * 100 + "vw";
        star.style.fontSize = (15 + Math.random() * 20) + "px";
        star.style.pointerEvents = "none";
        star.style.zIndex = "3";

        document.body.appendChild(star);

        star.animate([
            {
                transform: "translateY(0) rotate(0deg)",
                opacity: 1
            },
            {
                transform: "translateY(110vh) rotate(360deg)",
                opacity: 0
            }
        ], {
            duration: 5000 + Math.random() * 3000,
            easing: "linear"
        });

        setTimeout(() => star.remove(), 8000);

    }, 600);
}

createStars();

/* BALON TERBANG */
function createBalloons() {

    const colors = [
        "#ff9ecb",
        "#a5caff",
        "#c5a8ff",
        "#ffffff",
        "#ffcae3",
        "#8ed8e8"
    ];

    setInterval(() => {

        const balloon = document.createElement("div");

        balloon.className = "balloon";

        balloon.style.left = Math.random() * 95 + "vw";

        balloon.style.background =
            colors[Math.floor(Math.random() * colors.length)];

        const duration = 8000 + Math.random() * 5000;

        balloon.style.animationDuration = duration + "ms";

        document.body.appendChild(balloon);

        setTimeout(() => balloon.remove(), duration);

    }, 900);
}

createBalloons();

</script>

</body>
</html>
