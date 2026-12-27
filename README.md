<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SPYER — Clothing Brand</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap');
:root{--bg:#0b0b0c;--panel:#151618;--panel2:#1d1f22;--gray:#2d3034;--gray-light:#9ea2a8;--red:#d62a2a;--red-dark:#9f1a1f;--white:#f4f4f5;--line:#2a2c30}
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Cairo',sans-serif;background:var(--bg);color:var(--white);padding-bottom:84px;overflow-x:hidden}
body.locked{overflow:hidden;height:100vh}
#intro{position:fixed;inset:0;z-index:200;background:var(--bg);display:flex;align-items:center;justify-content:center;transition:opacity .8s,visibility .8s;cursor:pointer}
#intro.hide{opacity:0;visibility:hidden}
#intro img{width:min(86vw,520px);opacity:0;transform:scale(.85);animation:logoIn 1.4s cubic-bezier(.2,.8,.2,1) .2s forwards,glow 1.6s ease-in-out 1.2s 1}
#intro img,.logo-wrap img{-webkit-mask-image:radial-gradient(closest-side,#000 63%,transparent 100%);mask-image:radial-gradient(closest-side,#000 63%,transparent 100%)}
@keyframes logoIn{to{opacity:1;transform:scale(1)}}
@keyframes glow{50%{filter:drop-shadow(0 0 28px rgba(214,42,42,.8))}}
.hero{position:relative;text-align:center;padding:18px 16px 26px;background:radial-gradient(ellipse at 50% 0,#2a0d0f 0,var(--bg) 68%);border-bottom:1px solid var(--line);overflow:hidden}
.logo-wrap{width:min(92vw,460px);margin:0 auto;filter:drop-shadow(0 0 34px rgba(214,42,42,.35))}
.logo-wrap img{width:100%;display:block}
.tag{display:inline-block;margin-top:-6px;padding:5px 18px;border:1px solid var(--red);color:var(--red);border-radius:20px;font-size:12px;font-weight:800}
.hero p{margin-top:10px;font-size:13px;color:var(--gray-light)}
.products{max-width:600px;margin:0 auto;padding:22px 14px 20px;display:flex;flex-direction:column;gap:22px}
.sec-title{text-align:center;font-size:17px;font-weight:900;margin-bottom:-6px}.sec-title span{color:var(--red)}
#products{display:flex;flex-direction:column;gap:22px}
.card{background:var(--panel);border-radius:20px;padding:12px 12px 16px;border:1.5px solid var(--line);transition:.25s}
.card.in-cart{border-color:var(--red);box-shadow:0 0 26px rgba(214,42,42,.2)}
.img-wrap{width:100%;aspect-ratio:1/1;border-radius:14px;overflow:hidden;background:#000;display:flex;align-items:center;justify-content:center;color:var(--gray-light);margin-bottom:12px;border:1px solid var(--line)}
.img-wrap img{width:100%;height:100%;object-fit:cover}
.p-name{font-size:18px;font-weight:900;text-align:center;direction:ltr}
.p-price{font-size:24px;font-weight:900;color:var(--red);text-align:center;margin:4px 0 12px}
.qty{display:flex;align-items:center;justify-content:space-between;background:var(--bg);border:1px solid var(--line);border-radius:14px;padding:6px 12px;margin-bottom:10px}
.qty button{width:38px;height:38px;border:none;border-radius:10px;background:var(--red);color:#fff;font-size:22px;font-weight:900;cursor:pointer}
.qty span{font-size:18px;font-weight:900}
.sizebox{display:none;background:var(--panel2);border:1px solid var(--gray);border-radius:14px;padding:14px;margin-bottom:10px}
.card.in-cart .sizebox{display:block}
.sb-title{font-size:13px;font-weight:800;margin-bottom:10px}
.size-chips{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;direction:ltr}
.chip{padding:10px 0;border:2px solid var(--gray);border-radius:12px;background:var(--bg);color:var(--gray-light);font-family:inherit;font-size:15px;font-weight:900;cursor:pointer}
.chip.active{border-color:var(--red);background:var(--red);color:#fff}
.buy,.submit{width:100%;padding:14px;border:none;border-radius:14px;background:linear-gradient(135deg,var(--red),var(--red-dark));color:#fff;font-family:inherit;font-size:16px;font-weight:900;cursor:pointer}
.submit:disabled{opacity:.45;cursor:not-allowed}
.floating{position:fixed;bottom:0;right:0;left:0;z-index:50;display:none;align-items:center;justify-content:space-between;padding:12px 16px;background:#111214;border-top:2px solid var(--red)}
.floating.visible{display:flex}
.floating .info{font-size:13px;color:var(--gray-light)}.floating b{color:var(--red);font-size:16px}
.floating button{background:var(--red);color:#fff;border:none;border-radius:12px;padding:10px 20px;font-family:inherit;font-weight:900}
.order-wrap{max-width:560px;margin:10px auto 30px;padding:0 14px}
.order{background:var(--panel);padding:24px 18px;border-radius:20px;border:1px solid var(--line);border-top:4px solid var(--red)}
.order h3{text-align:center;font-size:19px;margin-bottom:16px}
.fg{margin-bottom:12px}
.fg label,.lbl{display:block;font-size:13px;font-weight:700;color:var(--gray-light);margin-bottom:4px}
.fg input,.fg select{width:100%;padding:11px 12px;border:1.5px solid var(--gray);border-radius:12px;font-family:inherit;font-size:14px;background:var(--bg);color:var(--white)}
.cart-box{background:var(--bg);border:1px dashed var(--gray);border-radius:14px;padding:12px;margin-bottom:14px}
.cart-box .t{font-size:12px;font-weight:800;color:var(--red)}
.line{display:flex;justify-content:space-between;gap:10px;font-size:13px;padding:6px 0;border-bottom:1px solid var(--line)}
.line small{display:block;color:var(--gray-light);font-size:11px}
.empty{text-align:center;font-size:12px;color:var(--gray-light)}
.del-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px}
.del{border:2px solid var(--gray);border-radius:14px;padding:10px;text-align:center;cursor:pointer;background:var(--bg);font-size:12px;font-weight:700}
.del.active{border-color:var(--red);background:rgba(214,42,42,.12)}
.del.disabled-opt{opacity:.4;pointer-events:none}
.dp{font-size:13px;font-weight:900;color:var(--red)}
.summary{background:var(--bg);border:1px solid var(--line);border-radius:14px;padding:14px;margin:6px 0 16px}
.row{display:flex;justify-content:space-between;font-size:13px;padding:3px 0;color:var(--gray-light)}
.row.total{font-size:18px;font-weight:900;color:var(--white);border-top:1px solid var(--line)}
.hint{font-size:12px;color:#ff8a8a;text-align:center;margin-top:8px;min-height:16px}
.faq{margin-top:20px;border-top:2px dashed var(--gray);padding-top:14px}
.faq h4{text-align:center;margin-bottom:10px}
.faq-item{background:var(--bg);border:1px solid var(--line);border-radius:12px;padding:10px 14px;margin-bottom:8px;font-size:12px}
.faq-item b{display:block}.faq-item span{color:var(--gray-light)}
.social{text-align:center;padding:10px 14px 36px}.social h4{margin-bottom:14px}
.social-btns{display:flex;justify-content:center;gap:12px;flex-wrap:wrap}
.soc{display:flex;align-items:center;gap:8px;padding:11px 18px;border-radius:14px;background:var(--panel2);border:1px solid var(--gray);color:#fff;text-decoration:none;font-size:14px;font-weight:800}
.soc svg{width:20px;height:20px;fill:currentColor}
.web{position:absolute;top:0;right:0;width:150px;height:150px;pointer-events:none;opacity:.55}
.spider-wrap{position:fixed;top:0;right:24px;z-index:40;pointer-events:none}
.thread{width:2px;height:0;margin:0 auto;background:linear-gradient(#6b6f76,#c4c7cc);transition:height 2.6s cubic-bezier(.3,.7,.3,1)}
.thread.follow{transition:height .35s ease-out}
.spider-wrap svg{display:block;width:44px;margin:-3px auto 0;opacity:0;transform-origin:50% 0;animation:fadeIn .4s ease 3s forwards,sway 3.6s ease-in-out 6s infinite}
@keyframes fadeIn{to{opacity:1}}
@keyframes sway{0%,100%{transform:rotate(-5deg)}50%{transform:rotate(5deg)}}
</style>
</head>
<body class="locked">
<div id="intro" onclick="closeIntro()"><img src="logo.jpg" alt="SPYER"></div>
<div class="hero">
<svg class="web" viewBox="0 0 150 150" fill="none" stroke="#8a8e95"><path d="M150 0L0 0M150 0L5 0M150 0L16 55.5M150 0L47.5 102.5M150 0L94.5 134M150 0L150 150M150 38A38 38 0 0 1 112 0M150 76A76 76 0 0 1 74 0M150 112A112 112 0 0 1 38 0M150 146A146 146 0 0 1 4 0"/></svg>
<div class="spider-wrap"><div class="thread"></div>
<svg viewBox="0 0 64 64" fill="none"><path stroke="#d62a2a" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" d="M26 26L12 14L6 24M25 29L8 28L4 40M25 34L8 42L8 54M26 38L14 54L18 62M38 26L52 14L58 24M39 29L56 28L60 40M39 34L56 42L56 54M38 38L50 54L46 62"/><ellipse cx="32" cy="40" rx="10" ry="13" fill="#d62a2a"/><circle cx="32" cy="24" r="6.5" fill="#d62a2a"/><path d="M28 35L36 35L32 40ZM28 47L36 47L32 42Z" fill="#f4f4f5"/><circle cx="29.5" cy="23" r="1.4" fill="#f4f4f5"/><circle cx="34.5" cy="23" r="1.4" fill="#f4f4f5"/></svg></div>
<div class="logo-wrap"><img src="logo.jpg" alt="SPYER Clothing Brand"></div>
<span class="tag">🕷️ NEW COLLECTION — HOODIES</span>
<p>هوديز بتصميم قوي وجودة عالية — اختر مقاسك بدقة</p>
</div>
<div class="products"><div class="sec-title">اختر <span>منتجك</span> الخاص بك</div><div id="products"></div></div>
<div class="floating" id="floating"><div class="info">المنتجات: <b id="fc-count">0</b> — المجموع: <b id="fc-total">0 دج</b></div><button onclick="scrollToOrder()">إتمام الطلب ←</button></div>
<div class="order-wrap" id="order-section"><div class="order">
<h3>🛒 معلومات الطلب والتوصيل</h3>
<div class="cart-box"><div class="t">🧾 المنتجات المختارة</div><div id="cart-lines"><div class="empty">لم تختر أي منتج بعد</div></div></div>
<div class="fg"><label>الاسم واللقب</label><input type="text" id="fullname" placeholder="أدخل اسمك الكامل"></div>
<div class="fg"><label>رقم الهاتف</label><input type="tel" id="phone" placeholder="06XXXXXXXX"></div>
<div class="fg"><label>الولاية</label><select id="wilaya" onchange="updateDelivery()"><option value="">— اختر الولاية —</option></select></div>
<span class="lbl">نوع التوصيل</span>
<div class="del-grid">
<div class="del" id="btn-home" onclick="setDelivery('home')"><div>🏠 للمنزل</div><div class="dp" id="p-home">—</div></div>
<div class="del" id="btn-office" onclick="setDelivery('office')"><div id="t-office">🏢 للمكتب</div><div class="dp" id="p-office">—</div></div>
</div>
<div class="fg"><label>البلدية / العنوان</label><input type="text" id="address" placeholder="اسم البلدية أو العنوان"></div>
<div class="summary">
<div class="row"><span>مجموع المنتجات:</span><span id="sum-products">0 دج</span></div>
<div class="row"><span>سعر التوصيل:</span><span id="sum-del">—</span></div>
<div class="row total"><span>المجموع الكلي:</span><span id="sum-total">—</span></div>
</div>
<button class="submit" id="submit-btn" onclick="sendOrder()" disabled>تأكيد الطلب الآن</button>
<div class="hint" id="hint"></div>
<div class="faq"><h4>❓ أسئلة شائعة</h4>
<div class="faq-item"><b>💳 طريقة الدفع؟</b><span>الدفع يد بيد عند استلام طلبيتك وإعادة معاينتها.</span></div>
<div class="faq-item"><b>🚚 مدة التوصيل؟</b><span>التوصيل سريع من يومين إلى ثلاثة أيام كأقصى حد.</span></div>
</div></div></div>
<div class="social"><h4>تابعنا على مواقع التواصل 🕷️</h4><div class="social-btns">
<a class="soc" href="https://www.instagram.com/spyer_fit?evlk=N3BhMzM3MnY4amZk" target="_blank" rel="noopener noreferrer"><svg viewBox="0 0 24 24"><path d="M7.5 2h9A5.5 5.5 0 0 1 22 7.5v9a5.5 5.5 0 0 1-5.5 5.5h-9A5.5 5.5 0 0 1 2 16.5v-9A5.5 5.5 0 0 1 7.5 2zm0 2A3.5 3.5 0 0 0 4 7.5v9A3.5 3.5 0 0 0 7.5 20h9a3.5 3.5 0 0 0 3.5-3.5v-9A3.5 3.5 0 0 0 16.5 4h-9zM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10zm0 2a3 3 0 1 0 0 6 3 3 0 0 0 0-6zm5.3-3.1a1.2 1.2 0 1 1 0 2.4 1.2 1.2 0 0 1 0-2.4z"/></svg>انستغرام</a>
<a class="soc" href="https://www.tiktok.com/@spyer_fit" target="_blank" rel="noopener noreferrer"><svg viewBox="0 0 24 24"><path d="M16.6 3h-3.2v12.2a2.7 2.7 0 1 1-2.7-2.7c.3 0 .5 0 .8.1V9.3a5.9 5.9 0 1 0 5.1 5.9V8.6a7.4 7.4 0 0 0 4.3 1.4V6.8A4.3 4.3 0 0 1 16.6 3z"/></svg>تيك توك</a>
</div></div>
<script>
var TELEGRAM_TOKEN = "8984328868:AAEjxhYfk_Iw6PhnSEIrsTZ3zCd_7zZHiLA";
var TELEGRAM_CHAT_ID = "8765345419";
// الولاية:سعر المنزل:سعر المكتب (0 = لا يوجد مكتب)
var RATES = {};
("Adrar:1500:750,Chlef:900:450,Laghouat:1000:500,Oum El Bouaghi:750:450,Batna:450:300,Bejaia:800:450,Biskra:750:450,Bechar:1000:500,Blida:700:450,Bouira:900:450,"+
"Tamanrasset:1700:800,Tebessa:900:450,Tlemcen:950:450,Tiaret:950:450,Tizi Ouzou:700:450,Alger:700:450,Djelfa:1050:600,Jijel:800:450,Setif:700:450,Saida:900:500,"+
"Skikda:750:450,Sidi Bel Abbes:800:0,Annaba:750:450,Guelma:750:450,Constantine:700:450,Medea:800:450,Mostaganem:800:450,Msila:800:450,Mascara:800:450,Ouargla:900:450,"+
"Oran:800:450,El Bayadh:1150:600,Illizi:1700:750,Bordj Bou Arreridj:700:450,Boumerdes:700:450,El Tarf:750:450,Tindouf:1700:0,Tissemsilt:800:450,El Oued:900:500,Khenchela:600:450,"+
"Souk Ahras:700:450,Tipaza:850:450,Mila:700:450,Ain Defla:800:450,Naama:1050:500,Ain Temouchent:800:450,Ghardaia:950:600,Relizane:800:500,Timimoun:1400:0,Bordj Badji Mokhtar:1500:0,"+
"Ouled Djellal:950:500,Beni Abbes:1000:0,In Salah:1500:750,In Guezzam:1550:0,Touggourt:900:500,Djanet:1600:750,El Mghair:900:500,El Meniaa:1000:0")
.split(',').forEach(function(r,i){var a=r.split(':');RATES[('0'+(i+1)).slice(-2)+' - '+a[0]]=[+a[1],+a[2]];});
var PRODUCTS = [
  { id: 1, name: "hoodie black and white", price: 4000, img: "صورة1.Png" },
  { id: 2, name: "hoodie SPYER", price: 4500, img: "صورة2.png" }
];
var SIZES=["S","M","L","XL"], cart={}, sel={}, currentDeliveryType=null;
function $(i){return document.getElementById(i)}
function closeIntro(){var e=$('intro');if(!e||e.classList.contains('hide'))return;e.classList.add('hide');document.body.classList.remove('locked');setTimeout(function(){e.remove()},900)}
setTimeout(closeIntro,2800);
function taille(s){return (s==="S"||s==="M")?"taille1":"taille2"}
function imgCandidates(name){var base=name.replace(/\.[^.]+$/,''),list=[name];['png','Png','PNG','jpg','jpeg','JPG','webp'].forEach(function(e){var f=base+'.'+e;if(list.indexOf(f)<0)list.push(f)});return list}
function nextImg(el,name){var list=imgCandidates(name),i=(+el.getAttribute('data-i'))+1;if(i<list.length){el.setAttribute('data-i',i);el.src=encodeURI(list[i])}else{el.onerror=null;el.parentElement.innerHTML='صورة المنتج'}}
function renderProducts(){
  $('products').innerHTML=PRODUCTS.map(function(p){
    sel[p.id]={size:null,ready:false};
    var chips=SIZES.map(function(s){return '<button type="button" class="chip" data-s="'+s+'" onclick="chooseSize('+p.id+',\''+s+'\')">'+s+'</button>'}).join('');
    return '<div class="card" id="card-'+p.id+'"><div class="img-wrap"><img src="'+encodeURI(p.img)+'" data-i="0" alt="'+p.name+'" onerror="nextImg(this,\''+p.img+'\')"></div>'+
      '<div class="p-name">'+p.name+'</div><div class="p-price">'+p.price+' دج</div>'+
      '<div class="qty"><button onclick="changeQty('+p.id+',-1)">−</button><span id="qty-'+p.id+'">0</span><button onclick="changeQty('+p.id+',1)">+</button></div>'+
      '<div class="sizebox" id="sizebox-'+p.id+'"><div class="sb-title">📏 اختر مقاسك</div><div class="size-chips" id="chips-'+p.id+'">'+chips+'</div></div>'+
      '<button class="buy" onclick="buyNow('+p.id+')">⚡ اشتري الآن</button></div>';
  }).join('');
}
function chooseSize(id,s){sel[id].size=s;sel[id].ready=true;document.querySelectorAll('#chips-'+id+' .chip').forEach(function(c){c.classList.toggle('active',c.getAttribute('data-s')===s)});updateCartUI()}
function setQty(id,n){cart[id]=n;$('qty-'+id).innerText=n;$('card-'+id).classList.toggle('in-cart',n>0);updateCartUI()}
function changeQty(id,d){setQty(id,Math.max(0,(cart[id]||0)+d))}
function buyNow(id){if(!cart[id])setQty(id,1);if(!sel[id].ready){$('sizebox-'+id).scrollIntoView({behavior:'smooth',block:'center'});return}scrollToOrder()}
function getCartItems(){return PRODUCTS.filter(function(p){return cart[p.id]>0}).map(function(p){return{p:p,qty:cart[p.id],lineTotal:cart[p.id]*p.price,s:sel[p.id]}})}
function getSubtotal(){return getCartItems().reduce(function(a,i){return a+i.lineTotal},0)}
function allSizesReady(){return getCartItems().every(function(i){return i.s.ready})}
function updateCartUI(){
  var items=getCartItems(),count=items.reduce(function(a,i){return a+i.qty},0),sub=getSubtotal();
  $('fc-count').innerText=count;$('fc-total').innerText=sub+' دج';
  $('floating').classList.toggle('visible',count>0);
  $('cart-lines').innerHTML=items.length?items.map(function(i){return '<div class="line"><span><span dir="ltr">'+i.p.name+'</span> × '+i.qty+'<small>'+(i.s.ready?'المقاس: '+i.s.size:'لم يتم تحديد المقاس بعد')+'</small></span><span>'+i.lineTotal+' دج</span></div>'}).join(''):'<div class="empty">لم تختر أي منتج بعد</div>';
  $('sum-products').innerText=sub+' دج';
  calculateTotal();
}
function scrollToOrder(){$('order-section').scrollIntoView({behavior:'smooth',block:'start'})}
document.addEventListener('DOMContentLoaded',function(){
  renderProducts();
  for(var w in RATES){var o=document.createElement('option');o.value=w;o.textContent=w;$('wilaya').appendChild(o)}
});
function updateDelivery(){
  var w=$('wilaya').value,b=$('btn-office');
  if(!RATES[w]){calculateTotal();return}
  var home=RATES[w][0],office=RATES[w][1];
  $('p-home').innerText=home+' دج';
  b.classList.toggle('disabled-opt',!office);
  $('t-office').innerText=office?'🏢 للمكتب':'🏢 لا يوجد مكتب في ولايتك';
  $('p-office').innerText=office?office+' دج':'غير متوفر';
  if(!office&&currentDeliveryType==='office')setDelivery('home');
  calculateTotal();
}
function setDelivery(type){
  var w=$('wilaya').value;
  if(!RATES[w]||(type==='office'&&!RATES[w][1]))return;
  currentDeliveryType=type;
  $('btn-home').classList.toggle('active',type==='home');
  $('btn-office').classList.toggle('active',type==='office');
  calculateTotal();
}
function calculateTotal(){
  var w=$('wilaya').value,sub=getSubtotal(),btn=$('submit-btn');
  $('hint').innerText='';
  if(!sub||!currentDeliveryType||!RATES[w]){$('sum-del').innerText='—';$('sum-total').innerText='—';btn.disabled=true;return}
  var cost=RATES[w][currentDeliveryType==='home'?0:1];
  $('sum-del').innerText=cost+' دج';$('sum-total').innerText=(sub+cost)+' دج';
  btn.disabled=!allSizesReady();
  if(btn.disabled)$('hint').innerText='يرجى اختيار المقاس تحت كل منتج.';
}
function sendOrder(){
  var name=$('fullname').value.trim(),phone=$('phone').value.trim(),wilaya=$('wilaya').value,address=$('address').value.trim(),items=getCartItems(),sub=getSubtotal();
  if(!name||!phone){alert('يرجى كتابة الاسم ورقم الهاتف');return}
  if(!items.length){alert('يرجى اختيار منتج واحد على الأقل');return}
  if(!allSizesReady()){alert('يرجى اختيار المقاس');return}
  var home=currentDeliveryType==='home',cost=RATES[wilaya][home?0:1],btn=$('submit-btn');
  btn.disabled=true;btn.innerText='جاري إرسال الطلب...';
  var itemsText=items.map(function(i){return '• '+i.p.name+' × '+i.qty+' = '+i.lineTotal+' دج\n   📏 المقاس: '+i.s.size+' ('+taille(i.s.size)+')'}).join('\n');
  var message='🛒 طلبية جديدة — SPYER\n\n👤 الاسم: '+name+'\n📞 الهاتف: '+phone+'\n📍 الولاية: '+wilaya+'\n🏠 العنوان/البلدية: '+(address||'غير محدد')+
    '\n\n📦 المنتجات:\n'+itemsText+'\n\n🚚 نوع التوصيل: '+(home?'توصيل للمنزل':'توصيل للمكتب')+' ('+cost+' دج)\n💰 مجموع المنتجات: '+sub+' دج\n💰 المجموع الكلي: '+(sub+cost)+' دج';
  function fail(m){alert(m);btn.disabled=false;btn.innerText='تأكيد الطلب الآن'}
  fetch('https://api.telegram.org/bot'+TELEGRAM_TOKEN+'/sendMessage',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({chat_id:TELEGRAM_CHAT_ID,text:message})})
  .then(function(r){return r.json()})
  .then(function(d){if(d.ok){alert('تم تسجيل طلبك بنجاح! وسنتصل بك قريباً لتأكيده.');location.reload()}else fail('حدث خطأ أثناء إرسال الطلب، يرجى المحاولة لاحقاً.')})
  .catch(function(){fail('تعذر الاتصال بالخادم، تحقق من الاتصال بالإنترنت.')});
}
(function(){
  var thread=document.querySelector('.thread');
  function place(){var h=document.documentElement.scrollHeight-window.innerHeight,p=h>0?Math.min(1,Math.max(0,window.scrollY/h)):0,max=Math.max(110,window.innerHeight-190);thread.style.height=(90+p*(max-90))+'px'}
  setTimeout(place,3000);
  setTimeout(function(){thread.classList.add('follow')},5800);
  window.addEventListener('scroll',function(){if(thread.style.height)place()},{passive:true});
  window.addEventListener('resize',function(){if(thread.style.height)place()});
})();
</script>
<script>
(function () {
// ===== المنتج الثالث: غيّر السعر والصور من هنا =====
PRODUCTS.push({ id: 3, name: "ensemble SPYER", price: 5500, img: "صورة3.png", cat: "ensemble" });
// 4 صور إضافية لكل منتج
var GALLERY = {
  1: ["صورة1-1.png", "صورة1-2.png", "صورة1-3.png", "صورة1-4.png"],
  2: ["صورة2-1.png", "صورة2-2.png", "صورة2-3.png", "صورة2-4.png"],
  3: ["صورة3-1.png", "صورة3-2.png", "صورة3-3.png", "صورة3-4.png"]
};

var css = document.createElement('style');
css.textContent = `
.card{position:relative}
.gal{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;max-height:0;overflow:hidden;opacity:0;transition:.4s}
.card.in-cart .gal{max-height:160px;opacity:1;margin-bottom:12px}
.gal button{aspect-ratio:1;border:2px solid var(--gray);border-radius:10px;background:#000;overflow:hidden;padding:0;color:var(--gray-light)}
.gal button.on{border-color:var(--red)}
.gal img{width:100%;height:100%;object-fit:cover}
.sq{animation:sq .4s}
@keyframes sq{30%{transform:scale(1.18,.78)}60%{transform:scale(.92,1.08)}}
.hold{position:relative;overflow:hidden;border:1px solid var(--red);background:none;color:#fff;border-radius:8px;padding:2px 8px;font:700 11px Cairo,sans-serif;touch-action:none;user-select:none;-webkit-user-select:none;align-self:center}
.hold::before{content:"";position:absolute;inset:0;background:var(--red);transform:scaleX(0);transform-origin:right;z-index:-1}
.hold{z-index:0}
.hold.go::before{transform:scaleX(1);transition:transform 1s linear}
.bar{display:flex;gap:8px;align-items:center;margin-bottom:-8px}
.tabs{position:relative;display:flex;flex:1;background:var(--panel);border-radius:12px;padding:4px}
.tabs button{flex:1;position:relative;z-index:1;border:0;background:none;color:#fff;font:800 13px Cairo,sans-serif;padding:8px 0}
.glide{position:absolute;top:4px;bottom:4px;background:var(--red);border-radius:9px;transition:.35s cubic-bezier(.3,1.4,.5,1)}
.find{display:flex;background:var(--panel);border-radius:12px;height:44px}
.find input{width:0;border:0;background:none;color:#fff;font-family:Cairo,sans-serif;outline:0;padding:0;transition:.4s}
.find.open input{width:120px;padding:0 10px}
.find button{width:44px;border:0;background:none;font-size:18px}
.fab{position:fixed;left:14px;bottom:88px;z-index:60;width:52px;height:52px;border-radius:26px;background:var(--red);overflow:hidden;transition:.4s cubic-bezier(.3,1.3,.5,1)}
.fab.open{width:170px;height:220px;border-radius:18px}
.fab>button{position:absolute;bottom:0;left:0;width:52px;height:52px;border:0;background:none;color:#fff;font-size:22px}
.fab nav{width:170px;padding:10px;opacity:0;visibility:hidden;transition:.25s}
.fab.open nav{opacity:1;visibility:visible}
.fab a{display:block;padding:8px;color:#fff;text-decoration:none;font:800 14px Cairo,sans-serif}
.sk{position:relative}
.sk::after{content:"";position:absolute;inset:0;background:linear-gradient(100deg,#151618 30%,#2d3034 50%,#151618 70%) 0 0/200% 100%;animation:sh 1.2s linear infinite}
.sk{width:100%}
@keyframes sh{to{background-position:-200% 0}}
.img-wrap{touch-action:pan-y}
.img-wrap img{transition:opacity .4s}
.sk img{opacity:0}
.submit.loading{background:linear-gradient(var(--red),var(--red)) right/0 100% no-repeat var(--gray);opacity:1;animation:load 8s ease-out forwards}
@keyframes load{to{background-size:92% 100%}}
.heart{position:absolute;top:20px;left:20px;z-index:2;width:42px;height:42px;border:0;background:none;padding:0}
.heart svg{width:100%;height:100%}
.heart .liq{transform:translateY(24px);transition:transform .9s}
.heart.on .liq{transform:translateY(0)}
.heart .wave{animation:wave 1.2s linear infinite}
@keyframes wave{to{transform:translateX(-12px)}}
.spider-wrap svg{pointer-events:auto;touch-action:none;cursor:grab}
.thread.spring{transition:height .9s cubic-bezier(.3,2.4,.4,1)}
body.locked{overflow:hidden}
.box{position:fixed;inset:0;z-index:300;background:rgba(0,0,0,.95);display:flex;align-items:center;justify-content:center;overflow:hidden}
.box img{max-width:100%;max-height:85%;object-fit:contain;color:#fff;transition:transform .3s;touch-action:none;cursor:zoom-in}
.box img.zoom{transform:scale(2.2);cursor:zoom-out}
.box button{position:absolute;z-index:1;width:46px;height:46px;border:0;border-radius:23px;background:#d62a2a;color:#fff;font-size:28px}
.box .x{top:16px;right:16px}.box .prev{left:10px;bottom:20px}.box .next{right:10px;bottom:20px}
.box span{position:absolute;bottom:32px;color:#fff}
@media(prefers-reduced-motion:reduce){.sq,.sk::after,.heart .wave{animation:none}}
`;
document.head.appendChild(css);

function el(html) { var d = document.createElement('div'); d.innerHTML = html; return d.firstElementChild; }

// عرض الصورة مكبّرة
function openBox(list, n) {
  var box = el('<div class="box" role="dialog" aria-modal="true" dir="ltr"><img alt="الصورة غير موجودة"><button class="x" aria-label="إغلاق">×</button><button class="prev" aria-label="السابق">‹</button><button class="next" aria-label="التالي">›</button><span></span></div>');
  var img = box.querySelector('img'), x0 = null;
  function show(i) {
    n = (i + list.length) % list.length;
    img.classList.remove('zoom');
    img.src = encodeURI(list[n]);
    box.querySelector('span').textContent = (n + 1) + ' / ' + list.length;
  }
  function close() { box.remove(); document.body.classList.remove('locked'); document.removeEventListener('keydown', key); }
  function key(e) { if (e.key === 'Escape') close(); if (e.key === 'ArrowLeft') show(n - 1); if (e.key === 'ArrowRight') show(n + 1); }
  box.querySelector('.x').onclick = close;
  box.querySelector('.prev').onclick = function () { show(n - 1); };
  box.querySelector('.next').onclick = function () { show(n + 1); };
  box.onclick = function (e) { if (e.target === box) close(); };
  img.onclick = function () { img.classList.toggle('zoom'); };
  img.onpointerdown = function (e) { x0 = e.clientX; };
  img.onpointerup = function (e) { if (x0 !== null && Math.abs(e.clientX - x0) > 50 && !img.classList.contains('zoom')) { show(n + (e.clientX < x0 ? 1 : -1)); img.onclick = null; setTimeout(function () { img.onclick = function () { img.classList.toggle('zoom'); }; }, 50); } x0 = null; };
  img.draggable = false;
  document.addEventListener('keydown', key);
  document.body.classList.add('locked');
  document.body.appendChild(box);
  show(n);
}

// حذف بالضغط المطوّل
var oldUpdate = updateCartUI;
updateCartUI = function () {
  oldUpdate();
  var items = getCartItems();
  document.querySelectorAll('#cart-lines .line').forEach(function (line, i) {
    var b = el('<button type="button" class="hold">اضغط مطولاً للحذف</button>'), t;
    function stop() { clearTimeout(t); b.classList.remove('go'); }
    b.onpointerdown = function () {
      b.classList.add('go');
      t = setTimeout(function () { setQty(items[i].p.id, 0); }, 1000);
    };
    b.onpointerup = b.onpointerleave = b.onpointercancel = stop;
    line.appendChild(b);
  });
};

// إذا لم توجد الصورة نزيل الهيكل
var oldNext = nextImg;
nextImg = function (img, name) {
  var wrap = img.parentElement;
  oldNext(img, name);
  if (!img.onerror) wrap.classList.remove('sk');
};

document.addEventListener('DOMContentLoaded', function () {
  PRODUCTS.forEach(function (p) {
    var card = document.getElementById('card-' + p.id);
    var wrap = card.querySelector('.img-wrap'), main = wrap.querySelector('img');

    // Skeleton
    wrap.classList.add('sk');
    main.draggable = false;
    main.addEventListener('load', function () { wrap.classList.remove('sk'); });
    if (main.complete && main.naturalWidth) wrap.classList.remove('sk');

    // معرض الصور الأربع
    var gal = el('<div class="gal"></div>');
    GALLERY[p.id].forEach(function (src, n) {
      var b = el('<button type="button"><img alt="صورة ' + (n + 1) + '" src="' + encodeURI(src) + '"></button>');
      b.onclick = function () { openBox(GALLERY[p.id], n); };
      b.querySelector('img').onerror = function () { b.textContent = n + 1; };
      gal.appendChild(b);
    });
    wrap.after(gal);

    // القلب السائل
    var h = el('<button type="button" class="heart" aria-label="المفضلة" aria-pressed="false"><svg viewBox="0 0 24 24"><clipPath id="hc' + p.id + '"><path d="M12 21C5 15 2 12 2 8a5 5 0 0 1 10-2 5 5 0 0 1 10 2c0 4-3 7-10 13z"/></clipPath><g clip-path="url(#hc' + p.id + ')"><g class="liq"><path class="wave" fill="#d62a2a" d="M0 4q3-3 6 0t6 0t6 0t6 0t6 0t6 0V30H0z"/></g></g><path fill="none" stroke="#fff" stroke-width="1.5" d="M12 21C5 15 2 12 2 8a5 5 0 0 1 10-2 5 5 0 0 1 10 2c0 4-3 7-10 13z"/></svg></button>');
    h.onclick = function () { h.setAttribute('aria-pressed', h.classList.toggle('on')); };
    card.appendChild(h);

    // الإمالة بالسحب
    wrap.onpointermove = function (e) {
      var r = wrap.getBoundingClientRect();
      var x = (e.clientX - r.left) / r.width - .5, y = (e.clientY - r.top) / r.height - .5;
      card.style.transform = 'perspective(700px) rotateY(' + x * 10 + 'deg) rotateX(' + -y * 10 + 'deg)';
    };
    wrap.onpointerleave = wrap.onpointerup = wrap.onpointercancel = function () { card.style.transform = ''; };
  });

  // التبويب المنزلق + البحث
  var bar = el('<div class="bar"><div class="tabs"><i class="glide"></i><button data-c="">الكل</button><button data-c="hoodie">هوديز</button><button data-c="ensemble">أونصومبل</button></div><div class="find"><input placeholder="ابحث..." aria-label="بحث"><button type="button" aria-label="بحث">🔍</button></div></div>');
  document.getElementById('products').before(bar);
  var cat = '', input = bar.querySelector('input'), glide = bar.querySelector('.glide');
  var tabs = bar.querySelectorAll('.tabs button');
  function filter() {
    var q = input.value.trim().toLowerCase();
    PRODUCTS.forEach(function (p) {
      var ok = (!cat || (p.cat || 'hoodie') === cat) && p.name.toLowerCase().includes(q);
      document.getElementById('card-' + p.id).style.display = ok ? '' : 'none';
    });
  }
  function move(t) { glide.style.left = t.offsetLeft + 'px'; glide.style.width = t.offsetWidth + 'px'; }
  tabs.forEach(function (t) { t.onclick = function () { cat = t.dataset.c; move(t); filter(); }; });
  move(tabs[0]);
  input.oninput = filter;
  bar.querySelector('.find button').onclick = function () {
    if (bar.querySelector('.find').classList.toggle('open')) input.focus();
    else { input.value = ''; filter(); }
    setTimeout(function () { move(bar.querySelector('[data-c="' + cat + '"]')); }, 420);
  };

  // قائمة تخرج من الزر
  var fab = el('<div class="fab"><nav><a href="#order-section">🛒 الطلب</a><a href="#">⬆️ أعلى الصفحة</a></nav><button type="button" aria-label="القائمة">☰</button></div>');
  document.querySelectorAll('.soc').forEach(function (a) {
    var c = a.cloneNode(true); c.className = ''; 
    var s = c.querySelector('svg'); if (s) s.remove();
    fab.querySelector('nav').appendChild(c);
  });
  fab.querySelector('button').onclick = function () { fab.classList.toggle('open'); };
  fab.querySelector('nav').onclick = function () { fab.classList.remove('open'); };
  document.body.appendChild(fab);

  // انضغاط الأزرار
  document.addEventListener('click', function (e) {
    var b = e.target.closest('.chip,.del,.qty button,.tabs button');
    if (!b) return;
    b.classList.remove('sq'); void b.offsetWidth; b.classList.add('sq');
  });

  // زر يتحول إلى شريط تقدم
  var btn = document.getElementById('submit-btn');
  new MutationObserver(function () {
    btn.classList.toggle('loading', btn.textContent.indexOf('جاري') === 0);
  }).observe(btn, { childList: true });

  // السحب المطاطي للعنكبوت
  var thread = document.querySelector('.thread'), spider = document.querySelector('.spider-wrap svg');
  spider.onpointerdown = function (e) {
    var y = e.clientY, base = thread.offsetHeight;
    spider.setPointerCapture(e.pointerId);
    thread.classList.remove('spring');
    thread.style.transition = 'none';
    spider.onpointermove = function (ev) { thread.style.height = base + Math.max(-60, (ev.clientY - y) * .6) + 'px'; };
    spider.onpointerup = spider.onpointercancel = function () {
      spider.onpointermove = null;
      thread.style.transition = '';
      thread.classList.add('spring');
      thread.style.height = base + 'px';
      setTimeout(function () { thread.classList.remove('spring'); }, 900);
    };
  };
});
})();
</script>
</body>
</html>
