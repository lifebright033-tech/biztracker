<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BizTrack — Business Activity Tracker</title>
  <style>
    :root{--navy:#132238;--blue:#3b82f6;--cyan:#06b6d4;--green:#16a34a;--red:#dc2626;--amber:#d97706;--ink:#1e293b;--muted:#64748b;--bg:#f4f7fb;--card:#fff;--line:#e2e8f0;--shadow:0 10px 30px rgba(15,23,42,.06)}
    *{box-sizing:border-box} body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,Arial;color:var(--ink);background:#071b33}
    button,input,select{font:inherit} button{cursor:pointer;border:0}.app{display:flex;min-height:100vh}.sidebar{width:250px;background:var(--navy);color:#dbeafe;padding:24px 16px;position:fixed;inset:0 auto 0 0;z-index:5}.brand{display:flex;align-items:center;gap:11px;padding:4px 10px 30px;color:#fff;font-weight:800;font-size:20px}.brand-mark{width:34px;height:34px;border-radius:11px;background:linear-gradient(135deg,#60a5fa,#22d3ee);display:grid;place-items:center;color:#0f172a;font-weight:900}.nav-label{font-size:10px;letter-spacing:1.6px;color:#8ba3c2;margin:10px 12px}.nav button{width:100%;display:flex;align-items:center;gap:12px;background:transparent;color:#b8c7da;padding:12px;border-radius:10px;text-align:left;margin:3px 0}.nav button:hover,.nav button.active{background:#243752;color:#fff}.nav button.active{box-shadow:inset 3px 0 var(--cyan)}.side-footer{position:absolute;bottom:22px;left:26px;right:26px;color:#8296b0;font-size:12px;line-height:1.5}.main{margin-left:250px;width:calc(100% - 250px);padding:26px 34px 50px}.topbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:28px}.eyebrow{font-size:12px;color:var(--muted);margin-bottom:5px}.topbar h1{margin:0;font-size:27px;color:var(--navy)}.actions{display:flex;gap:10px;align-items:center}.select,input,select{background:#fff;border:1px solid var(--line);border-radius:9px;padding:10px 12px;outline:none;color:var(--ink)}.select:focus,input:focus,select:focus{border-color:#93c5fd;box-shadow:0 0 0 3px #dbeafe}.btn{border-radius:9px;padding:10px 15px;font-weight:700}.btn.primary{background:var(--blue);color:#fff}.btn.primary:hover{background:#2563eb}.btn.ghost{background:#fff;border:1px solid var(--line);color:var(--ink)}.btn.danger{color:var(--red);background:#fee2e2}.icon-btn{width:30px;height:30px;border-radius:8px;background:#ffedd5;color:#c2410c;font-size:18px;font-weight:800;line-height:1}.icon-btn:hover{background:#fed7aa}.icon-btn.delete{background:#fee2e2;color:#b91c1c;font-size:15px}.icon-btn.delete:hover{background:#fecaca}.page{display:none}.page.active{display:block}.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-bottom:22px}.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:19px;box-shadow:var(--shadow)}.cards>.card{background:#87ceeb;border-color:#5bb9df;box-shadow:0 7px 0 #f97316,0 12px 22px rgba(239,68,68,.28)}.cards>.card .metric-top,.cards>.card .metric-value{color:#082f49}.cards>.card .trend{color:#075985}.metric-top{display:flex;justify-content:space-between;color:var(--muted);font-size:13px}.metric-icon{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;background:#bbf7d0;color:#7dd3fc;box-shadow:0 5px 0 #f97316,0 8px 14px rgba(239,68,68,.32)}.blue,.green,.orange,.purple{background:#bbf7d0;color:#7dd3fc}.metric-value{font-size:25px;font-weight:800;color:var(--navy);margin:15px 0 4px}.trend{font-size:12px}.up{color:var(--green)}.down{color:var(--red)}.grid-2{display:grid;grid-template-columns:1.5fr 1fr;gap:18px}.card h2{font-size:16px;margin:0 0 3px;color:var(--navy)}.sub{font-size:12px;color:var(--muted);margin-bottom:18px}.bars{height:220px;display:flex;align-items:end;gap:14px;padding:10px 4px 25px;border-bottom:1px solid var(--line)}.bar-wrap{height:100%;flex:1;display:flex;align-items:end;gap:4px;justify-content:center;position:relative}.bar{width:12px;border-radius:5px 5px 0 0;background:#93c5fd}.bar.alt{background:#38bdf8}.bar-label{position:absolute;bottom:-22px;font-size:11px;color:var(--muted)}.legend{display:flex;gap:18px;font-size:11px;color:var(--muted);margin-top:13px}.dot{display:inline-block;width:8px;height:8px;border-radius:50%;margin-right:5px}.activity{display:flex;align-items:center;gap:11px;padding:12px 0;border-bottom:1px solid #f1f5f9}.activity:last-child{border:0}.activity .avatar{width:30px;height:30px;border-radius:50%;display:grid;place-items:center;background:#e0f2fe;color:#0369a1;font-size:12px;font-weight:700}.activity strong{display:block;font-size:13px}.activity span{font-size:11px;color:var(--muted)}.amount{margin-left:auto;font-weight:700;font-size:13px}.table-card{margin-top:18px}.table-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:15px}.table{width:100%;border-collapse:collapse;font-size:13px}.table th{text-align:left;color:var(--muted);font-weight:600;font-size:11px;text-transform:uppercase;letter-spacing:.4px;padding:11px 10px;border-bottom:1px solid var(--line)}.table td{padding:13px 10px;border-bottom:1px solid #f1f5f9}.table tr:last-child td{border:0}.badge{padding:5px 8px;border-radius:20px;font-size:11px;font-weight:700}.badge.green{background:#dcfce7;color:#166534}.badge.amber{background:#fef3c7;color:#92400e}.badge.red{background:#fee2e2;color:#991b1b}.empty{text-align:center;color:var(--muted);padding:32px}.form-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:13px}.form-grid label{display:flex;flex-direction:column;gap:6px;font-size:12px;color:var(--muted);font-weight:600}.form-grid .full{grid-column:1/-1}.form-actions{display:flex;justify-content:flex-end;gap:9px;margin-top:18px}.report-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.report-big{font-size:28px;font-weight:800;color:var(--navy);margin-top:9px}.progress{height:8px;background:#e2e8f0;border-radius:9px;overflow:hidden;margin-top:13px}.progress i{display:block;height:100%;border-radius:9px;background:var(--blue)}.toast{position:fixed;right:22px;bottom:22px;background:var(--navy);color:#fff;padding:12px 16px;border-radius:9px;box-shadow:var(--shadow);display:none;font-size:13px;z-index:9}.mobile-menu{display:none}.topbar h1{color:#fff!important}.topbar .eyebrow{color:#a9bdd6}.search{width:100%;margin-bottom:10px}.lines{display:flex;flex-direction:column;gap:8px}.line{display:grid;grid-template-columns:1fr 80px 36px;gap:8px}.line select,.line input{min-width:0}.total{font-size:20px;font-weight:800;text-align:right}.table .btn{padding:6px 10px}
    @media(max-width:1000px){.cards{grid-template-columns:repeat(2,1fr)}.grid-2{grid-template-columns:1fr}.report-grid{grid-template-columns:1fr 1fr}}
    @media(max-width:700px){.sidebar{transform:translateX(-100%);transition:.2s}.sidebar.open{transform:translateX(0)}.main{margin-left:0;width:100%;padding:20px 15px}.mobile-menu{display:inline-grid;place-items:center;background:#fff;border:1px solid var(--line);border-radius:8px;width:40px;height:40px}.topbar{gap:10px;align-items:flex-start}.topbar h1{font-size:22px}.actions{flex-wrap:wrap;justify-content:flex-end}.actions .select{display:none}.cards,.report-grid{grid-template-columns:1fr 1fr}.card{padding:15px}.form-grid{grid-template-columns:1fr}.form-grid .full{grid-column:auto}.table-card{overflow:auto}.table{min-width:640px}}
  </style>
</head>
<body>
<div class="app">
  <aside class="sidebar" id="sidebar"><div class="brand"><div class="brand-mark">B</div>BizTrack</div><div class="nav-label">WORKSPACE</div><nav class="nav">
    <button class="active" data-page="dashboard">▦ <span>Dashboard</span></button><button data-page="sales">↗ <span>Sales</span></button><button data-page="expenses">↘ <span>Expenses</span></button><button data-page="inventory">▤ <span>Inventory / Stock</span></button><button data-page="customers">♙ <span>Customers</span></button><button data-page="receipts">▣ <span>Receipts</span></button><button data-page="reports">◔ <span>Reports</span></button><button data-page="settings">⚙ <span>Settings</span></button>
  </nav><div class="side-footer">Business activity at a glance.<br>Data is stored in this browser.</div></aside>
  <main class="main"><div class="topbar"><div style="display:flex;gap:10px;align-items:flex-start"><button class="mobile-menu" onclick="document.getElementById('sidebar').classList.toggle('open')">☰</button><div><div class="eyebrow" id="today"></div><h1 id="pageTitle">Welcome</h1></div></div><div class="actions"><select class="select" id="period" onchange="renderAll()"><option>This month</option><option>Last month</option><option>This year</option><option>All time</option></select><button class="btn primary" onclick="openModal('sale')">+ New sale</button></div></div>

  <section class="page active" id="dashboard"><div class="cards"><div class="card"><div class="metric-top">Revenue <div class="metric-icon blue">↗</div></div><div class="metric-value" id="revenueMetric">$0.00</div><div class="trend up">↑ Updated from sales</div></div><div class="card"><div class="metric-top">Expenses <div class="metric-icon orange">↘</div></div><div class="metric-value" id="expenseMetric">$0.00</div><div class="trend down">Operating costs</div></div><div class="card"><div class="metric-top">Net profit <div class="metric-icon green">◆</div></div><div class="metric-value" id="profitMetric">$0.00</div><div class="trend up">Sales less stock cost and expenses</div></div><div class="card"><div class="metric-top">Stock items <div class="metric-icon purple">▤</div></div><div class="metric-value" id="stockMetric">0</div><div class="trend" id="stockNote">Add inventory items</div></div></div><div class="grid-2"><div class="card"><h2>Cash flow overview</h2><div class="sub">Sales and expenses for the last 6 months</div><div class="bars" id="chart"></div><div class="legend"><span><i class="dot" style="background:#93c5fd"></i>Sales</span><span><i class="dot" style="background:#38bdf8"></i>Expenses</span></div></div><div class="card"><h2>Recent activity</h2><div class="sub">Your latest business records</div><div id="activity"></div></div></div><div class="card table-card"><div class="table-head"><div><h2>Recent sales</h2><div class="sub" style="margin:3px 0 0">Latest recorded transactions</div></div><button class="btn ghost" onclick="showPage('sales')">View all</button></div><div id="recentSales"></div></div></section>

  <section class="page" id="sales"><div class="card"><div class="table-head"><div><h2>Sales transactions</h2><div class="sub" style="margin:3px 0 0">Record and monitor incoming sales</div></div><button class="btn ghost" onclick="exportCSV()">Export CSV</button><button class="btn primary" onclick="openModal('sale')">+ Add sale</button></div><input class="search" data-table="salesTable" placeholder="Search sales" aria-label="Search sales"><div id="salesTable"></div></div></section>
  <section class="page" id="expenses"><div class="card"><div class="table-head"><div><h2>Expenses</h2><div class="sub" style="margin:3px 0 0">Track business spending</div></div><button class="btn primary" onclick="openModal('expense')">+ Add expense</button></div><div id="expensesTable"></div></div></section>
  <section class="page" id="inventory"><div class="card"><div class="table-head"><div><h2>Inventory & stock</h2><div class="sub" style="margin:3px 0 0">Keep an eye on your product quantities</div></div><button class="btn primary" onclick="openModal('stock')">+ Add item</button></div><input class="search" data-table="inventoryTable" placeholder="Search products" aria-label="Search products"><div id="inventoryTable"></div></div></section>
  <section class="page" id="customers"><div class="card"><div class="table-head"><div><h2>Customers</h2><div class="sub" style="margin:3px 0 0">Manage your customer list</div></div><button class="btn primary" onclick="openModal('customer')">+ Add customer</button></div><input class="search" data-table="customersTable" placeholder="Search customers" aria-label="Search customers"><div id="customersTable"></div></div></section>
  <section class="page" id="receipts"><div class="card"><div class="table-head"><div><h2>Receipts</h2><div class="sub" style="margin:3px 0 0">Sales receipts generated from your transactions</div></div><button class="btn ghost" onclick="printReceipt()">Print latest receipt</button></div><div id="receiptsTable"></div></div></section>
  <section class="page" id="reports"><div class="report-grid"><div class="card"><div class="eyebrow">Total revenue</div><div class="report-big" id="reportRevenue">$0.00</div><div class="progress"><i id="revProgress" style="width:0"></i></div></div><div class="card"><div class="eyebrow">Total expenses</div><div class="report-big" id="reportExpenses">$0.00</div><div class="progress"><i id="expProgress" style="width:0;background:#f59e0b"></i></div></div><div class="card"><div class="eyebrow">Profit margin</div><div class="report-big" id="reportMargin">0%</div><div class="progress"><i id="marginProgress" style="width:0;background:#22c55e"></i></div></div></div><div class="card table-card"><h2>Business summary</h2><div class="sub">A quick view of your tracked activity</div><div id="summaryTable"></div></div></section>
  <section class="page" id="settings"><div class="grid-2"><div class="card"><h2>Business details</h2><div class="sub">These details appear in your receipts and backup files.</div><form id="settingsForm" onsubmit="saveSettings(event)"><div class="form-grid"><label>Business name<input name="businessName" id="businessName" required></label><label>Phone number<input name="phone" id="businessPhone" placeholder="+254 7xx xxx xxx"></label><label>Email address<input name="email" id="businessEmail" type="email"></label><label>Location / address<input name="address" id="businessAddress"></label><label class="full">Receipt footer message<input name="footer" id="businessFooter"></label></div><div class="form-actions"><button class="btn primary">Save business details</button></div></form></div><div class="card"><h2>Backup & restore</h2><div class="sub">Keep a secure copy of your business records or move them to another browser.</div><button class="btn primary" onclick="exportBackup()">↓ Export backup file</button><button class="btn ghost" style="margin-left:8px" onclick="document.getElementById('backupFile').click()">↑ Restore backup</button><input id="backupFile" type="file" accept="application/json" style="display:none" onchange="importBackup(event)"><p class="sub" style="margin-top:18px">Backup includes sales, expenses, inventory, customers, debts, credit history, receipts, and business settings.</p></div></div></section>
  </main>
</div><div class="toast" id="toast"></div>

<div id="modal" style="display:none;position:fixed;inset:0;background:rgba(15,23,42,.5);z-index:8;align-items:center;justify-content:center;padding:15px"><div class="card" style="width:min(520px,100%);max-height:90vh;overflow:auto"><div class="table-head"><h2 id="modalTitle">Add record</h2><button class="btn ghost" onclick="closeModal()">✕</button></div><form id="recordForm" onsubmit="saveRecord(event)"><div id="modalFields" class="form-grid"></div><div class="form-actions"><button type="button" class="btn ghost" onclick="closeModal()">Cancel</button><button class="btn primary">Save record</button></div></form></div></div>
<script>
const KEY='biztrack-data';
const DEFAULTS={businessName:'My Business',phone:'',email:'',address:'',footer:'Thank you for your business.'};
const $=id=>document.getElementById(id);
const esc=v=>String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const round=n=>Math.round((Number(n)||0)*100)/100;
const money=n=>'KSh '+Number(n||0).toLocaleString('en-KE',{minimumFractionDigits:2,maximumFractionDigits:2});
const today=()=>{const d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')};
const sum=(a,f)=>round(a.reduce((t,x)=>t+f(x),0));

// Every record is cleaned on the way in (saved data and restored backups).
function normalise(d){
  d=d||{};const list=v=>Array.isArray(v)?v.filter(x=>x&&typeof x==='object'):[];
  const id=v=>String(v??'').replace(/[^\w-]/g,'');
  const out={
    sales:list(d.sales).map(x=>({...x,id:id(x.id),amount:round(x.amount),customerId:id(x.customerId),lines:list(x.lines).map(l=>({productId:id(l.productId),name:String(l.name??''),qty:Number(l.qty)||0,price:round(l.price),cost:round(l.cost)}))})),
    expenses:list(d.expenses).map(x=>({...x,id:id(x.id),amount:round(x.amount)})),
    stock:list(d.stock).map(x=>({...x,id:id(x.id),qty:Number(x.qty)||0,price:round(x.price),cost:round(x.cost)})),
    customers:list(d.customers).map(c=>({...c,id:id(c.id),name:String(c.name??''),spent:round(c.spent),debt:round(c.debt),creditLimit:round(c.creditLimit),creditHistory:list(c.creditHistory).map(h=>({...h,amount:round(h.amount)}))})),
    settings:Object.assign({},DEFAULTS,d.settings||{}),
    counters:Object.assign({},d.counters||{})
  };
  out.sales.forEach(x=>{if(!x.customerId){const c=out.customers.find(c=>c.name.toLowerCase()===String(x.customer||'').toLowerCase());if(c)x.customerId=c.id}});
  return out;
}
let data,locked=false;
function load(){
  try{data=normalise(JSON.parse(localStorage.getItem(KEY)||'null'))}
  catch(e){locked=true;data=normalise()}
}
function save(){
  if(locked){alert('Saved data could not be read, so nothing will be overwritten. Restore a backup file in Settings.');return false}
  try{localStorage.setItem(KEY,JSON.stringify(data));return true}
  catch(e){alert('Could not save. Browser storage is full or blocked. Export a backup now.');return false}
}
// IDs only ever go up, so a deleted record's number is never reused.
function nextId(kind,prefix,start){
  const used=data[kind].map(x=>parseInt(x.id.split('-')[1],10)||0);
  const n=Math.max(start,data.counters[kind]||0,...used)+1;
  data.counters[kind]=n;return prefix+'-'+n;
}
function inPeriod(date){
  const p=$('period').value,now=today();
  if(p==='All time')return true;
  if(p==='This year')return String(date).startsWith(now.slice(0,4));
  let y=+now.slice(0,4),m=+now.slice(5,7);
  if(p==='Last month'){m--;if(!m){m=12;y--}}
  return String(date).startsWith(y+'-'+String(m).padStart(2,'0'));
}
function totals(){
  const sales=data.sales.filter(x=>!x.voided&&inPeriod(x.date)),expenses=data.expenses.filter(x=>inPeriod(x.date));
  const revenue=sum(sales,x=>x.amount),spend=sum(expenses,x=>x.amount),cogs=sum(sales,x=>sum(x.lines,l=>l.qty*l.cost));
  return{sales,expenses,revenue,spend,cogs,profit:round(revenue-cogs-spend)};
}
function greeting(){const h=new Date().getHours();return h<12?'Good morning':h<17?'Good afternoon':'Good evening'}
function showPage(page){
  document.querySelectorAll('.page').forEach(x=>x.classList.toggle('active',x.id===page));
  document.querySelectorAll('.nav button').forEach(x=>x.classList.toggle('active',x.dataset.page===page));
  $('pageTitle').textContent=page==='dashboard'?greeting():page==='inventory'?'Inventory & Stock':page[0].toUpperCase()+page.slice(1);
  $('sidebar').classList.remove('open');renderAll();
}
document.querySelectorAll('.nav button').forEach(b=>b.onclick=()=>showPage(b.dataset.page));

let modalType='',editId='';
const field=(label,name,type='text',value='',extra='')=>`<label>${label}<input name="${name}" type="${type}" value="${esc(value)}" ${extra}></label>`;
const num='min="0" step="0.01" required';
function lineRow(){
  return `<div class="line"><select class="lp" aria-label="Product" onchange="saleTotal()">${data.stock.map(p=>`<option value="${p.id}" ${p.qty<=0?'disabled':''}>${esc(p.name)} — ${money(p.price)} (${p.qty} left)</option>`).join('')}</select><input class="lq" aria-label="Quantity" type="number" min="1" step="1" value="1" required oninput="saleTotal()"><button type="button" class="icon-btn delete" aria-label="Remove line" onclick="this.parentNode.remove();saleTotal()">✕</button></div>`;
}
function readLines(){return [...document.querySelectorAll('.line')].map(r=>({p:data.stock.find(p=>p.id===r.querySelector('.lp').value),qty:Number(r.querySelector('.lq').value)}))}
function saleTotal(){$('saleTotal').textContent='Total: '+money(sum(readLines(),l=>l.p?l.p.price*l.qty:0))}
function addLine(){$('lines').insertAdjacentHTML('beforeend',lineRow());const s=$('lines').lastElementChild.querySelector('select');const o=[...s.options].find(o=>!o.disabled);s.value=o?o.value:'';saleTotal()}

function openModal(type,id=''){
  if(type==='sale'&&!data.stock.some(p=>p.qty>0)){showPage('inventory');return toast('Add a product with stock before recording a sale')}
  if(type==='payment'&&!data.customers.some(c=>c.debt>0))return toast('No customer has an outstanding debt');
  modalType=type;editId=id;
  const p=data.stock.find(x=>x.id===id)||{},c=data.customers.find(x=>x.id===id&&type==='customer')||{};
  $('modalTitle').textContent={sale:'New sale',expense:'Add expense',stock:id?'Edit / restock product':'Add product',customer:id?'Edit customer':'Add customer',payment:'Record debt payment'}[type];
  const html={
    sale:()=>field('Date','date','date',today(),'required')+`<label>Customer<select name="customerId"><option value="">Walk-in customer</option>${data.customers.map(c=>`<option value="${c.id}">${esc(c.name)}</option>`).join('')}</select></label><div class="full lines" id="lines"></div><button type="button" class="btn ghost full" onclick="addLine()">+ Add another product</button><label>Payment<select name="payment"><option>Cash</option><option>M-Pesa</option><option>Card</option><option>Bank</option><option>Credit</option></select></label>`+field('Payment reference (optional)','reference')+'<div class="full total" id="saleTotal"></div>',
    expense:()=>field('Date','date','date',today(),'required')+`<label>Category<select name="category"><option>Supplies</option><option>Transport</option><option>Utilities</option><option>Rent</option><option>Salaries</option><option>Other</option></select></label><label class="full">Description<input name="description" required></label>`+field('Amount','amount','number','','min="0.01" step="0.01" required'),
    stock:()=>field('Product name','name','text',p.name,'required')+field('Category','category','text',p.category,'required')+field('Quantity in stock','qty','number',p.qty??'','min="0" step="1" required')+field('Low-stock alert at','reorder','number',p.reorder??10,'min="0" step="1" required')+field('Buying price (each)','cost','number',p.cost??'',num)+field('Selling price (each)','price','number',p.price??'',num),
    customer:()=>field('Full name','name','text',c.name,'required')+field('Phone','phone','tel',c.phone)+field('Email','email','email',c.email)+field('Credit limit (0 = no limit)','creditLimit','number',c.creditLimit||0,'min="0" step="0.01"'),
    payment:()=>`<label class="full">Customer<select name="customerId">${data.customers.filter(c=>c.debt>0).map(c=>`<option value="${c.id}">${esc(c.name)} — owes ${money(c.debt)}</option>`).join('')}</select></label>`+field('Payment date','date','date',today(),'required')+field('Amount paid','amount','number','','min="0.01" step="0.01" required')+'<label class="full">Note / reference<input name="note"></label>'
  };
  $('modalFields').innerHTML=html[type]();
  if(type==='sale')addLine();
  document.querySelector('#recordForm .form-actions').style.display='flex';$('modal').style.display='flex';
}
function closeModal(){$('modal').style.display='none'}
function saveRecord(e){
  e.preventDefault();if(modalType==='history')return;
  const f=Object.fromEntries(new FormData(e.target)),before=JSON.stringify(data);
  if(modalType==='sale'){
    const picked=readLines();
    if(!picked.length||picked.some(l=>!l.p||!Number.isInteger(l.qty)||l.qty<1))return toast('Choose a product and a whole quantity on every line');
    const need={};picked.forEach(l=>need[l.p.id]=(need[l.p.id]||0)+l.qty);
    const short=data.stock.find(p=>need[p.id]>p.qty);if(short)return toast('Only '+short.qty+' of '+short.name+' in stock');
    const lines=picked.map(l=>({productId:l.p.id,name:l.p.name,qty:l.qty,price:l.p.price,cost:l.p.cost}));
    const amount=sum(lines,l=>l.qty*l.price),c=data.customers.find(c=>c.id===f.customerId);
    if(f.payment==='Credit'){
      if(!c)return toast('Credit sales need a named customer');
      if(c.creditLimit>0&&round(c.debt+amount)>c.creditLimit)return toast('This sale would exceed the credit limit');
    }
    const sale={...f,id:nextId('sales','S',1000),customer:c?c.name:'Walk-in customer',lines,amount,item:lines.map(l=>l.qty+' × '+l.name).join(', ')};
    picked.forEach(l=>l.p.qty-=l.qty);
    if(c){c.spent=round(c.spent+amount);if(f.payment==='Credit'){c.debt=round(c.debt+amount);c.creditHistory.unshift({date:f.date,type:'Credit sale',amount,note:sale.item,reference:sale.id})}}
    data.sales.unshift(sale);
  }
  if(modalType==='expense')data.expenses.unshift({...f,id:nextId('expenses','E',200),amount:round(f.amount)});
  if(modalType==='stock'){
    const v={name:f.name.trim(),category:f.category.trim(),qty:+f.qty,reorder:+f.reorder,cost:round(f.cost),price:round(f.price)};
    const p=data.stock.find(x=>x.id===editId);
    if(p)Object.assign(p,v);else data.stock.unshift({id:nextId('stock','P',0),...v});
  }
  if(modalType==='customer'){
    const v={name:f.name.trim(),phone:f.phone,email:f.email,creditLimit:round(f.creditLimit)};
    const c=data.customers.find(x=>x.id===editId);
    if(c)Object.assign(c,v);else data.customers.unshift({id:nextId('customers','C',0),...v,spent:0,debt:0,creditHistory:[]});
  }
  if(modalType==='payment'){
    const c=data.customers.find(c=>c.id===f.customerId),amount=round(f.amount);
    if(!c)return;if(amount>c.debt)return toast('Payment cannot be more than the debt');
    c.debt=round(c.debt-amount);c.creditHistory.unshift({date:f.date,type:'Debt payment',amount:-amount,note:f.note||'Payment received',reference:'PAY-'+Date.now()});
  }
  if(!save()){data=JSON.parse(before);return}
  closeModal();renderAll();toast('Saved');
}
// Voiding keeps the record for audit, returns stock and reverses the customer balance.
function voidSale(id){
  const s=data.sales.find(x=>x.id===id);if(!s||s.voided)return;
  const c=data.customers.find(c=>c.id===s.customerId);
  if(s.payment==='Credit'&&c&&c.debt<s.amount)return toast('This credit sale has been partly or fully paid, so it cannot be voided');
  if(!confirm('Void sale '+s.id+' ('+money(s.amount)+')?'))return;
  const before=JSON.stringify(data);
  s.voided=true;
  s.lines.forEach(l=>{const p=data.stock.find(p=>p.id===l.productId);if(p)p.qty+=l.qty});
  if(c){c.spent=Math.max(0,round(c.spent-s.amount));if(s.payment==='Credit'){c.debt=round(c.debt-s.amount);c.creditHistory.unshift({date:today(),type:'Voided sale',amount:-s.amount,note:s.item,reference:s.id})}}
  if(!save())data=JSON.parse(before);renderAll();
}
function remove(kind,id,label){
  if(kind==='customers'&&data.customers.find(c=>c.id===id)?.debt>0)return toast('This customer still owes money');
  if(!confirm('Delete '+label+'?'))return;
  const before=JSON.stringify(data);data[kind]=data[kind].filter(x=>x.id!==id);if(!save())data=JSON.parse(before);renderAll();
}
function table(headers,rows){if(!rows.length)return '<div class="empty">No records yet.</div>';return '<table class="table"><thead><tr>'+headers.map(x=>'<th>'+x+'</th>').join('')+'</tr></thead><tbody>'+rows.join('')+'</tbody></table>'}
const status=x=>x.voided?'<span class="badge red">Voided</span>':`<span class="badge green">${esc(x.payment)}</span>`;
const btn=(text,call,cls='ghost')=>`<button type="button" class="btn ${cls}" onclick="${call}">${text}</button>`;
const low=p=>p.qty<=(p.reorder??10);
const newest=a=>[...a].sort((x,y)=>String(y.date).localeCompare(String(x.date)));
function renderDashboard(){
  const t=totals(),sales=newest(t.sales);
  $('revenueMetric').textContent=money(t.revenue);$('expenseMetric').textContent=money(t.spend);$('profitMetric').textContent=money(t.profit);
  $('stockMetric').textContent=data.stock.reduce((a,x)=>a+x.qty,0);$('stockNote').textContent=data.stock.filter(low).length+' product(s) low in stock';
  const now=new Date(),months=[...Array(6)].map((_,i)=>{const d=new Date(now.getFullYear(),now.getMonth()-5+i,1),k=d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0'),m=x=>String(x.date).startsWith(k)&&!x.voided;return{label:d.toLocaleString('en',{month:'short'}),s:sum(data.sales.filter(m),x=>x.amount),e:sum(data.expenses.filter(m),x=>x.amount)}});
  const max=Math.max(1,...months.flatMap(m=>[m.s,m.e]));
  $('chart').innerHTML=months.map(m=>`<div class="bar-wrap"><div class="bar" title="Sales ${money(m.s)}" style="height:${m.s/max*100}%"></div><div class="bar alt" title="Expenses ${money(m.e)}" style="height:${m.e/max*100}%"></div><span class="bar-label">${m.label}</span></div>`).join('');
  $('activity').innerHTML=sales.slice(0,3).map(x=>`<div class="activity"><div class="avatar">${esc(String(x.customer).slice(0,1).toUpperCase())}</div><div><strong>${esc(x.customer)}</strong><span>${esc(x.item)} · ${esc(x.date)}</span></div><div class="amount up">+${money(x.amount)}</div></div>`).join('')||'<div class="empty">No activity yet.</div>';
  $('recentSales').innerHTML=table(['Date','Customer','Item','Amount','Payment'],sales.slice(0,5).map(x=>`<tr><td>${esc(x.date)}</td><td>${esc(x.customer)}</td><td>${esc(x.item)}</td><td>${money(x.amount)}</td><td>${status(x)}</td></tr>`));
}
function renderTables(){
  const sales=newest(data.sales);
  $('salesTable').innerHTML=table(['ID','Date','Customer','Items','Amount','Payment','Action'],sales.map(x=>`<tr><td>${x.id}</td><td>${esc(x.date)}</td><td>${esc(x.customer)}</td><td>${esc(x.item)}</td><td>${money(x.amount)}</td><td>${status(x)}<br><small>${esc(x.reference)}</small></td><td>${x.voided?'':btn('Void',`voidSale('${x.id}')`,'danger')}</td></tr>`));
  $('expensesTable').innerHTML=table(['ID','Date','Category','Description','Amount','Action'],newest(data.expenses).map(x=>`<tr><td>${x.id}</td><td>${esc(x.date)}</td><td><span class="badge amber">${esc(x.category)}</span></td><td>${esc(x.description)}</td><td>${money(x.amount)}</td><td>${btn('Delete',`remove('expenses','${x.id}','this expense')`,'danger')}</td></tr>`));
  $('inventoryTable').innerHTML=table(['SKU','Product','Category','Qty','Buying','Selling','Status','Actions'],data.stock.map(x=>`<tr><td>${x.id}</td><td><strong>${esc(x.name)}</strong></td><td>${esc(x.category)}</td><td>${x.qty}</td><td>${money(x.cost)}</td><td>${money(x.price)}</td><td><span class="badge ${low(x)?'red':'green'}">${low(x)?'Low stock':'In stock'}</span></td><td>${btn('Edit / restock',`openModal('stock','${x.id}')`)} ${btn('Delete',`remove('stock','${x.id}','this product')`,'danger')}</td></tr>`));
  $('customersTable').innerHTML=table(['ID','Customer','Phone','Total spent','Debt','Status','Actions'],data.customers.map(x=>{const over=x.creditLimit>0&&x.debt>x.creditLimit;return `<tr><td>${x.id}</td><td><strong>${esc(x.name)}</strong><br><small>${esc(x.email)}</small></td><td>${esc(x.phone)}</td><td>${money(x.spent)}</td><td>${money(x.debt)}${x.creditLimit?`<br><small>Limit: ${money(x.creditLimit)}</small>`:''}</td><td><span class="badge ${x.debt>0?(over?'red':'amber'):'green'}">${x.debt>0?(over?'Over limit':'Owes'):'Clear'}</span></td><td>${btn('History',`showCreditHistory('${x.id}')`)} ${btn('Edit',`openModal('customer','${x.id}')`)} ${x.debt>0?btn('Payment',`openDebtPayment('${x.id}')`,'primary'):''} ${btn('Delete',`remove('customers','${x.id}','this customer')`,'danger')}</td></tr>`}));
  $('receiptsTable').innerHTML=table(['Receipt no.','Date','Customer','Items','Total','Action'],sales.filter(x=>!x.voided).map(x=>`<tr><td>R-${x.id.slice(2)}</td><td>${esc(x.date)}</td><td>${esc(x.customer)}</td><td>${esc(x.item)}</td><td>${money(x.amount)}</td><td>${btn('Print',`printReceipt('${x.id}')`)}</td></tr>`));
  document.querySelectorAll('.search').forEach(filterTable);
}
function filterTable(input){const q=input.value.toLowerCase();document.querySelectorAll('#'+input.dataset.table+' tbody tr').forEach(r=>r.style.display=r.textContent.toLowerCase().includes(q)?'':'none')}
document.querySelectorAll('.search').forEach(i=>i.oninput=()=>filterTable(i));
function openDebtPayment(id){openModal('payment');const s=document.querySelector('#modalFields select[name=customerId]');if(s)s.value=id}
function showCreditHistory(id){
  const c=data.customers.find(x=>x.id===id);if(!c)return;modalType='history';$('modalTitle').textContent='Credit history — '+c.name;
  $('modalFields').innerHTML='<div class="full" style="overflow:auto">'+table(['Date','Type','Amount','Note','Reference'],c.creditHistory.map(h=>`<tr><td>${esc(h.date)}</td><td>${esc(h.type)}</td><td class="${h.amount<0?'up':'down'}">${h.amount<0?'-':'+'}${money(Math.abs(h.amount))}</td><td>${esc(h.note)}</td><td>${esc(h.reference)}</td></tr>`))+'</div>';
  document.querySelector('#recordForm .form-actions').style.display='none';$('modal').style.display='flex';
}
function saveSettings(e){e.preventDefault();Object.assign(data.settings,Object.fromEntries(new FormData(e.target)));if(save()){renderSettings();toast('Business details saved')}}
function renderSettings(){for(const[id,k]of[['businessName','businessName'],['businessPhone','phone'],['businessEmail','email'],['businessAddress','address'],['businessFooter','footer']])$(id).value=data.settings[k]||''}
function download(name,text,type){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([text],{type}));a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)}
function exportBackup(){download((data.settings.businessName||'business')+'-backup-'+today()+'.json',JSON.stringify({format:'BizTrack backup',version:2,exportedAt:new Date().toISOString(),...data},null,2),'application/json')}
function exportCSV(){
  // Leading = + - @ are neutralised so spreadsheets do not run them as formulas.
  const cell=v=>{let s=String(v??'');if(/^[=+\-@\t\r]/.test(s))s="'"+s;return '"'+s.replace(/"/g,'""')+'"'};
  const rows=[['ID','Date','Customer','Items','Amount','Payment','Reference','Voided'],...newest(data.sales).map(x=>[x.id,x.date,x.customer,x.item,x.amount,x.payment,x.reference,x.voided?'Yes':'No'])];
  download('sales-'+today()+'.csv','﻿'+rows.map(r=>r.map(cell).join(',')).join('\r\n'),'text/csv');
}
function importBackup(e){
  const file=e.target.files[0];if(!file)return;const reader=new FileReader();
  reader.onload=()=>{try{
    const d=JSON.parse(reader.result);if(![d.sales,d.expenses,d.stock,d.customers].every(Array.isArray))throw 0;
    if(!confirm('Replace ALL current records with this backup?'))return;
    const old=data,wasLocked=locked;data=normalise(d);locked=false;
    if(!save()){data=old;locked=wasLocked;return}
    renderAll();renderSettings();toast('Backup restored');
  }catch(err){toast('Could not restore: invalid backup file')}finally{e.target.value=''}};
  reader.readAsText(file);
}
function renderReports(){
  const t=totals(),margin=t.revenue?t.profit/t.revenue*100:0,both=t.revenue+t.spend||1;
  $('reportRevenue').textContent=money(t.revenue);$('reportExpenses').textContent=money(t.spend);$('reportMargin').textContent=margin.toFixed(1)+'%';
  $('revProgress').style.width=t.revenue/both*100+'%';$('expProgress').style.width=t.spend/both*100+'%';$('marginProgress').style.width=Math.max(0,Math.min(100,margin))+'%';
  const rows=[['Period',esc($('period').value)],['Sales transactions',t.sales.length],['Revenue',money(t.revenue)],['Cost of goods sold',money(t.cogs)],['Expenses',money(t.spend)],['Net profit',money(t.profit)],['Customers',data.customers.length],['Total customer debt (now)',money(sum(data.customers,x=>x.debt))],['Stock value at buying price (now)',money(sum(data.stock,x=>x.qty*x.cost))]];
  $('summaryTable').innerHTML=table(['Measure','Value'],rows.map(r=>`<tr><td>${r[0]}</td><td>${r[1]}</td></tr>`));
}
function renderAll(){renderDashboard();renderTables();renderReports()}
let toastTimer;
function toast(t){const x=$('toast');x.textContent=t;x.style.display='block';clearTimeout(toastTimer);toastTimer=setTimeout(()=>x.style.display='none',3000)}
function printReceipt(id){
  const x=data.sales.find(s=>s.id===id&&!s.voided)||(!id&&newest(data.sales).find(s=>!s.voided));if(!x)return toast('No receipt available yet');
  const w=open('','_blank');if(!w)return toast('Allow pop-ups to print receipts');
  const s=data.settings,items=x.lines.length?x.lines.map(l=>`<p><span>${esc(l.qty)} × ${esc(l.name)} @ ${money(l.price)}</span><b>${money(l.qty*l.price)}</b></p>`).join(''):`<p><span>${esc(x.item)}</span><b>${money(x.amount)}</b></p>`;
  w.document.write(`<html><head><meta charset="utf-8"><title>Receipt R-${x.id.slice(2)}</title><style>body{font-family:Arial;max-width:300px;margin:10px auto;font-size:13px;color:#000}h2,.c{text-align:center}hr{border:0;border-top:1px dashed #000}p{display:flex;justify-content:space-between;gap:10px;margin:6px 0}.c{display:block}</style></head><body><h2>${esc(s.businessName)}</h2><p class="c">${[s.address,s.phone,s.email].filter(Boolean).map(esc).join('<br>')}</p><hr><p><span>Receipt</span><b>R-${x.id.slice(2)}</b></p><p><span>Date</span><span>${esc(x.date)}</span></p><p><span>Customer</span><span>${esc(x.customer)}</span></p><hr>${items}<hr><p><b>Total</b><b>${money(x.amount)}</b></p><p><span>Paid by</span><span>${esc(x.payment)} ${esc(x.reference)}</span></p><p class="c">${esc(s.footer)}</p><p class="c"><small>For record keeping only. Not a tax invoice.</small></p></body></html>`);
  w.document.close();w.focus();w.print();
}
addEventListener('storage',e=>{if(e.key===KEY){load();closeModal();renderAll();renderSettings()}});
load();
$('today').textContent=new Date().toLocaleDateString('en-KE',{weekday:'long',year:'numeric',month:'long',day:'numeric'});
$('pageTitle').textContent=greeting();
renderAll();renderSettings();
if(locked)toast('Saved data could not be read. Restore a backup in Settings.');
</script>
</body></html>
