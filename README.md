<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#170d1c">
<title>إلى سارة ❤️</title>
<style>
  *{box-sizing:border-box}
  body{margin:0;min-height:100vh;overflow-x:hidden;color:#fff7fb;
    font-family:Tahoma,Arial,sans-serif;background:radial-gradient(ellipse at 50% 35%,#48213d 0,#241328 48%,#100b17 100%);
    display:flex;align-items:center;justify-content:center;text-align:center}
  .stars,.stars:before,.stars:after{position:fixed;inset:0;pointer-events:none;content:"";
    background-image:radial-gradient(2px 2px at 20% 30%,#fff9 50%,transparent 60%),radial-gradient(1px 1px at 70% 20%,#fff8 50%,transparent 60%),radial-gradient(2px 2px at 85% 75%,#fff7 50%,transparent 60%),radial-gradient(1px 1px at 35% 80%,#fff8 50%,transparent 60%);
    background-size:240px 220px;animation:twinkle 5s ease-in-out infinite alternate}
  .stars:before{transform:translate(80px,40px);opacity:.5;animation-delay:-2s}
  @keyframes twinkle{to{opacity:.35;transform:translateY(-8px)}}
  main{width:min(94vw,560px);padding:28px 16px 36px;position:relative;z-index:1}
  .date{letter-spacing:3px;color:#f4b8d6;font-size:13px;margin-bottom:8px}
  h1{font-size:clamp(28px,7vw,42px);margin:0;color:#ffe4f0;text-shadow:0 0 22px #ff83bd66}
  .hint{color:#e9c9dc;margin:10px 0 0;font-size:15px}
  .scene{height:340px;position:relative;margin:0 auto;perspective:850px;cursor:pointer;outline:none}
  .bouquet{position:absolute;inset:0;transform-style:preserve-3d;animation:float 4s ease-in-out infinite}
  @keyframes float{0%,100%{transform:translateY(5px) rotateY(-5deg)}50%{transform:translateY(-9px) rotateY(5deg)}}
  .wrap{position:absolute;width:230px;height:170px;left:50%;top:158px;transform:translateX(-50%) rotateX(-8deg);
    background:linear-gradient(120deg,#f7d6e5,#c978a1 48%,#8e456e);clip-path:polygon(12% 0,88% 0,100% 100%,0 100%);
    filter:drop-shadow(0 18px 14px #0008);border-radius:8px}
  .wrap:after{content:"";position:absolute;left:0;right:0;top:0;height:100%;background:linear-gradient(90deg,#ffffff55,transparent 35%,#6d234b33 70%,#fff3)}
  .ribbon{position:absolute;z-index:5;left:50%;top:258px;transform:translateX(-50%);width:74px;height:25px;border-radius:50%;
    border:7px solid #f7bfd8;box-shadow:0 3px 8px #48152f}
  .ribbon:before,.ribbon:after{content:"";position:absolute;top:-4px;width:28px;height:27px;border:6px solid #f7bfd8}
  .ribbon:before{right:48px;border-radius:80% 20% 70% 30%;transform:rotate(25deg)}
  .ribbon:after{left:48px;border-radius:20% 80% 30% 70%;transform:rotate(-25deg)}
  .stem{position:absolute;width:5px;height:145px;left:50%;top:110px;background:linear-gradient(90deg,#285b3e,#70a66b,#214b35);
    transform-origin:top;border-radius:5px;box-shadow:0 0 5px #6a9b6b}
  .leaf{position:absolute;width:54px;height:23px;background:linear-gradient(135deg,#8fc47c,#24583c);
    border-radius:100% 0 100% 0;top:188px;left:calc(50% - 51px);transform:rotate(-25deg);box-shadow:inset 0 1px 3px #ffffff55}
  .leaf.two{left:calc(50% + 1px);top:204px;transform:scaleX(-1) rotate(-25deg)}
  .flower{position:absolute;left:50%;top:70px;width:90px;height:100px;transform:translateX(-50%) rotateX(-8deg);transform-style:preserve-3d}
  .petal{position:absolute;bottom:10px;left:50%;width:37px;height:69px;margin-left:-18px;
    border-radius:55% 55% 42% 42%;transform-origin:50% 95%;
    background:linear-gradient(145deg,#ffd2e5 0%,#f18bb8 48%,#c74382 100%);
    box-shadow:inset -5px -5px 10px #9c2b6255,inset 4px 3px 8px #fff8,0 5px 12px #6d164655}
  .p1{transform:rotate(-43deg) rotateY(-20deg) translateZ(3px)}
  .p2{transform:rotate(-21deg) translateZ(12px)}
  .p3{transform:rotate(0deg) translateZ(19px);height:76px}
  .p4{transform:rotate(21deg) translateZ(12px)}
  .p5{transform:rotate(43deg) rotateY(20deg) translateZ(3px)}
  .flower.small{transform:translateX(-50%) scale(.72);top:102px;left:31%}
  .flower.small.right{left:69%;top:96px;transform:translateX(-50%) scale(.78) rotateY(15deg)}
  .flower.small .petal{background:linear-gradient(145deg,#ffe0ec,#ee9bc1 55%,#bd4b86)}
  .center{position:absolute;z-index:3;left:50%;top:47px;width:18px;height:18px;border-radius:50%;transform:translateX(-50%);
    background:radial-gradient(circle at 35% 30%,#fff1b7,#f4a94f 55%,#b85b32);box-shadow:0 0 9px #ffd18b}
  .scene:focus-visible{filter:drop-shadow(0 0 12px #ff9bc9)}
  .petal-fall{position:fixed;top:-30px;color:#f5a6c9;opacity:.8;animation:fall linear infinite;pointer-events:none}
  @keyframes fall{to{transform:translate(50px,110vh) rotate(540deg);opacity:0}}
  .card{margin:0 auto;max-height:0;opacity:0;overflow:hidden;transform:translateY(12px);
    transition:max-height 1s ease,opacity .8s ease,transform .8s ease;
    background:linear-gradient(145deg,#ffffff14,#ffffff08);border:1px solid #f8c5df55;border-radius:22px;
    padding:0 22px;box-shadow:0 15px 45px #0004;backdrop-filter:blur(10px)}
  .card.show{max-height:420px;opacity:1;transform:translateY(0);padding:23px 22px;margin-top:8px}
  .card p{line-height:2.05;margin:7px 0;color:#ffedf5;font-size:15px}
  .card .sign{color:#ffb7d6;font-weight:bold;font-size:18px}
  button{margin-top:18px;border:1px solid #f6bdd8;background:#f6bdd8;color:#431b34;
    border-radius:30px;padding:11px 24px;font-size:15px;font-weight:bold;cursor:pointer;box-shadow:0 5px 18px #e77eae44}
  button:hover{transform:translateY(-2px)}
  .foot{font-size:12px;color:#c9a9bd;margin-top:18px}
  @media(max-width:380px){.scene{height:315px}.wrap{top:150px}.ribbon{top:248px}.flower{top:65px}}
</style>
</head>
<body>
<div class="stars"></div>
<main>
  <div class="date">18 DECEMBER ✦</div>
  <h1>إلى سارة، بكل الحب ❤️</h1>
  <p class="hint">في هالتاريخ، في وردة إلها حكاية… اضغطي على الباقة 🌷</p>

  <div class="scene" id="bouquet" role="button" tabindex="0" aria-label="افتحي باقة الورد">
    <div class="bouquet">
      <div class="stem"></div><div class="stem" style="transform:rotate(-24deg);height:130px"></div><div class="stem" style="transform:rotate(24deg);height:135px"></div>
      <div class="leaf"></div><div class="leaf two"></div>
      <div class="flower"><i class="petal p1"></i><i class="petal p2"></i><i class="petal p3"></i><i class="petal p4"></i><i class="petal p5"></i><i class="center"></i></div>
      <div class="flower small"><i class="petal p1"></i><i class="petal p2"></i><i class="petal p3"></i><i class="petal p4"></i><i class="petal p5"></i><i class="center"></i></div>
      <div class="flower small right"><i class="petal p1"></i><i class="petal p2"></i><i class="petal p3"></i><i class="petal p4"></i><i class="petal p5"></i><i class="center"></i></div>
      <div class="wrap"></div><div class="ribbon"></div>
    </div>
  </div>

  <section class="card" id="message">
    <p>في 18 December، حبيت أقدملك هالباقة الصغيرة، بس الحقيقة إنك إنتِ أجمل وردة بحياتي كلها.</p>
    <p>يمكن الورد بيذبل، ويمكن الأيام بتمر، بس مكانتك بقلبي ما بتتغير أبدًا. وجودك بحياتي بيخلّي لكل يوم معنى أحلى، ولكل لحظة طعم مختلف.</p>
    <p>بتمنى تضل ضحكتك منوّرة دنيتي، وتضلي قريبة من قلبي بكل الأيام الجاية.</p>
    <p class="sign">18 December مو مجرد تاريخ… هو فرصة أحكيلك فيها قديش إنتِ غالية عليّ، وقديش بحبك يا سارة. ❤️</p>
    <p>إلك كل الورد، وكل الحب، وكل قلبي. 🌹</p>
  </section>
  <button id="openBtn">افتحي رسالتك ❤️</button>
  <div class="foot">صُنعت بحب… إلك إنتِ يا سارة</div>
</main>
<script>
  const card=document.getElementById('message');
  const btn=document.getElementById('openBtn');
  function reveal(){card.classList.add('show');btn.textContent='بحبك يا سارة ❤️';btn.disabled=true;}
  document.getElementById('bouquet').addEventListener('click',reveal);
  document.getElementById('bouquet').addEventListener('keydown',e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();reveal();}});
  btn.addEventListener('click',reveal);
  for(let i=0;i<18;i++){const p=document.createElement('span');p.className='petal-fall';p.textContent=Math.random()>.5?'✿':'♥';p.style.left=Math.random()*100+'vw';p.style.animationDuration=(8+Math.random()*12)+'s';p.style.animationDelay=(-Math.random()*18)+'s';p.style.fontSize=(10+Math.random()*14)+'px';document.body.appendChild(p);}
</script>
</body>
</html>
