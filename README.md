# problemas-ambientales-san-miguel-
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Verificador de Problemas Ambientales — I.E. San Miguel de Piura</title>
  <style>
    :root{
      --bg:#f7fafc; --card:#ffffff; --muted:#6b7280; --accent:#0ea5a4; --danger:#ef4444;
      --radius:12px; font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    html,body{height:100%; margin:0; background:var(--bg); color:#111827}
    .wrap{max-width:1100px; margin:28px auto; padding:20px;}
    header{display:flex;gap:16px;align-items:flex-start; margin-bottom:18px}
    .branding{flex:1}
    h1{margin:0;font-size:1.35rem}
    p.lead{margin:6px 0 0;color:var(--muted)}
    .card{background:var(--card); border-radius:var(--radius); padding:16px; box-shadow:0 6px 18px rgba(2,6,23,0.06); margin-bottom:14px}
    .grid{display:grid; gap:12px}
    .grid.cols-3{grid-template-columns:repeat(3,1fr)}
    .flex{display:flex; gap:8px; align-items:center}
    .btn{background:var(--accent); color:white; border:none; padding:8px 12px; border-radius:10px; cursor:pointer}
    .btn.ghost{background:transparent; color:var(--accent); border:1px solid rgba(14,165,164,0.12)}
    .btn.danger{background:var(--danger)}
    input[type="text"], input[type="number"], textarea, select{
      width:100%; padding:8px; border-radius:8px; border:1px solid #e6e9ee; box-sizing:border-box;
    }
    .drop{border:2px dashed rgba(15,23,42,0.06); padding:18px; text-align:center; border-radius:10px; background:linear-gradient(180deg, rgba(255,255,255,0.6), transparent)}
    .drop.dragover{border-color:var(--accent); box-shadow:0 4px 18px rgba(14,165,164,0.08)}
    .audios-list{display:flex; flex-direction:column; gap:8px; margin-top:8px}
    .audio-item{display:flex; gap:12px; align-items:flex-start; padding:10px; border-radius:8px; background:#fafafa; border:1px solid #f0f2f5}
    .audio-meta{flex:1}
    .meta-row{display:flex; gap:8px; align-items:center; margin-bottom:6px}
    .tiny{font-size:0.85rem; color:var(--muted)}
    .stat-row{display:flex; gap:12px; flex-wrap:wrap}
    @media (max-width:800px){
      .grid.cols-3{grid-template-columns:1fr}
      header{flex-direction:column; align-items:stretch}
    }
    footer{font-size:0.85rem; color:var(--muted); margin-top:10px}
    .controls{display:flex; gap:8px; flex-wrap:wrap}
    .search{min-width:220px}
    .badge{background:#eef2f2;padding:6px 8px;border-radius:999px;font-weight:600}
    .smallbtn{padding:6px 8px;border-radius:8px;border:1px solid #e6e9ee;background:white;cursor:pointer}
    canvas{max-width:100%; height:140px}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="branding">
        <h1>I.E. San Miguel de Piura — Verificador de problemas ambientales</h1>
        <p class="lead">Página para registrar, documentar y verificar los principales problemas ambientales de la comunidad zamiguelina. Puedes subir muchos audios (entrevistas, testimonios), editar estadísticas y exportar los datos.</p>
        <div class="tiny" style="margin-top:8px">Estado local: <span id="storedStatus">Cargando...</span></div>
      </div>
      <div style="min-width:220px">
        <div class="card" style="padding:12px">
          <div style="font-weight:700;margin-bottom:6px">Contador</div>
          <div class="tiny">Audios subidos: <span id="countAudios">0</span></div>
          <div class="tiny">Tamaño total (aprox): <span id="sizeAudios">0 KB</span></div>
          <div style="margin-top:8px" class="controls">
            <button id="exportBtn" class="btn">Exportar JSON</button>
            <label class="smallbtn" style="display:inline-block; cursor:pointer">
              Importar JSON <input id="importFile" type="file" accept="application/json" style="display:none">
            </label>
            <button id="clearBtn" class="smallbtn">Borrar datos</button>
          </div>
        </div>
      </div>
    </header>

    <!-- Puntos clave -->
    <section class="card" aria-labelledby="puntosTitle">
      <h2 id="puntosTitle">Puntos clave — Verificación</h2>
      <p class="tiny">Anota los puntos que se verifican en campo (ej.: escasez de agua, contaminación de fuentes, gestión de residuos, erosión, etc.).</p>
      <div style="margin-top:10px" class="grid">
        <div style="display:flex; gap:8px">
          <input id="newPoint" type="text" placeholder="Nuevo punto (ej: Escasez de agua en el sector A)" />
          <button id="addPoint" class="btn">Agregar</button>
        </div>
        <ul id="pointsList" style="margin:0;padding-left:18px"></ul>
      </div>
    </section>

    <!-- Estadísticas + gráfico -->
    <section class="card" aria-labelledby="statsTitle">
      <h2 id="statsTitle">Estadísticas (editables)</h2>
      <p class="tiny">Introduce los valores reales de la institución para que el gráfico muestre la información.</p>

      <div class="grid cols-3" style="margin-top:10px">
        <div>
          <label class="tiny">Población total (estudiantes + personal)</label>
          <input id="poblacionTotal" type="number" min="0" value="1200" />
        </div>
        <div>
          <label class="tiny">Hogares con agua 24h (estimado)</label>
          <input id="hogares24h" type="number" min="0" value="420" />
        </div>
        <div>
          <label class="tiny">Toneladas de residuos mensuales (estimado)</label>
          <input id="residuosTon" type="number" step="0.1" value="3.2" />
        </div>
        <div>
          <label class="tiny">Árboles registrados en el colegio</label>
          <input id="arboles" type="number" min="0" value="18" />
        </div>
        <div>
          <label class="tiny">% con acceso 24h (calculado)</label>
          <input id="pct24h" type="number" value="35" />
        </div>
        <div style="display:flex; align-items:flex-end; gap:8px">
          <button id="updateChart" class="btn">Actualizar gráfico</button>
          <button id="resetStats" class="smallbtn">Reset valores</button>
        </div>
      </div>

      <div style="margin-top:14px">
        <canvas id="statsChart" role="img" aria-label="Gráfico de barras con estadísticas"></canvas>
      </div>
    </section>

    <!-- Audios -->
    <section class="card" aria-labelledby="audiosTitle">
      <h2 id="audiosTitle">Audios — Subir y verificar (soporta múltiples archivos)</h2>
      <p class="tiny">Puedes arrastrar y soltar o seleccionar archivos. El sistema acepta .mp3, .wav, .m4a y reproducirá los audios en línea. La página mantiene la metadata en el navegador.</p>

      <div class="grid" style="margin-top:10px">
        <div class="drop" id="dropZone" tabindex="0">
          <div style="display:flex; justify-content:center; align-items:center; gap:10px; flex-direction:column">
            <div style="font-weight:700">Arrastra y suelta aquí tus audios</div>
            <div class="tiny">o</div>
            <div>
              <input id="fileInput" type="file" accept="audio/*" multiple style="display:none">
              <button id="pickBtn" class="btn">Seleccionar archivos</button>
            </div>
            <div style="margin-top:8px" class="tiny">Recomendado: subir en lotes de 20-50 según la velocidad de tu equipo. No hay límite codificado; depende de la memoria del navegador.</div>
          </div>
        </div>

        <div style="display:flex; justify-content:space-between; align-items:center;">
          <div class="controls">
            <input id="searchAudio" class="search" type="text" placeholder="Buscar por título o descripción..." />
            <button id="clearSearch" class="smallbtn">Limpiar</button>
          </div>
          <div>
            <span class="badge">Audios: <span id="audioCountBadge">0</span></span>
          </div>
        </div>

        <div id="audiosContainer" class="audios-list"></div>
      </div>
    </section>

    <footer>
      <div class="tiny">Creado para I.E. San Miguel de Piura — Uso local y para publicación web. Nota: la exportación JSON incluye solo metadata (títulos, descripciones, lista de puntos, estadísticas). Para conservar los archivos de audio, descárgalos localmente o almacénalos en un servidor y usa rutas en el JSON.</div>
    </footer>
  </div>

  <script>
    // ======= Modelo en memoria =======
    const state = {
      puntos: [],
      estadisticas: {
        poblacion_total: 1200,
        hogares_con_agua_todo_el_dia: 420,
        porcentaje_agua_24h: 35,
        toneladas_residuos_mensual: 3.2,
        arboles_en_colegio: 18
      },
      audios: [] // {id, name, size, url, file, title, descripcion}
    };

    // ======= Utilidades =======
    const qs = sel => document.querySelector(sel);
    const qsa = sel => Array.from(document.querySelectorAll(sel));
    const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2,8);

    // ======= Elementos =======
    const storedStatus = qs('#storedStatus');
    const pointsList = qs('#pointsList');
    const newPoint = qs('#newPoint');
    const addPointBtn = qs('#addPoint');

    const poblacionTotal = qs('#poblacionTotal');
    const hogares24h = qs('#hogares24h');
    const residuosTon = qs('#residuosTon');
    const arboles = qs('#arboles');
    const pct24h = qs('#pct24h');
    const updateChartBtn = qs('#updateChart');
    const resetStatsBtn = qs('#resetStats');

    const dropZone = qs('#dropZone');
    const pickBtn = qs('#pickBtn');
    const fileInput = qs('#fileInput');
    const audiosContainer = qs('#audiosContainer');
    const audioCountBadge = qs('#audioCountBadge');
    const countAudios = qs('#countAudios');
    const sizeAudios = qs('#sizeAudios');
    const searchAudio = qs('#searchAudio');
    const clearSearch = qs('#clearSearch');

    const exportBtn = qs('#exportBtn');
    const importFile = qs('#importFile');
    const clearBtn = qs('#clearBtn');

    // Canvas chart
    const canvas = qs('#statsChart');
    const ctx = canvas.getContext('2d');

    // ======= LocalStorage keys =======
    const LS_KEY = 'sanmiguel_ambiental_v1';

    // ======= Inicialización =======
    function init(){
      // Cargar localStorage
      const raw = localStorage.getItem(LS_KEY);
      if (raw){
        try {
          const parsed = JSON.parse(raw);
          if (parsed.puntos) state.puntos = parsed.puntos;
          if (parsed.estadisticas) state.estadisticas = parsed.estadisticas;
          if (parsed.audios) {
            // import metadata only; files must be re-subidos para reproducir
            state.audios = parsed.audios.map(a => ({...a, url: null, file: null}));
          }
          storedStatus.textContent = 'Datos locales cargados';
        } catch(e){
          console.warn('No se pudo parsear LS', e);
          storedStatus.textContent = 'No hay datos locales válidos';
        }
      } else {
        storedStatus.textContent = 'No hay datos guardados (nuevo)';
      }

      // Bind values from state
      poblacionTotal.value = state.estadisticas.poblacion_total || 0;
      hogares24h.value = state.estadisticas.hogares_con_agua_todo_el_dia || 0;
      residuosTon.value = state.estadisticas.toneladas_residuos_mensual || 0;
      arboles.value = state.estadisticas.arboles_en_colegio || 0;
      pct24h.value = state.estadisticas.porcentaje_agua_24h || 0;

      renderPoints();
      renderAudios();
      drawChart();
      updateCounts();
    }

    // ======= Puntos clave =======
    addPointBtn.addEventListener('click', () => {
      const text = newPoint.value.trim();
      if (!text) return;
      state.puntos.push(text);
      newPoint.value = '';
      saveState();
      renderPoints();
    });

    function renderPoints(){
      pointsList.innerHTML = '';
      state.puntos.forEach((p, i) => {
        const li = document.createElement('li');
        li.style.marginBottom = '8px';
        li.innerHTML = \`
          <div style="display:flex; gap:10px; align-items:flex-start">
            <div style="width:28px;color:var(--muted)"><strong>\${i+1}.</strong></div>
            <div style="flex:1">
              <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
                <div>\${escapeHtml(p)}</div>
                <div>
                  <button class="smallbtn" data-idx="\${i}" aria-label="Eliminar punto">\u2716</button>
                </div>
              </div>
            </div>
          </div>\`;
        pointsList.appendChild(li);
      });

      // eliminar handlers
      qsa('button.smallbtn[data-idx]').forEach(btn => {
        btn.addEventListener('click', (e) => {
          const idx = Number(btn.getAttribute('data-idx'));
          state.puntos.splice(idx,1);
          saveState(); renderPoints();
        });
      });
    }

    // ======= Estadísticas y gráfico sencillo =======
    function collectStatsFromUI(){
      state.estadisticas.poblacion_total = Number(poblacionTotal.value) || 0;
      state.estadisticas.hogares_con_agua_todo_el_dia = Number(hogares24h.value) || 0;
      state.estadisticas.toneladas_residuos_mensual = Number(residuosTon.value) || 0;
      state.estadisticas.arboles_en_colegio = Number(arboles.value) || 0;
      // calcular porcentaje si posible:
      if (state.estadisticas.poblacion_total > 0){
        state.estadisticas.porcentaje_agua_24h = Math.round((state.estadisticas.hogares_con_agua_todo_el_dia / state.estadisticas.poblacion_total) * 100);
      }
      pct24h.value = state.estadisticas.porcentaje_agua_24h;
      saveState();
    }

    updateChartBtn.addEventListener('click', () => {
      collectStatsFromUI();
      drawChart();
    });

    resetStatsBtn.addEventListener('click', () => {
      state.estadisticas = {poblacion_total:1200, hogares_con_agua_todo_el_dia:420, porcentaje_agua_24h:35, toneladas_residuos_mensual:3.2, arboles_en_colegio:18};
      poblacionTotal.value = state.estadisticas.poblacion_total;
      hogares24h.value = state.estadisticas.hogares_con_agua_todo_el_dia;
      residuosTon.value = state.estadisticas.toneladas_residuos_mensual;
      arboles.value = state.estadisticas.arboles_en_colegio;
      pct24h.value = state.estadisticas.porcentaje_agua_24h;
      saveState();
      drawChart();
    });

    function drawChart(){
      // Simple bar chart: 4 métricas (pct24h, residuos, árboles, poblacion relativa)
      const w = canvas.clientWidth * devicePixelRatio;
      const h = 140 * devicePixelRatio;
      canvas.width = w; canvas.height = h;
      ctx.clearRect(0,0,w,h);

      const labels = ['% agua 24h','Toneladas residuos','Árboles colegio','Población (k)'];
      const values = [
        state.estadisticas.porcentaje_agua_24h || 0,
        Number(state.estadisticas.toneladas_residuos_mensual) || 0,
        Number(state.estadisticas.arboles_en_colegio) || 0,
        Math.round((Number(state.estadisticas.poblacion_total)||0)/1000) // población en miles para visualización
      ];

      // scaling
      const max = Math.max(...values, 1);
      const padding = 24 * devicePixelRatio;
      const barW = (w - padding*2) / values.length * 0.6;
      const gap = ((w - padding*2) / values.length) - barW;

      // axis labels
      ctx.font = (11*devicePixelRatio) + 'px sans-serif';
      ctx.fillStyle = '#374151';
      for(let i=0;i<values.length;i++){
        const x = padding + i*((barW+gap));
        const barH = ( (values[i]/max) * (h - padding*2) );
        const top = h - padding - barH;
        // bar
        ctx.fillStyle = '#0ea5a4';
        ctx.fillRect(x, top, barW, barH);
        // value text
        ctx.fillStyle = '#0b1220';
        ctx.font = (10*devicePixelRatio)+'px sans-serif';
        ctx.fillText(String(values[i]), x, top - 6);
        // label
        ctx.fillStyle = '#374151';
        ctx.font = (11*devicePixelRatio)+'px sans-serif';
        ctx.fillText(labels[i], x, h - padding + 14*devicePixelRatio);
      }
    }

    // ======= Audios: subida, DnD, render, buscar =======
    function handleFiles(files){
      const arr = Array.from(files);
      arr.forEach(file => {
        if (!file.type.startsWith('audio')) return;
        const item = {
          id: uid(),
          name: file.name,
          size: file.size,
          url: URL.createObjectURL(file),
          file: file,
          title: file.name.replace(/\.[^/.]+$/,''),
          descripcion: ''
        };
        state.audios.push(item);
      });
      saveState();
      renderAudios();
    }

    pickBtn.addEventListener('click', ()=> fileInput.click());
    fileInput.addEventListener('change', (e)=> {
      if (e.target.files.length) handleFiles(e.target.files);
      e.target.value = null;
    });

    // Drag & drop
    ['dragenter','dragover'].forEach(ev=>{
      dropZone.addEventListener(ev, (e)=>{
        e.preventDefault(); e.stopPropagation();
        dropZone.classList.add('dragover');
      });
    });
    ['dragleave','drop'].forEach(ev=>{
      dropZone.addEventListener(ev, (e)=>{
        e.preventDefault(); e.stopPropagation();
        if (ev === 'drop'){
          if (e.dataTransfer?.files?.length) handleFiles(e.dataTransfer.files);
        }
        dropZone.classList.remove('dragover');
      });
    });

    function renderAudios(filter=''){
      audiosContainer.innerHTML = '';
      const list = state.audios.filter(a => {
        const hay = (a.title + ' ' + (a.descripcion||'') + ' ' + a.name).toLowerCase();
        return hay.includes(filter.toLowerCase());
      });

      if (list.length === 0){
        audiosContainer.innerHTML = '<div class="tiny">No hay audios (o no se encontraron) — sube archivos o borra filtro de búsqueda.</div>';
      }

      list.forEach(a => {
        const div = document.createElement('div');
        div.className = 'audio-item';
        div.innerHTML = \`
          <div style="width:48px; display:flex; align-items:center; justify-content:center">
            <svg width="32" height="32" viewBox="0 0 24 24" fill="none"><path d="M3 10v4h4l5 4V6L7 10H3z" fill="#0ea5a4"/></svg>
          </div>
          <div class="audio-meta">
            <div class="meta-row">
              <input type="text" value="\${escapeHtml(a.title)}" data-id="\${a.id}" class="meta-title" style="font-weight:600" />
            </div>
            <div style="margin-bottom:6px">
              <textarea data-id="\${a.id}" class="meta-desc" rows="2" placeholder="Descripción (lugar, entrevistado, fecha)"></textarea>
            </div>
            <div class="meta-row">
              <div class="tiny">\${a.name} • \${Math.round(a.size/1024)} KB</div>
              <div style="margin-left:auto; display:flex; gap:8px">
                <button class="smallbtn playBtn" data-id="\${a.id}">Reproducir</button>
                <button class="smallbtn downloadBtn" data-id="\${a.id}">Descargar</button>
                <button class="smallbtn" data-id="\${a.id}" style="color:\${'var(--danger)'}">Eliminar</button>
              </div>
            </div>
            <div class="tiny audio-player-area" id="player-\${a.id}"></div>
          </div>
        \`;
        audiosContainer.appendChild(div);

        // set description value
        const descEl = div.querySelector('textarea.meta-desc');
        descEl.value = a.descripcion || '';

        // handlers
        div.querySelector('.meta-title').addEventListener('input', (e)=>{
          const id = e.target.getAttribute('data-id');
          const x = state.audios.find(z => z.id === id);
          if (x){ x.title = e.target.value; saveState(); renderAudios(searchAudio.value); }
        });
        descEl.addEventListener('input', (e)=>{
          const id = e.target.getAttribute('data-id');
          const x = state.audios.find(z => z.id === id);
          if (x){ x.descripcion = e.target.value; saveState(); }
        });
        div.querySelector('.playBtn').addEventListener('click', ()=>{
          const id = div.querySelector('.playBtn').getAttribute('data-id');
          playAudioInline(id);
        });
        div.querySelector('.downloadBtn').addEventListener('click', ()=>{
          const id = div.querySelector('.downloadBtn').getAttribute('data-id');
          downloadAudio(id);
        });
        div.querySelector('button[style*="color"]').addEventListener('click', (e)=>{
          const id = e.currentTarget.getAttribute('data-id');
          if (!confirm('¿Eliminar este audio? Esta acción eliminará la metadata local (el archivo permanece en tu PC).')) return;
          state.audios = state.audios.filter(xx => xx.id !== id);
          saveState();
          renderAudios(searchAudio.value);
        });
      });

      updateCounts();
    }

    function playAudioInline(id){
      const area = qs('#player-'+id);
      const aud = state.audios.find(a => a.id === id);
      if (!aud) return;
      area.innerHTML = '';
      if (!aud.url){
        area.innerHTML = '<div class="tiny">Audio no disponible para reproducción (importado como metadata). Re-sube el archivo original para reproducirlo.</div>';
        return;
      }
      const audioEl = document.createElement('audio');
      audioEl.controls = true;
      audioEl.src = aud.url;
      audioEl.style.width = '100%';
      area.appendChild(audioEl);
      audioEl.play().catch(()=>{/* silencio si autoplay bloqueado */});
    }

    function downloadAudio(id){
      const aud = state.audios.find(a=>a.id === id);
      if (!aud) return;
      if (!aud.file){
        alert('Este audio fue importado como metadata y no contiene el archivo. Vuelva a subir el archivo original para descargarlo.');
        return;
      }
      const url = URL.createObjectURL(aud.file);
      const a = document.createElement('a');
      a.href = url;
      a.download = aud.name;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
    }

    function updateCounts(){
      const c = state.audios.length;
      audioCountBadge.textContent = c;
      countAudios.textContent = c;
      const totalKB = Math.round(state.audios.reduce((s,a)=>s+(a.size||0),0)/1024);
      sizeAudios.textContent = totalKB + ' KB';
    }

    // ======= Save / Export / Import =======
    function saveState(){
      // Save metadata only (no file objects)
      const metadata = {
        puntos: state.puntos,
        estadisticas: state.estadisticas,
        audios: state.audios.map(a => ({
          id: a.id, name: a.name, size: a.size, title: a.title, descripcion: a.descripcion
        }))
      };
      localStorage.setItem(LS_KEY, JSON.stringify(metadata));
      storedStatus.textContent = 'Guardado localmente';
    }

    exportBtn.addEventListener('click', ()=>{
      const data = {
        puntos: state.puntos,
        estadisticas: state.estadisticas,
        audios: state.audios.map(a => ({id:a.id, name:a.name, size:a.size, title:a.title, descripcion:a.descripcion}))
      };
      const blob = new Blob([JSON.stringify(data, null, 2)], {type:'application/json'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'sanmiguel_ambiental_metadata.json';
      document.body.appendChild(a); a.click(); a.remove();
      URL.revokeObjectURL(url);
    });

    importFile.addEventListener('change', (e)=>{
      const f = e.target.files[0];
      if (!f) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try{
          const parsed = JSON.parse(ev.target.result);
          if (parsed.puntos) state.puntos = parsed.puntos;
          if (parsed.estadisticas) state.estadisticas = parsed.estadisticas;
          if (parsed.audios) {
            state.audios = parsed.audios.map(a => ({...a, url:null, file:null}));
          }
          saveState(); renderPoints(); renderAudios(); drawChart();
          alert('Importación completada. Atención: los archivos de audio deben subirse de nuevo para reproducirlos en el navegador.');
        } catch(err){
          alert('Archivo JSON inválido');
        }
      };
      reader.readAsText(f);
      e.target.value = null;
    });

    clearBtn.addEventListener('click', ()=>{
      if (!confirm('¿Borrar todos los datos locales (metadata)? Esta acción no eliminará archivos en tu PC.')) return;
      localStorage.removeItem(LS_KEY);
      state.puntos = [];
      state.audios = [];
      state.estadisticas = {poblacion_total:1200, hogares_con_agua_todo_el_dia:420, porcentaje_agua_24h:35, toneladas_residuos_mensual:3.2, arboles_en_colegio:18};
      saveState(); renderPoints(); renderAudios(); drawChart();
      storedStatus.textContent = 'Datos eliminados';
    });

    // ======= Search =======
    searchAudio.addEventListener('input', () => renderAudios(searchAudio.value));
    clearSearch.addEventListener('click', ()=> { searchAudio.value=''; renderAudios(''); });

    // ======= Helpers =======
    function escapeHtml(str){
      if(!str) return '';
      return String(str).replace(/[&<>"']/g, s => ({'&':'&amp;','<':'&lt;','>':'&gt;','\"':'&quot;',\"'\":'&#39;'}[s]));
    }

    // ======= Initialization: wire up events and load =======
    init();

    // Quick autosave state when page unloaded (metadata only)
    window.addEventListener('beforeunload', () => saveState());

    // When files are added by user via file input, attach file object
    // (we already create objectURLs and store file in handleFiles)
    // No additional code needed.

    // Accessibility: allow drop zone activation by keyboard: press Enter to open file picker
    dropZone.addEventListener('keydown', (e)=>{
      if (e.key === 'Enter' || e.key === ' ') fileInput.click();
    });

    // OPTIONAL: if user drags many files at once, throttle creation of object URLs (already handled)
  </script>
</body>
</html>
