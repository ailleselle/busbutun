# busbutun
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Question</title>
<style>
body{
  margin:0;
  font-family:Arial;
  background:#0f0c29;
  color:white;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  text-align:center;
  overflow:hidden;
}
.screen{display:none;}
.show{display:block;}

button{
  margin:10px;
  padding:12px 20px;
  border:none;
  border-radius:12px;
  background:#ff6ec7;
  color:white;
  font-size:16px;
}

#noBtn{position:relative;}
</style>
</head>
<body>

<div id="s1" class="screen show">
  <h2>У меня есть для тебя один вопрос...</h2>
  <button onclick="next(2)">Дальше</button>
</div>

<div id="s2" class="screen">
  <h2>Ты готов?</h2>
  <button onclick="next(3)">Да</button>
  <button id="noBtn">Нет</button>
</div>

<div id="s3" class="screen">
  <h2>Кто ты для меня?</h2>
  <button onclick="wrong()">Друг</button>
  <button onclick="wrong()">Знакомый</button>
  <button onclick="wrong()">Случайный</button>
</div>

<div id="s4" class="screen">
  <h2>Неправильный ответ...</h2>
</div>

<div id="s5" class="screen">
  <h2>Ты — очень важный человек для меня 💖</h2>
</div>

<script>
function next(n){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('show'));
  document.getElementById('s'+n).classList.add('show');
}

function wrong(){
  next(4);
  setTimeout(()=>next(5),2000);
}

const noBtn = document.getElementById('noBtn');
noBtn.addEventListener('click',()=>{
  noBtn.style.position='absolute';
  noBtn.style.left=Math.random()*80+'%';
  noBtn.style.top=Math.random()*80+'%';
});
</script>

</body>
</html>
