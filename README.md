(function () {
// ===== المنتج الثالث: غيّر السعر والصور من هنا =====
PRODUCTS.push({ id: 3, name: "ensemble SPYER", price: 7000, img: "صورة3.png", cat: "ensemble" });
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
@media(prefers-reduced-motion:reduce){.sq,.sk::after,.heart .wave{animation:none}}
`;
document.head.appendChild(css);

function el(html) { var d = document.createElement('div'); d.innerHTML = html; return d.firstElementChild; }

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
    var wrap = card.querySelector('.img-wrap'), main = wrap.querySelector('img'), first = null;

    // Skeleton
    wrap.classList.add('sk');
    main.draggable = false;
    main.addEventListener('load', function () { wrap.classList.remove('sk'); });
    if (main.complete && main.naturalWidth) wrap.classList.remove('sk');

    // معرض الصور الأربع
    var gal = el('<div class="gal"></div>');
    GALLERY[p.id].forEach(function (src, n) {
      var b = el('<button type="button"><img alt="صورة ' + (n + 1) + '" src="' + encodeURI(src) + '"></button>');
      b.onclick = function () {
        var t = b.querySelector('img'), img = wrap.querySelector('img');
        if (!t || !img) return;
        first = first || img.getAttribute('src');
        var was = b.classList.contains('on');
        gal.querySelectorAll('button').forEach(function (x) { x.classList.remove('on'); });
        b.classList.toggle('on', !was);
        img.src = was ? first : t.src;
      };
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
