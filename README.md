# new-2027
index.html

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<meta name="theme-color" content="#090d18">
<title>NEW ME 2027</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090d18;color:#f5f7ff;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;padding-bottom:90px}
header{padding:28px 20px 16px}
small,.muted{color:#929bb1}
h1{font-size:27px;margin:5px 0}
h2{font-size:19px;margin:8px 0 14px}
p{color:#aab3c8}
main{padding:0 16px}
.card{background:#151c2d;border:1px solid #252e43;border-radius:18px;padding:17px;margin:12px 0}
.hero{background:linear-gradient(135deg,#263c70,#18243e)}
.stats{display:flex;justify-content:space-between;gap:12px}
.stat{flex:1;background:#ffffff12;padding:13px;border-radius:13px}
.stat strong{font-size:23px;display:block}
.progress{height:8px;background:#303b54;border-radius:20px;overflow:hidden;margin-top:12px}
.progress span{display:block;height:100%;background:#83a8ff;width:0;transition:.2s}
.task{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid #293247}
.task:last-child{border:0}
.task input{width:20px;height:20px;accent-color:#83a8ff}
.task.done label{text-decoration:line-through;color:#8490a8}
button{border:0;border-radius:12px;padding:12px 15px;background:#779cff;color:#071020;font-weight:700;font-size:14px}
button.secondary{background:#29344b;color:#eaf0ff}
input,select{background:#0d1423;color:white;border:1px solid #34405a;border-radius:10px;padding:12px;min-width:0}
.field{display:flex;gap:8px;margin-top:10px}
.field input{flex:1;width:50%}
nav{position:fixed;bottom:0;left:0;right:0;background:#111827;border-top:1px solid #293247;display:flex;justify-content:space-around;padding:9px 3px calc(9px + env(safe-area-inset-bottom));z-index:5}
nav button{background:transparent;color:#9da9c2;padding:8px 5px;font-size:11px;flex:1}
nav button.active{color:#91b0ff}
.page{display:none}.page.active{display:block}
.big{font-size:30px;font-weight:800}
</style>
</head>
<body>
<header>
 <small>ТВОЙ ПЕРСОНАЛЬНЫЙ ПЛАН</small>
 <h1>NEW ME <span style="color:#91b0ff">2027</span></h1>
 <div class="muted" id="today"></div>
</header>
<main>
<section class="page active" id="home">
 <div class="card hero">
  <small>ТВОЙ ПРОГРЕСС СЕГОДНЯ</small>
  <div class="stats" style="margin-top:12px">
   <div class="stat"><strong id="percent">0%</strong><small>Выполнено</small></div>
   <div class="stat"><strong id="xp">0 XP</strong><small>Твой опыт</small></div>
   <div class="stat"><strong id="streak">0</strong><small>Серия дней</small></div>
  </div>
  <div class="progress"><span id="bar"></span></div>
 </div>
 <div class="card">
  <h2>☀️ Утро</h2><div id="morning"></div>
 </div>
 <div class="card">
  <h2>📚 День</h2><div id="day"></div>
 </div>
 <div class="card">
  <h2>🌙 Вечер</h2><div id="evening"></div>
 </div>
</section>
<section class="page" id="habits">
 <h2>Мои привычки</h2>
 <div class="card"><div id="habitList"></div>
 <div class="field"><input id="habitName" placeholder="Новая привычка"><button onclick="addHabit()">Добавить</button></div></div>
</section>
<section class="page" id="english">
 <h2>🇬🇧 Английский — 20 минут</h2>
 <div class="card">
  <p>Ежедневная практика</p>
  <div class="task"><input type="checkbox" id="eng1" onchange="saveExtra()"><label for="eng1">5–10 новых слов</label></div>
  <div class="task"><input type="checkbox" id="eng2" onchange="saveExtra()"><label for="eng2">Грамматика или упражнения</label></div>
  <div class="task"><input type="checkbox" id="eng3" onchange="saveExtra()"><label for="eng3">Видео, чтение или разговор</label></div>
  <p class="muted">Главное — заниматься регулярно, а не идеально.</p>
 </div>
</section>
<section class="page" id="sport">
 <h2>💪 Спорт</h2>
 <div class="card">
  <h2>План недели</h2>
  <p>Понедельник — тренировка A</p><p>Вторник — прогулка или активность</p>
  <p>Среда — тренировка B</p><p>Четверг — восстановление</p>
  <p>Пятница — тренировка A</p><p>Суббота — прогулка</p><p>Воскресенье — отдых</p>
 </div>
 <div class="card"><h2>Тренировка A</h2><p>Приседания — 2×10–12</p><p>Отжимания от опоры — 2×8–12</p><p>Ягодичный мост — 2×12–15</p><p>Выпады назад — 2×8 на ногу</p><p>Планка — 2×15–25 секунд</p></div>
 <div class="card"><h2>Тренировка B</h2><p>Приседания с паузой — 2×10</p><p>Отжимания от опоры — 2×8–12</p><p>Bird Dog — 2×10</p><p>Dead Bug — 2×10</p><p>W-разведения — 2×10</p></div>
</section>
<section class="page" id="money">
 <h2>💰 Мои финансы</h2>
 <div class="card"><small>Баланс записей</small><div class="big" id="balance">0 zł</div>
 <div class="field"><input id="amount" type="number" placeholder="Сумма zł"><select id="kind"><option value="in">Доход</option><option value="out">Расход</option></select></div>
 <div class="field"><input id="note" placeholder="Например, карманные деньги"><button onclick="addMoney()">Добавить</button></div></div>
 <div class="card"><h2>История</h2><div id="transactions"></div></div>
</section>
<section class="page" id="stats">
 <h2>📊 Моя статистика</h2>
 <div class="card"><div class="stats"><div><div class="big" id="doneCount">0</div><small>Задач выполнено</small></div><div><div class="big" id="habitCount">0</div><small>Привычек создано</small></div></div></div>
 <div class="card"><h2>🏆 Уровень</h2><div class="big" id="level">1</div><p id="levelText">Начало твоего пути</p></div>
 <div class="card"><h2>Резервная копия</h2><p>Сохрани свои данные в файл или восстанови их.</p>
 <button onclick="backup()">Экспорт данных</button>
 <div class="field"><input type="file" id="restoreFile" accept="application/json"><button class="secondary" onclick="restore()">Импорт</button></div></div>
</section>
</main>
<nav>
 <button class="active" onclick="show('home',this)">🏠<br>Главная</button>
 <button onclick="show('habits',this)">✅<br>Привычки</button>
 <button onclick="show('english',this)">🇬🇧<br>English</button>
 <button onclick="show('sport',this)">💪<br>Спорт</button>
 <button onclick="show('money',this)">💰<br>Финансы</button>
 <button onclick="show('stats',this)">📊<br>Прогресс</button>
</nav>
<script>
const defaults={
 morning:["Встать в 06:00","Заправить кровать","Почистить зубы","Умыться и уход за лицом","Позавтракать","Собраться на учёбу"],
 day:["Учёба","Пообедать","Английский — 20 минут","Домашние задания","Тренировка или прогулка"],
 evening:["Поужинать","Принять душ","Почистить зубы","Уход за лицом","Подготовить одежду и вещи","Убрать телефон и лечь спать около 22:00"]
};
const key='newme2027';
let data=JSON.parse(localStorage.getItem(key)||'null')||{checks:{},habits:[],money:[],xp:0,streak:0,lastDay:''};
let date=new Date().toLocaleDateString('sv-SE');
document.getElementById('today').textContent=new Date().toLocaleDateString('ru-RU',{weekday:'long',day:'numeric',month:'long'});
function save(){localStorage.setItem(key,JSON.stringify(data));render()}
function checked(id){return !!data.checks[date+'_'+id]}
function taskList(id,arr,target){
 document.getElementById(target).innerHTML=arr.map((t,i)=>{let k=id+i;return `<div class="task ${checked(k)?'done':''}"><input type="checkbox" ${checked(k)?'checked':''} onchange="toggle('${k}')"><label>${t}</label></div>`}).join('');
}
function toggle(k){let key2=date+'_'+k;data.checks[key2]=!data.checks[key2];if(data.checks[key2])data.xp+=10;else data.xp=Math.max(0,data.xp-10);save()}
function addHabit(){let v=document.getElementById('habitName').value.trim();if(!v)return;data.habits.push(v);document.getElementById('habitName').value='';save()}
function addMoney(){let a=Number(document.getElementById('amount').value),n=document.getElementById('note').value.trim(),k=document.getElementById('kind').value;if(a<=0)return;data.money.unshift({a,n,k});document.getElementById('amount').value='';document.getElementById('note').value='';save()}
function saveExtra(){save()}
function show(id,btn){document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));document.getElementById(id).classList.add('active');document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));btn.classList.add('active')}
function backup(){let b=new Blob([JSON.stringify(data,null,2)],{type:'application/json'}),u=URL.createObjectURL(b),a=document.createElement('a');a.href=u;a.download='new-me-backup.json';a.click();URL.revokeObjectURL(u)}
function restore(){let f=document.getElementById('restoreFile').files[0];if(!f)return;let r=new FileReader();r.onload=()=>{try{data=JSON.parse(r.result);save();alert('Данные восстановлены!')}catch(e){alert('Не удалось прочитать файл')}};r.readAsText(f)}
function render(){
 taskList('m',defaults.morning,'morning');taskList('d',defaults.day,'day');taskList('e',defaults.evening,'evening');
 document.getElementById('habitList').innerHTML=data.habits.map((h,i)=>`<div class="task"><span style="flex:1">${h}</span><button class="secondary" onclick="removeHabit(${i})">Удалить</button></div>`).join('');
 let total=Object.values(defaults).flat().length,done=Object.keys(data.checks).filter(k=>k.startsWith(date+'_')&&data.checks[k]).length,p=Math.round(done/total*100);
 document.getElementById('percent').textContent=p+'%';document.getElementById('bar').style.width=p+'%';
 document.getElementById('xp').textContent=data.xp+' XP';document.getElementById('streak').textContent=data.streak;
 document.getElementById('doneCount').textContent=done;document.getElementById('habitCount').textContent=data.habits.length;
 document.getElementById('level').textContent=Math.floor(data.xp/100)+1;document.getElementById('levelText').textContent='До следующего уровня: '+(100-data.xp%100)+' XP';
 let bal=data.money.reduce((s,x)=>s+(x.k==='in'?x.a:-x.a),0);document.getElementById('balance').textContent=bal.toFixed(2)+' zł';
 document.getElementById('transactions').innerHTML=data.money.map(x=>`<div class="task"><span style="flex:1">${x.n||'Запись'}</span><b style="color:${x.k==='in'?'#86d6a5':'#ff9999'}">${x.k==='in'?'+':'−'}${x.a} zł</b></div>`).join('')||'<p>Пока записей нет.</p>';
}
function removeHabit(i){data.habits.splice(i,1);save()}
render();
</script>
</body>
</html>
