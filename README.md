
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>To My Beloved One ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Dancing+Script:wght@600;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}

body{
 font-family:'Poppins',sans-serif;
 color:white;
 background:linear-gradient(-45deg,#17040c,#541027,#260817,#7c1c3b);
 background-size:400% 400%;
 animation:background 8s ease infinite;
 overflow-x:hidden;
}

@keyframes background{
 0%{background-position:0% 50%}
 50%{background-position:100% 50%}
 100%{background-position:0% 50%}
}

.container{
 width:90%;
 max-width:950px;
 margin:auto;
}

header{
 text-align:center;
 padding:35px 10px;
 font-family:'Dancing Script',cursive;
 font-size:30px;
 color:#ffb3ca;
}

.hero{
 min-height:85vh;
 display:flex;
 flex-direction:column;
 justify-content:center;
 align-items:center;
 text-align:center;
 padding:30px 10px;
}

.eyebrow{
 color:#ffb2c9;
 letter-spacing:5px;
 font-size:12px;
}

h1{
 font-family:'Playfair Display',serif;
 font-size:clamp(35px,7vw,65px);
 margin:25px 0;
 text-shadow:0 0 25px #ff638b;
}

.script{
 font-family:'Dancing Script',cursive;
 font-size:35px;
 color:#ffb5c9;
}

.hero p{
 max-width:680px;
 line-height:2;
 color:#f5dce5;
}

.eyes{
 display:flex;
 gap:22px;
 margin:35px;
}

.eye{
 width:40px;
 height:22px;
 background:white;
 border-radius:50%;
 position:relative;
 animation:blink 1s infinite;
}

.eye:after{
 content:"";
 position:absolute;
 width:13px;
 height:13px;
 background:#381020;
 border-radius:50%;
 left:14px;
 top:4px;
}

@keyframes blink{
 0%,44%,48%,100%{transform:scaleY(1)}
 46%{transform:scaleY(.08)}
}

button{
 border:none;
 cursor:pointer;
 border-radius:40px;
 padding:14px 30px;
 font-size:16px;
 font-weight:600;
 transition:.3s;
}

button:hover{
 transform:translateY(-4px);
 box-shadow:0 0 25px #ff8eac;
}

.primary{
 background:linear-gradient(120deg,#ffb1c7,#d83c6b);
 color:#360a1b;
}

.secondary{
 background:#ffffff15;
 border:1px solid #ffffff75;
 color:white;
}

section{
 padding:65px 0;
}

.card{
 padding:35px;
 background:#ffffff0c;
 border:1px solid #ffffff25;
 border-radius:25px;
 backdrop-filter:blur(10px);
 box-shadow:0 15px 50px #0004;
}

.kicker{
 color:#ffabc2;
 letter-spacing:4px;
 font-size:12px;
 text-transform:uppercase;
}

h2{
 font-family:'Playfair Display',serif;
 font-size:clamp(28px,5vw,42px);
 margin:15px 0 22px;
}

.card p{
 line-height:2;
 color:#f5dce5;
 margin:15px 0;
}

.center{text-align:center}

.grid{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:15px;
 margin-top:25px;
}

.memory{
 background:#ffffff0b;
 border:1px solid #ffffff22;
 padding:25px 15px;
 border-radius:20px;
}

.memory .emoji{
 font-size:35px;
}

.memory h3{
 margin:12px 0;
 font-family:'Playfair Display',serif;
}

.memory p{
 font-size:13px;
}

.quote{
 font-family:'Dancing Script',cursive;
 font-size:30px;
 color:#ffb4ca;
 line-height:1.6;
 margin:20px 0;
}

.final{
 text-align:center;
 padding-bottom:100px;
}

.final p{
 line-height:2;
 color:#f5dce5;
 max-width:700px;
 margin:auto;
}

.buttons{
 display:flex;
 justify-content:center;
 gap:20px;
 flex-wrap:wrap;
 margin-top:35px;
}

.buttons button{
 min-width:140px;
}

footer{
 text-align:center;
 padding:25px;
 color:#ffb6c9;
 border-top:1px solid #ffffff20;
}

/* Floating hearts */

.heart{
 position:fixed;
 bottom:-40px;
 pointer-events:none;
 animation:float 8s linear forwards;
 z-index:2;
}

@keyframes float{
 to{
 transform:translateY(-110vh) rotate(360deg);
 opacity:0;
 }
}

/* Popups */

.popup{
 position:fixed;
 inset:0;
 display:none;
 justify-content:center;
 align-items:center;
 background:#080208dc;
 backdrop-filter:blur(10px);
 z-index:10;
 padding:15px;
}

.popup.active{
 display:flex;
 animation:fade .4s;
}

@keyframes fade{
 from{opacity:0}
 to{opacity:1}
}

.popup-content{
 background:linear-gradient(145deg,#63152f,#230815);
 border:1px solid #ffb3ca70;
 border-radius:25px;
 padding:35px;
 width:100%;
 max-width:620px;
 max-height:85vh;
 overflow-y:auto;
 text-align:center;
 box-shadow:0 0 50px #ff416b40;
 animation:appear .4s;
}

@keyframes appear{
 from{transform:scale(.85) translateY(20px)}
 to{transform:scale(1) translateY(0)}
}

.popup-content h2{
 color:#ffc0d2;
}

.popup-content p{
 white-space:pre-line;
 line-height:1.9;
 color:#f9e1e9;
 text-align:left;
 margin:20px 0;
}

.popup-content .heart-icon{
 font-size:38px;
}

@media(max-width:650px){
 .grid{grid-template-columns:1fr}
 .card{padding:23px}
 .popup-content{padding:25px 20px}
 .script{font-size:27px}
}
</style>
</head>

<body>

<header>With Love, Always ❤️</header>

<main>

<div class="hero container">
 <div class="eyebrow">A MESSAGE FROM MY HEART</div>

 <div class="script">To My Beloved One ❤️</div>

 <h1>I Don't Want Us To Be Strangers, So...</h1>

 <p>
 I made this little space to say what I sometimes struggle
 to put into words. Please read it whenever you feel
 comfortable. There is no pressure, only honesty and love.
 </p>

 <div class="eyes">
  <div class="eye"></div>
  <div class="eye"></div>
 </div>

 <button class="primary" onclick="document.getElementById('apology').scrollIntoView({behavior:'smooth'})">
 Read My Heart ❤️
 </button>
</div>

<section class="container" id="apology">
 <div class="card">
  <div class="kicker">First, I want to say</div>
  <h2>I'm Truly Sorry. ❤️</h2>

  <p>
  I know I have hurt you, and I don't want to dismiss
  or make excuses for any of it. I understand that
  words alone cannot undo what happened or instantly
  make everything feel okay again.
  </p>

  <p>
  I am sorry for the moments when I made you feel
  unheard, hurt, or unsure of us.
  </p>

  <p>
  I have been thinking about my actions and the ways
  I could have handled things better. I want to become
  more patient, understanding, and thoughtful.
  Not just say that I have changed, but show it
  consistently through the way I treat you.
  </p>

  <p>
  I know rebuilding trust takes time, and I am willing
  to be patient and take responsibility for my part.
  </p>

  <p>
  I care about you deeply. I miss the comfort of being
  able to talk, laugh, and share little moments with you.
  I don't expect you to forget the hurt. I only hope that,
  when you're ready, we can have an honest conversation
  and understand each other a little better.
  </p>
 </div>
</section>

<section class="container">
 <div class="card center">
  <div class="kicker">What I still cherish</div>
  <h2>The Little Things Mean The Most</h2>

  <div class="grid">
   <div class="memory">
    <div class="emoji">🌹</div>
    <h3>Your Presence</h3>
    <p>Even an ordinary moment feels special when I get to share it with you.</p>
   </div>

   <div class="memory">
    <div class="emoji">💗</div>
    <h3>Our Conversations</h3>
    <p>The silly talks, the honest ones, and all the little things in between.</p>
   </div>

   <div class="memory">
    <div class="emoji">🧸</div>
    <h3>Your Smile</h3>
    <p>I hope life gives you more reasons to smile, feel safe, and be happy.</p>
   </div>
  </div>
 </div>
</section>

<section class="container">
 <div class="card">
  <div class="kicker">A promise I want to live by</div>
  <h2>Not Perfect Words, Better Actions.</h2>

  <div class="grid">
   <div class="memory">
    <h3>❤️ I'll Listen More</h3>
    <p>Your feelings deserve to be heard without interruption or defensiveness.</p>
   </div>

   <div class="memory">
    <h3>🌷 I'll Respect Your Space</h3>
    <p>I won't rush you or expect you to be ready before you are.</p>
   </div>

   <div class="memory">
    <h3>✨ I'll Keep Growing</h3>
    <p>Change should be something you can notice over time, not just something I promise today.</p>
   </div>
  </div>
 </div>
</section>

<section class="container">
 <div class="card center">
  <div class="kicker">If we get another chance</div>
  <h2>We Can Take It One Step At A Time.</h2>

  <div class="quote">
  "A fresh beginning doesn't need to be perfect.
  It just needs honesty, patience, and two people
  willing to understand."
  </div>

  <p>
  I'd love for us to make new memories, find reasons
  to laugh together again, and make space for the things
  that make us both feel cared for.
  </p>
 </div>
</section>

<section class="container final">
 <div class="kicker">One thing I'd like to ask</div>

 <h2>Can We Spend A Little Time Together And See Where Things Go?</h2>

 <p>
 I know you may need more time, and I respect that.
 Whatever your answer is, I want you to feel safe,
 heard, and free to choose what is right for you.
 </p>

 <div class="buttons">
  <button class="primary" onclick="showYes()">YES ❤️</button>
  <button class="secondary" onclick="showNo()">NO ❤️</button>
 </div>

 <p style="margin-top:25px;font-size:13px">
 No pressure. Your feelings matter to me. ❤️
 </p>
</section>

</main>

<footer>
 Made with a sincere heart ❤️
</footer>

<!-- Opening popup -->

<div class="popup active" id="welcome">
 <div class="popup-content">
  <div class="heart-icon">❤️</div>
  <h2>To My Beloved One ❤️</h2>

  <p style="text-align:center">
  How are youu? I know I have hurt you a lot,
  and I am truly sorry. I wish I could take away
  the pain I caused. I hope you can give me one
  more chance to show you that I can be more
  understanding, patient, and caring.

  I love youu alott.
  </p>

  <button class="primary" onclick="closeWelcome()">
   Continue ❤️
  </button>

  <p style="text-align:center;font-size:12px">
   This popup closes automatically after 30 seconds.
  </p>
 </div>
</div>

<!-- YES / NO popup -->

<div class="popup" id="response">
 <div class="popup-content">
  <div class="heart-icon">💗</div>
  <h2 id="popupTitle"></h2>
  <p id="popupMessage"></p>

  <button class="primary" onclick="closeResponse()">
   Close ❤️
  </button>
 </div>
</div>

<script>

/* Opening popup: 30 seconds */

let welcomeTimer=setTimeout(closeWelcome,30000);

function closeWelcome(){
 document.getElementById('welcome').classList.remove('active');
 clearTimeout(welcomeTimer);
}

/* YES message */

const yesMessage = `Thank you for saying yes. You honestly have no idea how happy that makes me. It means a lot to me that you're willing to give us a little time together.

I will love to spend time with you and fix this i wish things get better after this .I will make sure you will be never regretting the choice you made . Honestly, I'd be happy having you beside me, talking about little things, listening to you, making you laugh, and creating a beautiful memory together. I just want us to enjoy each other's company and feel happy again.

Let's choose somewhere we both feel comfortable, take things slowly, and enjoy every little moment together.

I don't expect everything to become perfect overnight. I just want this to be a fresh beginning for us—not just through words, but through my actions. I want to show you how much you mean to me and how genuinely I care about you.

I'm really looking forward to spending that time with you. ❤️`;

/* NO message */

const noMessage = `I know you may need more time, or perhaps going out together doesn't feel right for you at the moment. I respect that.

All I want is that we would have a little time spent together where we could think about us in a relaxed way. I know you are hurt, but I will take responsibility to heal youu. I have become a more understanding person than before. I hope you will understand my feelings for youu and how much I love youuu.

What matters to me is that you feel safe, heard, and comfortable. I will give you the space you need, and if you ever feel ready to talk or make a plan together, I would be glad to listen.

No rush, no pressure—your feelings matter to me. ❤️

I will be waiting for youu. ❤️`;

/* Show the selected message */

function showYes(){
 showPopup('You Just Made Me Smile! ❤️',yesMessage);
}

function showNo(){
 showPopup('I Understand ❤️',noMessage);
}

function showPopup(title,message){
 document.getElementById('popupTitle').textContent=title;
 document.getElementById('popupMessage').textContent=message;
 document.getElementById('response').classList.add('active');
}

function closeResponse(){
 document.getElementById('response').classList.remove('active');
}

/* Background transitions */

const backgrounds=[
 'linear-gradient(-45deg,#17040c,#541027,#260817,#7c1c3b)',
 'linear-gradient(-45deg,#260817,#761c3c,#3b1029,#17040c)',
 'linear-gradient(-45deg,#350b20,#811e42,#220813,#60152e)'
];

let backgroundIndex=0;

setInterval(()=>{
 backgroundIndex=(backgroundIndex+1)%backgrounds.length;
 document.body.style.background=backgrounds[backgroundIndex];
},2500);

/* Floating hearts */

function createHeart(){
 const heart=document.createElement('div');
 heart.className='heart';

 const symbols=['❤️','💗','💕','🌹','✨'];
 heart.textContent=symbols[Math.floor(Math.random()*symbols.length)];

 heart.style.left=Math.random()*100+'vw';
 heart.style.fontSize=(15+Math.random()*20)+'px';
 heart.style.animationDuration=(6+Math.random()*4)+'s';

 document.body.appendChild(heart);

 setTimeout(()=>heart.remove(),10000);
}

setInterval(createHeart,900);

</script>

</body>
</html>
