## Hi there 👋s<!DOCTYPE html>
<html lang="so">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Konjo.bet - Ciyaaraha & Lacag Bixinta</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #121212; color: white; text-align: center; padding: 20px; margin: 0; }
        .container { max-width: 800px; margin: auto; background: #1e1e1e; padding: 20px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.6); }
        h1 { color: #4CAF50; font-size: 32px; margin-bottom: 5px; }
        .subtitle { color: #aaa; font-size: 16px; margin-bottom: 25px; }
        h2 { color: #ff9800; border-bottom: 2px solid #ff9800; padding-bottom: 5px; margin-top: 30px; }
        
        /* Qaybta Ganacsiga & Xiriirka */
        .merchant-box { background: #252525; padding: 15px; border-radius: 10px; margin: 20px auto; max-width: 600px; border-left: 5px solid #ff9800; text-align: left; }
        .merchant-box p { margin: 8px 0; font-size: 16px; }
        .highlight { color: #ffcc00; font-weight: bold; }
        
        /* Badhamada Lacag Bixinta & WhatsApp */
        .btn { display: block; width: 85%; margin: 12px auto; padding: 14px; font-size: 16px; font-weight: bold; border: none; border-radius: 6px; cursor: pointer; text-decoration: none; text-align: center; transition: 0.3s; }
        .telebirr-btn { background-color: #0066cc; color: white; }
        .ebirr-btn { background-color: #ffcc00; color: black; }
        .whatsapp-btn { background-color: #25D366; color: white; }
        .btn:hover { opacity: 0.9; transform: scale(1.01); }

        /* Form-ka Akoonka Konjo.bet (Deposit, Withdraw, Transfer, Vouchers) */
        .account-box { background: #2a2a2a; padding: 25px; border-radius: 10px; margin: 25px auto; max-width: 500px; border: 1px solid #444; text-align: left; }
        .form-group { margin-bottom: 18px; }
        label { display: block; margin-bottom: 6px; font-weight: bold; color: #ccc; }
        input[type="number"], input[type="text"], select { width: 100%; padding: 10px; border-radius: 5px; border: 1px solid #555; background: #333; color: white; box-sizing: border-box; }
        .action-grid { display: flex; gap: 10px; margin-top: 15px; }
        .action-btn { flex: 1; padding: 12px; font-weight: bold; border: none; border-radius: 5px; cursor: pointer; color: white; }
        .dep-btn { background: #4CAF50; }
        .with-btn { background: #f44336; }
        .trans-btn { background: #2196F3; }
        
        /* Qaybta Vouchers */
        .voucher-box { background: #333; padding: 15px; border-radius: 6px; margin-top: 20px; border-top: 3px solid #9c27b0; }
        .v-btn { background: #9c27b0; color: white; width: 100%; margin-top: 8px; }

        /* Qaybta Ciyaaraha */
        .game-box { background: #000; padding: 20px; border-radius: 8px; margin: 25px auto; max-width: 400px; border: 2px solid #ff9800; }
        .game-btn { background: #ff9800; color: black; border: none; padding: 10px 20px; font-size: 16px; font-weight: bold; border-radius: 5px; cursor: pointer; transition: 0.3s; }
        .game-btn:hover { background: #e08600; }
        #crash-multiplier { font-size: 32px; color: #4CAF50; font-weight: bold; margin: 15px 0; }
    </style>
</head>
<body>

<div class="container">
    <h1>Konjo.bet</h1>
    <p class="subtitle">Ku soo dhowaw mareegta rasmiga ah ee ciyaaraha iyo maamulka akoonkaaga</p>

    <!-- 📞 XOGTA SHIRKADDA & XIRIIRKA 📞 -->
    <h2>📞 Ku Dir Lacagta Lambaradan (Merchant Info)</h2>
    <div class="merchant-box">
        <p>🔴 <strong>Telebirr:</strong> Waxaad lacagta ku dirtaa lambarkan: <span class="highlight">0920563391</span></p>
        <p>🟡 <strong>E-birr:</strong> Waxaad lacagta ku dirtaa lambarkan: <span class="highlight">0920563391</span></p>
        <p>💬 Wixii faahfaahin dheeraad ah ama caawinaad ah, fadlan nagala xiriir WhatsApp.</p>
    </div>

    <!-- BADHAMADA TOOSKA AH -->
    <button class="btn telebirr-btn" onclick="openTelebirr()">🔵 Telebirr Ku Dir (0920563391)</button>
    <button class="btn ebirr-btn" onclick="openEBirr()">🟡 E-birr Ku Dir (0920563391)</button>
    <a href="https://wa.me" target="_blank" class="btn whatsapp-btn">🟢 Nagala Soo Xiriir WhatsApp (0920563391)</a>

    <!-- 💳 MAAMULKA AKOONKA KONJO.BET (DEPOSIT / WITHDRAW / TRANSFER) 💳 -->
    <h2>👤 Maamulka Akoonka Konjo.bet</h2>
    <div class="account-box">
        <p style="text-align: center; color: #4CAF50; font-weight: bold; margin-top: 0;">Macmil, halkan ka maamulo lacag dhigashada iyo la bixidda</p>
        
        <div class="form-group">
            <label>Cadadka Lacagta (Amount):</label>
            <input type="number" id="amountInput" placeholder="Geli cadadka lacagta (ETB)">
        </div>

        <div class="form-group">
            <label>Ku Wareeji Lambar Kale (Transfer to):</label>
            <input type="text" id="transferInput" placeholder="Geli aqoonsiga akoonka / Lambarka">
        </div>

        <label>Dooro Tillaabada (Select Action):</label>
        <div class="action-grid">
            <button class="action-btn dep-btn" onclick="handleDeposit()">Deposit (Dhigo)</button>
            <button class="action-btn with-btn" onclick="handleWithdraw()">Withdraw (La Bax)</button>
        </div>
        
        <button class="action-btn trans-btn" style="width:100%; margin-top:10px;" onclick="handleTransfer()">Transfer (Xawaalad)</button>

        <!-- QAYBTA VOUCHERS -->
        <div class="voucher-box">
            <label>Nidaamka Vouchers (Geli Koodhka):</label>
            <input type="text" id="voucherInput" placeholder="Geli koodhka voucher-ka halkan">
            <button class="action-btn v-btn" onclick="handleVoucherJarid()">Jar Voucher (Dooqo)</button>
            <button class="action-btn v-btn" style="background:#555;" onclick="handleVoucherXaqiijin()">Xaqiiji Voucher</button>
        </div>
    </div>

    <!-- 🎮 CIYAARAHA 🎮 -->
    <h2>🎮 Ciyaaraha Tooska ah ee Shaqaynaya</h2>
    <div class="game-box">
        <h3>🚀 Ciyaarta Crash Simulator</h3>
        <p>Guji "START" si aad u bilowdo. Riix "CASH OUT" ka hor intaanay diyaaraddu dhicin!</p>
        <div id="crash-multiplier">1.00x</div>
        <button id="crash-btn" class="game-btn" onclick="toggleCrash()">START</button>
    </div>
</div>

<script>
const phoneNum = "0920563391";

function openTelebirr() {
    alert("Fadlan ka fur app-ka Telebirr taleefankaaga, kuna dir lacagta lambarka shirkadda: " + phoneNum);
}

function openEBirr() {
    alert("Fadlan ka fur app-ka E-birr taleefankaaga, kuna dir lacagta lambarka shirkadda: " + phoneNum);
}

// Deposit Function
function handleDeposit() {
    let amt = document.getElementById('amountInput').value;
    if(!amt || amt <= 0) {
        alert("Fadlan geli cadad lacag oo sax ah si aad u dhigato (Deposit).");
        return;
    }
    alert("Codsigaaga dhigashada ee " + amt + " ETB waa la helay. Fadlan ku xaqiiji adoo lacagta ku soo diraya Telebirr/E-birr lambarka: " + phoneNum);
}

// Withdraw Function
function handleWithdraw() {
    let amt = document.getElementById('amountInput').value;
    if(!amt || amt <= 0) {
        alert("Fadlan geli cadad lacag oo sax ah si aad ula baxdo (Withdraw).");
        return;
    }
    alert("Codsigaaga la bixidda ee " + amt + " ETB waa la diiwangeliyey. Wixii faahfaahin ah nagala soo xiriir WhatsApp-ka lambarkiisu yahay " + phoneNum);
}

// Transfer Function
function handleTransfer() {
    let amt = document.getElementById('amountInput').value;
    let target = document.getElementById('transferInput').value;
    if(!amt || amt <= 0 || !target) {
        alert("Fadlan geli cadadka lacagta iyo akoonka aad u wareejinayso (Transfer).");
        return;
    }
    alert("Lacag dhan " + amt + " ETB waxaa loo wareejinayaa akoonka: " + target + ". Codsigu waa socdaa.");
}

// Voucher Jarid
function handleVoucherJarid() {
    let code = document.getElementById('voucherInput').value;
    if(!code) {
        alert("Fadlan marka hore geli koodhka voucher-ka ee laga jarayo.");
        return;
    }
    alert("Voucher-ka koodhkiisu yahay [" + code + "] waa laga jaray akoonkaaga si guul leh.");
}

// Voucher Xaqiijin
function handleVoucherXaqiijin() {
    let code = document.getElementById('voucherInput').value;
    if(!code) {
        alert("Fadlan geli koodhka voucher-ka si loo xaqiijiyo.");
        return;
    }
    alert("Voucher-ka [" + code + "] waa la baaray, waa mid shaqaynaya oo diyaar ah.");
}

// --- CRASH GAME CODE ---
let crashInterval;
let multiplier = 1.00;
let isPlaying = false;

function toggleCrash() {
    const btn = document.getElementById('crash-btn');
    const display = document.getElementById('crash-multiplier');
    
    if (!isPlaying) {
        isPlaying = true;
        multiplier = 1.00;
        btn.innerText = "CASH OUT";
        btn.style.background = "#f44336";
        
        let crashPoint = (Math.random() * 4 + 1.1).toFixed(2);
        
        crashInterval = setInterval(() => {
            multiplier += 0.04;
            display.innerText = multiplier.toFixed(2) + "x";
            
            if (multiplier >= crashPoint) {
                clearInterval(crashInterval);
                display.innerText = "💥 CRASHED AT " + crashPoint + "x";
                resetCrashState();
            }
        }, 100);
    } else {
        clearInterval(crashInterval);
        display.innerText = "💰 Waad Guuleysatay: " + multiplier.toFixed(2) + "x";
        resetCrashState();
    }
}

function resetCrashState() {
    isPlaying = false;
    const btn = document.getElementById('crash-btn');
    btn.innerText = "START AGAIN";
    btn.style.background = "#ff9800";
}
</script>

</body>
</html>

<!--
**Ugaska2026/Ugaska2026** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
