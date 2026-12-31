
<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#fffc00">
<title>Snap Boost</title>

<style>
:root {
  --yellow: #fffc00;
  --ink: #171717;
  --muted: #777;
  --line: #ececec;
}

* {
  box-sizing: border-box;
}

html {
  width: 100%;
  overflow-x: hidden;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Tahoma, Arial, sans-serif;
  color: var(--ink);
  background:
    radial-gradient(circle at 15% 5%, #fff9a6 0, transparent 28%),
    linear-gradient(145deg, #fffef0, #f4f4f4 60%, #fff);
}

.container {
  width: 100%;
  max-width: 570px;
  margin: auto;
  padding: 25px 18px 45px;
}

header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 38px;
}

.logo {
  font-size: 22px;
  font-weight: 900;
  display: flex;
  align-items: center;
  gap: 9px;
}

.logo span {
  background: var(--yellow);
  padding: 9px;
  border-radius: 13px;
  box-shadow: 0 5px 14px #e6df0044;
}

.top-tag {
  font-size: 12px;
  color: #666;
  background: #fff;
  border: 1px solid var(--line);
  border-radius: 30px;
  padding: 8px 12px;
}

.hero {
  text-align: center;
  margin-bottom: 27px;
}

.hero h1 {
  font-size: clamp(25px, 6vw, 35px);
  line-height: 1.8;
  margin: 0 0 12px;
}

.hero h1 span {
  background: var(--yellow);
  padding: 3px 9px;
  border-radius: 8px;
}

.hero p {
  color: var(--muted);
  line-height: 1.9;
  font-size: 13px;
  margin: 0;
}

.card {
  background: white;
  padding: 23px;
  border: 1px solid #eee;
  border-radius: 22px;
  box-shadow: 0 12px 38px #0000000c;
  margin-bottom: 17px;
  width: 100%;
}

label {
  display: block;
  font-weight: bold;
  margin-bottom: 11px;
  font-size: 14px;
}

input {
  width: 100%;
  height: 53px;
  border: 1px solid #ddd;
  border-radius: 13px;
  padding: 12px 15px;
  font-size: 16px;
  direction: ltr;
  text-align: left;
  outline: none;
  transition: .2s;
  background: #fff;
}

input:focus {
  border-color: #c8c300;
  box-shadow: 0 0 0 4px #fffc0033;
}

.hint {
  font-size: 12px;
  color: #888;
  line-height: 1.8;
  margin: 9px 0 0;
}

/* Score selection */

.amounts {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
}

.amount {
  min-height: 58px;
  padding: 12px 4px;
  border: 1px solid #e5e5e5;
  background: #fafafa;
  border-radius: 15px;
  font-weight: bold;
  font-size: 17px;
  cursor: pointer;
  transition: .16s;
  color: #171717;
}

.amount:hover {
  transform: translateY(-2px);
}

.amount:active {
  transform: scale(.96);
}

.amount.active {
  background: var(--yellow);
  border-color: var(--yellow);
  box-shadow: 0 5px 14px #e6df0038;
}

/* Main button */

.main-btn {
  width: 100%;
  min-height: 55px;
  margin-top: 22px;
  border: 0;
  border-radius: 14px;
  background: var(--yellow);
  font-size: 16px;
  font-weight: 900;
  cursor: pointer;
  box-shadow: 0 7px 18px #e6df0044;
  transition: .2s;
  animation: softPulse 2.5s infinite;
}

.main-btn:hover {
  transform: translateY(-2px);
}

.main-btn:active {
  transform: scale(.96);
}

@keyframes softPulse {
  0%, 100% {
    box-shadow: 0 7px 18px #e6df0033;
  }
  50% {
    box-shadow: 0 7px 23px #e6df0080;
  }
}

/* Action buttons */

.actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.action-btn {
  width: 100%;
  min-height: 54px;
  border: 0;
  border-radius: 13px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  transition: .16s;
}

.action-btn:active {
  transform: scale(.96);
}

.snap-btn {
  background: var(--yellow);
  color: #171717;
}

.share-btn {
  background: #171717;
  color: white;
}

/* Notifications */

.notice {
  display: none;
  padding: 14px;
  margin-top: 15px;
  background: #fff9cc;
  border: 1px solid #eee58a;
  border-radius: 13px;
  font-size: 13px;
  line-height: 1.9;
  overflow-wrap: anywhere;
}

.notice.show {
  display: block;
  animation: pop .25s ease-out;
}

@keyframes pop {
  from {
    opacity: 0;
    transform: translateY(7px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Steps */

.steps {
  display: grid;
  gap: 11px;
  margin-top: 15px;
}

.step {
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 13px;
  border: 1px solid #eee;
  border-radius: 14px;
  background: #fff;
  transition: .2s;
}

.step.done {
  border-color: #b9e5c3;
  background: #f4fff6;
}

.step-icon {
  width: 35px;
  height: 35px;
  flex: 0 0 35px;
  display: grid;
  place-items: center;
  border-radius: 11px;
  background: #fff6a8;
  font-size: 17px;
}

.step.done .step-icon {
  background: #d9f5df;
}

.step-text {
  flex: 1;
  font-size: 13px;
  font-weight: bold;
  line-height: 1.6;
}

.status {
  font-size: 11px;
  color: #888;
  white-space: nowrap;
}

.step.done .status {
  color: #16833b;
}

/* Timer */

.timer-box {
  display: none;
  margin-top: 16px;
  padding: 17px;
  border-radius: 16px;
  background: #171717;
  color: white;
  text-align: center;
}

.timer-box.show {
  display: block;
  animation: pop .25s ease-out;
}

.timer-title {
  font-size: 12px;
  color: #ddd;
}

.timer {
  font-size: 34px;
  font-weight: 900;
  letter-spacing: 2px;
  direction: ltr;
  margin: 7px 0;
}

.timer-sub {
  font-size: 11px;
  color: #bbb;
  line-height: 1.7;
}

.progress {
  height: 6px;
  background: #444;
  border-radius: 9px;
  overflow: hidden;
  margin-top: 12px;
}

.progress span {
  display: block;
  height: 100%;
  width: 100%;
  background: var(--yellow);
  transition: width 1s linear;
}

footer {
  text-align: center;
  color: #999;
  font-size: 11px;
  margin-top: 26px;
  line-height: 1.8;
}

/* Mobile */

@media (max-width: 400px) {
  .container {
    padding: 20px 14px 35px;
  }

  .card {
    padding: 19px;
  }

  .amount {
    min-height: 53px;
    font-size: 15px;
  }

  .actions {
    grid-template-columns: 1fr;
  }

  .hero h1 {
    font-size: 26px;
  }
}
</style>
</head>

<body>

<div class="container">

<header>
  <div class="logo">
    <span>👻</span>
    Snap Boost
  </div>

  <div class="top-tag">
    Snapchat dashboard
  </div>
</header>

<section class="hero">

  <h1>
    زیادکردنی
    <span>سکۆری سناپچات</span>
  </h1>

  <p>
    یوسەرنەیمی سناپچات بنووسە و بڕی سکۆری دڵخوازت هەڵبژێرە.
  </p>

</section>

<section class="card">

  <label for="username">
    یوسەرنەیمی Snapchat
  </label>

  <input
    type="text"
    id="username"
    placeholder="Your Snapchat Username"
    autocomplete="off"
  >

  <br><br>

  <label>
    بڕی سکۆر هەڵبژێرە
  </label>

  <div class="amounts">

    <button class="amount active" type="button" data-value="1k">1k</button>
    <button class="amount" type="button" data-value="2k">2k</button>
    <button class="amount" type="button" data-value="3k">3k</button>

    <button class="amount" type="button" data-value="4k">4k</button>
    <button class="amount" type="button" data-value="5k">5k</button>
    <button class="amount" type="button" data-value="6k">6k</button>

    <button class="amount" type="button" data-value="7k">7k</button>
    <button class="amount" type="button" data-value="8k">8k</button>
    <button class="amount" type="button" data-value="9k">9k</button>

    <button class="amount" type="button" data-value="10k">10k</button>
    <button class="amount" type="button" data-value="20k">20k</button>
    <button class="amount" type="button" data-value="100k">100k</button>

  </div>

  <button class="main-btn" id="request" type="button">
    ⚡ جێبەجێکردنی داواکاری
  </button>

  <div class="notice" id="notice" role="status" aria-live="polite"></div>

</section>

<section class="card">

  <label>
    مەرجەکانی داواکاری
  </label>

  <p class="hint">
    بۆ تەواوکردنی دیمۆی داواکارییەکە، ئەم دوو هەنگاوە جێبەجێ بکە:
  </p>

  <div class="steps">

    <div class="step" id="stepAdd">

      <div class="step-icon">👻</div>

      <div class="step-text">
        1. زیادکردنی سناپەکە
      </div>

      <div class="status" id="addStatus">
        چاوەڕوان
      </div>

    </div>

    <div class="step" id="stepShare">

      <div class="step-icon">↗</div>

      <div class="step-text">
        2. شێرکردن بۆ 10 هاوڕێ
      </div>

      <div class="status" id="shareStatus">
        چاوەڕوان
      </div>

    </div>

  </div>

  <div class="actions" style="margin-top:15px">

    <button class="action-btn snap-btn" id="addSnap" type="button">
      👻 زیادکردنی سناپەکە
    </button>

    <button class="action-btn share-btn" id="share" type="button">
      ↗ شێرکردن بۆ 10 هاوڕێ
    </button>

  </div>

  <p class="hint">
    دەتوانیت لینکەکە بۆ هاوڕێکانت بنێریت. ئەم پەڕەیە ناتوانێت ژمارەی وەرگرەکان پشتڕاست بکاتەوە.
  </p>

  <div class="timer-box" id="timerBox">

    <div class="timer-title">
      کاتی چاوەڕوانی خەملێنراو
    </div>

    <div class="timer" id="timer">
      00:00
    </div>

    <div class="timer-sub" id="timerSub">
      تایمەرێکی دیمۆییە.
    </div>

    <div class="progress">
      <span id="progressBar"></span>
    </div>

  </div>

</section>

<footer>
  Snap Boost · Snapchat dashboard
</footer>

</div>

<script>

let selected = "1k";
let timerInterval = null;
let totalSeconds = 0;
let remainingSeconds = 0;

const snapURL =
"https://www.snapchat.com/add/lawa_av?share_id=lVCyzENSV04&locale=en-GB";

const notice = document.getElementById("notice");

/* Score selection */

document.querySelectorAll(".amount").forEach(button => {

  button.addEventListener("click", () => {

    document.querySelectorAll(".amount").forEach(item => {
      item.classList.remove("active");
    });

    button.classList.add("active");

    selected = button.dataset.value;

  });

});

/* Notification */

function showNotice(message) {

  notice.textContent = message;
  notice.classList.add("show");

}

/* Update steps */

function updateStep(which, done) {

  const step = document.getElementById(
    which === "add" ? "stepAdd" : "stepShare"
  );

  const status = document.getElementById(
    which === "add" ? "addStatus" : "shareStatus"
  );

  step.classList.toggle("done", done);

  status.textContent = done ? "✓ نیشان کرا" : "چاوەڕوان";

}

/* Add Snapchat */

document.getElementById("addSnap").addEventListener("click", () => {

  window.open(snapURL, "_blank", "noopener,noreferrer");

  updateStep("add", true);

  showNotice(
    "لینکی سناپ کراوەتەوە. ئەمە تەنها کلیککردن نیشان دەدات."
  );

});

/* Share */

document.getElementById("share").addEventListener("click", async () => {

  try {

    if (navigator.share) {

      await navigator.share({
        title: "Snapchat",
        text: "ئەم سناپە زیاد بکە 👻",
        url: snapURL
      });

      updateStep("share", true);

      showNotice(
        "مێنیوی شێرکردن بەکارهێنرا. ناردنی ڕاستەقینە بۆ 10 هاوڕێ پشتڕاست ناکرێتەوە."
      );

    } else if (navigator.clipboard && window.isSecureContext) {

      await navigator.clipboard.writeText(snapURL);

      showNotice(
        "لینکەکە کۆپی کرا. دەتوانیت بۆ هاوڕێکانت بینێریت."
      );

    } else {

      window.prompt(
        "لینکی سناپ کۆپی بکە:",
        snapURL
      );

    }

  } catch (error) {

    if (error.name !== "AbortError") {
      showNotice("کێشەیەک لە شێرکردندا ڕوویدا.");
    }

  }

});

/* Timer */

function formatTime(seconds) {

  const mins = Math.floor(seconds / 60)
    .toString().padStart(2, "0");

  const secs = (seconds % 60)
    .toString().padStart(2, "0");

  return mins + ":" + secs;

}

function startTimer() {

  if (timerInterval) {
    clearInterval(timerInterval);
  }

  totalSeconds = Math.floor(Math.random() * 60) * 60 + 60;

  remainingSeconds = totalSeconds;

  const box = document.getElementById("timerBox");
  const timer = document.getElementById("timer");
  const bar = document.getElementById("progressBar");
  const sub = document.getElementById("timerSub");

  box.classList.add("show");

  timer.textContent = formatTime(remainingSeconds);

  sub.textContent = "تکایە چاوەڕوان بە.";

  bar.style.width = "100%";

  timerInterval = setInterval(() => {

    remainingSeconds--;

    timer.textContent = formatTime(
      Math.max(0, remainingSeconds)
    );

    bar.style.width =
      (Math.max(0, remainingSeconds) / totalSeconds * 100) + "%";

    if (remainingSeconds <= 0) {

      clearInterval(timerInterval);

      timerInterval = null;

      sub.textContent =
        "کاتی چاوەڕوانی تەواو بوو. هیچ سکۆرێکی ڕاستەقینە زیاد نەکراوە.";

    }

  }, 1000);

}

/* Request */

document.getElementById("request").addEventListener("click", () => {

  const username = document.getElementById("username")
    .value.trim();

  if (!username) {

    showNotice(
      "⚠️ تکایە سەرەتا یوسەرنەیمی Snapchat بنووسە."
    );

    document.getElementById("username").focus();

    return;

  }

  showNotice(
    "داواکاری دیمۆ بۆ @" +
    username +
    " بە بڕی " +
    selected +
    " دروست کرا."
  );

  startTimer();

});

</script>

</body>
</html>
