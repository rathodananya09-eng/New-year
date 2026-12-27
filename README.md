# New-year

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Surprise 💗</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Trebuchet MS', sans-serif;
  background: #ffe1ec;
  color: #9b426b;
  text-align: center;
}

.page {
  min-height: 100vh;
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 25px;
}

.page.active {
  display: flex;
}

h1 { font-size: 30px; }

p {
  font-size: 17px;
  line-height: 1.6;
}

.sticker {
  font-size: 90px;
  margin: 15px;
}

input {
  padding: 15px;
  width: 180px;
  border: 2px solid #f3a3c1;
  border-radius: 15px;
  text-align: center;
  font-size: 22px;
  letter-spacing: 8px;
  outline: none;
}

button {
  background: #f18db3;
  color: white;
  border: none;
  border-radius: 25px;
  padding: 13px 28px;
  font-size: 16px;
  margin: 10px;
  cursor: pointer;
  box-shadow: 0 4px 8px #d78aa5;
}

button:hover {
  background: #e66f9f;
}

.message {
  background: #fff5f8;
  border-radius: 25px;
  padding: 25px;
  max-width: 400px;
  box-shadow: 0 5px 20px #eeb5ca;
}

.small {
  font-size: 13px;
  color: #b76b8b;
}
</style>
</head>

<body>

<!-- PAGE 1: PASSWORD -->
<div class="page active" id="page1">
  <div class="sticker">🎀🐱</div>
  <h1>Hey You! 💗</h1>

  <div class="message">
    <h3>A little surprise awaits...</h3>
    <p>Enter our secret 4-digit password!</p>

    <input type="password"
      id="password"
      maxlength="4"
      inputmode="numeric"
      placeholder="••••">

    <br>
    <button onclick="unlock()">Unlock 💌</button>
    <p class="small" id="error"></p>
  </div>
</div>

<!-- PAGE 2: QUESTION -->
<div class="page" id="page2">
  <div class="sticker">🐱💕</div>
  <h1>One Question!</h1>

  <div class="message">
    <h2>Do you love me? 🥺</h2>
    <p>Think carefully before answering!</p>

    <button onclick="showPage('page3')">YES 💗</button>
    <button onclick="showPage('page4')">NO 🙄</button>
  </div>
</div>

<!-- PAGE 3: YES -->
<div class="page" id="page3">
  <div class="sticker">🥹💗</div>

  <div class="message">
    <h1>I KNEW IT!!</h1>
    <p>You just made me the happiest person ever! 🥰</p>
    <h2>Sending you a million hugs! 🤗</h2>

    <button onclick="showPage('page5')">Continue 💌</button>
  </div>
</div>

<!-- PAGE 4: NO -->
<div class="page" id="page4">
  <div class="sticker">😾💢</div>

  <div class="message">
    <h1>EXCUSE ME?! 😭</h1>
    <p>Are you seriously choosing NO?</p>
    <h3>Try that answer again! 😤</h3>

    <button onclick="showPage('page2')">
      Okay fine, YES! 💗
    </button>
  </div>
</div>

<!-- PAGE 5: CUTE MESSAGE -->
<div class="page" id="page5">
  <div class="sticker">🐻💞</div>

  <div class="message">
    <h1>Listen, My Favourite Person!</h1>

    <p>
      You are my favourite notification,
      my happiest thought and my
      sweetest little distraction. 💗
    </p>

    <p>I'm so lucky to have you! 🥹</p>

    <button onclick="showPage('page6')">
      One Last Thing... 🎀
    </button>
  </div>
</div>

<!-- PAGE 6: FINAL SURPRISE -->
<div class="page" id="page6">
  <div class="sticker">💗🐱💗</div>

  <div class="message">
    <h1>I LOVE YOU! 💋</h1>
    <h2>Forever and Always ♾️</h2>

    <p>
      No matter what, you will always
      have a special place in my heart.
    </p>

    <h2>MWAHHH! 😚💕</h2>
    <p>Made with lots of love 🎀</p>

    <button onclick="showPage('page1')">
      Replay 🔄
    </button>
  </div>
</div>

<script>

// CHANGE YOUR PASSWORD HERE
const secretPassword = "2209";

function unlock() {
  const entered =
    document.getElementById("password").value;

  if (entered === secretPassword) {
    document.getElementById("error").innerText = "";
    document.getElementById("password").value = "";
    showPage("page2");
  } else {
    document.getElementById("error").innerText =
      "Wrong password! Try again cutie 🥺";
  }
}

function showPage(pageId) {
  document.querySelectorAll(".page").forEach(page => {
    page.classList.remove("active");
  });

  document.getElementById(pageId).classList.add("active");
}

</script>

</body>
</html>
