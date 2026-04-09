<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>فروشگاه آنلاین من</title>
<style>
body {font-family: Arial;direction: rtl;margin:0;background:#eef2f7;}
header {background:#111;color:white;padding:12px 20px;display:flex;justify-content:space-between;align-items:center;}
.container {padding:15px; max-width:520px; margin:auto;}
.card {background:white;border-radius:16px;margin-bottom:15px;box-shadow:0 4px 15px rgba(0,0,0,0.1);overflow:hidden;cursor:pointer;transition:0.3s;}
.card:hover {transform: scale(1.02);}
.card img {width:100%;height:180px;object-fit:cover;}
.card-body {padding:10px;}
.price {color:#4CAF50;font-weight:bold;}
button {padding:10px;margin-top:8px;width:100%;border:none;border-radius:10px;background:#111;color:white;cursor:pointer;}
input {width:100%;padding:10px;margin:5px 0;border-radius:8px;border:1px solid #ccc;}
nav {position:fixed;bottom:0;width:100%;background:white;display:flex;justify-content:space-around;border-top:1px solid #ccc;}
.footer {text-align:center;font-size:10px;margin-top:20px;color:#777;}
.modal {position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.7);display:none;align-items:center;justify-content:center;}
.modal-content {background:white;padding:15px;border-radius:15px;width:90%;}
</style>
</head>
<body>
<header>
 <div id="shopName">فروشگاه من</div>
 <div>👋 سلام</div>
</header>
<div class="container">
 <input placeholder="🔍 جستجو..." oninput="search(this.value)">
 <div id="main"></div>
</div>
<div class="modal" id="modal" onclick="closeModal()">
 <div class="modal-content" id="modalContent"></div>
</div>
<nav>
 <button onclick="showMain()">اصلی</button>
 <button onclick="showAdd()">add</button>
 <button onclick="showAccount()">account</button>
 <button onclick="showEdit()">ویرایش</button>
 <button onclick="adminPanel()">اداره</button>
</nav>
<script>
let products = JSON.parse(localStorage.getItem('products')) || [];
let accounts = JSON.parse(localStorage.getItem('accounts')) || [];
let currentUser = null;
let shopName = localStorage.getItem('shopName') || "فروشگاه من";
let unlocked = localStorage.getItem('unlocked') || false;
document.getElementById("shopName").innerText = shopName;

function save(){
 localStorage.setItem('products', JSON.stringify(products));
 localStorage.setItem('accounts', JSON.stringify(accounts));
 localStorage.setItem('shopName', shopName);
}

function renderMain(list=products){
 let html="";
 list.forEach((p,i)=>{
  html+=`<div class="card">
   <img src="${p.img}" onerror="this.src='https://via.placeholder.com/300'">
   <div class="card-body">
    <h4>فروشنده: ${p.owner}</h4>
    <h3>${p.name}</h3>
    <p class="price">${p.price} افغانی</p>
    <button onclick="buy(${i})">خرید</button>
   </div>
  </div>`;
 });
 document.getElementById("main").innerHTML=html+'<div class="footer">subhan</div>';
}

function buy(i){
 let p = products[i];
 let msg = `سلام، میخواهم این محصول را بخرم:\n${p.name} - ${p.price} افغانی\nفروشنده: ${p.owner}`;
 window.open(`https://wa.me/${p.phone}?text=${encodeURIComponent(msg)}`);
}

function search(val){
 renderMain(products.filter(p=>p.name.includes(val)));
}

function showMain(){renderMain();}

function showAdd(){
 if(!unlocked){
  let id = prompt("آیدی:");
  let pass = prompt("رمز:");
  let found = accounts.find(a=>a.id===id && a.pass===pass);
  if(!found) return alert("آیدی یا رمز اشتباه است");
  unlocked = true;
  currentUser = found;
 }
 document.getElementById("main").innerHTML=`
  <input type="file" id="imgFile">
  <input placeholder="نام محصول" id="name">
  <input placeholder="قیمت" id="price">
  <button onclick="addProduct()">اضافه کن</button>
 `;
}

function addProduct(){
 let file=document.getElementById('imgFile').files[0];
 let reader=new FileReader();
 reader.onload=function(){
  products.push({img:reader.result,name:name.value,price:price.value,owner:currentUser.id,phone:currentUser.phone});
  save();
  showMain();
 };
 if(file) reader.readAsDataURL(file);
}

function showAccount(){
 document.getElementById("main").innerHTML=`<h3>${shopName}</h3><p>محصولات: ${products.length}</p>`;
}

function showEdit(){
 let html="";
 products.forEach((p,i)=>{
  html+=`<div class="card">
   <input value="${p.name}" onchange="products[${i}].name=this.value;save()">
   <input value="${p.price}" onchange="products[${i}].price=this.value;save()">
   <button onclick="products.splice(${i},1);save();showEdit()">حذف</button>
  </div>`;
 });
 document.getElementById("main").innerHTML=html;
}

function adminPanel(){
 let pass = prompt("رمز اداره:");
 if(pass!=="subhan.am") return alert("رمز اشتباه است");
 let html=`<h3>ساخت حساب</h3>
 <input id="newId" placeholder="آیدی">
 <input id="newPass" placeholder="رمز">
 <input id="newPhone" placeholder="شماره واتساپ">
 <button onclick="createAcc()">ساخت</button><hr>`;
 accounts.forEach(a=>{html+=`<p>${a.id} - ${a.phone}</p>`;});
 document.getElementById("main").innerHTML=html;
}

function createAcc(){
 let id=document.getElementById('newId').value;
 let pass=document.getElementById('newPass').value;
 let phone=document.getElementById('newPhone').value;
 accounts.push({id,pass,phone});
 save();
 alert("حساب ساخته شد!");
 adminPanel();
}

showMain();
</script>
</body>
</html>
