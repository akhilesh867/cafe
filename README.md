<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Chai &amp; Chapters – Books, Board Games &amp; Brews</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@600;800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#fbf4e6;--surface:#fffaf0;--ink:#2b1d14;--muted:#6e5a4a;--accent:#c2410c;--accent-ink:#fff;--line:#e6d6bb;--hero:#f1dfbd;
  color-scheme:light;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#1c1410;--surface:#271c16;--ink:#f6e9d5;--muted:#c1ab93;--accent:#f08a4b;--accent-ink:#1c1410;--line:#3b2c22;--hero:#2d2018;color-scheme:dark}
}
:root[data-theme="dark"]{--bg:#1c1410;--surface:#271c16;--ink:#f6e9d5;--muted:#c1ab93;--accent:#f08a4b;--accent-ink:#1c1410;--line:#3b2c22;--hero:#2d2018;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'DM Sans',system-ui,sans-serif;line-height:1.6}
h1,h2,h3{font-family:'Fraunces',Georgia,serif;line-height:1.15;margin:0}
a{color:inherit}
.wrap{max-width:1000px;margin:0 auto;padding:0 20px}
nav{display:flex;justify-content:space-between;align-items:center;padding:18px 0}
.logo{font-family:'Fraunces',Georgia,serif;font-weight:800;font-size:1.25rem;text-decoration:none}
.logo span{color:var(--accent)}
nav ul{display:flex;gap:18px;list-style:none;margin:0;padding:0;font-weight:500;font-size:.95rem}
nav a{text-decoration:none;color:var(--muted)}
nav a:hover{color:var(--accent)}
.hero{background:var(--hero);border-bottom:1px solid var(--line)}
.hero .inner{padding:56px 0 72px;max-width:640px}
.tag{display:inline-block;background:var(--surface);border:1px solid var(--line);border-radius:99px;padding:4px 14px;font-size:.85rem;color:var(--muted);margin-bottom:18px}
h1{font-size:clamp(2.3rem,7vw,4rem);font-weight:800}
h1 em{color:var(--accent);font-style:normal}
.hero p{font-size:1.1rem;color:var(--muted);margin:18px 0 28px}
.btn{display:inline-block;background:var(--accent);color:var(--accent-ink);padding:12px 24px;border-radius:10px;font-weight:700;text-decoration:none;margin-right:10px}
.btn.alt{background:transparent;color:var(--ink);border:2px solid var(--ink)}
section{padding:60px 0}
h2{font-size:clamp(1.7rem,4.5vw,2.4rem);margin-bottom:8px}
.sub{color:var(--muted);margin:0 0 30px}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:20px}
.tabs button{font:inherit;font-weight:500;background:var(--surface);color:var(--ink);border:1px solid var(--line);border-radius:99px;padding:7px 18px;cursor:pointer}
.tabs button.on{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.menu{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:14px}
.item{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:16px}
.item .row{display:flex;justify-content:space-between;gap:10px;font-weight:700}
.item p{margin:6px 0 0;color:var(--muted);font-size:.92rem}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:22px}
.card .ic{font-size:1.8rem}
.card h3{font-size:1.2rem;margin:8px 0 6px}
.card p{margin:0;color:var(--muted);font-size:.95rem}
.band{background:var(--hero);border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.week{width:100%;border-collapse:collapse}
.week td{padding:10px 0;border-bottom:1px dashed var(--line)}
.week td:last-child{text-align:right;color:var(--muted)}
.visit{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:30px}
.pass{background:var(--surface);border:2px dashed var(--accent);border-radius:14px;padding:22px}
.stamps{display:flex;gap:8px;margin:14px 0}
.stamps button{width:38px;height:38px;border-radius:50%;border:2px solid var(--accent);background:transparent;color:var(--accent);cursor:pointer;font-size:1rem}
.stamps button.on{background:var(--accent);color:var(--accent-ink)}
footer{padding:30px 0;color:var(--muted);font-size:.9rem;text-align:center;border-top:1px solid var(--line)}
.add{font:inherit;font-weight:700;background:var(--accent);color:var(--accent-ink);border:0;border-radius:8px;padding:6px 14px;cursor:pointer;margin-top:10px}
.fab{position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:20;display:flex;flex-wrap:wrap;justify-content:flex-end;gap:8px;max-width:calc(100% - 32px)}
.fab button{font:inherit;font-weight:700;background:var(--ink);color:var(--bg);border:0;border-radius:99px;padding:12px 20px;cursor:pointer;box-shadow:0 4px 14px rgba(0,0,0,.25)}
.sheet{position:fixed;inset:0;z-index:30;background:rgba(0,0,0,.5);display:none;align-items:flex-end;justify-content:center}
.sheet.open{display:flex}
.panel{background:var(--surface);color:var(--ink);width:100%;max-width:520px;max-height:85vh;overflow:auto;border-radius:18px 18px 0 0;padding:20px;padding-bottom:calc(20px + env(safe-area-inset-bottom,0px))}
.line{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:8px 0;border-bottom:1px dashed var(--line)}
.qty{display:flex;align-items:center;gap:8px}
.qty button{width:28px;height:28px;border-radius:50%;border:1px solid var(--line);background:var(--bg);color:var(--ink);cursor:pointer;font-size:1rem}
.panel input,.panel textarea,#staffbox input{width:100%;font:inherit;padding:10px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink);margin-top:8px}
.err{color:#c0392b;font-weight:500;margin:8px 0 0}
.ord{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:16px;margin-bottom:12px}
.ord .top{display:flex;justify-content:space-between;gap:10px;font-weight:700;flex-wrap:wrap}
.ord ul{margin:8px 0;padding-left:20px;color:var(--muted)}
.sts{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px}
.sts button{font:inherit;font-size:.85rem;border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:99px;padding:4px 12px;cursor:pointer}
.sts button.on{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
@media(max-width:560px){nav ul{display:none}}
</style>
</head>
<body>
<header class="hero">
  <div class="wrap">
    <nav>
      <a class="logo" href="#top">Chai <span>&amp;</span> Chapters</a>
      <ul><li><a href="#menu">Menu</a></li><li><a href="#happenings">Happenings</a></li><li><a href="#visit">Visit</a></li></ul>
    </nav>
    <div class="inner" id="top">
      <span class="tag">☕ Books · Board games · Brews</span>
      <h1>Slow down. <em>Sip.</em> Turn a page.</h1>
      <p>A cozy, retro-styled cafe with a shelf of paperbacks, a cupboard of board games, and chai the way it’s meant to be made.</p>
      <a class="btn" href="#menu">See the menu</a><a class="btn alt" href="#visit">Plan a visit</a>
    </div>
  </div>
</header>

<section id="admin" hidden>
  <div class="wrap">
    <h2>Admin</h2>
    <p class="sub" id="admin-sub">Loading orders…</p>
    <div id="staffbox" style="margin-bottom:30px"></div>
    <h3 style="margin-bottom:12px">All orders</h3>
    <div id="orders"></div>
  </div>
</section>

<section id="kitchen" hidden>
  <div class="wrap">
    <h2>👨‍🍳 Kitchen</h2>
    <p class="sub" id="k-sub">Loading…</p>
    <div class="menu" id="korders"></div>
  </div>
</section>

<section id="floor" hidden>
  <div class="wrap">
    <h2>🧾 Floor</h2>
    <p class="sub" id="f-sub">Loading…</p>
    <div id="forders"></div>
  </div>
</section>

<section id="menu">
  <div class="wrap">
    <h2>The Menu</h2>
    <p class="sub">Classics with a creative twist. Everything made fresh.</p>
    <div class="tabs" id="tabs"></div>
    <div class="menu" id="menu-grid"></div>
  </div>
</section>

<section class="band" id="happenings">
  <div class="wrap">
    <h2>What’s Happening</h2>
    <p class="sub">More than a cup. There’s always something on.</p>
    <div class="cards">
      <div class="card"><div class="ic">📚</div><h3>Read &amp; Borrow</h3><p>Browse our shelves for free while you sip. Swap a book of your own and get a free cookie.</p></div>
      <div class="card"><div class="ic">🎲</div><h3>Game Library</h3><p>Over 40 board games. A small play fee comes off your bill when you order.</p></div>
      <div class="card"><div class="ic">🎤</div><h3>Open Mic Fridays</h3><p>Poetry, acoustic sets, and stories. Sign up at the counter, or just come to listen.</p></div>
      <div class="card"><div class="ic">🎨</div><h3>Weekday Workshops</h3><p>Latte art, baking, and sketching sessions on slower afternoons.</p></div>
    </div>
    <h3 style="margin:40px 0 10px">This Week</h3>
    <table class="week">
      <tr><td>Tuesday</td><td>Latte art basics, 4 PM</td></tr>
      <tr><td>Thursday</td><td>Board game night, 6 PM</td></tr>
      <tr><td>Friday</td><td>Open mic, 7 PM</td></tr>
      <tr><td>Sunday</td><td>Book swap brunch, 11 AM</td></tr>
    </table>
  </div>
</section>

<section id="visit">
  <div class="wrap visit">
    <div>
      <h2>Come Say Hello</h2>
      <p class="sub">Free Wi-Fi, a charger at every seat, and a quiet study corner.</p>
      <p><strong>Hours</strong><br>Mon–Fri: 9 AM – 10 PM<br>Sat–Sun: 8 AM – 11 PM</p>
      <p><strong>Find us</strong><br>12 Library Road, Your City<br>hello@chaiandchapters.example</p>
    </div>
    <div class="pass">
      <h3>Your Cafe Passport</h3>
      <p class="sub" style="margin:6px 0 0">Tap a stamp for each visit. Collect six and your next drink is on us.</p>
      <div class="stamps" id="stamps"></div>
      <p id="stamp-msg" style="margin:0;font-weight:700"></p>
    </div>
  </div>
</section>

<footer><div class="wrap">© 2026 Chai &amp; Chapters. Made with love and a lot of cardamom.</div></footer>

<div class="fab"><button id="adminbtn" hidden>🛠 Admin</button><button id="kitchenbtn" hidden>👨‍🍳 Kitchen</button><button id="floorbtn" hidden>🧾 Floor</button><button id="cartbtn">🛒 Cart (0)</button></div>
<div class="sheet" id="sheet"><div class="panel" id="panel"></div></div>

<script>
var MENU={
  "Chai & Coffee":[["Cutting Chai","₹40","Strong, sweet, and served in a classic small glass."],["Masala Cold Coffee","₹140","Cold brew, warm spices, and a hint of cinnamon."],["Jaggery Latte","₹130","Espresso and steamed milk sweetened with jaggery."],["Rose-Cardamom Milk","₹110","Chilled, floral, and not too sweet."]],
  "Bites":[["Bun Maska","₹70","Soft bun, thick butter, and a side of chai."],["Maggi Reloaded","₹110","Cheesy, veggie-loaded, and made your way."],["Build-Your-Own Toast","₹150","Pick a bread, a sauce, and three toppings."],["Dessert Flight","₹180","Three mini desserts on one plate."]],
  "Cold & Seasonal":[["Winter Cocoa Bar","₹160","Hot chocolate with a toppings tray: marshmallows, nuts, and caramel."],["Mint Mojito Cooler","₹120","Fresh mint, lime, and soda."],["Iced Kokum Tea","₹100","Tangy and refreshing."],["Mango Lassi","₹110","Thick, chilled, and seasonal."]]
};
var tabs=document.getElementById('tabs'),grid=document.getElementById('menu-grid');
function show(k){
  Array.prototype.forEach.call(tabs.children,function(b){b.className=b.textContent===k?'on':''});
  grid.innerHTML='';
  MENU[k].forEach(function(i){
    var d=document.createElement('div');d.className='item';
    var r=document.createElement('div');r.className='row';
    var a=document.createElement('span');a.textContent=i[0];
    var b=document.createElement('span');b.textContent=i[1];
    r.appendChild(a);r.appendChild(b);
    var p=document.createElement('p');p.textContent=i[2];
    var btn=document.createElement('button');btn.className='add';btn.textContent='+ Add to order';
    btn.onclick=function(){addToCart(i[0],price(i[1]))};
    d.appendChild(r);d.appendChild(p);d.appendChild(btn);grid.appendChild(d);
  });
}
Object.keys(MENU).forEach(function(k){var b=document.createElement('button');b.textContent=k;b.onclick=function(){show(k)};tabs.appendChild(b)});
show(Object.keys(MENU)[0]);

var st=document.getElementById('stamps'),msg=document.getElementById('stamp-msg'),count=0,btns=[];
function upd(){msg.textContent=count>=6?'🎉 Free drink unlocked!':count+' of 6 stamps'}
for(var n=0;n<6;n++){(function(){var b=document.createElement('button');b.textContent='☕';b.onclick=function(){b.className=b.className?'':'on';count=btns.filter(function(x){return x.className}).length;upd()};btns.push(b);st.appendChild(b)})()}
upd();

/* ---------- Ordering ---------- */
var cart={},form={name:'',table:'',note:''},placed=null,dbRef=null,uid=null;
var sheet=document.getElementById('sheet'),panel=document.getElementById('panel'),cartBtn=document.getElementById('cartbtn');
function price(p){return parseInt(String(p).replace(/[^0-9]/g,''),10)||0}
function cartCount(){var c=0;for(var k in cart)c+=cart[k].qty;return c}
function cartTotal(){var t=0;for(var k in cart)t+=cart[k].qty*cart[k].price;return t}
function el(t,c,x){var e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e}
function addToCart(name,pr){placed=null;if(!cart[name])cart[name]={price:pr,qty:0};cart[name].qty++;renderCart();cartBtn.textContent='🛒 Cart ('+cartCount()+')'}
function change(name,d){cart[name].qty+=d;if(cart[name].qty<=0)delete cart[name];renderCart()}
function field(tag,ph,key){var f=el(tag);f.placeholder=ph;f.value=form[key];f.oninput=function(){form[key]=f.value};return f}
function renderCart(){
  cartBtn.textContent='🛒 Cart ('+cartCount()+')';
  panel.innerHTML='';
  var h=el('div','line');h.appendChild(el('h3',null,'Your order'));
  var x=el('button','add','Close');x.style.marginTop='0';x.onclick=function(){sheet.classList.remove('open')};h.appendChild(x);panel.appendChild(h);
  if(placed){panel.appendChild(el('p',null,'✅ Order #'+placed+' placed! We’ll bring it to you shortly.'));return}
  var keys=Object.keys(cart);
  if(!keys.length){panel.appendChild(el('p','sub','Your cart is empty. Add something from the menu.'));return}
  keys.forEach(function(k){
    var l=el('div','line');l.appendChild(el('span',null,k));
    var q=el('div','qty');
    var m=el('button',null,'−');m.onclick=function(){change(k,-1)};
    var p=el('button',null,'+');p.onclick=function(){change(k,1)};
    q.appendChild(m);q.appendChild(el('span',null,String(cart[k].qty)));q.appendChild(p);
    q.appendChild(el('span',null,'₹'+cart[k].qty*cart[k].price));
    l.appendChild(q);panel.appendChild(l);
  });
  var t=el('div','line');t.appendChild(el('strong',null,'Total'));t.appendChild(el('strong',null,'₹'+cartTotal()));panel.appendChild(t);
  panel.appendChild(field('input','Your name','name'));
  panel.appendChild(field('input','Table number (or “Takeaway”)','table'));
  panel.appendChild(field('textarea','Notes (less sugar, no onion…)','note'));
  var err=el('p','err');panel.appendChild(err);
  var go=el('button','add','Place order');go.style.width='100%';go.style.padding='12px';
  go.onclick=function(){placeOrder(err,go)};panel.appendChild(go);
}
async function placeOrder(err,go){
  err.textContent='';
  if(!form.name.trim()){err.textContent='Please enter your name.';return}
  if(!dbRef){err.textContent='Online ordering is not available right now. Please order at the counter.';return}
  var items=Object.keys(cart).map(function(k){return {name:k,qty:cart[k].qty,price:cart[k].price}});
  var id='o'+Date.now().toString(36)+Math.random().toString(36).slice(2,5);
  go.disabled=true;
  try{
    if(!uid)throw new Error('no user');
    var ord={name:form.name.trim(),table:form.table.trim()||'Takeaway',note:form.note.trim(),items:items,total:cartTotal(),status:'new',createdAt:Date.now()};
    var ref=dbRef.collection('orders').doc(uid),snapC=await ref.get(),bag={};bag[id]=ord;
    if(snapC.exists)await ref.update({orders:bag});else await ref.set({orders:bag});
    placed=id.slice(-4).toUpperCase();cart={};form.note='';renderCart();
  }catch(e){go.disabled=false;err.textContent='Could not place the order. Please try again or ask at the counter.'}
}
cartBtn.onclick=function(){renderCart();sheet.classList.add('open')};
sheet.onclick=function(e){if(e.target===sheet)sheet.classList.remove('open')};

/* ---------- Portals (admin / kitchen / floor) ---------- */
var userNs=null,role=null,owner=false,allOrders=[],ordersOn=false;
var SECS=['admin','kitchen','floor'],BTNS={admin:'adminbtn',kitchen:'kitchenbtn',floor:'floorbtn'};
function showPortal(id,quiet){SECS.forEach(function(s){document.getElementById(s).hidden=(s!==id)});if(!quiet)document.getElementById(id).scrollIntoView({behavior:'smooth'})}
function sid(x){return '#'+x.id.slice(-4).toUpperCase()}
function ago(ts){var m=Math.max(0,Math.round((Date.now()-(ts||0))/60000));return m<1?'just now':m+' min ago'}
function setStatus(x,st){var p={};p[x.id]={status:st};return dbRef.collection('orders').doc(x.uid).update({orders:p})}
function itemsUl(o){var ul=el('ul');(o.items||[]).forEach(function(i){ul.appendChild(el('li',null,i.qty+' \u00d7 '+i.name))});return ul}
function sbtn(label,fn,on){var b=el('button',on?'on':'',label);b.onclick=fn;return b}
function tableLabel(t){return /^\d+$/.test(t)?'Table '+t:t}

function applyAccess(){
  var ok={admin:owner,kitchen:owner||role==='cook',floor:owner||role==='staff'},first=null;
  SECS.forEach(function(s){
    var b=document.getElementById(BTNS[s]);b.hidden=!ok[s];
    if(ok[s]){b.onclick=function(){showPortal(s)};if(!first)first=s}
  });
  if(!first){SECS.forEach(function(s){document.getElementById(s).hidden=true});return}
  var shown=SECS.some(function(s){return !document.getElementById(s).hidden&&ok[s]});
  if(!shown)showPortal(first,true);
  SECS.forEach(function(s){if(!ok[s])document.getElementById(s).hidden=true});
  if(!ordersOn)startOrders();
}
function startOrders(){
  ordersOn=true;
  dbRef.collection('orders').onSnapshot(function(snap){
    allOrders=[];
    snap.docs.forEach(function(cd){var m=(cd.data()||{}).orders||{};Object.keys(m).forEach(function(k){allOrders.push({uid:cd.id,id:k,o:m[k]})})});
    if(owner)renderAdmin();
    if(owner||role==='cook')renderKitchen();
    if(owner||role==='staff')renderFloor();
  },function(){['admin-sub','k-sub','f-sub'].forEach(function(i){document.getElementById(i).textContent='Could not load orders.'})});
}
function renderAdmin(){
  var box=document.getElementById('orders'),sub=document.getElementById('admin-sub');box.innerHTML='';
  var list=allOrders.slice().sort(function(a,b){return (b.o.createdAt||0)-(a.o.createdAt||0)}),active=0;
  list.forEach(function(x){
    var o=x.o;if(o.status!=='done')active++;
    var c=el('div','ord'),top=el('div','top');
    top.appendChild(el('span',null,sid(x)+' \u00b7 '+(o.name||'Guest')+' \u00b7 '+(o.table||'')));
    top.appendChild(el('span',null,'\u20b9'+(o.total||0)));c.appendChild(top);
    c.appendChild(el('div','sub',new Date(o.createdAt||0).toLocaleString()));
    c.appendChild(itemsUl(o));
    if(o.note)c.appendChild(el('p',null,'Note: '+o.note));
    var s=el('div','sts');
    ['new','preparing','ready','done'].forEach(function(st){s.appendChild(sbtn(st,function(){setStatus(x,st)},o.status===st))});
    s.appendChild(sbtn('delete',async function(){
      if(!confirm('Delete this order?'))return;
      var r=dbRef.collection('orders').doc(x.uid),sn=await r.get(),m=Object.assign({},(sn.data()||{}).orders||{});
      delete m[x.id];await r.set({orders:m});
    }));
    c.appendChild(s);box.appendChild(c);
  });
  sub.textContent=!list.length?'No orders yet. New orders appear here live.':active+' active order'+(active===1?'':'s')+' \u00b7 '+list.length+' total';
}
function renderKitchen(){
  var box=document.getElementById('korders');box.innerHTML='';
  var list=allOrders.filter(function(x){return x.o.status!=='ready'&&x.o.status!=='done'}).sort(function(a,b){return (a.o.createdAt||0)-(b.o.createdAt||0)});
  document.getElementById('k-sub').textContent=list.length?list.length+' to cook \u00b7 oldest first':'All caught up. New orders appear here live.';
  list.forEach(function(x){
    var o=x.o,c=el('div','ord'),top=el('div','top');
    top.appendChild(el('span',null,sid(x)+' \u00b7 '+tableLabel(o.table||'')));top.appendChild(el('span',null,ago(o.createdAt)));c.appendChild(top);
    c.appendChild(itemsUl(o));
    if(o.note)c.appendChild(el('p','err','Note: '+o.note));
    var nx=o.status==='preparing'?['Mark ready','ready']:['Start preparing','preparing'];
    var b=el('button','add',nx[0]);b.onclick=function(){b.disabled=true;setStatus(x,nx[1])};c.appendChild(b);
    box.appendChild(c);
  });
}
function renderFloor(){
  var box=document.getElementById('forders');box.innerHTML='';
  var act=allOrders.filter(function(x){return x.o.status!=='done'}),g={};
  act.forEach(function(x){var t=x.o.table||'Takeaway';(g[t]=g[t]||[]).push(x)});
  var rdy=function(t){return g[t].some(function(x){return x.o.status==='ready'})?0:1};
  var tables=Object.keys(g).sort(function(a,b){return rdy(a)-rdy(b)||a.localeCompare(b,undefined,{numeric:true})});
  var nr=act.filter(function(x){return x.o.status==='ready'}).length;
  document.getElementById('f-sub').textContent=act.length?nr+' ready to serve \u00b7 '+act.length+' open order'+(act.length===1?'':'s'):'No open orders.';
  tables.forEach(function(t){
    var c=el('div','ord'),top=el('div','top');top.appendChild(el('span',null,tableLabel(t)));c.appendChild(top);
    g[t].sort(function(a,b){return (a.o.createdAt||0)-(b.o.createdAt||0)}).forEach(function(x){
      var o=x.o,l=el('div','line'),left=el('div');
      left.appendChild(el('strong',null,sid(x)+' \u00b7 '+(o.name||'Guest')));
      var d=el('div',null,(o.items||[]).map(function(i){return i.qty+'\u00d7 '+i.name}).join(', '));d.style.color='var(--muted)';left.appendChild(d);
      l.appendChild(left);
      if(o.status==='ready'){var b=el('button','add','Serve \u2713');b.style.marginTop='0';b.onclick=function(){b.disabled=true;setStatus(x,'done')};l.appendChild(b)}
      else l.appendChild(el('span',null,o.status==='preparing'?'\ud83d\udd25 Cooking':'\u23f3 Waiting'));
      c.appendChild(l);
    });
    box.appendChild(c);
  });
}
function initStaffUI(){
  var box=document.getElementById('staffbox');box.innerHTML='';
  box.appendChild(el('h3',null,'Staff & cooks'));
  box.appendChild(el('p','sub','Only you can add or remove people here. They must already have access to this page.'));
  var inp=el('input');inp.placeholder='Search a person by name to add\u2026';
  var res=el('div'),list=el('div'),t=null;
  box.appendChild(inp);box.appendChild(res);box.appendChild(list);
  function give(id,r){dbRef.collection('roles').doc(id).set({role:r,addedAt:Date.now()});inp.value='';res.innerHTML=''}
  inp.oninput=function(){clearTimeout(t);t=setTimeout(async function(){
    var q=inp.value.trim();res.innerHTML='';if(!q)return;
    var hits=[];try{hits=await userNs.search(q)}catch(e){}
    if(!hits.length){res.appendChild(el('p','sub','No matches. Share this page with them first.'));return}
    hits.forEach(function(p){
      var l=el('div','line');l.appendChild(el('span',null,p.name||'Unnamed'));
      var s=el('div','sts');s.appendChild(sbtn('Add as Cook',function(){give(p.id,'cook')}));s.appendChild(sbtn('Add as Staff',function(){give(p.id,'staff')}));
      l.appendChild(s);res.appendChild(l);
    });
  },250)};
  dbRef.collection('roles').onSnapshot(async function(snap){
    var ids=snap.docs.map(function(d){return d.id}),pr={};
    try{if(ids.length)pr=await userNs.profiles(ids)}catch(e){}
    list.innerHTML='';
    snap.docs.forEach(function(d){
      var l=el('div','line'),n=(pr[d.id]&&pr[d.id].name)||'Someone';
      l.appendChild(el('span',null,n+' \u00b7 '+((d.data()||{}).role==='cook'?'Cook':'Staff')));
      l.appendChild(sbtn('Remove',function(){dbRef.collection('roles').doc(d.id).delete()}));list.appendChild(l);
    });
    if(!ids.length)list.appendChild(el('p','sub','No staff added yet.'));
  });
}
(async function(){
  try{
    if(!window.claude)return;
    dbRef=await window.claude.use('db');
    userNs=await window.claude.use('user');
    if(!userNs)return;
    uid=await userNs.id();
    if(!dbRef)return;
    owner=await userNs.isOwner();
    if(owner){initStaffUI();applyAccess()}
    else if(uid){dbRef.collection('roles').doc(uid).onSnapshot(function(s){role=s.exists?(s.data()||{}).role:null;applyAccess()},function(){})}
  }catch(e){}
})();
</script>
</body>
</html>
