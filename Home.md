Welcome to the eidsaed wiki!
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عيدية العيد</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --gold: #f0c040;
    --gold2: #e0a020;
    --green: #1a6b3a;
    --green2: #0d4a28;
    --cream: #fffbef;
    --dark: #0a2010;
  }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--green2);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    position: relative;
  }

  /* Stars background */
  .stars {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
  }
  .star {
    position: absolute;
    background: var(--gold);
    border-radius: 50%;
    animation: twinkle 2s infinite alternate;
  }

  @keyframes twinkle {
    0% { opacity: 0.2; transform: scale(1); }
    100% { opacity: 1; transform: scale(1.4); }
  }

  /* Lanterns */
  .lanterns {
    position: fixed;
    top: 0; left: 0; right: 0;
    display: flex;
    justify-content: space-around;
    padding: 0 20px;
    z-index: 1;
    pointer-events: none;
  }
  .lantern {
    font-size: 2.5rem;
    animation: swing 3s ease-in-out infinite alternate;
    transform-origin: top center;
    filter: drop-shadow(0 0 10px #f0c04099);
  }
  @keyframes swing {
    0% { transform: rotate(-8deg); }
    100% { transform: rotate(8deg); }
  }

  /* Main card */
  .card {
    background: linear-gradient(145deg, #fffbef, #fff8dc);
    border-radius: 24px;
    padding: 48px 40px 40px;
    max-width: 440px;
    width: 90%;
    position: relative;
    z-index: 10;
    box-shadow:
      0 0 0 4px var(--gold),
      0 0 0 8px var(--green),
      0 20px 60px rgba(0,0,0,0.5);
    text-align: center;
    animation: cardIn 0.8s cubic-bezier(0.34,1.56,0.64,1) both;
  }
  @keyframes cardIn {
    from { opacity: 0; transform: translateY(60px) scale(0.85); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }

  /* Crescent moon */
  .crescent {
    font-size: 5rem;
    line-height: 1;
    margin-bottom: 4px;
    animation: floatMoon 4s ease-in-out infinite;
    filter: drop-shadow(0 0 18px #f0c040cc);
  }
  @keyframes floatMoon {
    0%, 100% { transform: translateY(0) rotate(-5deg); }
    50% { transform: translateY(-10px) rotate(5deg); }
  }

  .stars-row {
    font-size: 1.4rem;
    letter-spacing: 6px;
    margin-bottom: 8px;
    color: var(--gold2);
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
  }

  h1 {
    font-family: 'Amiri', serif;
    font-size: 2.8rem;
    font-weight: 700;
    color: var(--green2);
    line-height: 1.2;
    margin-bottom: 6px;
    text-shadow: 2px 2px 0 rgba(240,192,64,0.3);
  }

  .subtitle {
    font-family: 'Amiri', serif;
    font-size: 1.4rem;
    color: var(--gold2);
    margin-bottom: 24px;
    font-weight: 700;
  }

  .divider {
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    margin: 16px 0 24px;
    border-radius: 2px;
  }

  .input-label {
    font-size: 1rem;
    font-weight: 700;
    color: var(--green2);
    margin-bottom: 10px;
    display: block;
  }

  .input-wrapper {
    position: relative;
    margin-bottom: 20px;
  }
  .phone-icon {
    position: absolute;
    right: 16px;
    top: 50%;
    transform: translateY(-50%);
    font-size: 1.3rem;
  }
  input[type="tel"] {
    width: 100%;
    padding: 14px 50px 14px 18px;
    border: 2.5px solid var(--gold);
    border-radius: 14px;
    font-family: 'Cairo', sans-serif;
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--green2);
    background: #fffef5;
    outline: none;
    text-align: right;
    direction: ltr;
    transition: border-color 0.3s, box-shadow 0.3s;
  }
  input[type="tel"]:focus {
    border-color: var(--green);
    box-shadow: 0 0 0 3px rgba(26,107,58,0.15);
  }
  input[type="tel"]::placeholder {
    color: #bbb;
    font-weight: 400;
  }

  .send-btn {
    width: 100%;
    padding: 15px;
    background: linear-gradient(135deg, #1a6b3a, #0d4a28);
    color: var(--gold);
    border: none;
    border-radius: 14px;
    font-family: 'Cairo', sans-serif;
    font-size: 1.2rem;
    font-weight: 900;
    cursor: pointer;
    letter-spacing: 1px;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 4px 20px rgba(13,74,40,0.4);
    position: relative;
    overflow: hidden;
  }
  .send-btn::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(240,192,64,0.15), transparent);
  }
  .send-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(13,74,40,0.5);
  }
  .send-btn:active { transform: translateY(0); }

  /* Loading state */
  .loading-msg {
    display: none;
    margin-top: 18px;
    font-size: 1rem;
    font-weight: 700;
    color: var(--green);
    align-items: center;
    justify-content: center;
    gap: 10px;
    animation: fadeIn 0.4s ease;
  }
  .loading-msg.show { display: flex; }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(5px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .spinner {
    width: 22px; height: 22px;
    border: 3px solid #e0e0e0;
    border-top-color: var(--green);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }

  /* Prank overlay */
  .prank-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: linear-gradient(135deg, #0d4a28, #1a2a0a);
    z-index: 100;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    padding: 30px;
    text-align: center;
    animation: overlayIn 0.5s cubic-bezier(0.34,1.56,0.64,1);
  }
  .prank-overlay.show { display: flex; }

  @keyframes overlayIn {
    from { opacity: 0; transform: scale(1.1); }
    to { opacity: 1; transform: scale(1); }
  }

  .prank-emoji {
    font-size: 5rem;
    margin-bottom: 16px;
    animation: shake 0.5s ease-in-out infinite alternate;
  }
  @keyframes shake {
    0% { transform: rotate(-10deg) scale(1); }
    100% { transform: rotate(10deg) scale(1.15); }
  }

  .prank-text-1 {
    font-family: 'Cairo', sans-serif;
    font-size: 1.9rem;
    font-weight: 900;
    color: var(--gold);
    line-height: 1.4;
    margin-bottom: 20px;
    text-shadow: 0 0 20px rgba(240,192,64,0.5);
  }

  .prank-divider {
    width: 80%;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold2), transparent);
    margin: 16px auto;
    border-radius: 2px;
  }

  .prank-text-2 {
    font-family: 'Cairo', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    color: #a8e6c0;
    line-height: 1.6;
  }

  .prank-close {
    margin-top: 32px;
    padding: 12px 36px;
    background: var(--gold);
    color: var(--green2);
    border: none;
    border-radius: 30px;
    font-family: 'Cairo', sans-serif;
    font-size: 1rem;
    font-weight: 900;
    cursor: pointer;
    transition: transform 0.2s;
    box-shadow: 0 4px 20px rgba(240,192,64,0.4);
  }
  .prank-close:hover { transform: scale(1.05); }

  /* Confetti particles */
  .confetti-container {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 99;
    display: none;
  }
  .confetti-container.show { display: block; }
  .confetti-particle {
    position: absolute;
    width: 10px; height: 10px;
    border-radius: 2px;
    animation: confettiFall linear forwards;
  }
  @keyframes confettiFall {
    0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
    100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
  }

  /* Decorative corners */
  .corner {
    position: absolute;
    width: 28px; height: 28px;
    font-size: 1.1rem;
    display: flex; align-items: center; justify-content: center;
  }
  .corner.tl { top: 10px; right: 10px; }
  .corner.tr { top: 10px; left: 10px; }
  .corner.bl { bottom: 10px; right: 10px; }
  .corner.br { bottom: 10px; left: 10px; }
</style>
</head>
<body>

<div class="stars" id="stars"></div>

<div class="lanterns">
  <span class="lantern" style="animation-delay:0s">🪔</span>
  <span class="lantern" style="animation-delay:0.5s">🏮</span>
  <span class="lantern" style="animation-delay:1s">🪔</span>
  <span class="lantern" style="animation-delay:0.3s">🏮</span>
  <span class="lantern" style="animation-delay:0.8s">🪔</span>
</div>

<div class="card">
  <div class="corner tl">✦</div>
  <div class="corner tr">✦</div>
  <div class="corner bl">✦</div>
  <div class="corner br">✦</div>

  <div class="crescent">🌙</div>
  <div class="stars-row">★ ★ ★ ★ ★</div>
  <h1>عيدية العيد</h1>
  <div class="subtitle">عيد مبارك وكل عام وأنتم بخير 🎊</div>
  <div class="divider"></div>

  <label class="input-label">أدخل رقم جوالك لاستلام عيديتك 💰</label>
  <div class="input-wrapper">
    <span class="phone-icon">📱</span>
    <input type="tel" id="phoneInput" placeholder="05XXXXXXXX" maxlength="13">
  </div>

  <button class="send-btn" onclick="handleSend()">
    💸 إرسال العيدية
  </button>

  <div class="loading-msg" id="loadingMsg">
    <div class="spinner"></div>
    <span>جاري الإرسال...</span>
  </div>
</div>

<!-- Confetti -->
<div class="confetti-container" id="confetti"></div>

<!-- Prank Overlay -->
<div class="prank-overlay" id="prankOverlay">
  <div class="prank-emoji">😂🤣😂</div>
  <div class="prank-text-1">
    مصدق إني أديك عيدية؟!<br>
    يا مدلدل روح شُخ! 🤦
  </div>
  <div class="prank-divider"></div>
  <div class="prank-text-2">
    روح يا جلنف اتغطّى ونام كويس<br>
    قال ابعتلك عيدية يا حمار! 🐴😂
  </div>
  <button class="prank-close" onclick="closePrank()">حسناً أنا خسرت 😔</button>
</div>

<script>
  // Generate stars
  const starsEl = document.getElementById('stars');
  for (let i = 0; i < 60; i++) {
    const s = document.createElement('div');
    s.className = 'star';
    const size = Math.random() * 3 + 1;
    s.style.cssText = `
      width:${size}px; height:${size}px;
      top:${Math.random()*100}%;
      left:${Math.random()*100}%;
      animation-delay:${Math.random()*3}s;
      animation-duration:${Math.random()*2+1.5}s;
    `;
    starsEl.appendChild(s);
  }

  function handleSend() {
    const phone = document.getElementById('phoneInput').value.trim();
    if (!phone) {
      document.getElementById('phoneInput').style.borderColor = '#e74c3c';
      setTimeout(() => document.getElementById('phoneInput').style.borderColor = 'var(--gold)', 1200);
      return;
    }

    // Show loading
    document.getElementById('loadingMsg').classList.add('show');
    document.querySelector('.send-btn').disabled = true;
    document.querySelector('.send-btn').style.opacity = '0.7';

    // After delay, show prank
    setTimeout(() => {
      document.getElementById('loadingMsg').classList.remove('show');
      launchConfetti();
      setTimeout(() => {
        document.getElementById('prankOverlay').classList.add('show');
      }, 400);
    }, 2800);
  }

  function launchConfetti() {
    const container = document.getElementById('confetti');
    container.classList.add('show');
    const colors = ['#f0c040','#1a6b3a','#e74c3c','#fff','#f39c12','#2ecc71'];
    for (let i = 0; i < 80; i++) {
      const p = document.createElement('div');
      p.className = 'confetti-particle';
      const size = Math.random() * 10 + 6;
      p.style.cssText = `
        left:${Math.random()*100}%;
        width:${size}px; height:${size}px;
        background:${colors[Math.floor(Math.random()*colors.length)]};
        animation-duration:${Math.random()*2+1.5}s;
        animation-delay:${Math.random()*0.5}s;
        border-radius:${Math.random()>0.5?'50%':'2px'};
      `;
      container.appendChild(p);
    }
    setTimeout(() => {
      container.classList.remove('show');
      container.innerHTML = '';
    }, 3500);
  }

  function closePrank() {
    document.getElementById('prankOverlay').classList.remove('show');
    document.querySelector('.send-btn').disabled = false;
    document.querySelector('.send-btn').style.opacity = '1';
    document.getElementById('phoneInput').value = '';
  }
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عيدية العيد</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --gold: #f0c040;
    --gold2: #e0a020;
    --green: #1a6b3a;
    --green2: #0d4a28;
    --cream: #fffbef;
    --dark: #0a2010;
  }

  body {
    font-family: 'Cairo', sans-serif;
    background: var(--green2);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    position: relative;
  }

  /* Stars background */
  .stars {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
  }
  .star {
    position: absolute;
    background: var(--gold);
    border-radius: 50%;
    animation: twinkle 2s infinite alternate;
  }

  @keyframes twinkle {
    0% { opacity: 0.2; transform: scale(1); }
    100% { opacity: 1; transform: scale(1.4); }
  }

  /* Lanterns */
  .lanterns {
    position: fixed;
    top: 0; left: 0; right: 0;
    display: flex;
    justify-content: space-around;
    padding: 0 20px;
    z-index: 1;
    pointer-events: none;
  }
  .lantern {
    font-size: 2.5rem;
    animation: swing 3s ease-in-out infinite alternate;
    transform-origin: top center;
    filter: drop-shadow(0 0 10px #f0c04099);
  }
  @keyframes swing {
    0% { transform: rotate(-8deg); }
    100% { transform: rotate(8deg); }
  }

  /* Main card */
  .card {
    background: linear-gradient(145deg, #fffbef, #fff8dc);
    border-radius: 24px;
    padding: 48px 40px 40px;
    max-width: 440px;
    width: 90%;
    position: relative;
    z-index: 10;
    box-shadow:
      0 0 0 4px var(--gold),
      0 0 0 8px var(--green),
      0 20px 60px rgba(0,0,0,0.5);
    text-align: center;
    animation: cardIn 0.8s cubic-bezier(0.34,1.56,0.64,1) both;
  }
  @keyframes cardIn {
    from { opacity: 0; transform: translateY(60px) scale(0.85); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }

  /* Crescent moon */
  .crescent {
    font-size: 5rem;
    line-height: 1;
    margin-bottom: 4px;
    animation: floatMoon 4s ease-in-out infinite;
    filter: drop-shadow(0 0 18px #f0c040cc);
  }
  @keyframes floatMoon {
    0%, 100% { transform: translateY(0) rotate(-5deg); }
    50% { transform: translateY(-10px) rotate(5deg); }
  }

  .stars-row {
    font-size: 1.4rem;
    letter-spacing: 6px;
    margin-bottom: 8px;
    color: var(--gold2);
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
  }

  h1 {
    font-family: 'Amiri', serif;
    font-size: 2.8rem;
    font-weight: 700;
    color: var(--green2);
    line-height: 1.2;
    margin-bottom: 6px;
    text-shadow: 2px 2px 0 rgba(240,192,64,0.3);
  }

  .subtitle {
    font-family: 'Amiri', serif;
    font-size: 1.4rem;
    color: var(--gold2);
    margin-bottom: 24px;
    font-weight: 700;
  }

  .divider {
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold), transparent);
    margin: 16px 0 24px;
    border-radius: 2px;
  }

  .input-label {
    font-size: 1rem;
    font-weight: 700;
    color: var(--green2);
    margin-bottom: 10px;
    display: block;
  }

  .input-wrapper {
    position: relative;
    margin-bottom: 20px;
  }
  .phone-icon {
    position: absolute;
    right: 16px;
    top: 50%;
    transform: translateY(-50%);
    font-size: 1.3rem;
  }
  input[type="tel"] {
    width: 100%;
    padding: 14px 50px 14px 18px;
    border: 2.5px solid var(--gold);
    border-radius: 14px;
    font-family: 'Cairo', sans-serif;
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--green2);
    background: #fffef5;
    outline: none;
    text-align: right;
    direction: ltr;
    transition: border-color 0.3s, box-shadow 0.3s;
  }
  input[type="tel"]:focus {
    border-color: var(--green);
    box-shadow: 0 0 0 3px rgba(26,107,58,0.15);
  }
  input[type="tel"]::placeholder {
    color: #bbb;
    font-weight: 400;
  }

  .send-btn {
    width: 100%;
    padding: 15px;
    background: linear-gradient(135deg, #1a6b3a, #0d4a28);
    color: var(--gold);
    border: none;
    border-radius: 14px;
    font-family: 'Cairo', sans-serif;
    font-size: 1.2rem;
    font-weight: 900;
    cursor: pointer;
    letter-spacing: 1px;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 4px 20px rgba(13,74,40,0.4);
    position: relative;
    overflow: hidden;
  }
  .send-btn::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(240,192,64,0.15), transparent);
  }
  .send-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 30px rgba(13,74,40,0.5);
  }
  .send-btn:active { transform: translateY(0); }

  /* Loading state */
  .loading-msg {
    display: none;
    margin-top: 18px;
    font-size: 1rem;
    font-weight: 700;
    color: var(--green);
    align-items: center;
    justify-content: center;
    gap: 10px;
    animation: fadeIn 0.4s ease;
  }
  .loading-msg.show { display: flex; }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(5px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .spinner {
    width: 22px; height: 22px;
    border: 3px solid #e0e0e0;
    border-top-color: var(--green);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }

  /* Prank overlay */
  .prank-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: linear-gradient(135deg, #0d4a28, #1a2a0a);
    z-index: 100;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    padding: 30px;
    text-align: center;
    animation: overlayIn 0.5s cubic-bezier(0.34,1.56,0.64,1);
  }
  .prank-overlay.show { display: flex; }

  @keyframes overlayIn {
    from { opacity: 0; transform: scale(1.1); }
    to { opacity: 1; transform: scale(1); }
  }

  .prank-emoji {
    font-size: 5rem;
    margin-bottom: 16px;
    animation: shake 0.5s ease-in-out infinite alternate;
  }
  @keyframes shake {
    0% { transform: rotate(-10deg) scale(1); }
    100% { transform: rotate(10deg) scale(1.15); }
  }

  .prank-text-1 {
    font-family: 'Cairo', sans-serif;
    font-size: 1.9rem;
    font-weight: 900;
    color: var(--gold);
    line-height: 1.4;
    margin-bottom: 20px;
    text-shadow: 0 0 20px rgba(240,192,64,0.5);
  }

  .prank-divider {
    width: 80%;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--gold2), transparent);
    margin: 16px auto;
    border-radius: 2px;
  }

  .prank-text-2 {
    font-family: 'Cairo', sans-serif;
    font-size: 1.3rem;
    font-weight: 700;
    color: #a8e6c0;
    line-height: 1.6;
  }

  .prank-close {
    margin-top: 32px;
    padding: 12px 36px;
    background: var(--gold);
    color: var(--green2);
    border: none;
    border-radius: 30px;
    font-family: 'Cairo', sans-serif;
    font-size: 1rem;
    font-weight: 900;
    cursor: pointer;
    transition: transform 0.2s;
    box-shadow: 0 4px 20px rgba(240,192,64,0.4);
  }
  .prank-close:hover { transform: scale(1.05); }

  /* Confetti particles */
  .confetti-container {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 99;
    display: none;
  }
  .confetti-container.show { display: block; }
  .confetti-particle {
    position: absolute;
    width: 10px; height: 10px;
    border-radius: 2px;
    animation: confettiFall linear forwards;
  }
  @keyframes confettiFall {
    0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
    100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
  }

  /* Decorative corners */
  .corner {
    position: absolute;
    width: 28px; height: 28px;
    font-size: 1.1rem;
    display: flex; align-items: center; justify-content: center;
  }
  .corner.tl { top: 10px; right: 10px; }
  .corner.tr { top: 10px; left: 10px; }
  .corner.bl { bottom: 10px; right: 10px; }
  .corner.br { bottom: 10px; left: 10px; }
</style>
</head>
<body>

<div class="stars" id="stars"></div>

<div class="lanterns">
  <span class="lantern" style="animation-delay:0s">🪔</span>
  <span class="lantern" style="animation-delay:0.5s">🏮</span>
  <span class="lantern" style="animation-delay:1s">🪔</span>
  <span class="lantern" style="animation-delay:0.3s">🏮</span>
  <span class="lantern" style="animation-delay:0.8s">🪔</span>
</div>

<div class="card">
  <div class="corner tl">✦</div>
  <div class="corner tr">✦</div>
  <div class="corner bl">✦</div>
  <div class="corner br">✦</div>

  <div class="crescent">🌙</div>
  <div class="stars-row">★ ★ ★ ★ ★</div>
  <h1>عيدية العيد</h1>
  <div class="subtitle">عيد مبارك وكل عام وأنتم بخير 🎊</div>
  <div class="divider"></div>

  <label class="input-label">أدخل رقم جوالك لاستلام عيديتك 💰</label>
  <div class="input-wrapper">
    <span class="phone-icon">📱</span>
    <input type="tel" id="phoneInput" placeholder="05XXXXXXXX" maxlength="13">
  </div>

  <button class="send-btn" onclick="handleSend()">
    💸 إرسال العيدية
  </button>

  <div class="loading-msg" id="loadingMsg">
    <div class="spinner"></div>
    <span>جاري الإرسال...</span>
  </div>
</div>

<!-- Confetti -->
<div class="confetti-container" id="confetti"></div>

<!-- Prank Overlay -->
<div class="prank-overlay" id="prankOverlay">
  <div class="prank-emoji">😂🤣😂</div>
  <div class="prank-text-1">
    مصدق إني أديك عيدية؟!<br>
    يا مدلدل روح شُخ! 🤦
  </div>
  <div class="prank-divider"></div>
  <div class="prank-text-2">
    روح يا جلنف اتغطّى ونام كويس<br>
    قال ابعتلك عيدية يا حمار! 🐴😂
  </div>
  <button class="prank-close" onclick="closePrank()">حسناً أنا خسرت 😔</button>
</div>

<script>
  // Generate stars
  const starsEl = document.getElementById('stars');
  for (let i = 0; i < 60; i++) {
    const s = document.createElement('div');
    s.className = 'star';
    const size = Math.random() * 3 + 1;
    s.style.cssText = `
      width:${size}px; height:${size}px;
      top:${Math.random()*100}%;
      left:${Math.random()*100}%;
      animation-delay:${Math.random()*3}s;
      animation-duration:${Math.random()*2+1.5}s;
    `;
    starsEl.appendChild(s);
  }

  function handleSend() {
    const phone = document.getElementById('phoneInput').value.trim();
    if (!phone) {
      document.getElementById('phoneInput').style.borderColor = '#e74c3c';
      setTimeout(() => document.getElementById('phoneInput').style.borderColor = 'var(--gold)', 1200);
      return;
    }

    // Show loading
    document.getElementById('loadingMsg').classList.add('show');
    document.querySelector('.send-btn').disabled = true;
    document.querySelector('.send-btn').style.opacity = '0.7';

    // After delay, show prank
    setTimeout(() => {
      document.getElementById('loadingMsg').classList.remove('show');
      launchConfetti();
      setTimeout(() => {
        document.getElementById('prankOverlay').classList.add('show');
      }, 400);
    }, 2800);
  }

  function launchConfetti() {
    const container = document.getElementById('confetti');
    container.classList.add('show');
    const colors = ['#f0c040','#1a6b3a','#e74c3c','#fff','#f39c12','#2ecc71'];
    for (let i = 0; i < 80; i++) {
      const p = document.createElement('div');
      p.className = 'confetti-particle';
      const size = Math.random() * 10 + 6;
      p.style.cssText = `
        left:${Math.random()*100}%;
        width:${size}px; height:${size}px;
        background:${colors[Math.floor(Math.random()*colors.length)]};
        animation-duration:${Math.random()*2+1.5}s;
        animation-delay:${Math.random()*0.5}s;
        border-radius:${Math.random()>0.5?'50%':'2px'};
      `;
      container.appendChild(p);
    }
    setTimeout(() => {
      container.classList.remove('show');
      container.innerHTML = '';
    }, 3500);
  }

  function closePrank() {
    document.getElementById('prankOverlay').classList.remove('show');
    document.querySelector('.send-btn').disabled = false;
    document.querySelector('.send-btn').style.opacity = '1';
    document.getElementById('phoneInput').value = '';
  }
</script>
</body>
</html>
