# index.html
<!doctype html>
<html lang="mr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#14532d">
<title>माझे जनरल स्टोअर</title>
<style>
:root{--green:#166534;--bg:#f4f7f4;--ink:#17231b;--muted:#647067;--line:#dce5dd}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,-apple-system,"Noto Sans Devanagari",sans-serif}
header{background:var(--green);color:white;padding:20px 16px 16px}header h1{margin:0;font-size:23px}header p{margin:5px 0 0;font-size:13px;opacity:.9}
main{max-width:760px;margin:auto;padding:14px}.tabs{display:flex;gap:8px;overflow:auto;padding:3px 0 12px}
button,.tab{border:0;border-radius:10px;padding:11px 14px;font-weight:650;font-size:14px;cursor:pointer}
.tab{background:#e5ece6;color:#294332;white-space:nowrap}.tab.active,.primary{background:var(--green);color:white}
.card{background:white;border:1px solid var(--line);border-radius:14px;padding:15px;margin:0 0 13px;box-shadow:0 2px 8px #15351b0a}
h2{font-size:18px;margin:0 0 12px}h3{font-size:15px;margin:0 0 8px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.field{margin-bottom:10px}.field.full{grid-column:1/-1}
label{display:block;font-size:13px;color:#46554a;margin-bottom:5px}
input,select,textarea{width:100%;padding:12px;border:1px solid #cbd7cd;border-radius:9px;font:inherit;font-size:16px;background:white;color:var(--ink)}
.actions{display:flex;gap:8px;flex-wrap:wrap}.secondary{background:#e7eee8;color:#24432c}.danger{background:#fee2e2;color:#991b1b}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px}.stat{background:#f0f6f0;border-radius:11px;padding:12px}.stat small{color:var(--muted)}.stat strong{display:block;font-size:21px;margin-top:3px}
.item{display:flex;justify-content:space-between;gap:10px;align-items:center;border-top:1px solid var(--line);padding:11px 0}.item:first-child{border-top:0}.item small{display:block;color:var(--muted);margin-top:3px}.right{text-align:right}.hidden{display:none!important}.empty{color:var(--muted);text-align:center;padding:18px}
footer{text-align:center;color:var(--muted);font-size:12px;padding:12px}
@media(max-width:420px){.grid{grid-template-columns:1fr}.field.full{grid-column:auto}.stats{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<header><h1 id="storeTitle">माझे जनरल स्टोअर</h1><p id="storeSub">दुकानाचा हिशोब आणि स्टॉक</p></header>
<main>
<div class="tabs">
<button class="tab active" data-tab="home">होम</button>
<button class="tab" data-tab="shop">दुकान माहिती</button>
<button class="tab" data-tab="products">वस्तू / स्टॉक</button>
<button class="tab" data-tab="sales">विक्री</button>
<button class="tab" data-tab="expenses">खर्च</button>
<button class="tab" data-tab="backup">बॅकअप</button>
</div>

<section id="home">
<div class="card"><h2>आजचा हिशोब</h2><div class="stats">
<div class="stat"><small>आजची विक्री</small><strong id="todaySales">₹0</strong></div>
<div class="stat"><small>आजचा खर्च</small><strong id="todayExpenses">₹0</strong></div>
<div class="stat"><small>एकूण वस्तू</small><strong id="productCount">0</strong></div>
<div class="stat"><small>कमी स्टॉक</small><strong id="lowStock">0</strong></div>
</div></div>
<div class="card"><h2>अलीकडील विक्री</h2><div id="recentSales" class="empty">अजून विक्री नोंदवलेली नाही.</div></div>
</section>

<section id="shop" class="hidden">
<div class="card"><h2>दुकानाची माहिती</h2><form id="shopForm">
<div class="field"><label>दुकानाचे नाव</label><input id="shopName" placeholder="उदा. माझे जनरल स्टोअर"></div>
<div class="grid">
<div class="field"><label>मालकाचे नाव</label><input id="owner" placeholder="मालकाचे नाव"></div>
<div class="field"><label>मोबाईल नंबर</label><input id="phone" inputmode="tel" placeholder="मोबाईल नंबर"></div>
<div class="field full"><label>दुकानाचा पत्ता</label><textarea id="address" rows="2" placeholder="पूर्ण पत्ता"></textarea></div>
</div><button class="primary" type="submit">माहिती सेव्ह करा</button>
</form></div>
</section>

<section id="products" class="hidden">
<div class="card"><h2>नवीन वस्तू जोडा</h2><form id="productForm">
<div class="grid">
<div class="field"><label>वस्तूचे नाव *</label><input id="pname" required placeholder="उदा. साखर"></div>
<div class="field"><label>प्रकार / कंपनी</label><input id="pcat" placeholder="किराणा"></div>
<div class="field"><label>खरेदी किंमत (₹)</label><input id="pcost" type="number" min="0" step=".01" value="0"></div>
<div class="field"><label>विक्री किंमत (₹)</label><input id="pprice" type="number" min="0" step=".01" required></div>
<div class="field"><label>सध्याचा स्टॉक</label><input id="pqty" type="number" min="0" step="1" value="0"></div>
<div class="field"><label>कमी स्टॉक मर्यादा</label><input id="pmin" type="number" min="0" value="5"></div>
</div><button class="primary" type="submit">वस्तू सेव्ह करा</button>
</form></div>
<div class="card"><h2>वस्तूंची यादी</h2><div id="productList" class="empty">वस्तू जोडलेल्या नाहीत.</div></div>
</section>

<section id="sales" class="hidden">
<div class="card"><h2>विक्री नोंदवा</h2><form id="saleForm">
<div class="field"><label>वस्तू निवडा *</label><select id="saleProduct" required><option value="">वस्तू निवडा</option></select></div>
<div class="grid">
<div class="field"><label>प्रमाण</label><input id="saleQty" type="number" min="1" step="1" value="1" required></div>
<div class="field"><label>एकूण रक्कम (₹)</label><input id="saleTotal" readonly placeholder="आपोआप मोजले जाईल"></div>
<div class="field"><label>ग्राहकाचे नाव (ऐच्छिक)</label><input id="customer" placeholder="ग्राहकाचे नाव"></div>
</div><button class="primary" type="submit">विक्री सेव्ह करा</button>
</form></div>
<div class="card"><h2>विक्री नोंदी</h2><div id="salesList" class="empty">विक्री नोंद नाही.</div></div>
</section>

<section id="expenses" class="hidden">
<div class="card"><h2>खर्च नोंदवा</h2><form id="expenseForm">
<div class="field"><label>खर्चाचे कारण *</label><input id="expenseName" required placeholder="उदा. दुकान भाडे"></div>
<div class="grid"><div class="field"><label>रक्कम (₹) *</label><input id="expenseAmount" type="number" min=".01" step=".01" required></div>
<div class="field"><label>तारीख</label><input id="expenseDate" type="date" required></div></div>
<button class="primary" type="submit">खर्च सेव्ह करा</button>
</form></div>
<div class="card"><h2>खर्चाच्या नोंदी</h2><div id="expenseList" class="empty">खर्च नोंद नाही.</div></div>
</section>

<section id="backup" class="hidden">
<div class="card"><h2>डेटाचा बॅकअप</h2><p>मोबाईल बदलण्यापूर्वी किंवा ब्राउझरचा डेटा साफ करण्यापूर्वी बॅकअप डाउनलोड करा.</p>
<div class="actions"><button class="primary" id="exportBtn">बॅकअप डाउनलोड करा</button><label class="secondary" style="display:inline-block;padding:11px 14px;border-radius:10px;cursor:pointer">बॅकअप परत भरा<input id="importFile" type="file" accept="application/json" hidden></label></div>
<p style="font-size:12px;color:#647067">माहिती या मोबाईलच्या या ब्राउझरमध्ये सेव्ह होते. ब्राउझरचा डेटा पुसल्यास माहिती जाऊ शकते.</p>
</div>
<div class="card"><h2>सर्व माहिती पुसा</h2><button class="danger" id="clearBtn">सर्व डेटा डिलीट करा</button></div>
</section>
<footer>तुमचा डेटा या मोबाईलमध्येच सेव्ह होतो.</footer>
</main>
<script>
const KEY='generalStoreLocalV1';
let db=JSON.parse(localStorage.getItem(KEY)||'null')||{shop:{},products:[],sales:[],expenses:[]};
const $=id=>document.getElementById(id);
const money=n=>'₹'+Number(n||0).toLocaleString('en-IN',{maximumFractionDigits:2});
const today=()=>new Date().toISOString().slice(0,10);
function save(){localStorage.setItem(KEY,JSON.stringify(db));render()}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function showTab(tab){document.querySelectorAll('main section').forEach(s=>s.classList.add('hidden'));$(tab).classList.remove('hidden');document.querySelectorAll('.tab').forEach(b=>b.classList.toggle('active',b.dataset.tab===tab))}
document.querySelectorAll('.tab').forEach(b=>b.addEventListener('click',()=>showTab(b.dataset.tab)));
$('shopForm').addEventListener('submit',e=>{e.preventDefault();db.shop={name:$('shopName').value,owner:$('owner').value,phone:$('phone').value,address:$('address').value};save();alert('दुकानाची माहिती सेव्ह झाली.')});
$('productForm').addEventListener('submit',e=>{e.preventDefault();db.products.push({id:crypto.randomUUID(),name:$('pname').value.trim(),cat:$('pcat').value,cost:+$('pcost').value,price:+$('pprice').value,qty:+$('pqty').value,min:+$('pmin').value});e.target.reset();$('pcost').value=0;$('pqty').value=0;$('pmin').value=5;save();alert('वस्तू सेव्ह झाली.')});
function updateTotal(){let p=db.products.find(x=>x.id===$('saleProduct').value);$('saleTotal').value=p?money(p.price*(+$('saleQty').value||0)):''}
$('saleProduct').addEventListener('change',updateTotal);$('saleQty').addEventListener('input',updateTotal);
$('saleForm').addEventListener('submit',e=>{e.preventDefault();let p=db.products.find(x=>x.id===$('saleProduct').value),q=+$('saleQty').value;if(!p)return;if(q>p.qty){alert('इतका स्टॉक उपलब्ध नाही.');return}p.qty-=q;db.sales.unshift({id:crypto.randomUUID(),name:p.name,qty:q,total:p.price*q,customer:$('customer').value,date:today()});e.target.reset();$('saleQty').value=1;save();alert('विक्री सेव्ह झाली आणि स्टॉक कमी झाला.')});
$('expenseDate').value=today();
$('expenseForm').addEventListener('submit',e=>{e.preventDefault();db.expenses.unshift({id:crypto.randomUUID(),name:$('expenseName').value,amount:+$('expenseAmount').value,date:$('expenseDate').value});e.target.reset();$('expenseDate').value=today();save();alert('खर्च सेव्ह झाला.')});
function render(){
$('storeTitle').textContent=db.shop.name||'माझे जनरल स्टोअर';$('storeSub').textContent=[db.shop.owner,db.shop.phone,db.shop.address].filter(Boolean).join(' • ')||'दुकानाचा हिशोब आणि स्टॉक';
$('shopName').value=db.shop.name||'';$('owner').value=db.shop.owner||'';$('phone').value=db.shop.phone||'';$('address').value=db.shop.address||'';
$('todaySales').textContent=money(db.sales.filter(x=>x.date===today()).reduce((a,x)=>a+x.total,0));
$('todayExpenses').textContent=money(db.expenses.filter(x=>x.date===today()).reduce((a,x)=>a+x.amount,0));
$('productCount').textContent=db.products.length;$('lowStock').textContent=db.products.filter(x=>x.qty<=x.min).length;
$('productList').innerHTML=db.products.length?db.products.map(p=>`<div class="item"><div><b>${esc(p.name)}</b><small>${esc(p.cat)} • खरेदी ${money(p.cost)} • विक्री ${money(p.price)}</small><small>स्टॉक: ${p.qty} ${p.qty<=p.min?' • कमी स्टॉक':''}</small></div><div class="right"><button class="secondary" onclick="restock('${p.id}')">स्टॉक +</button><button class="danger" onclick="delProduct('${p.id}')">हटवा</button></div></div>`).join(''):'<div class="empty">वस्तू जोडलेल्या नाहीत.</div>';
$('saleProduct').innerHTML='<option value="">वस्तू निवडा</option>'+db.products.map(p=>`<option value="${p.id}">${esc(p.name)} — ${money(p.price)} (स्टॉक ${p.qty})</option>`).join('');
$('salesList').innerHTML=db.sales.length?db.sales.map(s=>`<div class="item"><div><b>${esc(s.name)} × ${s.qty}</b><small>${esc(s.date)} ${s.customer?'• '+esc(s.customer):''}</small></div><b>${money(s.total)}</b></div>`).join(''):'<div class="empty">विक्री नोंद नाही.</div>';
$('expenseList').innerHTML=db.expenses.length?db.expenses.map(x=>`<div class="item"><div><b>${esc(x.name)}</b><small>${esc(x.date)}</small></div><b>${money(x.amount)}</b></div>`).join(''):'<div class="empty">खर्च नोंद नाही.</div>';
$('recentSales').innerHTML=db.sales.length?db.sales.slice(0,5).map(s=>`<div class="item"><div><b>${esc(s.name)} × ${s.qty}</b><small>${esc(s.date)}</small></div><b>${money(s.total)}</b></div>`).join(''):'अजून विक्री नोंदवलेली नाही.';
}
window.restock=id=>{let p=db.products.find(x=>x.id===id),n=prompt('किती स्टॉक वाढवायचा?', '1');if(n!==null&&Number.isFinite(+n)&&+n>0){p.qty+=Math.floor(+n);save()}};
window.delProduct=id=>{if(confirm('ही वस्तू हटवायची का?')){db.products=db.products.filter(x=>x.id!==id);save()}};
$('exportBtn').onclick=()=>{let blob=new Blob([JSON.stringify(db,null,2)],{type:'application/json'}),a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='general-store-backup-'+today()+'.json';a.click();URL.revokeObjectURL(a.href)};
$('importFile').onchange=async e=>{let f=e.target.files[0];if(!f)return;try{let d=JSON.parse(await f.text());if(!d.shop||!Array.isArray(d.products)||!Array.isArray(d.sales)||!Array.isArray(d.expenses))throw Error();if(confirm('सध्याचा डेटा बदलून बॅकअपमधील डेटा भरायचा का?')){db=d;save();alert('बॅकअप परत भरला.')}}catch{alert('ही बॅकअप फाईल योग्य नाही.')}e.target.value=''};
$('clearBtn').onclick=()=>{if(confirm('सर्व दुकान माहिती, स्टॉक, विक्री आणि खर्च कायमचे पुसायचे?')){db={shop:{},products:[],sales:[],expenses:[]};save()}};
render();
</script>
</body></html>