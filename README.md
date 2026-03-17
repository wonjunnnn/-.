<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>한자 암기왕(202204280 최원준)</title>
<style>
body { font-family: Arial; text-align: center; background:#0f172a; color:#fff; }
.container { max-width:500px; margin:auto; padding:20px; }
.card { background:#1e293b; padding:20px; border-radius:16px; margin:20px 0; }
button { padding:10px 20px; margin:5px; border:none; border-radius:10px; cursor:pointer; }
.correct { color:#22c55e; }
.wrong { color:#ef4444; }
.badge { background:#334155; padding:5px 10px; border-radius:10px; display:inline-block; margin:5px; }
</style>
</head>
<body>
<div class="container">
<h1>🔥 한자 암기왕(202204280 최원준)</h1>
<p id="level"></p>

<div id="menu">
<button onclick="startStudy()">학습</button>
<button onclick="startQuiz()">퀴즈</button>
<button onclick="startWrongMode()">오답만 학습</button>
</div>

<div id="study" style="display:none;">
<div class="card">
<h2 id="hanja"></h2>
<p id="meaning"></p>
<p id="story"></p>
<p id="emotion" class="badge"></p>
</div>
<button onclick="nextCard()">다음</button>
<button onclick="goMenu()">메뉴</button>
</div>

<div id="quiz" style="display:none;">
<div class="card">
<h2 id="q_hanja"></h2>
<div id="choices"></div>
</div>
<button onclick="goMenu()">메뉴</button>
</div>

</div>

<script>

// 🔥 100자 한자 데이터
const data = [
{hanja:"一",meaning:"한 일"},{hanja:"二",meaning:"두 이"},{hanja:"三",meaning:"석 삼"},
{hanja:"四",meaning:"넉 사"},{hanja:"五",meaning:"다섯 오"},{hanja:"六",meaning:"여섯 육"},
{hanja:"七",meaning:"일곱 칠"},{hanja:"八",meaning:"여덟 팔"},{hanja:"九",meaning:"아홉 구"},
{hanja:"十",meaning:"열 십"},{hanja:"人",meaning:"사람 인"},{hanja:"大",meaning:"큰 대"},
{hanja:"小",meaning:"작을 소"},{hanja:"山",meaning:"산 산"},{hanja:"水",meaning:"물 수"},
{hanja:"火",meaning:"불 화"},{hanja:"木",meaning:"나무 목"},{hanja:"金",meaning:"쇠 금"},
{hanja:"土",meaning:"흙 토"},{hanja:"日",meaning:"날 일"},{hanja:"月",meaning:"달 월"},
{hanja:"年",meaning:"해 년"},{hanja:"中",meaning:"가운데 중"},{hanja:"上",meaning:"위 상"},
{hanja:"下",meaning:"아래 하"},{hanja:"左",meaning:"왼 좌"},{hanja:"右",meaning:"오른 우"},
{hanja:"力",meaning:"힘 력"},{hanja:"心",meaning:"마음 심"},{hanja:"手",meaning:"손 수"},
{hanja:"足",meaning:"발 족"},{hanja:"目",meaning:"눈 목"},{hanja:"耳",meaning:"귀 이"},
{hanja:"口",meaning:"입 구"},{hanja:"見",meaning:"볼 견"},{hanja:"言",meaning:"말씀 언"},
{hanja:"車",meaning:"수레 차"},{hanja:"馬",meaning:"말 마"},{hanja:"魚",meaning:"물고기 어"},
{hanja:"鳥",meaning:"새 조"},{hanja:"雨",meaning:"비 우"},{hanja:"風",meaning:"바람 풍"},
{hanja:"電",meaning:"번개 전"},{hanja:"花",meaning:"꽃 화"},{hanja:"草",meaning:"풀 초"},
{hanja:"竹",meaning:"대나무 죽"},{hanja:"石",meaning:"돌 석"},{hanja:"王",meaning:"임금 왕"},
{hanja:"子",meaning:"아들 자"},{hanja:"女",meaning:"여자 녀"},{hanja:"學",meaning:"배울 학"},
{hanja:"校",meaning:"학교 교"},{hanja:"生",meaning:"날 생"},{hanja:"先",meaning:"먼저 선"},
{hanja:"友",meaning:"벗 우"},{hanja:"名",meaning:"이름 명"},{hanja:"文",meaning:"글월 문"},
{hanja:"字",meaning:"글자 자"},{hanja:"書",meaning:"글 서"},{hanja:"讀",meaning:"읽을 독"},
{hanja:"食",meaning:"먹을 식"},{hanja:"飮",meaning:"마실 음"},{hanja:"衣",meaning:"옷 의"},
{hanja:"住",meaning:"살 주"},{hanja:"行",meaning:"다닐 행"},{hanja:"來",meaning:"올 래"},
{hanja:"去",meaning:"갈 거"},{hanja:"出",meaning:"날 출"},{hanja:"入",meaning:"들 입"},
{hanja:"多",meaning:"많을 다"},{hanja:"少",meaning:"적을 소"},{hanja:"長",meaning:"길 장"},
{hanja:"短",meaning:"짧을 단"},{hanja:"高",meaning:"높을 고"},{hanja:"低",meaning:"낮을 저"},
{hanja:"新",meaning:"새 신"},{hanja:"古",meaning:"옛 고"},{hanja:"正",meaning:"바를 정"},
{hanja:"不",meaning:"아닐 불"},{hanja:"有",meaning:"있을 유"},{hanja:"無",meaning:"없을 무"},
{hanja:"愛",meaning:"사랑 애"},{hanja:"友",meaning:"벗 우"},{hanja:"家",meaning:"집 가"},
{hanja:"國",meaning:"나라 국"},{hanja:"民",meaning:"백성 민"},{hanja:"軍",meaning:"군사 군"},
{hanja:"休",meaning:"쉴 휴"},{hanja:"立",meaning:"설 립"},{hanja:"走",meaning:"달릴 주"},
{hanja:"開",meaning:"열 개"},{hanja:"閉",meaning:"닫을 폐"},{hanja:"買",meaning:"살 매"},
{hanja:"賣",meaning:"팔 매"},{hanja:"笑",meaning:"웃을 소"},{hanja:"哭",meaning:"울 곡"}
];

let index=0, exp=0, level=1;
let wrongNotes = JSON.parse(localStorage.getItem("wrongNotes")) || [];
let wrongMode=false, wrongQueue=[];

function save(){
 localStorage.setItem('hanjaData', JSON.stringify({exp,level,wrongNotes}));
}

function load(){
 let saved = JSON.parse(localStorage.getItem('hanjaData'));
 if(saved){ exp=saved.exp; level=saved.level; wrongNotes=saved.wrongNotes || []; }
 updateLevel();
}

function updateLevel(){
 if(exp>=100){ level++; exp=0; }
 level.innerText=`Lv.${level} | EXP:${exp}`;
 save();
}

function startStudy(){ hideAll(); study.style.display='block'; showCard(); }
function showCard(){
 let d=data[index];
 hanja.innerText=d.hanja;
 meaning.innerText=d.meaning;
 story.innerText="";
 emotion.innerText="";
}
function nextCard(){ index=(index+1)%data.length; showCard(); }

function startQuiz(){
 wrongMode=false;
 hideAll();
 quiz.style.display='block';
 nextQuiz();
}

function startWrongMode(){
 if(wrongNotes.length===0){ alert("오답 없음"); return; }
 wrongMode=true;
 wrongQueue=[...wrongNotes].sort((a,b)=>b.wrongCount-a.wrongCount);
 hideAll();
 quiz.style.display='block';
 nextWrongQuiz();
}

function nextQuiz(){
 let current = data[Math.floor(Math.random()*data.length)];
 renderQuestion(current);
}

function nextWrongQuiz(){
 if(wrongQueue.length===0){
   alert("오답 정복 완료 🔥");
   goMenu();
   return;
 }
 let current = wrongQueue[0];
 renderQuestion(current);
}

function renderQuestion(current){
 q_hanja.innerText=current.hanja;
 choices.innerHTML='';

 let options=[current.meaning];
 while(options.length<4){
   let rand = data[Math.floor(Math.random()*data.length)].meaning;
   if(!options.includes(rand)) options.push(rand);
 }
 options.sort(()=>Math.random()-0.5);

 options.forEach(opt=>{
   let btn=document.createElement('button');
   btn.innerText=opt;

   btn.onclick=()=>{
     if(opt===current.meaning){
       btn.className='correct';
       exp+=20;

       if(wrongMode){
         wrongNotes = wrongNotes.filter(q=>q.hanja!==current.hanja);
         wrongQueue.shift();
       }

     }else{
       btn.className='wrong';

       let found = wrongNotes.find(q=>q.hanja===current.hanja);
       if(found){
         found.wrongCount++;
       }else{
         wrongNotes.push({...current, wrongCount:1});
       }
     }

     updateLevel();
     localStorage.setItem("wrongNotes", JSON.stringify(wrongNotes));

     setTimeout(()=>{
       wrongMode ? nextWrongQuiz() : nextQuiz();
     },800);
   }

   choices.appendChild(btn);
 });
}

function goMenu(){ hideAll(); menu.style.display='block'; }
function hideAll(){ menu.style.display='none'; study.style.display='none'; quiz.style.display='none'; }

load();
</script>
</body>
</html>
