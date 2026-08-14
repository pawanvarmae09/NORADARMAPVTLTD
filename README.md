<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#0f766e">
<title>Nora Derma Pvt. Ltd. — Online Orders</title>
<style>
:root{--p:#0f766e;--pd:#115e59;--bg:#f7faf9;--card:#fff;--text:#17201f;--muted:#64716f;--line:#dfe8e5;--danger:#b42318}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;background:var(--bg);color:var(--text)}
header{background:linear-gradient(135deg,#0f766e,#134e4a);color:#fff;padding:22px 16px 26px;position:sticky;top:0;z-index:20;box-shadow:0 4px 18px #0002}
.header{max-width:1100px;margin:auto;display:flex;align-items:center;justify-content:space-between;gap:12px}.brand h1{margin:0;font-size:23px}.brand p{margin:4px 0 0;font-size:13px;opacity:.9}.contact{font-size:12px;text-align:right;line-height:1.5}
main{max-width:1100px;margin:auto;padding:18px 14px 100px}.hero{background:#e7f5f2;border:1px solid #cde8e2;border-radius:18px;padding:18px;margin-bottom:16px}.hero h2{margin:0 0 6px;font-size:22px}.hero p{margin:0;color:var(--muted);font-size:14px}
.filters{display:flex;gap:8px;overflow:auto;padding:4px 1px 12px;scrollbar-width:none}.filters::-webkit-scrollbar{display:none}.filter{border:1px solid var(--line);background:#fff;color:var(--text);padding:9px 14px;border-radius:999px;white-space:nowrap;cursor:pointer}.filter.active{background:var(--p);border-color:var(--p);color:#fff}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.product{background:var(--card);border:1px solid var(--line);border-radius:16px;overflow:hidden;box-shadow:0 3px 12px #1231}.product img{width:100%;aspect-ratio:1/1;object-fit:cover;background:#eef3f2;display:block}.body{padding:12px}.cat{font-size:11px;color:var(--p);font-weight:700;text-transform:uppercase;letter-spacing:.04em}.product h3{font-size:16px;margin:4px 0}.desc{font-size:12px;color:var(--muted);min-height:34px;margin:0 0 10px}.price{font-size:18px;font-weight:800;margin-bottom:10px}.add{width:100%;border:0;background:var(--p);color:#fff;border-radius:10px;padding:11px;font-weight:700;cursor:pointer}.add:active{transform:scale(.98)}
#cartBtn{position:fixed;right:16px;bottom:18px;z-index:30;border:0;border-radius:50px;background:#111827;color:#fff;padding:13px 17px;box-shadow:0 8px 25px #0004;cursor:pointer;font-weight:700}.badge{background:#f59e0b;color:#111;padding:2px 7px;border-radius:20px;margin-left:5px}
#wa{position:fixed;left:15px;bottom:18px;z-index:30;background:#25d366;color:#fff;text-decoration:none;padding:12px 15px;border-radius:30px;font-weight:700;box-shadow:0 8px 22px #0003}
.overlay{position:fixed;inset:0;background:#0008;z-index:40;display:none;align-items:flex-end;justify-content:center}.overlay.show{display:flex}.modal{background:#fff;width:min(680px,100%);max-height:92vh;overflow:auto;border-radius:22px 22px 0 0;padding:18px}.modalHead{display:flex;justify-content:space-between;align-items:center}.modal h2{margin:0}.close{border:0;background:#eef2f1;border-radius:50%;width:38px;height:38px;font-size:20px;cursor:pointer}.cartRow{display:grid;grid-template-columns:1fr auto auto;gap:10px;align-items:center;border-bottom:1px solid var(--line);padding:12px 0}.cartName{font-weight:700}.cartMeta{font-size:12px;color:var(--muted)}.qty{display:flex;align-items:center;gap:7px}.qty button{width:30px;height:30px;border:1px solid var(--line);background:#fff;border-radius:8px;cursor:pointer}.remove{border:0;background:none;color:var(--danger);font-size:12px;cursor:pointer}.total{display:flex;justify-content:space-between;font-size:19px;font-weight:800;padding:16px 0}.primary{width:100%;border:0;background:var(--p);color:#fff;padding:13px;border-radius:11px;font-weight:800;font-size:15px;cursor:pointer}
.form{display:none}.form.show{display:block}.form label{display:block;font-size:13px;font-weight:700;margin:12px 0 6px}.form input,.form textarea{width:100%;padding:12px;border:1px solid #ccd8d5;border-radius:10px;font:inherit}.form textarea{min-height:85px;resize:vertical}.note{font-size:12px;color:var(--muted);margin:10px 0}.success{text-align:center;padding:20px}.success h2{color:var(--p)}.waLink{display:inline-block;margin-top:10px;background:#25d366;color:#fff;text-decoration:none;padding:12px 16px;border-radius:10px;font-weight:700}
footer{text-align:center;color:var(--muted);font-size:12px;padding:25px 12px;border-top:1px solid var(--line)}
@media(min-width:700px){.grid{grid-template-columns:repeat(4,1fr)}main{padding-top:24px}.overlay{align-items:center}.modal{border-radius:22px}}
</style>
</head>
<body>
<header><div class="header"><div class="brand"><h1>Nora Derma Pvt. Ltd.</h1><p>Represented by ND Clinic &amp; Lab</p></div><div class="contact">Gori Nagari, near Birla Hospital, Indore<br>☎ 95227-45828</div></div></header>

<main>
<section class="hero"><h2>Skin Care &amp; Hair Care</h2><p>Order online easily. We will contact you on WhatsApp to confirm availability, pricing and delivery.</p></section>
<div id="filters" class="filters"></div>
<section id="products" class="grid"></section>
</main>

<a id="wa" href="https://wa.me/919522745828" target="_blank" rel="noopener">💬 WhatsApp</a>
<button id="cartBtn" onclick="openCart()">🛒 Cart <span id="count" class="badge">0</span></button>

<div id="overlay" class="overlay" onclick="if(event.target===this)closeCart()">
<div class="modal">
<div class="modalHead"><h2 id="modalTitle">Your Cart</h2><button class="close" onclick="closeCart()">×</button></div>
<div id="cartView"></div>
<div id="checkoutForm" class="form">
<form id="orderForm" action="https://formspree.io/f/YOUR_FORMSPREE_FORM_ID" method="POST">
<input type="hidden" name="_subject" value="New Online Order — Nora Derma Pvt. Ltd.">
<input type="hidden" name="order_summary" id="orderSummary">
<label>Customer Name *</label><input name="customer_name" required autocomplete="name">
<label>Phone Number *</label><input name="customer_phone" required type="tel" inputmode="tel" autocomplete="tel">
<label>Delivery Address *</label><textarea name="delivery_address" required autocomplete="street-address"></textarea>
<label>Special Instructions</label><textarea name="special_instructions" placeholder="Optional"></textarea>
<p class="note">Your order is an order request only. No online payment is taken.</p>
<button class="primary" type="submit">Submit Order</button>
</form>
</div>
<div id="success" class="success" style="display:none"><h2>Order placed!</h2><p>Nora Derma Pvt. Ltd. will contact you on WhatsApp to confirm.</p><a class="waLink" href="https://wa.me/919522745828" target="_blank" rel="noopener">Message us on WhatsApp</a></div>
</div></div>

<footer>Nora Derma Pvt. Ltd. · Skin Care &amp; Hair Care · Orders are confirmed manually.</footer>

<script>
const products=[
{name:"Mela Glow",price:540,cat:"Skin Care",img:"https://i.ibb.co/8gSXjs8b/file-0000000007388207b87c2ce3be5781d7.png",desc:"Skin-care product for a brighter-looking complexion."},
{name:"Lumina Hair Roller",price:350,cat:"Hair Care",img:"https://i.ibb.co/jkFczPPc/file-0000000079ec71fa8a7608edece43591.png",desc:"Premium Lumina roller for dark spots and styling care."},
{name:"Derma Glow Lotion",price:420,cat:"Skin Care",img:"https://i.ibb.co/rRGw8zQx/file-000000002c8071fd93dabeaa88c94f73.png",desc:"Daily-use cosmetic lotion for smooth, cared-for skin."},
{name:"Vitamin Face Wash",price:220,cat:"Skin Care",img:"https://i.ibb.co/8gSXjs8b/file-0000000007388207b87c2ce3be5781d7.png",desc:"Gentle face cleansing for a fresh daily routine."},
{name:"Hair Care Serum",price:399,cat:"Hair Care",img:"https://i.ibb.co/jkFczPPc/file-0000000079ec71fa8a7608edece43591.png",desc:"Lightweight serum for a neat, smooth hair-care routine."},
{name:"Brightening Cream",price:475,cat:"Skin Care",img:"https://i.ibb.co/rRGw8zQx/file-000000002c8071fd93dabeaa88c94f73.png",desc:"Simple cosmetic cream for everyday skin care."},
{name:"Scalp Care Oil",price:325,cat:"Hair Care",img:"https://i.ibb.co/jkFczPPc/file-0000000079ec71fa8a7608edece43591.png",desc:"Hair and scalp care oil for a regular grooming routine."},
{name:"Daily Moisturizer",price:360,cat:"Skin Care",img:"https://i.ibb.co/8gSXjs8b/file-0000000007388207b87c2ce3be5781d7.png",desc:"Everyday moisturizer for comfortable, hydrated-looking skin."},
{name:"Hair Styling Roller Set",price:350,cat:"Hair Care",img:"https://i.ibb.co/jkFczPPc/file-0000000079ec71fa8a7608edece43591.png",desc:"Reusable rollers designed for easy at-home styling."},
{name:"Skin Care Combo",price:699,cat:"Combos",img:"https://i.ibb.co/rRGw8zQx/file-000000002c8071fd93dabeaa88c94f73.png",desc:"Convenient combination for a simple skin-care routine."}
];
let cart=JSON.parse(localStorage.getItem("noraCart")||"[]");
const money=n=>`₹${n.toLocaleString("en-IN")}`;
function save(){localStorage.setItem("noraCart",JSON.stringify(cart));updateCount()}
function updateCount(){document.getElementById("count").textContent=cart.reduce((s,x)=>s+x.qty,0)}
function renderFilters(){let cats=["All",...new Set(products.map(p=>p.cat))];document.getElementById("filters").innerHTML=cats.map((c,i)=>`<button class="filter ${i===0?"active":""}" onclick="filterProducts('${c}',this)">${c}</button>`).join("")}
function renderProducts(cat="All"){document.getElementById("products").innerHTML=products.filter(p=>cat==="All"||p.cat===cat).map((p,i)=>`<article class="product"><img loading="lazy" src="${p.img}" alt="${p.name}"><div class="body"><div class="cat">${p.cat}</div><h3>${p.name}</h3><p class="desc">${p.desc}</p><div class="price">${money(p.price)}</div><button class="add" onclick="add(${i})">Add to Cart</button></div></article>`).join("")}
function filterProducts(cat,btn){document.querySelectorAll(".filter").forEach(x=>x.classList.remove("active"));btn.classList.add("active");renderProducts(cat)}
function add(i){let p=products[i],x=cart.find(x=>x.name===p.name);x?x.qty++:cart.push({name:p.name,price:p.price,qty:1});save();renderCart();document.getElementById("cartBtn").animate([{transform:"scale(1)"},{transform:"scale(1.12)"},{transform:"scale(1)"}],{duration:300})}
function change(name,d){let x=cart.find(x=>x.name===name);if(!x)return;x.qty+=d;if(x.qty<1)cart=cart.filter(y=>y.name!==name);save();renderCart()}
function removeItem(name){cart=cart.filter(x=>x.name!==name);save();renderCart()}
function total(){return cart.reduce((s,x)=>s+x.price*x.qty,0)}
function renderCart(){let v=document.getElementById("cartView");if(!cart.length){v.innerHTML='<p class="note">Your cart is empty.</p>';return}
v.innerHTML=cart.map(x=>`<div class="cartRow"><div><div class="cartName">${x.name}</div><div class="cartMeta">${money(x.price)} × ${x.qty} = ${money(x.price*x.qty)}</div><button class="remove" onclick="removeItem('${x.name.replace(/'/g,"\\'")}')">Remove</button></div><div class="qty"><button onclick="change('${x.name.replace(/'/g,"\\'")}',-1)">−</button><b>${x.qty}</b><button onclick="change('${x.name.replace(/'/g,"\\'")}',1)">+</button></div><b>${money(x.price*x.qty)}</b></div>`).join("")+`<div class="total"><span>Grand Total</span><span>${money(total())}</span></div><button class="primary" onclick="startCheckout()">Place Order</button>`}
function openCart(){document.getElementById("overlay").classList.add("show");resetModal();renderCart()}
function closeCart(){document.getElementById("overlay").classList.remove("show")}
function resetModal(){document.getElementById("modalTitle").textContent="Your Cart";document.getElementById("cartView").style.display="block";document.getElementById("checkoutForm").classList.remove("show");document.getElementById("success").style.display="none"}
function startCheckout(){if(!cart.length)return;document.getElementById("cartView").style.display="none";document.getElementById("checkoutForm").classList.add("show");document.getElementById("modalTitle").textContent="Checkout"}
function makeSummary(data){return ["NORA DERMA PVT. LTD. — NEW ORDER","",...cart.map(x=>`${x.name} | Qty: ${x.qty} | Price: ${money(x.price)} | Subtotal: ${money(x.price*x.qty)}`),"",`GRAND TOTAL: ${money(total())}`,"","CUSTOMER DETAILS",`Name: ${data.get("customer_name")}`,`Phone: ${data.get("customer_phone")}`,`Address: ${data.get("delivery_address")}`,`Special Instructions: ${data.get("special_instructions")||"None"}`].join("\\n")}
document.getElementById("orderForm").addEventListener("submit",async e=>{e.preventDefault();let f=e.currentTarget,d=new FormData(f);document.getElementById("orderSummary").value=makeSummary(d);try{let r=await fetch(f.action,{method:"POST",body:new FormData(f),headers:{Accept:"application/json"}});if(!r.ok)throw new Error();localStorage.removeItem("noraCart");cart=[];updateCount();document.getElementById("checkoutForm").classList.remove("show");document.getElementById("cartView").style.display="none";document.getElementById("success").style.display="block";document.getElementById("modalTitle").textContent="Thank You";f.reset()}catch(err){alert("Order could not be submitted. Please check your Formspree form ID and internet connection, then try again.")}});
renderFilters();renderProducts();updateCount();
</script>
</body>
</html>
