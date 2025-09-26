<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Tela de Xingamentos Engraçados</title>
  <style>
    body{
      margin:0;
      padding:0;
      background:#000;
      overflow:hidden;
      height:100vh;
      width:100vw;
      font-family:Arial, Helvetica, sans-serif;
    }
    .word{
      position:absolute;
      font-size:2rem;
      font-weight:bold;
      opacity:0;
      animation: fadeMove 5s linear forwards;
    }
    @keyframes fadeMove{
      0%{opacity:0; transform:translateY(20px) scale(0.8);}
      10%{opacity:1;}
      90%{opacity:1;}
      100%{opacity:0; transform:translateY(-40px) scale(1.2);}
    }
  </style>
</head>
<body>
  <script>
    const phrases = [
      'VTNC',
      'FALSA DO KRL',
      'VOU TROCAR DE AMIGA',
      'MT FALSIDADE',
      'CABEÇUDA',
      'N TOMA BANHO',
      'KRAY',
      'POHA!',
      'FEDORENTE',
      'SE FODA!'
    ];

    function randomColor(){
      const colors = ['#ff595e','#ffca3a','#8ac926','#1982c4','#6a4c93','#f72585','#3a86ff'];
      return colors[Math.floor(Math.random()*colors.length)];
    }

    function randomPosition(){
      const x = Math.random()*window.innerWidth*0.8;
      const y = Math.random()*window.innerHeight*0.8;
      return {x,y};
    }

    function spawn(){
      const div = document.createElement('div');
      div.className = 'word';
      div.textContent = phrases[Math.floor(Math.random()*phrases.length)];
      const pos = randomPosition();
      div.style.left = pos.x+ 'px';
      div.style.top = pos.y+ 'px';
      div.style.color = randomColor();
      document.body.appendChild(div);
      setTimeout(()=>div.remove(), 5000);
    }

    setInterval(spawn, 1000);
  </script>
</body>
</html>
