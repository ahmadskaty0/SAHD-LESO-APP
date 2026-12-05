
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مستودعي</title>
<style>
body{font-family:Arial;background:#101827;color:white;margin:0;padding:20px}
h1{text-align:center;color:#55d6a5}
.box{background:#1e293b;padding:18px;border-radius:14px;margin:15px 0}
input,button{width:100%;padding:13px;margin:7px 0;border:0;border-radius:8px;box-sizing:border-box;font-size:16px}
input{background:#334155;color:white}
button{background:#10b981;color:white;font-weight:bold}
.item{background:#334155;padding:12px;border-radius:8px;margin:8px 0}
small{color:#cbd5e1}
</style>
</head>
<body>
<h1>📦 مستودعي</h1>
<div class="box">
<h3>إضافة مادة جديدة</h3>
<input id="name" placeholder="اسم المادة">
<input id="qty" type="number" placeholder="الكمية">
<input id="price" type="number" placeholder="السعر">
<button onclick="addItem()">إضافة للمستودع</button>
</div>
<div class="box">
<h3>المخزون</h3>
<div id="items"></div>
</div>
<script>
let stock=JSON.parse(localStorage.getItem("stock")||"[]");
function show(){
items.innerHTML="";
stock.forEach((x,i)=>{
items.innerHTML+=`<div class="item"><b>${x.name}</b><br>الكمية: ${x.qty}<br>السعر: ${x.price}<button onclick="del(${i})">حذف</button></div>`;
});
}
function addItem(){
let n=document.getElementById("name").value;
let q=document.getElementById("qty").value;
let p=document.getElementById("price").value;
if(!n||!q){alert("أدخل اسم المادة والكمية");return}
stock.push({name:n,qty:q,price:p});
localStorage.setItem("stock",JSON.stringify(stock));
document.getElementById("name").value="";
document.getElementById("qty").value="";
document.getElementById("price").value="";
show();
}
function del(i){
stock.splice(i,1);
localStorage.setItem("stock",JSON.stringify(stock));
show();
}
show();
</script>
</body>
</html>
