<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DESIGN ARTB</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 font-family:Arial,sans-serif;
 background:#101010;
 color:white;
}
header{
 text-align:center;
 padding:45px 15px;
 background:linear-gradient(135deg,#080808,#292016);
 border-bottom:2px solid #c69b45;
}
header h1{
 color:#d8ad55;
 font-size:38px;
 letter-spacing:4px;
 margin:0 0 12px;
}
header p{color:#ddd}
nav{
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:10px;
 padding:18px;
 background:#171717;
 position:sticky;
 top:0;
 z-index:5;
}
nav button{
 background:transparent;
 color:#d8ad55;
 border:1px solid #c69b45;
 padding:10px 16px;
 cursor:pointer;
 border-radius:5px;
}
nav button:hover{background:#c69b45;color:#111}
h2{
 text-align:center;
 color:#d8ad55;
 margin:35px 10px 20px;
}
.products{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:20px;
 padding:20px;
 max-width:1200px;
 margin:auto;
}
.product{
 background:#1b1b1b;
 border:1px solid #40331e;
 border-radius:10px;
 overflow:hidden;
 text-align:center;
 padding-bottom:18px;
}
.product img{
 width:100%;
 height:230px;
 object-fit:contain;
 background:#fff;
}
.product h3{color:#e0b85d;font-size:17px}
.price{font-size:20px;font-weight:bold}
.quantity{
 display:flex;
 justify-content:center;
 align-items:center;
 gap:18px;
 margin:14px 0;
}
.quantity button{
 background:#c69b45;
 color:#111;
 border:0;
 border-radius:5px;
 font-size:21px;
 font-weight:bold;
 width:38px;
 height:34px;
 cursor:pointer;
}
.quantity span{
 font-size:19px;
 min-width:20px;
}
.product .add{
 background:#c69b45;
 color:#111;
 border:0;
 padding:11px 18px;
 border-radius:5px;
 cursor:pointer;
 font-weight:bold;
}
.cart{
 max-width:850px;
 margin:30px auto;
 padding:20px;
 background:#1b1b1b;
 border:1px solid #c69b45;
 border-radius:10px;
}
.cart-item{
 display:flex;
 justify-content:space-between;
 align-items:center;
 gap:10px;
 border-bottom:1px solid #444;
 padding:12px 0;
 flex-wrap:wrap;
}
.qty button{
 background:#c69b45;
 border:0;
 padding:5px 11px;
 cursor:pointer;
 margin:0 4px;
}
.total{
 text-align:right;
 color:#e0b85d;
 font-size:23px;
 font-weight:bold;
 margin-top:20px;
}
form{
 max-width:650px;
 margin:25px auto;
 padding:20px;
 background:#1b1b1b;
 border:1px solid #c69b45;
 border-radius:10px;
}
form input,form textarea{
 display:block;
 width:100%;
 padding:13px;
 margin:12px 0;
 background:#101010;
 border:1px solid #555;
 border-radius:5px;
 color:white;
 font-size:15px;
}
form label{color:#d8ad55}
form button{
 width:100%;
 margin-top:12px;
 background:#c69b45;
 color:#111;
 border:0;
 padding:13px;
 border-radius:5px;
 font-weight:bold;
 cursor:pointer;
}
#success{
 display:none;
 text-align:center;
 max-width:650px;
 margin:25px auto;
 padding:30px 15px;
 background:#102719;
 border:1px solid #28a745;
 border-radius:10px;
}
.check{color:#35d46b;font-size:55px}
footer{
 text-align:center;
 padding:25px;
 color:#aaa;
 border-top:1px solid #554322;
 margin-top:40px;
}
</style>
</head>

<body>

<header>
<h1>DESIGN ARTB</h1>
<p>Votre boutique de mugs personnalisés</p>
<p style="color:#d8ad55">L'élégance dans chaque détail</p>
</header>

<nav>
<button onclick="showCategory('all')">TOUS</button>
<button onclick="showCategory('simple')">MUG SIMPLE</button>
<button onclick="showCategory('perso')">MUG PERSONNALISÉ</button>
<button onclick="showCategory('magic')">MUGS MAGIC</button>
<button onclick="document.getElementById('panier').scrollIntoView({behavior:'smooth'})">MON PANIER 🛒</button>
</nav>

<h2>NOS COLLECTIONS</h2>
<div class="products" id="products"></div>

<section class="cart" id="panier">
<h2>MON PANIER</h2>
<div id="cartItems">Votre panier est vide.</div>
<div class="total">TOTAL : <span id="total">0</span> DT</div>
</section>

<h2>FINALISER MA COMMANDE</h2>

<form id="orderForm"
action="https://formsubmit.co/khwajih20@gmail.com"
method="POST">

<input type="hidden" name="_subject" value="Nouvelle commande - DESIGN ARTB">
<input type="hidden" name="_template" value="table">
<input type="hidden" name="_captcha" value="false">
<input type="hidden" name="_next" value="">

<label>Nom et prénom</label>
<input type="text" name="Nom" id="nom" required placeholder="Votre nom complet">

<label>Téléphone</label>
<input type="tel" name="Téléphone" id="telephone" required placeholder="Votre numéro">

<label>Email</label>
<input type="email" name="Email" id="email" required placeholder="Votre email">

<label>Adresse de livraison</label>
<textarea name="Adresse" id="adresse" required placeholder="Votre adresse complète"></textarea>

<input type="hidden" name="Produits commandés" id="produitsCommande">
<input type="hidden" name="Total" id="totalCommande">

<button type="submit" id="submitBtn">CONFIRMER MA COMMANDE</button>
</form>

<div id="success">
<div class="check">✓</div>
<h2 style="color:#35d46b">VOTRE COMMANDE A ÉTÉ ENVOYÉE !</h2>
<p>Merci pour votre confiance.</p>
<p>Votre commande sera traitée dans les meilleurs délais.</p>
</div>

<footer>
<p>© 2026 DESIGN ARTB - Tous droits réservés</p>
<p>Merci de votre confiance ❤️</p>
</footer>

<script>
const products = [
{id:"s1",name:"MUG SIMPLE 01",price:17,category:"simple",img:"https://i.ibb.co/3bgdBw8/Caneca-Bicolor-Personalizada.jpg"},
{id:"s2",name:"MUG SIMPLE 02",price:17,category:"simple",img:"https://i.ibb.co/N2Rw0c1q/watermarked-img-516590929684373707.jpg"},
{id:"s3",name:"MUG SIMPLE 03",price:17,category:"simple",img:"https://i.ibb.co/V0SRvbRs/watermarked-img-16281181963833082128.jpg"},
{id:"s4",name:"MUG SIMPLE 04",price:17,category:"simple",img:"https://i.ibb.co/7NBjRVNB/watermarked-img-14546475104109716306.jpg"},

{id:"p1",name:"MUG PERSONNALISÉ 01",price:20,category:"perso",img:"https://i.ibb.co/nNqBWjr7/782852347756091489.jpg"},
{id:"p2",name:"MUG PERSONNALISÉ 02",price:20,category:"perso",img:"https://i.ibb.co/FLPBX1TV/watermarked-img-12321989188963553555.jpg"},
{id:"p3",name:"MUG PERSONNALISÉ 03",price:20,category:"perso",img:"https://i.ibb.co/4HpzMqj/watermarked-img-1552798030534736230.png"},
{id:"p4",name:"MUG PERSONNALISÉ 04",price:20,category:"perso",img:"https://i.ibb.co/kr17Kzs/Por-fin-llega-febrero-El-mes-del-amor-y-del.jpg"},

{id:"m1",name:"MUGS MAGIC 01",price:25,category:"magic",img:"https://i.ibb.co/JTR99fK/watermarked-img-7963777886373285718.jpg"},
{id:"m2",name:"MUGS MAGIC 02",price:25,category:"magic",img:"https://i.ibb.co/Jjdt3ns3/watermarked-img-11896686481051524423.jpg"},
{id:"m3",name:"MUGS MAGIC 03",price:25,category:"magic",img:"https://i.ibb.co/Nn7cFzmV/watermarked-img-11186959685364153056.jpg"},
{id:"m4",name:"MUGS MAGIC 04",price:25,category:"magic",img:"https://i.ibb.co/cpRy7MW/watermarked-img-7261480176433483322.jpg"}
];

let quantities={};
let cart=[];

products.forEach(p=>quantities[p.id]=0);

function renderProducts(category="all"){
 const container=document.getElementById("products");
 container.innerHTML="";
 products.filter(p=>category==="all"||p.category===category).forEach(p=>{
  container.innerHTML+=`
  <div class="product">
   <img src="${p.img}" alt="${p.name}">
   <h3>${p.name}</h3>
   <div class="price">${p.price} DT</div>

   <div class="quantity">
    <button type="button" onclick="changeProductQty('${p.id}',-1)">−</button>
    <span id="q-${p.id}">${quantities[p.id]}</span>
    <button type="button" onclick="changeProductQty('${p.id}',1)">+</button>
   </div>

   <button class="add" type="button" onclick="addToCart('${p.id}')">
    AJOUTER AU PANIER
   </button>
  </div>`;
 });
}

function showCategory(category){renderProducts(category)}

function changeProductQty(id,amount){
 quantities[id]=Math.max(0,quantities[id]+amount);
 const display=document.getElementById("q-"+id);
 if(display)display.textContent=quantities[id];
}

function addToCart(id){
 const qty=quantities[id];
 if(qty<=0){
  alert("Choisissez une quantité avec + avant d'ajouter.");
  return;
 }
 const product=products.find(p=>p.id===id);
 const existing=cart.find(p=>p.id===id);
 if(existing)existing.qty+=qty;
 else cart.push({...product,qty:qty});
 quantities[id]=0;
 const display=document.getElementById("q-"+id);
 if(display)display.textContent=0;
 renderCart();
}

function changeCartQty(id,amount){
 const item=cart.find(p=>p.id===id);
 if(!item)return;
 item.qty+=amount;
 if(item.qty<=0)cart=cart.filter(p=>p.id!==id);
 renderCart();
}

function renderCart(){
 const container=document.getElementById("cartItems");
 if(cart.length===0){
  container.innerHTML="Votre panier est vide.";
 }else{
  container.innerHTML=cart.map(p=>`
   <div class="cart-item">
    <span>${p.name} - ${p.price} DT</span>
    <div class="qty">
     <button type="button" onclick="changeCartQty('${p.id}',-1)">−</button>
     ${p.qty}
     <button type="button" onclick="changeCartQty('${p.id}',1)">+</button>
    </div>
    <strong>${p.price*p.qty} DT</strong>
   </div>
  `).join("");
 }
 document.getElementById("total").textContent=
 cart.reduce((sum,p)=>sum+p.price*p.qty,0);
}
document.getElementById("orderForm").addEventListener("submit", async function(e){
 e.preventDefault();

 if(cart.length===0){
  alert("Veuillez ajouter au moins un produit à votre panier.");
  return;
 }

 const btn=document.getElementById("submitBtn");
 btn.disabled=true;
 btn.textContent="ENVOI EN COURS...";

 const data={
  _subject:"Nouvelle commande - DESIGN ARTB",
  _template:"table",
  _captcha:"false",
  Nom:document.getElementById("nom").value,
  Téléphone:document.getElementById("telephone").value,
  Email:document.getElementById("email").value,
  Adresse:document.getElementById("adresse").value,
  "Produits commandés":cart.map(p=>p.name+" x "+p.qty+" = "+(p.price*p.qty)+" DT").join("\n"),
  Total:document.getElementById("total").textContent+" DT"
 };

 try{
  const response=await fetch("https://formsubmit.co/ajax/khwajih20@gmail.com",{
   method:"POST",
   headers:{
    "Content-Type":"application/json",
    "Accept":"application/json"
   },
   body:JSON.stringify(data)
  });

  const result=await response.json();

  if(response.ok && result.success){
   document.getElementById("orderForm").style.display="none";
   document.getElementById("success").style.display="block";
   document.getElementById("success").scrollIntoView({behavior:"smooth"});
  }else{
   throw new Error("Échec de l'envoi");
  }
 }catch(error){
  alert("Erreur d'envoi. Veuillez réessayer.");
  btn.disabled=false;
  btn.textContent="CONFIRMER MA COMMANDE";
 }
});
