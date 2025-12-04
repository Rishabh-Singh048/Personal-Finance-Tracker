<!-- Save as index.html and open in a browser -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Personal Finance Tracker + Age Calculator</title>
  <style>
    :root{font-family:Inter,system-ui,Arial;--accent:#2b6cb0}
    body{margin:0;background:#f4f6f8;color:#111;display:flex;min-height:100vh;align-items:flex-start;justify-content:center;padding:28px}
    .app{width:100%;max-width:1000px;background:#fff;border-radius:12px;box-shadow:0 6px 30px rgba(0,0,0,.08);overflow:hidden;display:grid;grid-template-columns:1fr 360px}
    header{grid-column:1/-1;padding:18px 24px;border-bottom:1px solid #eee;display:flex;align-items:center;justify-content:space-between}
    h1{font-size:18px;margin:0}
    .main{padding:18px;overflow:auto}
    .side{padding:18px;border-left:1px solid #f0f0f0;background:linear-gradient(180deg,#fbfdff,#ffffff)}
    .card{background:#fff;padding:12px;border-radius:10px;margin-bottom:12px;border:1px solid #f0f4f8}
    label{display:block;font-size:13px;margin-bottom:6px;color:#444}
    input,select,textarea{width:100%;padding:8px;border-radius:8px;border:1px solid #ddd;font-size:14px}
    .row{display:flex;gap:8px}
    .row > *{flex:1}
    button{background:var(--accent);color:#fff;border:0;padding:8px 10px;border-radius:8px;cursor:pointer}
    button.ghost{background:transparent;color:var(--accent);border:1px solid var(--accent)}
    table{width:100%;border-collapse:collapse;margin-top:10px}
    th,td{padding:8px;text-align:left;border-bottom:1px dashed #eee;font-size:13px}
    .muted{color:#666;font-size:13px}
    .total{font-weight:700;font-size:16px}
    .cat-pill{display:inline-block;padding:4px 8px;border-radius:999px;font-size:12px;border:1px solid #eee;background:#fafafa;margin-right:6px}
    .sm{font-size:12px;padding:6px 8px;border-radius:6px}
    .danger{background:#ffe9e9;color:#b00000;border:1px solid #ffd5d5}
    footer{padding:8px 16px;border-top:1px solid #f0f0f0;font-size:13px;color:#666}
    .flex-between{display:flex;justify-content:space-between;gap:8px;align-items:center}
    .cp{word-break:break-word}
  </style>
</head>
<body>
  <div class="app" role="application" aria-label="Personal Finance Tracker">
    <header>
      <h1>Personal Finance Tracker <span class="muted">— Age Calculator included</span></h1>
      <div class="muted">Class demo ready</div>
    </header>

    <main class="main">
      <section class="card">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div>
            <div class="muted">Overall Balance</div>
            <div id="overallTotal" class="total">₹0</div>
            <div id="monthTotal" class="muted">This month: ₹0</div>
          </div>
          <div style="text-align:right">
            <button id="exportBtn" class="sm ghost">Export JSON</button>
            <button id="importBtn" class="sm" style="margin-left:6px">Import</button>
            <input id="fileImport" type="file" accept="application/json" style="display:none">
          </div>
        </div>
      </section>

      <section class="card" aria-labelledby="add-expense">
        <h3 id="add-expense">Add Expense</h3>
        <div style="margin-top:8px">
          <label>Amount (₹)</label>
          <input id="amount" type="number" min="0" step="0.01" placeholder="Enter amount" />

          <label style="margin-top:8px">Category</label>
          <select id="category">
            <option>Food</option>
            <option>Transport</option>
            <option>Shopping</option>
            <option>Bills</option>
            <option>Entertainment</option>
            <option>Other</option>
          </select>

          <label style="margin-top:8px">Date</label>
          <input id="date" type="date" />

          <label style="margin-top:8px">Note (optional)</label>
          <input id="note" type="text" placeholder="Lunch, taxi, electricity..." />

          <div style="margin-top:10px;display:flex;gap:8px">
            <button id="addBtn">Add Expense</button>
            <button id="clearAll" class="ghost">Clear All</button>
          </div>
        </div>
      </section>

      <section class="card">
        <h3>Expenses</h3>
        <table id="expenseTable" aria-live="polite">
          <thead>
            <tr><th>Date</th><th>Category</th><th>Note</th><th>Amount</th><th>Action</th></tr>
          </thead>
          <tbody id="expenseBody"></tbody>
        </table>
      </section>

      <section class="card">
        <h3>Category Summary</h3>
        <div id="categorySummary" class="muted">No data yet</div>
      </section>
    </main>

    <aside class="side">
      <section class="card">
        <h3>Age Calculator</h3>
        <label>Date of Birth</label>
        <input id="dob" type="date" />
        <div style="margin-top:8px" class="row">
          <button id="calcAge">Calculate Age</button>
          <button id="clearAge" class="ghost">Clear</button>
        </div>
        <div style="margin-top:12px" id="ageResult" class="muted">Enter DOB to see age</div>
      </section>

      <section class="card">
        <h3>Quick Actions</h3>
        <div class="flex-between">
          <button id="todayBtn" class="sm ghost">Set Date → Today</button>
          <button id="last7" class="sm ghost">Last 7 days</button>
        </div>
        <div style="margin-top:8px" id="notes" class="muted cp">Save or export your data before wiping localStorage.</div>
      </section>

      <section class="card">
        <h3>Instructions</h3>
        <ol style="padding-left:16px;margin:0" class="muted">
          <li>Save file as <code>index.html</code> and open in browser.</li>
          <li>Use Export to backup. Import to restore.</li>
          <li>Works offline. Uses browser storage.</li>
        </ol>
      </section>
    </aside>

    <footer>Made for college demo • Data stored locally • Simple, no server</footer>
  </div>

<script>
/* Personal Finance Tracker + Age Calculator
   Minimal, single-file app. Uses localStorage key "pft_data_v1".
*/

// ---------- Data layer ----------
const STORAGE_KEY = 'pft_data_v1';
let state = { expenses: [] };

function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) state = JSON.parse(raw);
  } catch(e) { console.error('Load error', e) }
}

function save() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
}

// ---------- Helpers ----------
function formatCurrency(v){ return '₹' + Number(v).toLocaleString('en-IN', {maximumFractionDigits:2}) }
function todayISO(){ return new Date().toISOString().slice(0,10) }

// Age calculation returning years, months, days
function calcAgeFromDOB(dobISO) {
  if (!dobISO) return null;
  const dob = new Date(dobISO + 'T00:00:00');
  const now = new Date();

  let years = now.getFullYear() - dob.getFullYear();
  let months = now.getMonth() - dob.getMonth();
  let days = now.getDate() - dob.getDate();

  if (days < 0) {
    // borrow days from previous month
    const prevMonth = new Date(now.getFullYear(), now.getMonth(), 0); // last day of previous month
    days += prevMonth.getDate();
    months -= 1;
  }
  if (months < 0) {
    months += 12;
    years -= 1;
  }
  if (years < 0) return null;
  return { years, months, days };
}

// ---------- Rendering ----------
function render() {
  const tbody = document.getElementById('expenseBody');
  tbody.innerHTML = '';
  state.expenses.sort((a,b)=> new Date(b.date) - new Date(a.date));
  state.expenses.forEach((e, idx)=>{
    const tr = document.createElement('tr');
    tr.innerHTML = `<td>${e.date}</td>
      <td><span class="cat-pill">${escapeHtml(e.category)}</span></td>
      <td>${escapeHtml(e.note || '')}</td>
      <td>${formatCurrency(e.amount)}</td>
      <td><button data-idx="${idx}" class="sm danger">Delete</button></td>`;
    tbody.appendChild(tr);
  });

  // Totals
  const total = state.expenses.reduce((s,x)=> s + Number(x.amount), 0);
  document.getElementById('overallTotal').textContent = formatCurrency(total);

  // Month total
  const thisMonth = state.expenses.filter(x=> x.date && x.date.startsWith(todayISO().slice(0,7))).reduce((s,x)=> s + Number(x.amount),0);
  document.getElementById('monthTotal').textContent = 'This month: ' + formatCurrency(thisMonth);

  // Category summary
  const byCat = {};
  state.expenses.forEach(x=> {
    byCat[x.category] = (byCat[x.category] || 0) + Number(x.amount);
  });
  const catDiv = document.getElementById('categorySummary');
  if (Object.keys(byCat).length === 0) {
    catDiv.textContent = 'No data yet';
  } else {
    catDiv.innerHTML = '';
    Object.entries(byCat).forEach(([cat,amt])=>{
      const el = document.createElement('div');
      el.innerHTML = `<span class="cat-pill">${escapeHtml(cat)}</span> ${formatCurrency(amt)}`;
      catDiv.appendChild(el);
    });
  }

  // attach delete handlers
  document.querySelectorAll('button[data-idx]').forEach(btn=>{
    btn.addEventListener('click', (ev)=>{
      const i = Number(ev.currentTarget.dataset.idx);
      if (confirm('Delete this entry?')) {
        state.expenses.splice(i,1);
        save();
        render();
      }
    });
  });
}

// small helper to avoid XSS from user input
function escapeHtml(s=''){
  return String(s).replace(/[&<>"']/g, (m)=> ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
}

// ---------- Actions ----------
document.getElementById('addBtn').addEventListener('click', ()=>{
  const amt = Number(document.getElementById('amount').value || 0);
  const cat = document.getElementById('category').value;
  const date = document.getElementById('date').value || todayISO();
  const note = document.getElementById('note').value || '';
  if (!amt || amt <= 0) { alert('Enter a valid amount'); return; }
  state.expenses.push({ amount: Number(amt.toFixed(2)), category:cat, date, note });
  save();
  render();
  // clear minimal fields
  document.getElementById('amount').value = '';
  document.getElementById('note').value = '';
});

document.getElementById('clearAll').addEventListener('click', ()=>{
  if (!confirm('Clear all expenses? This cannot be undone unless you have an export.')) return;
  state.expenses = [];
  save();
  render();
});

document.getElementById('todayBtn').addEventListener('click', ()=>{
  document.getElementById('date').value = todayISO();
});

document.getElementById('last7').addEventListener('click', ()=>{
  const d = new Date();
  d.setDate(d.getDate()-7);
  const iso = d.toISOString().slice(0,10);
  // filter list to last 7 days view by temporarily showing an alert with count
  const cnt = state.expenses.filter(x=> x.date >= iso).length;
  alert(cnt + ' entries in last 7 days. Use the table to review them.');
});

// Age calculator
document.getElementById('calcAge').addEventListener('click', ()=>{
  const dob = document.getElementById('dob').value;
  const res = calcAgeFromDOB(dob);
  const el = document.getElementById('ageResult');
  if (!res) { el.textContent = 'Invalid DOB or DOB is in the future.'; return; }
  el.innerHTML = `<strong>${res.years} years, ${res.months} months, ${res.days} days</strong>`;
});
document.getElementById('clearAge').addEventListener('click', ()=>{
  document.getElementById('dob').value = '';
  document.getElementById('ageResult').textContent = 'Enter DOB to see age';
});

// Export / Import
document.getElementById('exportBtn').addEventListener('click', ()=>{
  const dataStr = JSON.stringify(state, null, 2);
  const blob = new Blob([dataStr], {type:'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'pft_backup.json'; a.click();
  URL.revokeObjectURL(url);
});

document.getElementById('importBtn').addEventListener('click', ()=>{
  document.getElementById('fileImport').click();
});
document.getElementById('fileImport').addEventListener('change', (ev)=>{
  const f = ev.target.files[0];
  if (!f) return;
  const reader = new FileReader();
  reader.onload = (e)=>{
    try {
      const parsed = JSON.parse(e.target.result);
      if (parsed && Array.isArray(parsed.expenses)) {
        if (confirm('Import will overwrite current data. Continue?')) {
          state = parsed;
          save();
          render();
          alert('Import successful');
        }
      } else alert('Invalid file format');
    } catch(err){ alert('Failed to parse file') }
  };
  reader.readAsText(f);
});

// init
load();
render();

// small UX: prefill date field with today
document.getElementById('date').value = todayISO();
</script>
</body>
</html>
