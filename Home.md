Welcome to the vercel wiki!
<html>
<body>
<!--StartFragment-->
<!DOCTYPE html>
--
<html lang="pt-BR">
<head>

<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Minha Vitrine - Loja Online</title>
<meta name="description" content="Vitrine moderna de produtos, com categorias organizadas, painel administrativo e SEO completo.">
 
<style>
:root{
--bg:#f6f7fb; --card:#fff; --muted:#6b7280; --accent:#0ea5a4; --header:#0b1220;
--maxwidth:1200px;
}
*{box-sizing:border-box}
html,body{margin:0;padding:0;height:100%}
body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, Arial;background:var(--bg);color:#0b1220}
 
/* Header */
header{position:fixed;top:0;left:0;right:0;height:64px;background:var(--header);color:#fff;display:flex;align-items:center;justify-content:space-between;padding:0 16px;z-index:1000}
header h1{font-size:18px;margin:0}
.header-right{display:flex;align-items:center;gap:10px}
.socials{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.socials a{display:inline-flex;align-items:center;justify-content:center}
.socials a img{width:34px;height:34px;border-radius:8px;background:#fff;padding:3px;display:block;object-fit:contain}
 
/* Layout */
.wrap{max-width:var(--maxwidth);margin:0 auto;padding:84px 16px 32px;display:flex;gap:20px;align-items:flex-start}
main{flex:1}
aside.sidebar{width:300px;position:sticky;top:84px;height:fit-content;padding:14px;border-left:1px solid rgba(15,23,42,0.05);background:transparent}
.section-title{font-size:16px;margin:0 0 12px}
 
/* Products */
.products-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:18px}
.card{background:var(--card);padding:12px;border-radius:12px;box-shadow:0 10px 30px rgba(14,21,47,0.06);display:flex;flex-direction:column;min-height:220px}
.card img{width:100%;height:140px;object-fit:cover;border-radius:8px}
.card h3{margin:10px 0 6px;font-size:16px}
.card p{margin:0 0 8px;color:var(--muted);flex:0 0 auto}
.card .price{margin-top:auto;font-weight:700}
.btn{display:inline-block;padding:8px 10px;border-radius:8px;background:var(--accent);color:#fff;text-decoration:none;margin-top:8px;text-align:center}
 
footer{padding:24px;text-align:center;color:var(--muted)}
 
/* FAB and Admin Panel */
.fab{position:fixed;right:20px;bottom:20px;background:var(--accent);width:56px;height:56px;border-radius:14px;border:none;color:#fff;font-size:20px;cursor:pointer;box-shadow:0 10px 30px rgba(14,21,47,0.12);z-index:1200}
#adminPanel{position:fixed;right:0;top:64px;width:420px;height:calc(100vh - 64px);background:#fff;box-shadow:-6px 0 30px rgba(2,6,23,0.12);transform:translateX(100%);transition:transform .25s;padding:16px;overflow:auto;z-index:1250}
#adminPanel.open{transform:translateX(0)}
#adminPanel h3{margin-top:0}
label{display:block;margin:8px 0 4px;color:var(--muted)}
input,textarea,select{width:100%;padding:8px;border-radius:8px;border:1px solid #eef2f6}
.list{margin-top:12px}
.list-item{display:flex;justify-content:space-between;align-items:center;padding:8px 6px;border-bottom:1px solid #f0f3f7}
.small-btn{padding:6px 8px;border-radius:8px;border:none;background:#111;color:#fff;cursor:pointer}
.muted{color:var(--muted);font-size:13px}
 
/* Responsive */
@media (max-width:980px){
.wrap{padding:100px 12px 20px;display:block}
aside.sidebar{position:static;width:100%;height:auto;margin-top:20px;border-left:none;background:transparent}
#adminPanel{width:100%;height:70vh;left:0;right:0;top:auto;bottom:0;transform:translateY(100%)}
#adminPanel.open{transform:translateY(0)}
}
</style>
</head>
<body>
<!-- HEADER -->
<header>
<h1>Minha Vitrine</h1>
<div class="header-right">
<nav class="socials" id="headerSocials" aria-label="Redes sociais"></nav>
</div>
</header>
 
<!-- LAYOUT -->
<div class="wrap" role="main">
<main>
<h2 class="section-title">Produtos em destaque</h2>
<div id="productsGrid" class="products-grid" aria-live="polite"></div>
<footer>© <span id="year"></span> Minha Vitrine — Todos os direitos reservados.</footer>
</main>
 
<aside class="sidebar" aria-label="Categorias">
<h3 class="section-title">Categorias</h3>
<nav id="categoryList"></nav>
</aside>
</div>
 
<!-- Admin floating button -->
<button class="fab" id="openAdminBtn" title="Abrir painel">⚙️</button>
 
<!-- Admin panel -->
<aside id="adminPanel" aria-hidden="true">
<div style="display:flex;justify-content:space-between;align-items:center">
<h3>Painel Administrativo</h3>
<div>
<button id="saveAllBtn" class="small-btn" title="Salvar tudo">Salvar</button>
<button id="closeAdminBtn" style="margin-left:8px;padding:8px;border-radius:8px">Fechar</button>
</div>
</div>
 
<!-- Login simples -->
<div id="adminLogin" style="margin-top:12px">
<label>Senha do painel</label>
<input id="adminPassword" type="password" placeholder="Digite a senha (padrão: admin123)">
<div style="margin-top:8px">
<button id="adminLoginBtn" style="background:#111;color:#fff;padding:8px;border-radius:8px;border:none">Entrar</button>
</div>
</div>
 
<!-- Admin area (escondido até login) -->
<div id="adminArea" style="display:none;margin-top:12px">
 
<!-- Produtos -->
<section>
<h4 style="margin:6px 0">Adicionar / Editar Produto</h4>
<input type="hidden" id="editIndex">
<label>Título</label><input id="p_title" placeholder="Título">
<label>Preço (ex: 99.90)</label><input id="p_price" placeholder="Preço">
<label>Link do produto</label><input id="p_link" placeholder="https://">
<label>Imagem (upload ou URL)</label>
<input type="file" id="p_image_file" accept="image/*">
<input id="p_image_url" placeholder="ou cole URL da imagem">
<label>Descrição</label><textarea id="p_desc" rows="3"></textarea>
<label>Categoria</label><select id="p_category"></select>
<div style="display:flex;gap:8px;margin-top:8px">
<button id="addOrUpdateProduct" style="background:var(--accent);color:#fff;border:none;padding:8px;border-radius:8px">Adicionar / Atualizar</button>
<button id="clearProduct" style="border:1px solid #e6e9ef;padding:8px;border-radius:8px">Limpar</button>
</div>
<div class="list" id="productsAdminList"></div>
</section>
 
<hr>
 
<!-- Categorias -->
<section>
<h4 style="margin:6px 0">Categorias</h4>
<div style="display:flex;gap:8px">
<input id="newCategory" placeholder="Nova categoria">
<button id="addCategoryBtn" style="background:var(--accent);color:#fff;border:none;padding:8px;border-radius:8px">Adicionar</button>
</div>
<div class="list" id="categoriesAdminList"></div>
</section>
 
<hr>
 
<!-- Redes sociais -->
<section>
<h4 style="margin:6px 0">Redes Sociais</h4>
<label>Nome</label><input id="s_name" placeholder="WhatsApp, Instagram...">
<label>URL</label><input id="s_url" placeholder="https://">
<label>Ícone (URL da imagem)</label><input id="s_icon" placeholder="https://">
<div style="display:flex;gap:8px;margin-top:8px">
<button id="addSocialBtn" style="background:var(--accent);color:#fff;border:none;padding:8px;border-radius:8px">Adicionar / Atualizar</button>
<button id="clearSocialBtn" style="border:1px solid #e6e9ef;padding:8px;border-radius:8px">Limpar</button>
</div>
<div class="list" id="socialsAdminList"></div>
</section>
 
<hr>
 
<!-- Gerar arquivos -->
<section>
<h4 style="margin:6px 0">Gerar arquivos</h4>
<button id="downloadSitemap" style="background:#0b1220;color:#fff;padding:8px;border-radius:8px;border:none">Baixar sitemap.xml</button>
<button id="downloadRobots" style="margin-left:8px;padding:8px;border-radius:8px">Baixar robots.txt</button>
</section>
</div>
</aside>
 
<!-- JSON-LD dinamico -->
<script type="application/ld+json" id="jsonld-products"></script>
 
<!-- Script principal -->
<script>
(function(){
// placeholders / fallbacks
const PLACEHOLDER_IMG = "https://via.placeholder.com/900x600?text=Sem+Imagem";
const PLACEHOLDER_ICON = "https://cdn-icons-png.flaticon.com/512/3917/3917033.png";
 
// storage helpers
const STORE = {
get(k,fallback){ try{ const v=localStorage.getItem(k); return v?JSON.parse(v):fallback }catch(e){return fallback} },
set(k,v){ try{ localStorage.setItem(k, JSON.stringify(v)); }catch(e){} }
};
 
// initial data defaults
let products = STORE.get('mv_products', null);
let categories = STORE.get('mv_categories', null);
let socials = STORE.get('mv_socials', null);
 
if(!categories){ categories = ["Todos","Roupas","Eletrônicos","Acessórios"]; STORE.set('mv_categories', categories); }
if(!products){
products = [
{title:"Camiseta Básica", price:"99.90", link:"#", image:"https://via.placeholder.com/900x600?text=Camiseta", desc:"Camiseta confortável", category:"Roupas"},
{title:"Fone Bluetooth", price:"149.90", link:"#", image:"https://via.placeholder.com/900x600?text=Fone", desc:"Som cristalino", category:"Eletrônicos"}
];
STORE.set('mv_products', products);
}
 
// If socials exist but are missing YouTube/TikTok, add them (don't overwrite user custom socials)
if(!socials){
socials = [
{name:"WhatsApp", url:"https://wa.me/5500000000000", icon:"https://cdn-icons-png.flaticon.com/512/733/733585.png"},
{name:"Instagram", url:"https://instagram.com/seusite", icon:"https://cdn-icons-png.flaticon.com/512/2111/2111463.png"},
{name:"Facebook", url:"https://facebook.com/seusite", icon:"https://cdn-icons-png.flaticon.com/512/733/733547.png"},
{name:"YouTube", url:"https://youtube.com/seusite", icon:"https://cdn-icons-png.flaticon.com/512/1384/1384060.png"},
{name:"TikTok", url:"https://tiktok.com/@seusite", icon:"https://cdn-icons-png.flaticon.com/512/3046/3046121.png"}
];
STORE.set('mv_socials', socials);
} else {
// ensure YouTube and TikTok exist (add only if missing)
const ensure = (nm, obj) => {
if(!socials.some(s=>s.name && s.name.toLowerCase()===nm.toLowerCase())){
socials.push(obj);
}
};
ensure('YouTube', {name:"YouTube", url:"https://youtube.com/seusite", icon:"https://cdn-icons-png.flaticon.com/512/1384/1384060.png"});
ensure('TikTok', {name:"TikTok", url:"https://tiktok.com/@seusite", icon:"https://cdn-icons-png.flaticon.com/512/3046/3046121.png"});
STORE.set('mv_socials', socials);
}
 
// DOM refs
const productsGrid = document.getElementById('productsGrid');
const categoryList = document.getElementById('categoryList');
const headerSocials = document.getElementById('headerSocials');
const yearEl = document.getElementById('year');
yearEl.textContent = new Date().getFullYear();
 
// admin refs
const adminPanel = document.getElementById('adminPanel');
const openAdminBtn = document.getElementById('openAdminBtn');
const closeAdminBtn = document.getElementById('closeAdminBtn');
const adminLogin = document.getElementById('adminLogin');
const adminLoginBtn = document.getElementById('adminLoginBtn');
const adminPassword = document.getElementById('adminPassword');
const adminArea = document.getElementById('adminArea');
const saveAllBtn = document.getElementById('saveAllBtn');
 
// product inputs
const editIndexEl = document.getElementById('editIndex');
const p_title = document.getElementById('p_title');
const p_price = document.getElementById('p_price');
const p_link = document.getElementById('p_link');
const p_image_file = document.getElementById('p_image_file');
const p_image_url = document.getElementById('p_image_url');
const p_desc = document.getElementById('p_desc');
const p_category = document.getElementById('p_category');
const addOrUpdateProductBtn = document.getElementById('addOrUpdateProduct');
const clearProductBtn = document.getElementById('clearProduct');
const productsAdminList = document.getElementById('productsAdminList');
 
// categories
const newCategoryEl = document.getElementById('newCategory');
const addCategoryBtn = document.getElementById('addCategoryBtn');
const categoriesAdminList = document.getElementById('categoriesAdminList');
 
// socials
const s_name = document.getElementById('s_name');
const s_url = document.getElementById('s_url');
const s_icon = document.getElementById('s_icon');
const addSocialBtn = document.getElementById('addSocialBtn');
const clearSocialBtn = document.getElementById('clearSocialBtn');
const socialsAdminList = document.getElementById('socialsAdminList');
 
// files
const jsonldEl = document.getElementById('jsonld-products');
 
// ---------- Helpers ----------
function escapeHtml(s){ if(s===null\|\|s===undefined) return ''; return String(s).replace(/[&<>"']/g, m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m])); }
function persist(){ STORE.set('mv_products', products); STORE.set('mv_categories', categories); STORE.set('mv_socials', socials); updateJSONLD(); }
 
// ---------- Renderers ----------
function renderHeaderSocials(){
headerSocials.innerHTML = '';
(socials.length ? socials : []).forEach(s=>{
const a = document.createElement('a');
a.href = s.url \|\| '#';
a.target = '_blank';
a.rel = 'noopener noreferrer';
a.title = s.name \|\| 'Rede social';
const img = document.createElement('img');
img.src = (s.icon && s.icon.trim()) ? s.icon : PLACEHOLDER_ICON;
img.alt = s.name \|\| 'Social';
a.appendChild(img);
headerSocials.appendChild(a);
});
}
 
function renderCategories(){
categoryList.innerHTML = '';
(categories \|\| []).forEach(cat=>{
const a = document.createElement('a');
a.href = '#';
a.textContent = cat;
a.style.display = 'block';
a.style.padding = '8px';
a.style.marginBottom = '6px';
a.style.background = '#fff';
a.style.borderRadius='6px';
a.addEventListener('click', (e)=>{ e.preventDefault(); if(cat==='Todos'){ renderProducts(); } else { renderProducts(cat); }});
categoryList.appendChild(a);
});
// populate admin select for product category
p_category.innerHTML = '';
(categories \|\| []).forEach(c => { const opt = document.createElement('option'); opt.value = c; opt.textContent = c; p_category.appendChild(opt); });
}
 
function renderProducts(filterCategory){
productsGrid.innerHTML = '';
const list = filterCategory ? products.filter(p=>p.category===filterCategory) : products;
(list \|\| []).forEach((p,i)=>{
const card = document.createElement('article'); card.className = 'card';
const imgSrc = p.image && p.image.trim() ? p.image : PLACEHOLDER_IMG;
// use escaped values
card.innerHTML = `<img src="${escapeHtml(imgSrc)}" alt="${escapeHtml(p.title)}"><h3>${escapeHtml(p.title)}</h3><p>${escapeHtml(p.desc\|\|'')}</p><div class="price">${p.price?('R$ '+escapeHtml(p.price)):""}</div><a class="btn" href="${escapeHtml(p.link\|\|'#')}" target="_blank" rel="noopener">Ver Produto</a>`;
productsGrid.appendChild(card);
});
updateJSONLD();
renderAdminLists(); // keep admin lists in sync
}
 
function renderAdminLists(){
// products admin list
productsAdminList.innerHTML = '';
(products \|\| []).forEach((p,i)=>{
const div = document.createElement('div'); div.className='list-item';
div.innerHTML = `<div style="max-width:60%"><strong>${escapeHtml(p.title)}</strong><div class="muted">${escapeHtml(p.category)}</div></div>`;
const controls = document.createElement('div');
const editBtn = document.createElement('button'); editBtn.textContent='Editar'; editBtn.className='small-btn'; editBtn.onclick=()=> loadProductToForm(i);
const delBtn = document.createElement('button'); delBtn.textContent='Excluir'; delBtn.style.marginLeft='8px'; delBtn.onclick=()=>{ if(confirm('Excluir produto?')){ products.splice(i,1); persist(); renderProducts(); } };
controls.appendChild(editBtn); controls.appendChild(delBtn);
div.appendChild(controls);
productsAdminList.appendChild(div);
});
 
// categories admin list
categoriesAdminList.innerHTML = '';
(categories \|\| []).forEach((c,i)=>{
const div=document.createElement('div'); div.className='list-item';
div.innerHTML = `<div>${escapeHtml(c)}</div>`;
const right=document.createElement('div');
const editBtn=document.createElement('button'); editBtn.textContent='Editar'; editBtn.className='small-btn'; editBtn.onclick=()=> {
const newName = prompt('Novo nome da categoria:', c);
if(newName && newName.trim()){
// update category and keep product categories consistent (optional)
const old = categories[i];
categories[i] = newName.trim();
products.forEach(p => { if(p.category === old) p.category = newName.trim(); });
persist(); renderCategories(); renderProducts();
}
};
const delBtn=document.createElement('button'); delBtn.textContent='Excluir'; delBtn.style.marginLeft='8px'; delBtn.onclick=()=> {
if(confirm('Excluir categoria? (os produtos manterão o valor atual)')){ categories.splice(i,1); persist(); renderCategories(); renderProducts(); }
};
right.appendChild(editBtn); right.appendChild(delBtn); div.appendChild(right); categoriesAdminList.appendChild(div);
});
 
// socials admin list
socialsAdminList.innerHTML = '';
(socials \|\| []).forEach((s,i)=>{
const div=document.createElement('div'); div.className='list-item';
div.innerHTML = `<div style="max-width:60%"><strong>${escapeHtml(s.name)}</strong><div class="muted">${escapeHtml(s.url)}</div></div>`;
const right=document.createElement('div');
const editBtn=document.createElement('button'); editBtn.textContent='Editar'; editBtn.className='small-btn'; editBtn.onclick=()=> { s_name.value = s.name; s_url.value = s.url; s_icon.value = s.icon; addSocialBtn.dataset.editIndex = i; };
const delBtn=document.createElement('button'); delBtn.textContent='Excluir'; delBtn.style.marginLeft='8px'; delBtn.onclick=()=>{ if(confirm('Excluir social?')){ socials.splice(i,1); persist(); renderHeaderSocials(); renderAdminLists(); } };
right.appendChild(editBtn); right.appendChild(delBtn); div.appendChild(right); socialsAdminList.appendChild(div);
});
}
 
// ---------- Actions ----------
// Admin open/close
openAdminBtn.addEventListener('click', ()=>{ adminPanel.classList.toggle('open'); adminPanel.setAttribute('aria-hidden', adminPanel.classList.contains('open') ? 'false' : 'true'); });
closeAdminBtn.addEventListener('click', ()=>{ adminPanel.classList.remove('open'); adminPanel.setAttribute('aria-hidden','true'); });
 
// simple login to reveal adminArea
adminLoginBtn.addEventListener('click', ()=> {
if(adminPassword.value === 'admin123'){ adminLogin.style.display='none'; adminArea.style.display='block'; renderAdminLists(); } else { alert('Senha incorreta'); }
});
 
saveAllBtn.addEventListener('click', ()=> { persist(); alert('Dados salvos no navegador (localStorage).'); });
 
// add/update product (supports file upload or image URL)
addOrUpdateProductBtn.addEventListener('click', ()=> {
const idx = editIndexEl.value;
const file = p_image_file.files[0];
if(file){
const reader = new FileReader();
reader.onload = function(e){ upsertProduct(idx, e.target.result); }
reader.readAsDataURL(file);
} else {
upsertProduct(idx, p_image_url.value && p_image_url.value.trim() ? p_image_url.value.trim() : '');
}
});
 
function upsertProduct(idx, imageData){
const title = (p_title.value \|\| '').trim();
if(!title) return alert('Título obrigatório');
const item = {
title,
price: (p_price.value \|\| '').trim(),
link: (p_link.value \|\| '').trim(),
image: imageData \|\| (p_image_url.value \|\| '').trim() \|\| '',
desc: (p_desc.value \|\| '').trim(),
category: p_category.value \|\| (categories[1]\|\|'')
};
if(idx !== '') {
products[idx] = item;
} else {
products.push(item);
}
persist(); renderProducts(); cleanProductForm(); alert('Produto salvo');
}
 
function loadProductToForm(i){
const p = products[i];
editIndexEl.value = i;
p_title.value = p.title \|\| '';
p_price.value = p.price \|\| '';
p_link.value = p.link \|\| '';
p_image_url.value = p.image \|\| '';
p_desc.value = p.desc \|\| '';
p_category.value = p.category \|\| (categories[1]\|\|'');
window.scrollTo({top:0,behavior:'smooth'});
}
 
clearProductBtn.addEventListener('click', cleanProductForm);
function cleanProductForm(){ editIndexEl.value=''; p_title.value=''; p_price.value=''; p_link.value=''; p_image_file.value=''; p_image_url.value=''; p_desc.value=''; p_category.value = categories[1] \|\| categories[0] \|\| ''; }
 
// categories add
addCategoryBtn.addEventListener('click', ()=> {
const v = (newCategoryEl.value \|\| '').trim();
if(!v) return alert('Informe o nome da categoria');
if(categories.includes(v)) return alert('Categoria já existe');
categories.push(v); persist(); newCategoryEl.value=''; renderCategories(); renderProducts(); renderAdminLists();
});
 
// socials add/update
addSocialBtn.addEventListener('click', ()=> {
const name = (s_name.value \|\| '').trim();
const url = (s_url.value \|\| '').trim();
const icon = (s_icon.value \|\| '').trim();
if(!name \|\| !url) return alert('Preencha nome e URL da rede social');
const editIdx = addSocialBtn.dataset.editIndex;
if(typeof editIdx !== 'undefined'){
socials[editIdx] = {name, url, icon};
delete addSocialBtn.dataset.editIndex;
} else {
socials.push({name, url, icon});
}
persist(); renderHeaderSocials(); renderAdminLists(); cleanSocialForm(); alert('Rede social salva');
});
 
clearSocialBtn.addEventListener('click', cleanSocialForm);
function cleanSocialForm(){ s_name.value=''; s_url.value=''; s_icon.value=''; delete addSocialBtn.dataset.editIndex; }
 
// Generate sitemap.xml (categories + homepage)
document.getElementById('downloadSitemap').addEventListener('click', ()=> {
const base = "https://www.seusite.com";
let xml = '<?xml version="1.0" encoding="UTF-8"?>\n<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">\n';
xml += `<url><loc>${base}/</loc></url>\n`;
(categories \|\| []).forEach(c => { if(c && c !== 'Todos') xml += `<url><loc>${base}/categoria/${encodeURIComponent(String(c).toLowerCase())}</loc></url>\n`; });
xml += '</urlset>';
const blob = new Blob([xml], {type: 'application/xml'}); const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = 'sitemap.xml'; a.click();
});
 
// Generate robots.txt
document.getElementById('downloadRobots').addEventListener('click', ()=> {
const txt = `User-agent: *\nAllow: /\n\nSitemap: https://www.seusite.com/sitemap.xml\n`;
const blob = new Blob([txt], {type:'text/plain'}); const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download='robots.txt'; a.click();
});
 
// JSON-LD builder
function updateJSONLD(){
const json = {
"@context":"https://schema.org",
"@type":"ItemList",
"itemListElement": (products \|\| []).map((p,i)=>({
"@type":"ListItem","position":i+1,
"item": {
"@type":"Product",
"name": p.title,
"image": p.image \|\| PLACEHOLDER_IMG,
"description": p.desc \|\| '',
"url": p.link \|\| window.location.href,
...(p.price ? { "offers": { "@type":"Offer","price": String(p.price).replace(',','.'), "priceCurrency":"BRL" } } : {}),
"category": p.category \|\| ''
}
}))
};
jsonldEl.textContent = JSON.stringify(json, null, 2);
}
 
// initial render
renderHeaderSocials();
renderCategories();
renderProducts();
 
// expose for debugging if needed
window.renderProducts = renderProducts;
window.renderCategories = renderCategories;
window.renderHeaderSocials = renderHeaderSocials;
window.openAdminPanel = ()=> { adminPanel.classList.add('open'); adminPanel.setAttribute('aria-hidden','false'); };
})();
</script>
</body>
</html>
 

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>