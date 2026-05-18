# Skill 04 — Visualizacao HTML Premium no Power BI (DAX Measure)

## O que este skill produz

Dashboard HTML completo rodando dentro de um visual "HTML Content" do Power BI.
O resultado esperado é um painel escuro com:
- Header com relógio em tempo real, inputs de data e toggle dark/light
- 5 KPI cards com tendência e número de referência (KPI-01 … KPI-05)
- Gráfico de linha (receita/período) com tooltip enriquecido
- Donut chart (share por canal) com legenda lateral customizada
- Bar chart (leads por canal)
- Tabela de performance por canal com badges TOP / OK / LOW
- Rodapé de IA (OpenAI) para gerar insights
- Background animado (partículas + linhas) e scanline
- Entrada de dados via JSON embutido — zero roundtrips ao Power BI

---

## ❶ REGRA ABSOLUTA — ASPAS SIMPLES

**HTML deve usar APENAS aspas simples em CSS, JS e atributos HTML.**
O DAX usa aspas duplas como delimitador de string; qualquer aspas dupla no
template quebra a medida inteira sem mensagem de erro clara.

```
ERRADO:  style="color: #fff"
CORRETO: style='color: #fff'

ERRADO:  { "key": "value" }          ← nunca escrever JSON literal no HTML
CORRETO: usar UNICHAR(34) no DAX para gerar aspas do JSON (ver Passo 2)
```

---

## ❷ Arquitetura — fluxo de dados

```
Modelo Power BI
  └─ Medida DAX "Visual Dashboard"
       ├─ Passo 1: CROSSJOIN data × canal → ADDCOLUMNS com medidas
       ├─ Passo 2: CONCATENATEX → JSON compacto com UNICHAR(34)
       └─ Passo 3: RETURN string HTML completa com JSON embutido em <div id='raw'>

HTML renderizado pelo visual
  └─ JS lê <div id='raw'>, parseia JSON
       ├─ Filtro De/Até → array em memória
       ├─ Recalcula KPIs, charts e tabela via Chart.js
       └─ Zero chamadas adicionais ao Power BI
```

---

## ❸ Estrutura da Medida DAX

### Passo 1 — Gerar base por data × canal

```dax
VAR _base =
    ADDCOLUMNS(
        CROSSJOIN(
            VALUES(dCalendario[Data]),
            VALUES(campanhas[Canal])
        ),
        "r",  [Total Receita],
        "c",  [Total Custo],
        "l",  [Total Leads],
        "s",  [Total Vendas],
        "cl", [Total Cliques],
        "i",  [Total Impressoes]
    )
```

### Passo 2 — Serializar JSON compacto (UNICHAR obrigatório)

```dax
VAR _json =
    '{"records":[' &
    CONCATENATEX(
        FILTER(_base, [r] > 0),
        '{' &
        UNICHAR(34) & 'd'  & UNICHAR(34) & ':' &
            UNICHAR(34) & FORMAT(dCalendario[Data],'YYYY-MM-DD') & UNICHAR(34) & ',' &
        UNICHAR(34) & 'c'  & UNICHAR(34) & ':' &
            UNICHAR(34) & campanhas[Canal] & UNICHAR(34) & ',' &
        UNICHAR(34) & 'r'  & UNICHAR(34) & ':' & FORMAT([r],'0')  & ',' &
        UNICHAR(34) & 'co' & UNICHAR(34) & ':' & FORMAT([c],'0')  & ',' &
        UNICHAR(34) & 'l'  & UNICHAR(34) & ':' & FORMAT([l],'0')  & ',' &
        UNICHAR(34) & 's'  & UNICHAR(34) & ':' & FORMAT([s],'0')  & ',' &
        UNICHAR(34) & 'cl' & UNICHAR(34) & ':' & FORMAT([cl],'0') & ',' &
        UNICHAR(34) & 'i'  & UNICHAR(34) & ':' & FORMAT([i],'0')  &
        '}',
        ','
    ) & ']}'
```

**Chaves usadas no JS:**
| Chave | Significado  |
|-------|-------------|
| `d`   | Data YYYY-MM-DD |
| `c`   | Canal (string) |
| `r`   | Receita |
| `co`  | Custo |
| `l`   | Leads |
| `s`   | Vendas |
| `cl`  | Cliques |
| `i`   | Impressoes |

### Passo 3 — Injetar no HTML e retornar

```dax
VAR _html = '...template completo (ver seção ❺)...'
RETURN _html & '<div id=''raw'' style=''display:none;''>' & _json & '</div>
<script>update();</script></body></html>'
```

> **Dica:** Construa o HTML sem a tag `</body></html>` e concatene ao final
> junto com a div #raw e o script de inicialização.

---

## ❹ Design System — CSS Variables e Fontes

### Imports obrigatórios (dentro de `<head>`)

```html
<script src='https://cdn.jsdelivr.net/npm/chart.js'></script>
<link href='https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Exo+2:wght@300;400;600;700;900&display=swap' rel='stylesheet'>
```

- **Exo 2** — corpo, labels, valores
- **Share Tech Mono** — títulos de seção, badges, relógio, valores de KPI

### Tokens de cores — Dark + Light

```css
:root {
  --bg:#04040f; --bg2:#080818; --card:#0b0b1e; --card2:#0f0f25;
  --border:#1a1a3e; --accent:#6d28d9; --accent2:#4f46e5;
  --glow:rgba(109,40,217,0.4); --glow2:rgba(79,70,229,0.3);
  --text:#e2e8f0; --muted:#64748b;
  --success:#10b981; --warn:#f59e0b; --danger:#ef4444;
  --scan:rgba(109,40,217,0.06);
  --tt-bg:#0d0d28; --tt-border:#4f46e5;
}
[data-theme='light'] {
  --bg:#f0f4ff; --bg2:#e8eeff; --card:#ffffff; --card2:#f5f7ff;
  --border:#c7d2fe; --accent:#6d28d9; --accent2:#4f46e5;
  --glow:rgba(109,40,217,0.2);
  --text:#1e1b4b; --muted:#6366f1;
  --success:#059669; --warn:#d97706; --danger:#dc2626;
  --scan:rgba(109,40,217,0.03);
  --tt-bg:#f5f3ff; --tt-border:#6d28d9;
}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'Exo 2',sans-serif;background:var(--bg);color:var(--text);
     min-height:100vh;overflow-x:hidden;position:relative;}
```

### Paleta de canais (JS — mapeamento por nome)

```javascript
var CANAL_COLORS = {
  'Google Ads':     '#7c3aed',
  'Meta Ads':       '#3b82f6',
  'Instagram':      '#ec4899',
  'Facebook':       '#f59e0b',
  'TikTok':         '#10b981',
  'YouTube':        '#ef4444',
  'Email':          '#06b6d4',
  'Google Display': '#8b5cf6'
};
var FALLBACK_COLORS = [
  '#7c3aed','#3b82f6','#ec4899','#f59e0b',
  '#10b981','#ef4444','#06b6d4','#8b5cf6','#f97316','#14b8a6'
];
function gc(name, idx) {
  return CANAL_COLORS[name] || FALLBACK_COLORS[idx % FALLBACK_COLORS.length];
}
```

---

## ❺ Componentes HTML — Templates prontos

### 5.1 Background animado (canvas de partículas)

Colocar **antes** do `<div class='content'>`, logo após `<body>`.

```html
<canvas id='bg-canvas'></canvas>
<div class='scanline'></div>
```

```css
#bg-canvas{position:fixed;top:0;left:0;width:100%;height:100%;
           z-index:0;pointer-events:none;opacity:0.55;}
[data-theme='light'] #bg-canvas{opacity:0.18;}
.scanline{position:fixed;top:0;left:0;width:100%;height:3px;
          background:linear-gradient(90deg,transparent,var(--accent),transparent);
          animation:scan 6s linear infinite;z-index:1;pointer-events:none;}
@keyframes scan{0%{top:-3px;}100%{top:100vh;}}
```

```javascript
(function(){
  var canvas=document.getElementById('bg-canvas');
  var ctx=canvas.getContext('2d');
  var W,H,nodes=[];
  function resize(){W=canvas.width=window.innerWidth;H=canvas.height=window.innerHeight;}
  resize(); window.addEventListener('resize',resize);
  for(var i=0;i<55;i++){
    nodes.push({x:Math.random()*W,y:Math.random()*H,
                vx:(Math.random()-.5)*.35,vy:(Math.random()-.5)*.35,
                r:Math.random()*1.8+.6});
  }
  function draw(){
    ctx.clearRect(0,0,W,H);
    var dk=document.documentElement.getAttribute('data-theme')!=='light';
    var lc=dk?'rgba(109,40,217,':'rgba(99,102,241,';
    var dc=dk?'rgba(139,92,246,':'rgba(99,102,241,';
    nodes.forEach(function(n){
      n.x+=n.vx; n.y+=n.vy;
      if(n.x<0||n.x>W)n.vx*=-1; if(n.y<0||n.y>H)n.vy*=-1;
    });
    for(var i=0;i<nodes.length;i++){
      for(var j=i+1;j<nodes.length;j++){
        var dx=nodes[i].x-nodes[j].x, dy=nodes[i].y-nodes[j].y;
        var d=Math.sqrt(dx*dx+dy*dy);
        if(d<140){
          ctx.beginPath(); ctx.moveTo(nodes[i].x,nodes[i].y);
          ctx.lineTo(nodes[j].x,nodes[j].y);
          ctx.strokeStyle=lc+(1-d/140)*0.45+')';
          ctx.lineWidth=.7; ctx.stroke();
        }
      }
    }
    nodes.forEach(function(n){
      ctx.beginPath(); ctx.arc(n.x,n.y,n.r,0,Math.PI*2);
      ctx.fillStyle=dc+'0.8)'; ctx.fill();
    });
    requestAnimationFrame(draw);
  }
  draw();
})();
```

### 5.2 Header

```html
<div class='header'>
  <div class='logo-area'>
    <div class='logo-icon'>
      <svg viewBox='0 0 24 24'><path d='M3 18h4v-6H3v6zm0-8h4V4H3v6zm6 8h4v-4H9v4zm0-8h4V4H9v6zm6 8h4V4h-4v14z'/></svg>
    </div>
    <div>
      <div class='title'>MARKETING <span>ANALYTICS</span><span class='status-dot'></span></div>
      <div style='font-family:Share Tech Mono,monospace;font-size:0.6rem;color:var(--muted);
                  letter-spacing:2px;margin-top:2px;' id='sys-clock'>SYSTEM ONLINE</div>
    </div>
  </div>
  <div class='header-right'>
    <input type='password' id='apiKey' placeholder='OpenAI Key'>
    <input type='date' id='start' value='2024-01-01'>
    <input type='date' id='end'   value='2024-12-31'>
    <button class='theme-btn' onclick='toggleTheme()' id='theme-btn'>[ LIGHT ]</button>
  </div>
</div>
```

```css
.header{display:flex;justify-content:space-between;align-items:center;
        margin-bottom:20px;padding-bottom:14px;border-bottom:1px solid var(--border);}
.logo-area{display:flex;align-items:center;gap:14px;}
.logo-icon{width:38px;height:38px;border:2px solid var(--accent);border-radius:10px;
           display:flex;align-items:center;justify-content:center;
           animation:pulse-border 2s ease-in-out infinite;}
@keyframes pulse-border{0%,100%{box-shadow:0 0 0 0 var(--glow);}50%{box-shadow:0 0 0 6px transparent;}}
.logo-icon svg{width:20px;height:20px;fill:var(--accent);}
.title{font-family:'Share Tech Mono',monospace;font-size:1.3rem;letter-spacing:3px;
       text-transform:uppercase;}
.title span{color:var(--accent);}
.status-dot{width:8px;height:8px;background:var(--success);border-radius:50%;
            animation:blink 1.4s ease-in-out infinite;display:inline-block;margin-left:8px;}
@keyframes blink{0%,100%{opacity:1;}50%{opacity:0.2;}}
.header-right{display:flex;align-items:center;gap:10px;flex-wrap:wrap;}
input[type=password],input[type=date]{
  background:var(--card2);border:1px solid var(--border);color:var(--text);
  padding:7px 12px;border-radius:8px;font-size:0.78rem;font-family:'Exo 2',sans-serif;}
input:focus{outline:none;border-color:var(--accent);}
.theme-btn{background:var(--card2);border:1px solid var(--border);color:var(--text);
           padding:7px 14px;border-radius:8px;font-size:0.78rem;
           font-family:'Share Tech Mono',monospace;cursor:pointer;letter-spacing:1px;}
.theme-btn:hover{border-color:var(--accent);color:var(--accent);}
```

```javascript
// Relógio UTC em tempo real
setInterval(function(){
  var now=new Date();
  document.getElementById('sys-clock').innerText=
    'SYS '+now.toISOString().replace('T',' ').substr(0,19)+' UTC';
},1000);

function toggleTheme(){
  var html=document.documentElement;
  var isDark=html.getAttribute('data-theme')==='dark';
  html.setAttribute('data-theme',isDark?'light':'dark');
  document.getElementById('theme-btn').innerText=isDark?'[ DARK ]':'[ LIGHT ]';
  setTimeout(function(){update();},50); // rerender charts com novas cores
}
```

### 5.3 KPI Cards

```html
<div class='kpi-grid'>
  <div class='kpi-card'><div class='kpi-corner'>KPI-01</div>
    <div class='kpi-label'>Receita</div>
    <div id='v1' class='kpi-value'>—</div>
    <div class='kpi-trend' style='color:var(--success)'>▲ 12.5%</div></div>
  <!-- repetir para KPI-02 … KPI-05 -->
</div>
```

```css
.kpi-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:12px;margin-bottom:16px;}
.kpi-card{background:var(--card);padding:16px 18px;border-radius:14px;
          border:1px solid var(--border);position:relative;overflow:hidden;
          transition:border-color .25s,transform .2s;}
.kpi-card:hover{border-color:var(--accent);transform:translateY(-2px);}
/* barra superior que aparece no hover */
.kpi-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;
                  background:linear-gradient(90deg,transparent,var(--accent),transparent);
                  opacity:0;transition:opacity .3s;}
.kpi-card:hover::before{opacity:1;}
.kpi-corner{position:absolute;top:8px;right:10px;font-family:'Share Tech Mono',monospace;
            font-size:0.6rem;color:var(--muted);letter-spacing:1px;}
.kpi-label{color:var(--muted);font-size:0.7rem;font-weight:600;
           text-transform:uppercase;letter-spacing:2px;}
.kpi-value{font-size:1.45rem;font-weight:700;margin:6px 0 4px;}
.kpi-trend{font-size:0.72rem;font-weight:600;}
```

### 5.4 Layout de gráficos

```html
<!-- Linha principal: linha + donut -->
<div class='charts-row'>
  <div class='chart-box'>
    <div class='chart-header'>
      <div class='chart-title'>▸ RECEITA / PERÍODO</div>
      <div class='chart-sub'>Evolução diária da receita no período selecionado.</div>
    </div>
    <div class='chart-line-wrap'><canvas id='c1'></canvas></div>
  </div>
  <div class='chart-box'>
    <div class='chart-header'>
      <div class='chart-title'>▸ SHARE POR CANAL</div>
      <div class='chart-sub'>Distribuição percentual da receita entre os canais.</div>
    </div>
    <div class='donut-panel'>
      <div class='donut-wrap'>
        <canvas id='c2' width='175' height='175'></canvas>
        <div class='donut-center'>
          <div class='donut-center-label'>TOTAL</div>
          <div class='donut-center-val' id='donut-total'>—</div>
        </div>
      </div>
      <div class='donut-legend' id='donut-legend'></div>
    </div>
  </div>
</div>

<!-- Linha inferior: bar + tabela -->
<div class='bottom-row'>
  <div class='chart-box'>
    <div class='chart-header'>
      <div class='chart-title'>▸ LEADS POR CANAL</div>
      <div class='chart-sub'>Volume de leads capturados por canal.</div>
    </div>
    <div class='chart-bar-wrap'><canvas id='c3'></canvas></div>
  </div>
  <div class='chart-box'>
    <div class='chart-header'>
      <div class='chart-title'>▸ PERFORMANCE POR CANAL</div>
      <div class='chart-sub'>Ranking por receita. TOP ≥ 4x · OK ≥ 2x · LOW &lt; 2x.</div>
    </div>
    <div class='table-wrap'>
      <table id='canal-table'>
        <thead><tr><th>Canal</th><th>Receita</th><th>ROAS</th><th>Leads</th><th>Status</th></tr></thead>
        <tbody id='canal-tbody'></tbody>
      </table>
    </div>
  </div>
</div>
```

```css
.charts-row{display:grid;grid-template-columns:1fr 380px;gap:14px;margin-bottom:14px;}
.bottom-row{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;}
.chart-box{background:var(--card);padding:18px;border-radius:16px;
           border:1px solid var(--border);position:relative;overflow:hidden;}
.chart-box::after{content:'';position:absolute;inset:0;
                  background:var(--scan);pointer-events:none;}
.chart-header{margin-bottom:12px;}
.chart-title{font-family:'Share Tech Mono',monospace;font-size:0.72rem;
             color:var(--muted);letter-spacing:2px;text-transform:uppercase;}
.chart-sub{font-size:0.68rem;color:var(--muted);opacity:0.65;margin-top:4px;line-height:1.45;}
.chart-line-wrap{height:280px;}
.chart-bar-wrap{height:190px;}

/* Donut */
.donut-panel{display:grid;grid-template-columns:180px 1fr;gap:16px;align-items:center;}
.donut-wrap{position:relative;display:flex;align-items:center;justify-content:center;}
.donut-center{position:absolute;text-align:center;pointer-events:none;}
.donut-center-label{font-size:0.62rem;font-family:'Share Tech Mono',monospace;
                    color:var(--muted);letter-spacing:1px;text-transform:uppercase;}
.donut-center-val{font-size:1.05rem;font-weight:700;}
.donut-legend{display:flex;flex-direction:column;gap:6px;overflow-y:auto;max-height:240px;}
.dl-item{display:flex;align-items:center;justify-content:space-between;
         padding:7px 10px;border-radius:8px;background:var(--card2);
         border:1px solid var(--border);transition:border-color .2s;}
.dl-item:hover{border-color:var(--accent);}
.dl-left{display:flex;align-items:center;gap:8px;font-size:0.75rem;}
.dl-dot{width:9px;height:9px;border-radius:50%;flex-shrink:0;}
.dl-pct{font-weight:700;font-size:0.82rem;}
.dl-val{font-size:0.65rem;color:var(--muted);font-family:'Share Tech Mono',monospace;}

/* Tabela */
.table-wrap{overflow:auto;max-height:225px;}
table{width:100%;border-collapse:collapse;font-size:0.75rem;}
thead th{font-family:'Share Tech Mono',monospace;font-size:0.65rem;color:var(--muted);
         text-transform:uppercase;letter-spacing:1px;padding:6px 10px;
         border-bottom:1px solid var(--border);text-align:left;
         position:sticky;top:0;background:var(--card);}
tbody tr{transition:background .15s;}
tbody tr:hover{background:var(--card2);}
tbody td{padding:7px 10px;border-bottom:1px solid var(--border);}
.badge{display:inline-block;padding:2px 8px;border-radius:20px;font-size:0.65rem;font-weight:700;}
.badge-good{background:rgba(16,185,129,0.15);color:#10b981;}
.badge-warn{background:rgba(245,158,11,0.15);color:#f59e0b;}
.badge-bad{background:rgba(239,68,68,0.15);color:#ef4444;}
```

### 5.5 Rodapé de IA

```html
<div class='ai-footer'>
  <div id='ai-text'><b>[ IA INSIGHT ]</b> Insira sua chave OpenAI e filtre o período.</div>
  <button class='btn-ai' onclick='askIA()'>GERAR ANÁLISE</button>
</div>
```

```css
.ai-footer{background:var(--card);padding:16px 20px;border-radius:16px;
           border:1px solid var(--accent);display:flex;justify-content:space-between;
           align-items:center;gap:16px;position:relative;overflow:hidden;}
.ai-footer::before{content:'';position:absolute;inset:0;
                   background:linear-gradient(135deg,rgba(109,40,217,0.05),transparent);
                   pointer-events:none;}
#ai-text{font-size:0.85rem;color:var(--muted);flex-grow:1;line-height:1.6;}
#ai-text b{color:var(--accent);}
.btn-ai{background:linear-gradient(135deg,var(--accent),var(--accent2));
        color:white;border:none;padding:10px 22px;border-radius:10px;font-weight:700;
        cursor:pointer;font-family:'Share Tech Mono',monospace;font-size:0.78rem;
        letter-spacing:1px;transition:all .2s;white-space:nowrap;}
.btn-ai:hover{transform:translateY(-1px);box-shadow:0 4px 20px var(--glow);}
```

```javascript
async function askIA(){
  var key=document.getElementById('apiKey').value;
  if(!key)return alert('Insira a API Key da OpenAI.');
  document.getElementById('ai-text').innerHTML='<b>[ IA ]</b> Processando dados...';
  try{
    var res=await fetch('https://api.openai.com/v1/chat/completions',{
      method:'POST',
      headers:{'Content-Type':'application/json','Authorization':'Bearer '+key},
      body:JSON.stringify({
        model:'gpt-4o-mini',
        messages:[{role:'user',content:
          'Analise estes dados de marketing digital PT-BR:\n'+
          'Receita R$'+window.lastStats.r+
          ', Investimento R$'+window.lastStats.co+
          ', ROAS '+(window.lastStats.r/(window.lastStats.co||1)).toFixed(2)+'x'+
          ', Leads '+window.lastStats.l+
          ', Vendas '+window.lastStats.s+
          '. Forneça exatamente 3 insights objetivos e acionáveis numerados.'}],
        max_tokens:400
      })
    });
    var json=await res.json();
    document.getElementById('ai-text').innerHTML=
      '<b>[ IA INSIGHT ]</b> '+json.choices[0].message.content.replace(/\n/g,'<br>');
  }catch(e){
    document.getElementById('ai-text').innerHTML='<b>[ ERRO ]</b> Falha ao conectar na IA.';
  }
}
```

### 5.6 Tooltip customizado (substitui o tooltip padrão do Chart.js)

```html
<div id='chart-tooltip'>
  <div class='tt-title' id='tt-title'></div>
  <div id='tt-body'></div>
</div>
```

```css
#chart-tooltip{display:none;position:fixed;pointer-events:none;
               background:var(--tt-bg);border:1px solid var(--tt-border);
               border-radius:12px;padding:12px 16px;font-size:0.78rem;
               color:var(--muted);z-index:9999;box-shadow:0 8px 32px var(--glow);
               min-width:190px;line-height:2;backdrop-filter:blur(8px);}
.tt-title{font-family:'Share Tech Mono',monospace;color:var(--text);
          margin-bottom:6px;font-size:0.8rem;border-bottom:1px solid var(--border);
          padding-bottom:5px;letter-spacing:1px;}
.tt-row{display:flex;justify-content:space-between;gap:18px;}
.tt-lbl{color:var(--muted);}
.tt-val{color:var(--text);font-weight:600;font-family:'Share Tech Mono',monospace;}
.tt-hi{color:var(--accent);font-weight:700;}
```

```javascript
var ttEl=document.getElementById('chart-tooltip');

function showTT(e,title,rows){
  document.getElementById('tt-title').innerHTML=title;
  document.getElementById('tt-body').innerHTML=rows.map(function(r){
    return '<div class=\'tt-row\'><span class=\'tt-lbl\'>'+r[0]+'</span>'+
           '<span class=\'tt-val '+(r[2]||'')+'\'>'+r[1]+'</span></div>';
  }).join('');
  ttEl.style.display='block';
  moveTT(e);
}
function moveTT(e){
  var x=e.clientX+14, y=e.clientY-8;
  if(x+ttEl.offsetWidth>window.innerWidth) x=e.clientX-ttEl.offsetWidth-14;
  ttEl.style.left=x+'px'; ttEl.style.top=y+'px';
}
function hideTT(){ttEl.style.display='none';}
document.addEventListener('mousemove',function(e){
  window._me=e;
  if(ttEl.style.display!='none') moveTT(e);
});

// Plugin para gráfico de linha
function extLineTT(globalFiltered){
  return {enabled:false,external:function(ctx){
    var tp=ctx.tooltip;
    if(tp.opacity===0){hideTT();return;}
    var dp=tp.dataPoints[0], label=dp.label, value=dp.raw;
    var dr=globalFiltered.filter(function(r){return r.d===label;});
    var leads=dr.reduce(function(s,x){return s+x.l;},0);
    var vendas=dr.reduce(function(s,x){return s+x.s;},0);
    var custo=dr.reduce(function(s,x){return s+x.co;},0);
    var roas=custo>0?(value/custo).toFixed(2):'—';
    showTT(window._me,'&#9656; '+label,[
      ['Receita','R$ '+value.toLocaleString('pt-BR'),'tt-hi'],
      ['Custo','R$ '+custo.toLocaleString('pt-BR'),''],
      ['ROAS',roas+'x',''],
      ['Leads',leads.toLocaleString('pt-BR'),''],
      ['Vendas',vendas.toLocaleString('pt-BR'),'']
    ]);
  }};
}

// Plugin para donut
function extDonutTT(globalFiltered){
  return {enabled:false,external:function(ctx){
    var tp=ctx.tooltip;
    if(tp.opacity===0){hideTT();return;}
    var dp=tp.dataPoints[0], label=dp.label, value=dp.raw;
    var total=globalFiltered.reduce(function(s,x){return s+x.r;},0);
    var pct=total>0?((value/total)*100).toFixed(1):'0';
    var cr=globalFiltered.filter(function(r){return r.c===label;});
    var cl=cr.reduce(function(s,x){return s+x.l;},0);
    showTT(window._me,'&#9656; '+label,[
      ['Share',pct+'%','tt-hi'],
      ['Receita','R$ '+value.toLocaleString('pt-BR'),''],
      ['Leads',cl.toLocaleString('pt-BR'),'']
    ]);
  }};
}

// Plugin para bar
function extBarTT(globalFiltered){
  return {enabled:false,external:function(ctx){
    var tp=ctx.tooltip;
    if(tp.opacity===0){hideTT();return;}
    var dp=tp.dataPoints[0], label=dp.label, value=dp.raw;
    var cr=globalFiltered.filter(function(r){return r.c===label;});
    var rev=cr.reduce(function(s,x){return s+x.r;},0);
    var vend=cr.reduce(function(s,x){return s+x.s;},0);
    showTT(window._me,'&#9656; '+label,[
      ['Leads',value.toLocaleString('pt-BR'),'tt-hi'],
      ['Receita','R$ '+rev.toLocaleString('pt-BR'),''],
      ['Vendas',vend.toLocaleString('pt-BR'),'']
    ]);
  }};
}
```

### 5.7 Funções helpers do Chart.js (tema-aware)

```javascript
function isDark(){return document.documentElement.getAttribute('data-theme')==='dark';}
function gridColor(){return isDark()?'rgba(255,255,255,0.06)':'rgba(0,0,0,0.08)';}
function tickColor(){return isDark()?'#4a4a6a':'#6366f1';}
```

---

## ❻ JavaScript — Lógica de Render Completa

```javascript
var charts={}, globalFiltered=[];

function update(){
  try{
    var raw=document.getElementById('raw');
    if(!raw||!raw.innerText.trim()) return;
    var data=JSON.parse(raw.innerText);
    var s=document.getElementById('start').value;
    var e=document.getElementById('end').value;
    globalFiltered=data.records.filter(function(r){return r.d>=s&&r.d<=e;});

    // Agregados totais
    var T=globalFiltered.reduce(function(a,r){
      a.r+=+r.r; a.co+=+r.co; a.l+=+r.l; a.s+=+r.s; return a;
    },{r:0,co:0,l:0,s:0});
    window.lastStats=T;

    // KPI cards
    document.getElementById('v1').innerText='R$ '+T.r.toLocaleString('pt-BR');
    document.getElementById('v2').innerText='R$ '+T.co.toLocaleString('pt-BR');
    document.getElementById('v3').innerText=(T.co>0?(T.r/T.co):0).toFixed(2)+'x';
    document.getElementById('v4').innerText=T.l.toLocaleString('pt-BR');
    document.getElementById('v5').innerText='R$ '+(T.s>0?(T.co/T.s):0).toFixed(2);

    render(globalFiltered, T);
  }catch(err){console.error(err);}
}

function render(f, T){
  // ── Gráfico de linha ──────────────────────────────────────
  var labs=[...new Set(f.map(function(r){return r.d;}))].sort().slice(-30);
  var rD=labs.map(function(l){
    return f.filter(function(r){return r.d===l;}).reduce(function(s,x){return s+(+x.r);},0);
  });
  if(charts.l) charts.l.destroy();
  charts.l=new Chart(document.getElementById('c1'),{
    type:'line',
    data:{labels:labs,datasets:[{
      label:'Receita',data:rD,borderColor:'#7c3aed',tension:0.4,fill:true,
      backgroundColor:'rgba(124,58,237,0.08)',
      pointBackgroundColor:'#7c3aed',pointRadius:3,pointHoverRadius:6,borderWidth:2
    }]},
    options:{responsive:true,maintainAspectRatio:false,
      interaction:{mode:'index',intersect:false},
      plugins:{legend:{labels:{color:tickColor(),font:{family:'Exo 2'}}},
               tooltip:extLineTT(f)},
      scales:{
        x:{ticks:{color:tickColor(),font:{size:9},maxTicksLimit:10},grid:{color:gridColor()}},
        y:{ticks:{color:tickColor(),font:{size:9},
                  callback:function(v){return 'R$'+(v/1000).toFixed(0)+'k';}},
           grid:{color:gridColor()}}
      }}
  });
  document.getElementById('c1').addEventListener('mouseleave',hideTT);

  // ── Donut ─────────────────────────────────────────────────
  var chans=[...new Set(f.map(function(r){return r.c;}))];
  var cD=chans.map(function(c){
    return f.filter(function(r){return r.c===c;}).reduce(function(s,x){return s+(+x.r);},0);
  });
  var total=cD.reduce(function(a,b){return a+b;},0);
  var colors=chans.map(function(c,i){return gc(c,i);});

  document.getElementById('donut-total').innerText='R$'+(total/1000000).toFixed(1)+'M';

  if(charts.d) charts.d.destroy();
  charts.d=new Chart(document.getElementById('c2'),{
    type:'doughnut',
    data:{labels:chans,datasets:[{data:cD,backgroundColor:colors,
          borderColor:isDark()?'#0b0b1e':'#ffffff',borderWidth:3,hoverOffset:8}]},
    options:{responsive:false,cutout:'70%',
             plugins:{legend:{display:false},tooltip:extDonutTT(f)}}
  });
  document.getElementById('c2').addEventListener('mouseleave',hideTT);

  // Legenda do donut gerada em JS
  var sorted=chans.map(function(c,i){return{name:c,val:cD[i],color:colors[i]};})
                  .sort(function(a,b){return b.val-a.val;});
  document.getElementById('donut-legend').innerHTML=sorted.map(function(item){
    var pct=total>0?((item.val/total)*100).toFixed(1):'0.0';
    return '<div class=\'dl-item\'>' +
      '<div class=\'dl-left\'>' +
        '<div class=\'dl-dot\' style=\'background:'+item.color+'\'></div>'+item.name+
      '</div>' +
      '<div><div class=\'dl-pct\'>'+pct+'%</div>' +
      '<div class=\'dl-val\'>R$'+(item.val/1000).toFixed(0)+'k</div></div>' +
    '</div>';
  }).join('');

  // ── Bar chart ─────────────────────────────────────────────
  var lD=chans.map(function(c){
    return f.filter(function(r){return r.c===c;}).reduce(function(s,x){return s+(+x.l);},0);
  });
  if(charts.b) charts.b.destroy();
  charts.b=new Chart(document.getElementById('c3'),{
    type:'bar',
    data:{labels:chans,datasets:[{
      label:'Leads',data:lD,
      backgroundColor:chans.map(function(c,i){return gc(c,i)+'cc';}),
      borderRadius:6,borderSkipped:false
    }]},
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:extBarTT(f)},
      scales:{
        x:{ticks:{color:tickColor(),font:{size:9}},grid:{display:false}},
        y:{ticks:{color:tickColor(),font:{size:9}},grid:{color:gridColor()}}
      }}
  });
  document.getElementById('c3').addEventListener('mouseleave',hideTT);

  // ── Tabela de performance ─────────────────────────────────
  var tbody=document.getElementById('canal-tbody');
  tbody.innerHTML=sorted.map(function(item){
    var cr=f.filter(function(r){return r.c===item.name;});
    var leads=cr.reduce(function(s,x){return s+(+x.l);},0);
    var custo=cr.reduce(function(s,x){return s+(+x.co);},0);
    var roas=custo>0?(item.val/custo):0;
    var rv=roas.toFixed(1);
    var badge=roas>=4?'<span class=\'badge badge-good\'>TOP</span>':
              roas>=2?'<span class=\'badge badge-warn\'>OK</span>':
                      '<span class=\'badge badge-bad\'>LOW</span>';
    return '<tr><td><span style=\'display:inline-block;width:8px;height:8px;' +
           'border-radius:50%;background:'+item.color+';margin-right:6px\'></span>' +
           item.name+'</td>' +
           '<td style=\'font-family:Share Tech Mono,monospace\'>R$'+(item.val/1000).toFixed(0)+'k</td>' +
           '<td style=\'font-family:Share Tech Mono,monospace\'>'+rv+'x</td>' +
           '<td>'+leads.toLocaleString('pt-BR')+'</td>' +
           '<td>'+badge+'</td></tr>';
  }).join('');
}

document.getElementById('start').onchange=update;
document.getElementById('end').onchange=update;
```

---

## ❼ Animações de entrada

```css
@keyframes fadeUp{from{opacity:0;transform:translateY(16px);}to{opacity:1;transform:translateY(0);}}
.kpi-card{animation:fadeUp .5s ease both;}
.kpi-card:nth-child(1){animation-delay:.05s;}
.kpi-card:nth-child(2){animation-delay:.10s;}
.kpi-card:nth-child(3){animation-delay:.15s;}
.kpi-card:nth-child(4){animation-delay:.20s;}
.kpi-card:nth-child(5){animation-delay:.25s;}
.charts-row,.bottom-row,.ai-footer{animation:fadeUp .6s ease .3s both;}
```

---

## ❽ Estrutura DAX completa (esqueleto)

```dax
Visual Dashboard =
VAR _base = ADDCOLUMNS( CROSSJOIN(...), "r", [Receita], "co", [Custo], "l", [Leads], "s", [Vendas] )
VAR _json = '{"records":[' & CONCATENATEX( FILTER(_base,[r]>0), '{' & ... & '}', ',' ) & ']}'
VAR _html =
"<!DOCTYPE html>
<html lang='pt-br' data-theme='dark'>
<head>
<meta charset='UTF-8'>
<script src='https://cdn.jsdelivr.net/npm/chart.js'></script>
<link href='https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Exo+2:wght@300;400;600;700;900&display=swap' rel='stylesheet'>
<style>
  ... (CSS variables + componentes da seção ❹ e ❺)
</style>
</head>
<body>
<canvas id='bg-canvas'></canvas>
<div class='scanline'></div>
<div id='chart-tooltip'><div class='tt-title' id='tt-title'></div><div id='tt-body'></div></div>
<div class='content'>
  ... (header, kpi-grid, charts-row, bottom-row, ai-footer)
</div>
<div id='raw' style='display:none;'>" & _json & "</div>
<script>
  ... (background canvas + relógio + toggleTheme + helpers + update() + render() + askIA())
  update();
</script>
</body>
</html>"
RETURN _html
```

---

## ❾ Limites de tamanho e otimização

| Componente | Meta | Limite |
|---|---|---|
| JSON de dados | < 15 KB | < 20 KB |
| HTML + CSS + JS | < 10 KB | < 15 KB |
| **Total da medida DAX** | < 25 KB | **< 30 KB** |

**Se o JSON exceder o limite:**
1. `FILTER(_base, [r] > 0)` — já exclui zeros (obrigatório)
2. Agregar por semana: `FORMAT(dCalendario[Data], 'YYYY-WW')`
3. Agregar por mês: `FORMAT(dCalendario[Data], 'YYYY-MM')`
4. Reduzir chaves JSON: usar letras únicas (`r`, `c`, `l`, `s`)

---

## ❿ Checklist antes de salvar a medida

- [ ] Zero aspas duplas no template HTML
- [ ] `UNICHAR(34)` usado em todas as chaves e strings do JSON
- [ ] `FILTER(_base, [r] > 0)` presente
- [ ] `<div id='raw' style='display:none;'>` + `</div>` presentes
- [ ] `update()` chamado no final do `<script>`
- [ ] `Chart.js` importado via CDN
- [ ] `data-theme='dark'` no `<html>` como padrão
- [ ] Todas as referências de tabelas/colunas DAX corretas para o modelo
- [ ] Medida testada com filtro de data de 1 mês e 12 meses
