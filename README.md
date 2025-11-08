<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<title>ECOLUX Connect — MVP</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  :root{
    --green:#3CB878; --gold:#C9A635; --ink:#444444; --bg:#f6f7f8; --white:#fff;
    --muted:#8a8f98; --soft:#eef1f4; --danger:#e05555; --ok:#2db463; --warn:#f0ad4e;
    --radius:12px; --radius-sm:10px; --shadow:0 6px 20px rgba(0,0,0,.07)
  }
  *{box-sizing:border-box}
  html,body{height:100%}
  body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 Inter,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial}
  a{color:inherit;text-decoration:none}
  .app{display:grid;grid-template-columns:260px 1fr;min-height:100vh}
  .sidebar{background:#111;color:#ddd;padding:18px;position:sticky;top:0;height:100vh}
  .brand{display:flex;align-items:center;gap:10px;margin-bottom:18px}
  .brand .logo{width:34px;height:34px;border-radius:10px;background:
    radial-gradient(120% 100% at 0% 0%, var(--gold), transparent 60%),
    linear-gradient(135deg,var(--green),#26a868)}
  .brand h1{font-size:16px;color:#fff;margin:0;letter-spacing:.2px}
  .nav a{display:flex;align-items:center;gap:10px;padding:10px 12px;border-radius:10px;color:#cbd3df}
  .nav a:hover,.nav a.active{background:#1a1f25;color:#fff}
  .nav .hr{height:1px;background:#23272c;margin:12px 0}
  .content{padding:24px 24px 80px}
  .topbar{display:flex;align-items:center;gap:12px;margin-bottom:16px}
  .search{display:flex;gap:8px;align-items:center;background:var(--white);border-radius:12px;padding:8px 10px;box-shadow:var(--shadow)}
  .search input{border:none;outline:none;min-width:260px}
  .btn{background:var(--green);color:#fff;padding:10px 14px;border:none;border-radius:10px;cursor:pointer}
  .btn.ghost{background:#e9f6ef;color:#157a4e}
  .btn.warn{background:var(--gold);color:#111}
  .btn.danger{background:var(--danger)}
  .btn:disabled{opacity:.6;cursor:not-allowed}
  .cards{display:grid;grid-template-columns:repeat(12,1fr);gap:16px}
  .card{grid-column:span 4;background:var(--white);border-radius:var(--radius);padding:16px;box-shadow:var(--shadow)}
  .card.full{grid-column:1/-1}
  .kpi{font-size:26px;font-weight:700}
  .muted{color:var(--muted)}
  .table{width:100%;border-collapse:separate;border-spacing:0 8px}
  .row{background:var(--white);box-shadow:var(--shadow);border-radius:12px;display:grid;grid-template-columns:1.2fr .7fr .5fr .6fr .5fr auto;gap:12px;align-items:center;padding:12px 14px;margin:6px 0}
  .badge{font-size:12px;padding:4px 8px;border-radius:999px;background:#edf1f5;color:#445}
  .badge.ok{background:#e7f6ed;color:#1e7c52}
  .badge.warn{background:#fff6e5;color:#9a6b12}
  .badge.danger{background:#ffe9e9;color:#9a1e1e}
  .pill{padding:7px 10px;border-radius:10px;background:#f3f5f7}
  .grid{display:grid;gap:14px}
  .grid.cols-2{grid-template-columns:1fr 1fr}
  .grid.cols-3{grid-template-columns:1fr 1fr 1fr}
  .group{background:var(--white);border-radius:12px;padding:14px;box-shadow:var(--shadow)}
  .group h3{margin:0 0 8px}
  .list{display:grid;gap:10px}
  .item{border:1px solid #eef; border-radius:10px; padding:10px 12px; display:grid; gap:8px}
  .label{font-size:12px;color:var(--muted)}
  .field{display:grid;gap:6px}
  .field input,.field select,.field textarea{padding:10px;border-radius:10px;border:1px solid #e5e8ee;background:#fff}
  .right{margin-left:auto}
  .flex{display:flex;gap:10px;align-items:center}
  .toast{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);background:#101417;color:#dff7e7;border:1px solid #2a3;box-shadow:var(--shadow);padding:10px 14px;border-radius:10px;opacity:0;pointer-events:none;transition:.25s}
  .toast.show{opacity:1;pointer-events:auto}
  .footer{color:#99a; font-size:12px; margin-top:16px}
  @media (max-width: 1020px){
    .app{grid-template-columns:1fr}
    .sidebar{position:relative;height:auto;border-bottom:1px solid #222}
    .row{grid-template-columns:1.2fr .8fr .6fr .7fr auto}
    .cards .card{grid-column:1/-1}
    .search input{min-width:140px}
  }
</style>
</head>
<body>
<div class="app">
  <aside class="sidebar">
    <div class="brand">
      <div class="logo"></div>
      <h1>ECOLUX Connect</h1>
    </div>
    <nav class="nav">
      <a href="#/dashboard" data-nav="dashboard">🏠 Tableau de bord</a>
      <a href="#/projects" data-nav="projects">🏗️ Projets</a>
      <a href="#/tickets" data-nav="tickets">🧰 Tickets SAV</a>
      <a href="#/settings" data-nav="settings">⚙️ Paramètres</a>
      <div class="hr"></div>
      <a href="#/logout" data-nav="logout">🚪 Déconnexion</a>
    </nav>
    <div class="footer">© ECOLUX BTP — Orchestrateur Digital</div>
  </aside>

  <main class="content">
    <div class="topbar">
      <div class="search">
        <svg width="18" height="18" viewBox="0 0 24 24"><path fill="#777" d="M9.5 3a6.5 6.5 0 0 1 5.2 10.4l5 5a1 1 0 0 1-1.4 1.4l-5-5A6.5 6.5 0 1 1 9.5 3m0 2a4.5 4.5 0 1 0 0 9a4.5 4.5 0 0 0 0-9"/></svg>
        <input id="q" placeholder="Rechercher un projet…">
      </div>
      <button class="btn ghost" id="btn-export">Exporter JSON</button>
      <label class="btn ghost" style="cursor:pointer">
        Importer JSON
        <input type="file" id="file-import" accept="application/json" style="display:none">
      </label>
      <span class="pill right" id="user-pill">Connecté</span>
    </div>

    <div id="view"></div>
  </main>
</div>

<div class="toast" id="toast">Message</div>

<script>
/* ------------------------
   Utils & Message helper
-------------------------*/
const $$ = (sel, root=document)=>root.querySelector(sel);
const $$$ = (sel, root=document)=>[...root.querySelectorAll(sel)];
function uid(p='ID'){return `${p}-${Math.random().toString(36).slice(2,10)}`}
function showMessage(msg){ const t=$$('#toast'); t.textContent=msg; t.classList.add('show'); setTimeout(()=>t.classList.remove('show'), 2200) }
function fmtMoney(n){ return new Intl.NumberFormat('fr-FR',{style:'currency',currency:'XOF',maximumFractionDigits:0}).format(n||0) }
function todayIso(){ return new Date().toISOString() }

/* ------------------------
   Auth (JWT + API)
-------------------------*/
const API_URL = 'http://127.0.0.1:8000/api'; // URL de votre backend Django

/**
 * Tente de se connecter à l'API Django.
 */
async function login(username, password) {
  try {
    const response = await fetch('http://127.0.0.1:8000/api/token/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password })
    });
    if (!response.ok) {
      console.error('Échec de la connexion');
      showMessage('Identifiants incorrects');
      return false;
    }
    const data = await response.json(); // { access: "...", refresh: "..." }
    localStorage.setItem('jwt_access_token', data.access);
    localStorage.setItem('jwt_refresh_token', data.refresh);
    showMessage('Connexion réussie !');
    return true;
  } catch (err) {
    console.error('Erreur lors de la connexion:', err);
    return false;
  }
}

/**
 * Gère la déconnexion
 */
function logout() {
  localStorage.removeItem('jwt_access_token');
  localStorage.removeItem('jwt_refresh_token');
  showMessage('Déconnexion');
  location.reload(); 
}

/**
 * Récupère le token d'accès stocké
 */
function getAuthToken() {
  return localStorage.getItem('jwt_access_token');
}

/**
 * Helper pour les requêtes à l'API
 */
async function apiFetch(endpoint, options = {}) {
  const token = getAuthToken();
  
  const defaultHeaders = {
    'Content-Type': 'application/json',
  };
  
  if (token) {
    defaultHeaders['Authorization'] = `Bearer ${token}`;
  }

  options.headers = { ...defaultHeaders, ...options.headers };
  
  const response = await fetch(`${API_URL}/${endpoint}/`, options); // Ajoute le '/' final pour Django

  if (!response.ok) {
    if (response.status === 401) {
      showMessage('Session expirée. Veuillez vous reconnecter.');
      logout(); 
    }
    throw new Error('Erreur API: ' + response.statusText);
  }
  
  if (response.status === 204) return null; // Pour les "DELETE"
  return response.json();
}

/* ------------------------
   Data SDK (connecté à Django)
-------------------------*/
const STORE_KEY = 'ecolux_connect_v1'; // (Utilisé pour l'import/export local)
let db = { items: [] }; // Cache local des données
window.db = db; // Rendre 'db' global pour seedDemoProjects

const dataSdk = {
  projectsData: [], // Cache pour les projets

  async load() {
    // Charge les projets. L'API Django (get_queryset) filtre déjà par utilisateur.
    this.projectsData = await apiFetch('projects');
    
    // Charge tous les autres éléments
    const [milestones, activities, tickets] = await Promise.all([
      apiFetch('milestones'),
      apiFetch('activities'),
      apiFetch('tickets')
    ]);

    // On remplit le cache 'db.items' pour que les vues fonctionnent
    db.items = [
      ...this.projectsData.map(p => ({...p, type: 'project'})),
      ...milestones.map(m => ({...m, type: 'milestone'})),
      ...activities.map(a => ({...a, type: 'activity'})),
      ...tickets.map(t => ({...t, type: 'ticket'}))
    ];

    window.projectsData = this.projectsData;
    return { isOk: true, count: db.items.length };
  },

  async save() { 
    // Plus nécessaire, les données sont sauvegardées via API.
    // On garde la clé 'STORE_KEY' pour l'import/export local.
    localStorage.setItem(STORE_KEY, JSON.stringify(db));
    return { isOk: true };
  },

  async list(filterFn = () => true) {
    // Les vues utilisent ce 'list' pour filtrer le cache local
    return db.items.filter(filterFn);
  },

  async byId(id) {
    // L'ID Django est un entier, pas un string 'PRJ-...'
    // On convertit en nombre si c'est un ID numérique
    const numericId = /^\d+$/.test(id) ? parseInt(id, 10) : id;
    
    let item = db.items.find(x => x.id === numericId);
    
    if (item) return item;

    // Si non trouvé (ex: après création), on le cherche
    // Note: Pour être robuste, il faudrait savoir le type (project, ticket...)
    console.warn(`Item ${id} non trouvé dans le cache.`);
    return null;
  },

  async create(obj) {
    let endpoint = '';
    // On retire l'ID 'uid' généré localement, Django va en créer un.
    delete obj.id; 
    
    if (obj.type === 'project') endpoint = 'projects';
    else if (obj.type === 'milestone') endpoint = 'milestones';
    else if (obj.type === 'ticket') endpoint = 'tickets';
    else if (obj.type === 'activity') endpoint = 'activities';
    else return { isOk: false, error: 'Type inconnu' };

    // L'API renvoie l'objet créé avec son 'id' de base de données
    const newItem = await apiFetch(endpoint, {
      method: 'POST',
      body: JSON.stringify(obj)
    });
    
    newItem.type = obj.type; // On rajoute le type pour le cache local
    db.items.push(newItem); // Met à jour le cache local
    
    // Si c'est un projet, on met à jour la liste globale
    if(newItem.type === 'project') window.projectsData.push(newItem);
    
    window.dispatchEvent(new CustomEvent('data:changed'));
    return { isOk: true, id: newItem.id };
  },

  async update(id, patch) {
    const item = db.items.find(x => x.id === id);
    if (!item) return { isOk: false };
    
    let endpoint = '';
    if (item.type === 'project') endpoint = `projects/${id}`;
    else if (item.type === 'milestone') endpoint = `milestones/${id}`;
    else if (item.type === 'ticket') endpoint = `tickets/${id}`;
    else if (item.type === 'activity') endpoint = `activities/${id}`;
    else return { isOk: false, error: 'Type inconnu' };

    // PATCH n'envoie que les champs modifiés
    const updatedItem = await apiFetch(endpoint, {
      method: 'PATCH', 
      body: JSON.stringify(patch)
    });
    
    updatedItem.type = item.type; // Préserve le type
    // Remplace l'ancien objet dans le cache local
    Object.assign(item, updatedItem); 
    
    window.dispatchEvent(new CustomEvent('data:changed'));
    return { isOk: true };
  },

  async remove(id) {
    const item = db.items.find(x => x.id === id);
    if (!item) return { isOk: false };
    
    let endpoint = '';
    if (item.type === 'project') endpoint = `projects/${id}`;
    else if (item.type === 'milestone') endpoint = `milestones/${id}`;
    else if (item.type === 'ticket') endpoint = `tickets/${id}`;
    else if (item.type === 'activity') endpoint = `activities/${id}`;
    else return { isOk: false, error: 'Type inconnu' };

    await apiFetch(endpoint, {
      method: 'DELETE'
    });
    
    db.items = db.items.filter(x => x.id !== id); // Met à jour le cache
    if (item.type === 'project') {
      window.projectsData = window.projectsData.filter(p => p.id !== id);
    }
    
    window.dispatchEvent(new CustomEvent('data:changed'));
    return { isOk: true };
  },
};
window.dataSdk = dataSdk;

/* ------------------------
   Router
-------------------------*/
const routes = {
  '/dashboard': renderDashboard,
  '/projects': renderProjects,
  '/projects/:id': renderProject,
  '/tickets': renderTickets,
  '/settings': renderSettings,
  // '/logout' est géré par un click handler dédié
};
function parseHash(){
  const h = location.hash.replace('#','') || '/dashboard';
  const parts = h.split('/').filter(Boolean);
  if(parts[0]==='projects' && parts[1]) return {path:'/projects/:id', params:{id: parseInt(parts[1], 10)}}; // Utilise l'ID numérique
  return {path:'/' + (parts[0]||'dashboard'), params:{}};
}
function navigate(){ const {path, params}=parseHash(); $$$('.nav a').forEach(a=>a.classList.toggle('active', a.getAttribute('href').includes(path.replace(':id', params.id||'')))); (routes[path]||renderDashboard)(params) }
window.addEventListener('hashchange', navigate);

/* ------------------------
   Views (Inchangées)
-------------------------*/
async function renderDashboard(){
  const view = $('#view'); 
  // On utilise le cache 'db.items' qui a été chargé au démarrage
  const items = db.items; 
  const projects = items.filter(x=>x.type==='project');
  const tickets = items.filter(x=>x.type==='ticket');
  const paidMilestones = items.filter(x=>x.type==='milestone' && x.milestone_status==='PAID');
  const paidAmount = paidMilestones.reduce((s,m)=>s+(parseInt(m.amount, 10)||0),0);

  view.innerHTML = `
    <div class="cards">
      <div class="card"><div class="label">Projets actifs</div><div class="kpi">${projects.length}</div></div>
      <div class="card"><div class="label">Tickets ouverts</div><div class="kpi">${tickets.filter(t=>t.ticket_status!=='CLOSED').length}</div></div>
      <div class="card"><div class="label">Facturé (cumul jalons payés)</div><div class="kpi">${fmtMoney(paidAmount)}</div></div>
      <div class="card full">
        <div class="flex"><h3 style="margin:0">Derniers projets</h3><span class="right"></span><a class="btn ghost" href="#/projects">Voir tout</a></div>
        <div style="margin-top:12px">
          ${projects.slice(-5).reverse().map(p=>rowProject(p)).join('') || '<div class="muted">Aucun projet</div>'}
        </div>
      </div>
    </div>`;
}
function rowProject(p){
  const progress = Math.max(0, Math.min(100, p.progress||0));
  const badge = p.status==='En cours' ? 'badge ok' : p.status==='En pause' ? 'badge warn' : 'badge';
  return `<div class="row">
    <div><b>${p.project_name}</b><div class="muted">${p.project_code||''} — ${p.client_name||''}</div></div>
    <div>${fmtMoney(p.budget)}</div>
    <div>${p.surface||'-'} m²</div>
    <div><span class="${badge}">${p.status||'—'}</span></div>
    <div><span class="badge">${p.current_phase||'—'}</span></div>
    <div class="right"><a class="btn" href="#/projects/${p.id}">Ouvrir</a></div>
  </div>`;
}
async function renderProjects(){
  const view = $('#view');
  const q = ($('#q').value||'').trim().toLowerCase();
  const all = db.items.filter(x=>x.type==='project'); // Utilise le cache
  const list = all.filter(p=>{
    const blob = [p.project_name,p.project_code,p.client_name,p.description,p.status].join(' ').toLowerCase();
    return !q || blob.includes(q);
  }).sort((a,b)=> (b.created_at||'').localeCompare(a.created_at||''));
  view.innerHTML = `
    <div class="cards">
      <div class="card full">
        <div class="flex"><h2 style="margin:0">Projets</h2><span class="right"></span>
          <button class="btn" id="btn-new">+ Nouveau projet</button>
        </div>
        <div style="margin-top:10px">
          ${list.map(p=>rowProject(p)).join('') || '<div class="muted">Aucun projet</div>'}
        </div>
      </div>
    </div>`;
  $('#btn-new').onclick = openProjectDialog;
}
async function renderProject({id}){
  const p = db.items.find(x=>x.id===id && x.type==='project');
  if(!p){ location.hash = '#/projects'; return }
  
  const acts = db.items.filter(x=>x.type==='activity' && x.project_id===id).sort((a,b)=>(b.created_at||'').localeCompare(a.created_at||''));
  const mls  = db.items.filter(x=>x.type==='milestone' && x.project_id===id);
  const tks  = db.items.filter(x=>x.type==='ticket' && x.project_id===id).sort((a,b)=>(b.updated_at||'').localeCompare(a.updated_at||''));

  $('#view').innerHTML = `
    <div class="cards">
      <div class="card full">
        <div class="flex">
          <div>
            <h2 style="margin:0">${p.project_name}</h2>
            <div class="muted">${p.project_code||''} • ${p.client_name||''}</div>
          </div>
          <span class="right"></span>
          <button class="btn ghost" id="btn-edit">Modifier</button>
          <button class="btn danger" id="btn-del">Supprimer</button>
        </div>
      </div>

      <div class="card">
        <div class="label">Budget</div><div class="kpi">${fmtMoney(p.budget)}</div>
        <div class="label">Surface</div><div>${p.surface||'-'} m²</div>
        <div class="label">Avancement</div><div>${p.progress||0}%</div>
      </div>
      <div class="card">
        <div class="label">Statut</div><div><span class="badge">${p.status||'—'}</span></div>
        <div class="label">Phase</div><div><span class="badge">${p.current_phase||'—'}</span></div>
        <div class="label">Chef de projet</div><div>${p.manager||'—'}</div>
      </div>
      <div class="card">
        <div class="label">Description</div><div>${p.description||'—'}</div>
      </div>

      <div class="card full">
        <div class="flex"><h3 style="margin:0">Jalons</h3><span class="right"></span><button class="btn ghost" id="btn-add-m">+ Jalon</button></div>
        <div class="list" id="mls">
          ${mls.map(m=>`<div class="item">
            <div class="flex">
              <b>${m.milestone_name}</b>
              <span class="badge">${m.milestone_id||''}</span>
              <span class="badge ${m.milestone_status==='PAID'?'ok':m.milestone_status==='REQUESTED'?'warn':''}">${m.milestone_status||'—'}</span>
              <span class="right"></span>
              <span class="pill">${fmtMoney(m.amount)}</span>
            </div>
            <div class="muted">Phase: ${m.phase_id||'—'} • Créé le ${(m.created_at||'').slice(0,10)}</div>
          </div>`).join('') || '<div class="muted">Aucun jalon</div>'}
        </div>
      </div>

      <div class="card full">
        <div class="flex"><h3 style="margin:0">Activités</h3><span class="right"></span><button class="btn ghost" id="btn-add-a">+ Activité</button></div>
        <div class="list" id="acts">
          ${acts.map(a=>`<div class="item">
              <div class="flex">
                <b>${a.activity_title}</b>
                <span class="badge">${a.activity_status}</span>
                <span class="right"></span>
                <span class="pill">${a.folder_name||'—'}</span>
              </div>
              <div class="muted">${a.activity_description||''}</div>
              <div class="muted">Phase: ${a.phase_id||'—'} • ${(a.created_at||'').slice(0,16).replace('T',' ')}</div>
            </div>`).join('') || '<div class="muted">Aucune activité</div>'}
        </div>
      </div>

      <div class="card full">
        <div class="flex"><h3 style="margin:0">Tickets SAV</h3><span class="right"></span><button class="btn ghost" id="btn-add-t">+ Ticket</button></div>
        <div class="list" id="tks">
          ${tks.map(t=>`<div class="item">
              <div class="flex">
                <b>${t.ticket_title}</b>
                <span class="badge ${t.ticket_status==='OPEN'?'warn':t.ticket_status==='CLOSED'?'ok':''}">${t.ticket_status}</span>
                <span class="right"></span>
                <span class="pill">${t.priority||'—'}</span>
              </div>
              <div>${t.ticket_description||''}</div>
              <div class="muted">Zone: ${t.zone||'—'} • Assigné: ${t.assigned_to||'—'} • MAJ: ${(t.updated_at||'').slice(0,16).replace('T',' ')}</div>
            </div>`).join('') || '<div class="muted">Aucun ticket</div>'}
        </div>
      </div>
    </div>
  `;
  // actions
  $('#btn-edit').onclick = ()=> openProjectDialog(p);
  $('#btn-del').onclick = async ()=>{
    if(!confirm('Supprimer ce projet et ses éléments liés ?')) return;
    // La suppression en cascade est gérée par Django (on_delete=models.CASCADE)
    await dataSdk.remove(p.id);
    showMessage('Projet supprimé');
    location.hash='#/projects';
  };
  $('#btn-add-a').onclick = ()=> openActivityDialog(p.id);
  $('#btn-add-m').onclick = ()=> openMilestoneDialog(p.id, p.budget||0);
  $('#btn-add-t').onclick = ()=> openTicketDialog(p.id);
}
async function renderTickets(){
  const view = $('#view');
  const q = ($('#q').value||'').toLowerCase();
  const list = db.items.filter(x=>x.type==='ticket').filter(t=>{
    const blob = [t.ticket_title,t.ticket_description,t.zone,t.assigned_to,t.project_id].join(' ').toLowerCase();
    return !q || blob.includes(q);
  }).sort((a,b)=>(b.updated_at||'').localeCompare(a.updated_at||''));
  // map project names
  const projects = db.items.filter(x=>x.type==='project'); 
  const name = id => (projects.find(p=>p.id===id)||{}).project_name||id;

  view.innerHTML = `
    <div class="cards">
      <div class="card full">
        <div class="flex"><h2 style="margin:0">Tickets SAV</h2></div>
        <div class="list">
          ${list.map(t=>`<div class="item">
            <div class="flex">
              <b>${t.ticket_title}</b>
              <span class="badge ${t.ticket_status==='OPEN'?'warn':t.ticket_status==='CLOSED'?'ok':''}">${t.ticket_status}</span>
              <span class="right"></span>
              <a class="btn ghost" href="#/projects/${t.project_id}">${name(t.project_id)}</a>
            </div>
            <div>${t.ticket_description||''}</div>
            <div class="muted">Zone: ${t.zone||'—'} • Assigné: ${t.assigned_to||'—'} • MAJ: ${(t.updated_at||'').slice(0,16).replace('T',' ')}</div>
          </div>`).join('') || '<div class="muted">Aucun ticket</div>'}
        </div>
      </div>
    </div>`;
}
async function renderSettings(){
  $('#view').innerHTML = `
    <div class="cards">
      <div class="card full">
        <h2>Paramètres</h2>
        <div class="grid cols-2">
          <div class="group">
            <h3>Informations société</h3>
            <div class="field"><label>Nom affiché</label><input id="st-name" value="ECOLUX BTP"></div>
            <div class="field"><label>Couleur primaire</label><input id="st-color" value="#3CB878" type="color"></div>
            <div class="field"><button class="btn" id="st-save">Sauvegarder</button></div>
          </div>
          <div class="group">
            <h3>Données</h3>
            <p class="muted">Données synchronisées avec le serveur Django. Le seeder local peut ne pas fonctionner si les ID de projets sont différents.</p>
            <div class="flex">
              <button class="btn warn" id="seed">⚡ Injecter démo 3 projets</button>
              <button class="btn danger" id="reset">🗑️ Réinitialiser (non implémenté)</button>
            </div>
          </div>
        </div>
      </div>
    </div>`;
  $('#st-save').onclick = ()=> showMessage('🔧 (démo) Paramètres enregistrés');
  $('#seed').onclick = ()=> seedDemoProjects();
  $('#reset').onclick = ()=> showMessage('Non implémenté. Gérer via l\'admin Django.');
}

/* ------------------------
   Dialogs (Modaux)
-------------------------*/
// Les ID sont maintenant gérés par Django. 'p.id' sera un nombre.
function openProjectDialog(p=null){
  const isEdit = !!p;
  const host = document.createElement('div'); Object.assign(host.style,{position:'fixed',inset:'0',background:'rgba(0,0,0,.35)',display:'grid',placeItems:'center',zIndex:1000});
  host.innerHTML = `
    <div class="group" style="min-width:340px; max-width:560px; background:#fff">
      <h3>${isEdit?'Modifier le projet':'Nouveau projet'}</h3>
      <div class="grid cols-2">
        <div class="field"><label>Nom</label><input id="p-name" value="${p?.project_name||''}"></div>
        <div class="field"><label>Code</label><input id="p-code" value="${p?.project_code||''}"></div>
        <div class="field"><label>Client</label><input id="p-client" value="${p?.client_name||''}"></div>
        <div class="field"><label>Chef de projet</label><input id="p-manager" value="${p?.manager||'Admin ECOLUX'}"></div>
        <div class="field"><label>Budget (XOF)</label><input type="number" id="p-budget" value="${p?.budget||0}"></div>
        <div class="field"><label>Surface (m²)</label><input type="number" id="p-surf" value="${p?.surface||0}"></div>
        <div class="field"><label>Statut</label>
          <select id="p-status">
            <option ${p?.status==='En cours'?'selected':''}>En cours</option>
            <option ${p?.status==='En pause'?'selected':''}>En pause</option>
            <option ${p?.status==='Clôturé'?'selected':''}>Clôturé</option>
          </select>
        </div>
        <div class="field"><label>Phase</label>
          <select id="p-phase">
            <option ${p?.current_phase==='PH1'?'selected':''} value="PH1">PH1</option>
            <option ${p?.current_phase==='PH2'?'selected':''} value="PH2">PH2</option>
            <option ${p?.current_phase==='PH3'?'selected':''} value="PH3">PH3</option>
            <option ${p?.current_phase==='PH4'?'selected':''} value="PH4">PH4</option>
            <option ${p?.current_phase==='PH5'?'selected':''} value="PH5">PH5</option>
            <option ${p?.current_phase==='PH6'?'selected':''} value="PH6">PH6</option>
            <option ${p?.current_phase==='PH7'?'selected':''} value="PH7">PH7</option>
          </select>
        </div>
        <div class="field" style="grid-column:1/-1"><label>Description</label><textarea id="p-desc" rows="3">${p?.description||''}</textarea></div>
      </div>
      <div class="flex" style="justify-content:flex-end">
        <button class="btn ghost" id="p-cancel">Annuler</button>
        <button class="btn" id="p-save">${isEdit?'Enregistrer':'Créer'}</button>
      </div>
    </div>`;
  document.body.append(host);
  $('#p-cancel',host).onclick = ()=> host.remove();
  $('#p-save',host).onclick = async ()=>{
    const obj = {
      type:'project',
      // id: géré par Django
      project_name: $('#p-name',host).value.trim(),
      project_code: $('#p-code',host).value.trim(),
      client_name: $('#p-client',host).value.trim(),
      manager: $('#p-manager',host).value.trim(),
      budget: +$('#p-budget',host).value||0,
      surface: +$('#p-surf',host).value||0,
      status: $('#p-status',host).value,
      current_phase: $('#p-phase',host).value,
      description: $('#p-desc',host).value.trim(),
      progress: p?.progress||0,
      // created_at: géré par Django
    };
    if(!obj.project_name){ showMessage('Nom requis'); return }
    
    let result;
    if(isEdit) {
        result = await dataSdk.update(p.id, obj);
    } else {
        result = await dataSdk.create(obj);
    }
    
    host.remove(); 
    showMessage(isEdit?'Projet mis à jour':'Projet créé'); 
    location.hash = '#/projects/'+(isEdit ? p.id : result.id);
  };
}
function openActivityDialog(project_id){
  const host = document.createElement('div'); Object.assign(host.style,{position:'fixed',inset:'0',background:'rgba(0,0,0,.35)',display:'grid',placeItems:'center',zIndex:1000});
  host.innerHTML = `
    <div class="group" style="min-width:340px;background:#fff">
      <h3>Ajouter une activité</h3>
      <div class="grid cols-2">
        <div class="field"><label>Titre</label><input id="a-title"></div>
        <div class="field"><label>Statut</label>
          <select id="a-status"><option>DRAFT</option><option>REVIEW</option><option>PUBLISHED</option></select>
        </div>
        <div class="field"><label>Phase</label><input id="a-phase" value="PH4"></div>
        <div class="field"><label>Dossier</label><input id="a-folder" value="Planchers"></div>
        <div class="field" style="grid-column:1/-1"><label>Description</label><textarea id="a-desc" rows="3">Conforme plans.</textarea></div>
      </div>
      <div class="flex" style="justify-content:flex-end">
        <button class="btn ghost" id="a-cancel">Annuler</button>
        <button class="btn" id="a-save">Ajouter</button>
      </div>
    </div>`;
  document.body.append(host);
  $('#a-cancel',host).onclick = ()=> host.remove();
  $('#a-save',host).onclick = async ()=>{
    const obj = {
      type:'activity', project: project_id, // L'API attend 'project' (l'ID)
      activity_title: $('#a-title',host).value.trim(),
      activity_status: $('#a-status',host).value,
      phase_id: $('#a-phase',host).value.trim(),
      folder_name: $('#a-folder',host).value.trim(),
      activity_description: $('#a-desc',host).value.trim(),
    };
    if(!obj.activity_title){ showMessage('Titre requis'); return }
    await dataSdk.create(obj); host.remove(); showMessage('Activité ajoutée'); navigate();
  };
}
function openMilestoneDialog(project_id, budget=0){
  const host = document.createElement('div'); Object.assign(host.style,{position:'fixed',inset:'0',background:'rgba(0,0,0,.35)',display:'grid',placeItems:'center',zIndex:1000});
  host.innerHTML = `
    <div class="group" style="min-width:340px;background:#fff">
      <h3>Ajouter un jalon</h3>
      <div class="grid cols-2">
        <div class="field"><label>ID</label><input id="m-id" value="M${Math.floor(Math.random()*9)+1}"></div>
        <div class="field"><label>Nom</label><input id="m-name" value="Acompte"></div>
        <div class="field"><label>Montant</label><input id="m-amount" type="number" value="${Math.round(budget*0.2)||0}"></div>
        <div class="field"><label>Statut</label>
          <select id="m-status"><option>PLANNED</option><option>REQUESTED</option><option>PAID</option></select>
        </div>
        <div class="field"><label>Phase</label><input id="m-phase" value="PH4"></div>
      </div>
      <div class="flex" style="justify-content:flex-end">
        <button class="btn ghost" id="m-cancel">Annuler</button>
        <button class="btn" id="m-save">Ajouter</button>
      </div>
    </div>`;
  document.body.append(host);
  $('#m-cancel',host).onclick = ()=> host.remove();
  $('#m-save',host).onclick = async ()=>{
    const obj = {
      type:'milestone', project: project_id,
      milestone_id: $('#m-id',host).value.trim(),
      milestone_name: $('#m-name',host).value.trim(),
      amount: +$('#m-amount',host).value||0,
      milestone_status: $('#m-status',host).value,
      phase_id: $('#m-phase',host).value.trim(),
    };
    if(!obj.milestone_id || !obj.milestone_name){ showMessage('Champs requis'); return }
    await dataSdk.create(obj); host.remove(); showMessage('Jalon ajouté'); navigate();
  };
}
function openTicketDialog(project_id){
  const host = document.createElement('div'); Object.assign(host.style,{position:'fixed',inset:'0',background:'rgba(0,0,0,.35)',display:'grid',placeItems:'center',zIndex:1000});
  host.innerHTML = `
    <div class="group" style="min-width:340px;background:#fff">
      <h3>Nouveau ticket SAV</h3>
      <div class="grid cols-2">
        <div class="field"><label>Titre</label><input id="t-title" value="Intervention"></div>
        <div class="field"><label>Priorité</label><select id="t-prio"><option>LOW</option><option selected>MEDIUM</option><option>HIGH</option></select></div>
        <div class="field"><label>Statut</label><select id="t-status"><option>OPEN</option><option>IN_PROGRESS</option><option>CLOSED</option></select></div>
        <div class="field"><label>Zone</label><input id="t-zone" value="RDC"></div>
        <div class="field"><label>Assigné à</label><input id="t-assign" value=""></div>
        <div class="field" style="grid-column:1/-1"><label>Description</label><textarea id="t-desc" rows="3">Détail du problème…</textarea></div>
      </div>
      <div class="flex" style="justify-content:flex-end">
        <button class="btn ghost" id="t-cancel">Annuler</button>
        <button class="btn" id="t-save">Créer</button>
      </div>
    </div>`;
  // Note : 'Assigné à' (assigned_to) attend un ID utilisateur.
  // Pour la démo, on le laisse en texte vide, l'API devrait l'accepter (null=True)
  document.body.append(host);
  $('#t-cancel',host).onclick = ()=> host.remove();
  $('#t-save',host).onclick = async ()=>{
    const obj = {
      type:'ticket', project: project_id,
      ticket_title: $('#t-title',host).value.trim(),
      ticket_description: $('#t-desc',host).value.trim(),
      ticket_status: $('#t-status',host).value,
      priority: $('#t-prio',host).value,
      zone: $('#t-zone',host).value.trim(),
      // assigned_to: (ici on devrait mettre un ID utilisateur, mais on le laisse null)
      comments_count: 0
    };
    if(!obj.ticket_title){ showMessage('Titre requis'); return }
    await dataSdk.create(obj); host.remove(); showMessage('Ticket créé'); navigate();
  };
}

/* ------------------------
   Import / Export (Local)
-------------------------*/
// (Ceci exporte/importe le cache local 'db', pas la BDD serveur)
$('#btn-export').onclick = async ()=>{
  const blob = new Blob([JSON.stringify(db,null,2)], {type:'application/json'});
  const a = document.createElement('a'); a.href = URL.createObjectURL(blob);
  a.download = `ecolux-connect-cache-${new Date().toISOString().slice(0,10)}.json`; a.click();
  URL.revokeObjectURL(a.href);
};
$('#file-import').addEventListener('change', async (e)=>{
  const f = e.target.files[0]; if(!f) return;
  const text = await f.text();
  try{
    const parsed = JSON.parse(text);
    if(!parsed || !Array.isArray(parsed.items)) throw new Error('Format invalide');
    db = parsed; await dataSdk.save(); showMessage('Import local réussi'); navigate();
  }catch(err){ alert('Import impossible : ' + err.message) }
});

/* ------------------------
   Seed 3 projets démo
-------------------------*/
// Attention : Le seeder crée des projets liés à l'utilisateur connecté.
async function seedDemoProjects(){
  // await dataSdk.load(); // Déjà fait dans init()
  const exists = db.items.some(x=>x.type==='project' && /Villa Almadies/.test(x.project_name||''));
  if(exists){ showMessage('Démo déjà injectée'); return }
  
  const code = (n)=>`ECO-${new Date().getFullYear()}-${String(n).padStart(4,'0')}`;
  
  async function createMilestones(pid, budget){
    const base = [
      { id:'M1', name:'Contrat', pct:30, phase:'PH1', status:'PAID' },
      { id:'M2', name:"Hors d'eau / Hors d'air", pct:40, phase:'PH4', status:'REQUESTED' },
      { id:'M3', name:'Solde', pct:30, phase:'PH7', status:'PLANNED' }
    ];
    for(const m of base){
      await dataSdk.create({
        type:'milestone', project:pid, milestone_id:m.id,
        milestone_name:m.name, amount:Math.round((budget||0)*m.pct/100),
        milestone_status:m.status, phase_id:m.phase
      });
    }
  }
  async function createActivities(pid){
    const acts = [
      { st:'PUBLISHED', ph:'PH4', folder:'Planchers', title:'Coulage dalle R+1' },
      { st:'REVIEW',    ph:'PH4', folder:'Elevations_RDC_R+N', title:'Ferraillage escalier principal' },
      { st:'DRAFT',     ph:"PH5", folder:'Electricite', title:'Chemins de câbles – cage A' }
    ];
    for(const a of acts){
      await dataSdk.create({
        type:'activity', project:pid, phase_id:a.ph, folder_name:a.folder,
        activity_title:a.title, activity_description:'Conforme plans. Contrôles OK.', activity_status:a.st
      });
    }
  }
  async function createOneTicket(pid){
    await dataSdk.create({
      type:'ticket', project:pid, ticket_title:'Fuite légère WC invité',
      ticket_description:'Joint à reprendre, trace d’humidité.', ticket_status:'OPEN', priority:'MEDIUM',
      zone:'RDC - Sanitaires', comments_count:1
    });
  }

  // Villa
  const villaRes = await dataSdk.create({type:'project', project_code:code(1), project_name:'Villa Almadies R+2', client_name:'Mme Diallo', surface:156, budget:85000000, progress:18, current_phase:'PH4', status:'En cours', description:'Villa — RDC+2', manager:'Admin ECOLUX'});
  const villaId = villaRes.id;
  await createMilestones(villaId, 85000000); await createActivities(villaId); await createOneTicket(villaId);
  
  // Immeuble
  const immRes = await dataSdk.create({type:'project', project_code:code(2), project_name:'Immeuble Liberté R+7', client_name:'M. Ndiaye', surface:300, budget:450000000, progress:42, current_phase:'PH4', status:'En cours', description:'Immeuble — R+7', manager:'Admin ECOLUX'});
  const immId = immRes.id;
  await createMilestones(immId, 450000000); await createActivities(immId);
  
  // Orphelinat
  const orpRes = await dataSdk.create({type:'project', project_code:code(3), project_name:'Orphelinat 600 m²', client_name:'Association Toubatoul', surface:600, budget:180000000, progress:65, current_phase:'PH5', status:'En cours', description:'Équipement — RDC+1', manager:'Admin ECOLUX'});
  const orpId = orpRes.id;
  await createMilestones(orpId, 180000000); await createActivities(orpId);

  showMessage('💡 Démo : 3 projets injectés'); 
  await dataSdk.load(); // Re-charge tout depuis l'API pour être synchro
  navigate();
}

/* ------------------------
   Boot (Démarrage)
-------------------------*/
async function init(){
  const token = getAuthToken();
  
  if (!token) {
    // PAS de token : On affiche une vue "Login"
    $$('.app').innerHTML = `
      <div class="group" style="margin:auto; min-width:320px; max-width:400px; padding:24px;">
        <div class="brand" style="justify-content:center;">
          <div class="logo"></div>
          <h1>ECOLUX Connect</h1>
        </div>
        <h3 style="text-align:center; margin-top:0;">Connexion</h3>
        <div class="grid">
          <div class="field"><label>Nom d'utilisateur</label><input id="login-user"></div>
          <div class="field"><label>Mot de passe</label><input id="login-pass" type="password"></div>
          <div class="field"><button class="btn" id="login-btn">Se connecter</button></div>
        </div>
      </div>
    `;
    
    // Ajout du formulaire de connexion
    $('#login-btn').onclick = async () => {
      const user = $('#login-user').value;
      const pass = $('#login-pass').value;
      const btn = $('#login-btn');
      btn.textContent = 'Connexion...'; btn.disabled = true;
      
      const success = await login(user, pass);
      
      if (success) {
        location.reload(); // Recharge la page, qui va maintenant voir le token
      } else {
        btn.textContent = 'Se connecter'; btn.disabled = false;
        // Le message d'erreur est géré par la fonction login()
      }
    };
    return; // On arrête l'initialisation
  }
  
  // ON A UN TOKEN : On continue
  try {
    $('#user-pill').textContent = 'Connecté'; // Mettre à jour la pastille
    
    await dataSdk.load();
    
    // Première ouverture (sur un nouveau compte) : injecte démo
    if(db.items.filter(x=>x.type==='project').length === 0){
      await seedDemoProjects();
    }
    
    $('#q').addEventListener('input', ()=>{ if(location.hash.startsWith('#/projects')) renderProjects() });
    window.addEventListener('data:changed', ()=>navigate());
    
    // Gérer la déconnexion
    $$('.nav a[data-nav="logout"]').onclick = (e) => {
      e.preventDefault(); // Empêche le changement de hash
      logout();
    };
    
    navigate();
  } catch (err) {
    console.error("Échec du chargement des données:", err);
    // L'erreur 401 est déjà gérée par apiFetch
  }
}
init();

</script>
</body>
</html>
