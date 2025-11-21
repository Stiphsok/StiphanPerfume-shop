<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>متجر العطور الاحترافي</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
<script src="https://js.stripe.com/v3/"></script>
<style>
body { font-family: 'Cairo', sans-serif; margin:0; padding:0; direction: rtl; background:#f7f7f7; }
header { background:#222; color:#fff; padding:20px; text-align:center; }
nav a { color:#fff; text-decoration:none; margin:0 15px; font-weight:bold; }
.hero { background:#555; color:#fff; text-align:center; padding:80px 20px; font-size:2em; }
.filters { text-align:center; margin:20px; }
.filters select { padding:8px; margin:0 5px; border-radius:5px; border:1px solid #ccc; }
.products { display:grid; grid-template-columns:repeat(auto-fit, minmax(250px,1fr)); gap:20px; padding:20px; max-width:1200px; margin:auto; }
.product-card { background:#fff; border-radius:10px; overflow:hidden; box-shadow:0 2px 10px rgba(0,0,0,0.1); text-align:center; transition:0.3s; padding-bottom:10px; }
.product-card:hover { transform:translateY(-5px); }
.product-card img { width:100%; height:250px; object-fit:cover; }
.product-card h3 { margin:10px 0 5px; }
.product-card p { margin:5px 0 10px; color:#555; }
.product-card button { background:#222; color:#fff; border:none; padding:8px 15px; margin:5px; cursor:pointer; border-radius:5px; }
footer { background:#222; color:#fff; text-align:center; padding:20px; }
.admin-panel { background:#fff; padding:20px; max-width:900px; margin:20px auto; border-radius:10px; box-shadow:0 2px 10px rgba(0,0,0,0.1); }
.admin-panel h2 { text-align:center; margin-bottom:20px; }
.admin-panel label { display:block; margin-top:10px; }
.admin-panel input, .admin-panel textarea, .admin-panel select { width:100%; padding:8px; margin-top:5px; border-radius:5px; border:1px solid #ccc; }
.admin-panel button { margin-top:15px; padding:10px 15px; background:#222; color:#fff; border:none; cursor:pointer; border-radius:5px; }
.product-inputs { border:1px solid #ccc; padding:10px; margin-top:10px; border-radius:5px; background:#f9f9f9; }
.cart { position:fixed; top:20px; left:20px; background:#fff; border-radius:10px; padding:10px; box-shadow:0 2px 10px rgba(0,0,0,0.3); max-width:300px; z-index:1000; }
.cart h3 { margin:0 0 10px 0; }
.cart-item { display:flex; justify-content:space-between; margin-bottom:5px; }
.cart button { padding:3px 8px; background:#c00; border:none; color:#fff; border-radius:3px; cursor:pointer; }
.reviews { text-align:right; margin:10px; border-top:1px solid #ccc; padding-top:5px; }
.reviews-list div{border-bottom:1px solid #eee; padding:5px 0;}
</style>
</head>
<body>

<header>
<h1>متجر العطور الاحترافي</h1>
<nav>
<a href="#home">الرئيسية</a>
<a href="#products">العطور</a>
<a href="#about">عن البراند</a>
<a href="#contact">تواصل معنا</a>
</nav>
</header>

<section class="hero" id="home">
<div id="hero-text">اكتشف عطرًا يناسب شخصيتك</div>
</section>

<div class="filters">
<label>فلتر حسب النوع:</label>
<select id="filter-type">
<option value="all">الكل</option>
<option value="زهري">زهري</option>
<option value="خشبي">خشبي</option>
<option value="فاكهي">فاكهي</option>
</select>
<label>فلتر حسب السعر (أقل من):</label>
<select id="filter-price">
<option value="9999">الكل</option>
<option value="50">50$</option>
<option value="100">100$</option>
<option value="150">150$</option>
</select>
<button onclick="applyFilters()">تطبيق الفلاتر</button>
</div>

<section class="products" id="products"></section>

<div class="cart" id="cart">
<h3>سلة المشتريات</h3>
<div id="cart-items"></div>
<p>الإجمالي: $<span id="cart-total">0</span></p>
<button onclick="checkout()">الدفع</button>
</div>

<section id="about" style="padding:40px; text-align:center;">
<h2>عن البراند</h2>
<p id="about-text">نحن نقدم أفضل العطور الفاخرة التي تناسب كل الأذواق، مع الجودة والتميز.</p>
</section>

<section id="contact" style="padding:40px; text-align:center;">
<h2>تواصل معنا</h2>
<p id="contact-text">للطلبات والاستفسارات، راسلنا على واتساب أو البريد الإلكتروني.</p>
</section>

<footer>
© 2025 متجر العطور الاحترافي | جميع الحقوق محفوظة
</footer>

<!-- لوحة التحكم -->
<div class="admin-panel">
<h2>لوحة تحكم الموقع</h2>
<label>نص البطل (Hero Text)</label>
<input type="text" id="input-hero" placeholder="اكتب نص البطل هنا">
<h3>إضافة / تعديل المنتجات</h3>
<div id="product-list"></div>
<button onclick="addProductInput()">إضافة منتج جديد</button>
<h3>نصوص الصفحات</h3>
<label>نص صفحة عن البراند</label>
<textarea id="about-input"></textarea>
<label>نص صفحة التواصل</label>
<textarea id="contact-input"></textarea>
<button onclick="updateSite()">تحديث الموقع</button>
</div>

<script>
let productsData=[];
let cart=[];
let reviewsData = JSON.parse(localStorage.getItem('reviewsData') || '{}');

// إدارة المنتجات
function addProductInput(product={name:'',price:'',img:'',type:'زهري'}){
  const container=document.getElementById('product-list');
  const div=document.createElement('div');
  div.className='product-inputs';
  div.innerHTML=`
<label>اسم المنتج</label><input type="text" class="prod-name" value="${product.name}">
<label>السعر</label><input type="text" class="prod-price" value="${product.price}">
<label>رابط صورة المنتج</label><input type="text" class="prod-img" value="${product.img}">
<label>نوع المنتج</label>
<select class="prod-type">
<option value="زهري" ${product.type==='زهري'?'selected':''}>زهري</option>
<option value="خشبي" ${product.type==='خشبي'?'selected':''}>خشبي</option>
<option value="فاكهي" ${product.type==='فاكهي'?'selected':''}>فاكهي</option>
</select>
<button type="button" onclick="removeProductInput(this)">حذف هذا المنتج</button>`;
  container.appendChild(div);
}

function removeProductInput(button){button.parentElement.remove();}

function updateSite(){
  document.getElementById('hero-text').innerText=document.getElementById('input-hero').value;
  productsData=[];
  document.querySelectorAll('.product-inputs').forEach(div=>{
    const name=div.querySelector('.prod-name').value;
    const price=parseFloat(div.querySelector('.prod-price').value);
    const img=div.querySelector('.prod-img').value;
    const type=div.querySelector('.prod-type').value;
    productsData.push({name,price,img,type});
  });
  renderProducts(productsData);
  document.getElementById('about-text').innerText=document.getElementById('about-input').value;
  document.getElementById('contact-text').innerText=document.getElementById('contact-input').value;
  alert('تم تحديث الموقع!');
}

// عرض المنتجات
function renderProducts(data){
  const container=document.getElementById('products');
  container.innerHTML='';
  data.forEach(p=>{
    const card=document.createElement('div');
    card.className='product-card';
    const pid=p.name.replace(/\s/g,'');
    const whatsappLink=`https://wa.me/1234567890?text=${encodeURIComponent("أريد طلب " + p.name + " بسعر $" + p.price)}`;
    card.innerHTML=`
<img src="${p.img}" alt="${p.name}">
<h3>${p.name}</h3>
<p>$${p.price}</p>
<button onclick="addToCart('${p.name}',${p.price})">أضف للسلة</button>
<button onclick="window.open('${whatsappLink}','_blank')">اطلب عبر واتساب</button>
<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_blank" style="display:inline-block;">
<input type="hidden" name="cmd" value="_xclick">
<input type="hidden" name="business" value="your-paypal-email@example.com">
<input type="hidden" name="item_name" value="${p.name}">
<input type="hidden" name="amount" value="${p.price}">
<input type="hidden" name="currency_code" value="USD">
<button type="submit">اشترِ الآن</button>
</form>
<button onclick="payWithStripe('${p.name}', ${p.price})">اشترِ بالبطاقة (Stripe)</button>
<div class="reviews" id="reviews-${pid}">
<h4>التقييمات:</h4>
<div class="reviews-list"></div>
<label>أضف مراجعتك:</label>
<textarea class="review-text" placeholder="اكتب تعليقك هنا"></textarea>
<label>تقييم:</label>
<select class="review-stars">
<option value="1">1⭐</option>
<option value="2">2⭐</option>
<option value="3">3⭐</option>
<option value="4">4⭐</option>
<option value="5">5⭐</option>
</select>
<button onclick="addReview('${pid}')">إرسال المراجعة</button>
<p>متوسط التقييم: <span class="avg-rating">0</span>⭐</p>
</div>`;
    container.appendChild(card);
    renderReviews(pid);
  });
}

// سلة المشتريات
function addToCart(name,price){const item=cart.find(i=>i.name===name);if(item){item.qty+=1;}else{cart.push({name,price,qty:1});}renderCart();}
function removeFromCart(name){cart=cart.filter(i=>i.name!==name);renderCart();}
function renderCart(){
  const container=document.getElementById('cart-items');
  container.innerHTML='';
  let total=0;
  cart.forEach(i=>{
    total+=i.price*i.qty;
    const div=document.createElement('div');
    div.className='cart-item';
    div.innerHTML=`${i.name} x${i.qty} <span>$${(i.price*i.qty).toFixed(2)}</span> <button onclick="removeFromCart('${i.name}')">حذف</button>`;
    container.appendChild(div);
  });
  document.getElementById('cart-total').innerText=total.toFixed(2);
}
function checkout(){if(cart.length===0){alert('سلة المشتريات فارغة!');return;}alert('سيتم توجيهك للدفع عبر PayPal.');}

// مراجعات العملاء
function addReview(productId){
  const container=document.getElementById('reviews-'+productId);
  const text=container.querySelector('.review-text').value;
  const stars=parseInt(container.querySelector('.review-stars').value);
  if(!reviewsData[productId]) reviewsData[productId]=[];
  reviewsData[productId].push({text,stars});
  localStorage.setItem('reviewsData',JSON.stringify(reviewsData));
  renderReviews(productId);
  container.querySelector('.review-text').value='';
}
function renderReviews(productId){
  const container=document.getElementById('reviews-'+productId);
  const list=container.querySelector('.reviews-list');
  list.innerHTML='';
  if(!reviewsData[productId]) reviewsData[productId]=[];
  let totalStars=0;
  reviewsData[productId].forEach(r=>{
    const div=document.createElement('div');
    div.innerHTML=`<strong>${r.stars}⭐</strong> - ${r.text}`;
    list.appendChild(div);
    totalStars+=r.stars;
  });
  const avg=reviewsData[productId].length?(totalStars/reviewsData[productId].length).toFixed(1):0;
  container.querySelector('.avg-rating').innerText=avg;
}

// الفلاتر
function applyFilters(){
  const typeFilter=document.getElementById('filter-type').value;
  const priceFilter=parseFloat(document.getElementById('filter-price').value);
  const filtered=productsData.filter(p=>
    (typeFilter==='all'||p.type===typeFilter) && (p.price<=priceFilter)
  );
  renderProducts(filtered);
}

// Stripe Checkout
function payWithStripe(productName, price){
  fetch('/create-checkout-session', {
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify({productName, price})
  })
  .then(res=>res.json())
  .then(session=>{
    const stripe=Stripe('YOUR_PUBLISHABLE_KEY'); // ضع مفتاحك هنا
    return stripe.redirectToCheckout({sessionId: session.id});
  })
  .then(result=>{if(result.error) alert(result.error.message);})
  .catch(err=>console.error(err));
}

// مثال منتجات افتراضية
addProductInput({name:'عطر زهري',price:120,img:'https://images.unsplash.com/photo-1600185364510-7b2cf4ebf6a2',type:'زهري'});
addProductInput({name:'عطر خشبي',price:130,img:'https://images.unsplash.com/photo-1562158075-9b2d79ff9a2f',type:'خشبي'});
addProductInput({name:'عطر فاكهي',price:110,img:'https://images.unsplash.com/photo-1581020309721-9d5c8c5b0d8b',type:'فاكهي'});
updateSite();
</script>

</body>
</html>
