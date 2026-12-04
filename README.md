<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Кликер</title>
<style>
  html, body {
    margin: 0;
    height: 100%;
    background: linear-gradient(135deg, #1e1e2f, #2d2d44);
    font-family: Arial, sans-serif;
    overflow: hidden;
    touch-action: manipulation; /* убирает задержку и зум при тапе */
    -webkit-tap-highlight-color: transparent;
    user-select: none;
  }
  #counter {
    color: #fff;
    font-size: 48px;
    text-align: center;
    padding-top: 12vh;
    text-shadow: 0 2px 10px rgba(0,0,0,.5);
  }
  #counter small {
    display: block;
    font-size: 16px;
    opacity: .7;
  }
  #tapzone {
    position: absolute;
    inset: 0;              /* тапать можно по всему экрану */
    cursor: pointer;
  }
  .pop {
    position: absolute;
    color: #ffd76e;
    font-size: 22px;
    font-weight: bold;
    pointer-events: none;
    animation: fly 0.8s ease-out forwards;
  }
  @keyframes fly {
    to { transform: translateY(-80px); opacity: 0; }
  }
  .ring {
    position: absolute;
    border: 2px solid rgba(255,255,255,.7);
    border-radius: 50%;
    pointer-events: none;
    animation: ring 0.5s ease-out forwards;
  }
  @keyframes ring {
    from { width: 10px; height: 10px; opacity: 1; }
    to   { width: 90px; height: 90px; opacity: 0; }
  }
</style>
</head>
<body>

<div id="counter">0<small>тапов</small></div>
<div id="tapzone"></div>

<script>
  let count = +(localStorage.getItem('clicks') || 0);
  const counter = document.getElementById('counter');
  const tapzone = document.getElementById('tapzone');
  render();

  function render() {
    counter.innerHTML = count + '<small>тапов</small>';
  }

  tapzone.addEventListener('pointerdown', e => {
    count++;
    localStorage.setItem('clicks', count);
    render();

    // всплывающее "+1"
    const pop = document.createElement('div');
    pop.className = 'pop';
    pop.textContent = '+1';
    pop.style.left = (e.clientX - 10) + 'px';
    pop.style.top = (e.clientY - 30) + 'px';
    document.body.appendChild(pop);
    setTimeout(() => pop.remove(), 800);

    // расходящееся колечко
    const ring = document.createElement('div');
    ring.className = 'ring';
    ring.style.left = (e.clientX - 5) + 'px';
    ring.style.top = (e.clientY - 5) + 'px';
    document.body.appendChild(ring);
    setTimeout(() => ring.remove(), 500);
  });
</script>

</body>
</html>
