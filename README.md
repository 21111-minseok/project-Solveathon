# project-Solveathon
#lim super dangerous
#hong big 
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>한 자리 수 덧셈</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; min-height: 100vh; display: flex; align-items: center; justify-content: center;
    font-family: system-ui, -apple-system, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
    background: #fdf6e3; color: #333;
  }
  main { width: min(420px, 92vw); text-align: center; }
  h1 { font-size: 1.4rem; margin: 0 0 1rem; }
  .score { display: flex; justify-content: space-around; margin-bottom: 1rem; font-size: 1rem; }
  .problem {
    background: #fff; border-radius: 20px; padding: 1.5rem 1rem; box-shadow: 0 4px 12px rgba(0,0,0,.08);
    font-size: 3.2rem; font-weight: 700; letter-spacing: .05em;
  }
  .answer {
    display: inline-block; min-width: 2.2ch; border-bottom: 4px solid #e8a33d; color: #e8a33d;
  }
  .message { height: 2rem; margin: .8rem 0; font-size: 1.2rem; font-weight: 600; }
  .ok { color: #2e9d5b; } .no { color: #d9534f; }
  .pad { display: grid; grid-template-columns: repeat(3, 1fr); gap: .6rem; }
  button {
    font: inherit; font-size: 1.6rem; padding: .8rem 0; border: none; border-radius: 14px;
    background: #fff; box-shadow: 0 2px 6px rgba(0,0,0,.1); cursor: pointer;
  }
  button:active { transform: scale(.96); }
  button.check { background: #e8a33d; color: #fff; }
  button.clear { background: #eee; }
</style>
</head>
<body>
<main>
  <h1>한 자리 수 덧셈</h1>
  <div class="score">
    <span>맞힌 문제: <b id="correct">0</b></span>
    <span>푼 문제: <b id="total">0</b></span>
  </div>
  <div class="problem">
    <span id="a"></span> + <span id="b"></span> = <span class="answer" id="answer">&nbsp;</span>
  </div>
  <div class="message" id="message"></div>
  <div class="pad" id="pad"></div>
</main>
<script>
  const $ = (id) => document.getElementById(id);
  let a, b, input = "", correct = 0, total = 0, locked = false;

  function newProblem() {
    a = Math.floor(Math.random() * 10);
    b = Math.floor(Math.random() * 10);
    input = "";
    locked = false;
    $("a").textContent = a;
    $("b").textContent = b;
    render();
    $("message").textContent = "";
    $("message").className = "message";
  }

  function render() {
    $("answer").textContent = input === "" ? "\u00a0" : input;
  }

  function press(d) {
    if (locked || input.length >= 2) return;
    input += d;
    render();
  }

  function clearInput() {
    if (locked) return;
    input = "";
    render();
  }

  function check() {
    if (locked || input === "") return;
    total++;
    const msg = $("message");
    if (Number(input) === a + b) {
      correct++;
      msg.textContent = "정답이에요! 🎉";
      msg.className = "message ok";
      locked = true;
      setTimeout(newProblem, 900);
    } else {
      msg.textContent = "다시 해 볼까요?";
      msg.className = "message no";
      input = "";
      render();
    }
    $("correct").textContent = correct;
    $("total").textContent = total;
  }

  const keys = ["1","2","3","4","5","6","7","8","9","지우기","0","확인"];
  for (const k of keys) {
    const btn = document.createElement("button");
    btn.textContent = k;
    if (k === "확인") { btn.className = "check"; btn.onclick = check; }
    else if (k === "지우기") { btn.className = "clear"; btn.style.fontSize = "1.1rem"; btn.onclick = clearInput; }
    else btn.onclick = () => press(k);
    $("pad").appendChild(btn);
  }

  document.addEventListener("keydown", (e) => {
    if (/^[0-9]$/.test(e.key)) press(e.key);
    else if (e.key === "Enter") check();
    else if (e.key === "Backspace") clearInput();
  });

  newProblem();
</script>
</body>
</html>
