<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Harbelife Zayıflama Takip</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
    body { font-family: Arial, sans-serif; margin:0; padding:0; background:#f5f5f5; }
    header { background:#4CAF50; color:white; padding:20px; text-align:center; }
    .container { max-width:800px; margin:20px auto; background:white; padding:20px; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.1);}
    input, button { padding:10px; margin:5px 0; width:100%; border-radius:5px; border:1px solid #ccc; }
    button { background:#4CAF50; color:white; border:none; cursor:pointer; }
    button:hover { background:#45a049; }
    canvas { max-width:100%; }
    .motivasyon { background:#e7f3e7; padding:10px; margin:10px 0; border-left:5px solid #4CAF50; border-radius:5px; }
</style>
</head>
<body>

<header>
    <h1>Harbelife Zayıflama Takip</h1>
</header>

<div class="container">
    <h2>Kullanıcı Girişi</h2>
    <input type="text" id="username" placeholder="İsminiz">
    <button onclick="login()">Giriş Yap</button>

    <div id="app" style="display:none;">
        <h2>Hoşgeldin, <span id="user"></span>!</h2>

        <h3>Kilo Girişi</h3>
        <input type="number" id="kilo" placeholder="Kilonuzu girin (kg)">
        <button onclick="addKilo()">Ekle</button>

        <h3>Hedef Kilo</h3>
        <input type="number" id="hedef" placeholder="Hedef kilonuz (kg)">
        <button onclick="setHedef()">Belirle</button>
        <p id="hedefText"></p>

        <h3>Kilo Grafiği</h3>
        <canvas id="kiloChart"></canvas>

        <div class="motivasyon" id="motivasyon">
            Motivasyon mesajları burada görünecek!
        </div>
    </div>
</div>

<script>
let user = '';
let kiloData = [];
let labels = [];
let hedefKilo = null;
let chart;

function login() {
    user = document.getElementById('username').value;
    if(user.trim() === '') { alert('Lütfen isim girin.'); return; }
    document.getElementById('user').innerText = user;
    document.getElementById('app').style.display = 'block';
}

function addKilo() {
    let kilo = parseFloat(document.getElementById('kilo').value);
    if(isNaN(kilo)) { alert('Lütfen geçerli kilo girin.'); return; }
    kiloData.push(kilo);
    labels.push('Gün ' + kiloData.length);
    updateChart();
    updateMotivasyon();
    document.getElementById('kilo').value = '';
}

function setHedef() {
    let hedef = parseFloat(document.getElementById('hedef').value);
    if(isNaN(hedef)) { alert('Lütfen geçerli hedef girin.'); return; }
    hedefKilo = hedef;
    document.getElementById('hedefText').innerText = `Hedef kilonuz: ${hedefKilo} kg`;
    updateMotivasyon();
}

function updateChart() {
    if(chart) chart.destroy();
    const ctx = document.getElementById('kiloChart').getContext('2d');
    chart = new Chart(ctx, {
        type: 'line',
        data: {
            labels: labels,
            datasets: [{
                label: 'Kilo (kg)',
                data: kiloData,
                borderColor: '#4CAF50',
                fill: false,
                tension:0.2
            }]
        },
        options: {
            responsive:true,
            scales: { y: { beginAtZero:false } }
        }
    });
}

function updateMotivasyon() {
    let mesaj = '';
    if(kiloData.length === 0) {
        mesaj = 'Başlamak için kilo girin!';
    } else if(hedefKilo) {
        let fark = kiloData[kiloData.length-1] - hedefKilo;
        if(fark > 0) {
            mesaj = `Hedefinize biraz kaldı! Devam! 💪`;
        } else if(fark === 0) {
            mesaj = 'Tebrikler! Hedef kilonuza ulaştınız! 🎉';
        } else {
            mesaj = 'Hedefin altına düştünüz, süper! 🏆';
        }
    } else {
        mesaj = 'Kilo verilerini girerek hedef belirleyin!';
    }
    document.getElementById('motivasyon').innerText = mesaj;
}
</script>

</body>
</html>
