<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>SafeZone Pets · Historias de Usuario</title>
  <meta name="description" content="Wiki de GitHub para SafeZone Pets – Aplicación de seguridad y rastreo para mascotas. Historias de usuario, criterios de aceptación y prioridades." />
  <style>
    :root{
      --bg: #0d1117;          /* GitHub dark */
      --panel: #161b22;
      --text: #c9d1d9;
      --muted: #8b949e;
      --accent: #2f81f7;
      --ok: #2ea043;
      --warn: #d29922;
      --danger: #f85149;
      --chip: #30363d;
      --border: #30363d;
      --shadow: 0 2px 12px rgba(0,0,0,.35);
    }
    @media (prefers-color-scheme: light){
      :root{
        --bg: #ffffff;
        --panel: #f6f8fa;
        --text: #24292f;
        --muted: #57606a;
        --accent: #0969da;
        --ok: #1a7f37;
        --warn: #9a6700;
        --danger: #cf222e;
        --chip: #eaeef2;
        --border: #d0d7de;
        --shadow: 0 2px 10px rgba(27,31,36,.08);
      }
    }
    * { box-sizing: border-box; }
    html,body{ height:100%; }
    body{
      margin:0; font: 15px/1.5 system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Helvetica, Arial, "Apple Color Emoji","Segoe UI Emoji";
      background: var(--bg); color: var(--text);
    }
    header{
      position:sticky; top:0; z-index:10; backdrop-filter: blur(8px);
      background: color-mix(in srgb, var(--bg) 80%, transparent);
      border-bottom: 1px solid var(--border);
    }
    .wrap{ max-width: 1100px; margin: 0 auto; padding: 1rem; }
    h1{ font-size: clamp(1.6rem, 2.5vw, 2.2rem); margin: .2rem 0 .3rem; }
    .subtitle{ color: var(--muted); margin: 0 0 .6rem; }
    .toolbar{ display:flex; gap:.6rem; flex-wrap: wrap; align-items: center; padding:.6rem 0 .8rem; }
    .toolbar input[type="search"]{
      flex:1; min-width: 220px; padding:.65rem .8rem; border-radius: .6rem; border:1px solid var(--border); background: var(--panel); color: var(--text);
    }
    .chips{ display:flex; gap:.4rem; flex-wrap: wrap; }
    .chip{ display:inline-flex; align-items:center; gap:.4rem; padding:.35rem .6rem; border-radius: 999px; background: var(--chip); border:1px solid var(--border); font-size:.9rem; }
    .chip input{ margin:0; }
    .legend{ display:flex; gap:.5rem; align-items:center; color: var(--muted); font-size:.9rem; }
    .dot{ width:.6rem; height:.6rem; border-radius:50%; display:inline-block; }
    .high{ background: var(--danger); }
    .medium{ background: var(--warn); }
    .low{ background: var(--ok); }

    nav.toc{
      background: var(--panel); border:1px solid var(--border); border-radius:.8rem; box-shadow: var(--shadow);
      padding: .8rem; margin: 1rem 0 1.2rem;
    }
    .toc h2{ font-size:1.05rem; margin:.2rem 0 .6rem; }
    .toc ul{ margin:.2rem 0; padding-left:1.1rem; columns: 2; column-gap: 2rem; }
    .toc a{ color: var(--accent); text-decoration: none; }

    section{ margin: 1.2rem 0; }

    .grid{ display:grid; grid-template-columns: repeat(12, 1fr); gap: 1rem; }
    .card{
      grid-column: span 12;
      background: var(--panel); border:1px solid var(--border); border-radius: .9rem; padding: 1rem; box-shadow: var(--shadow);
    }
    @media(min-width: 760px){ .card{ grid-column: span 6; } }
    @media(min-width: 1080px){ .card{ grid-column: span 4; } }

    .card h3{ margin:.2rem 0 .4rem; font-size:1.05rem; }
    .meta{ display:flex; justify-content:space-between; align-items:center; gap:.5rem; flex-wrap: wrap; color: var(--muted); font-size:.9rem; }
    .badge{ padding:.25rem .5rem; border-radius:.5rem; background: var(--chip); border:1px solid var(--border); font-weight:600; }
    .prio-high{ border-color: var(--danger); color: var(--danger); }
    .prio-medium{ border-color: var(--warn); color: var(--warn); }
    .prio-low{ border-color: var(--ok); color: var(--ok); }

    details{ border-top:1px dashed var(--border); margin-top:.6rem; padding-top:.6rem; }
    summary{ cursor:pointer; color: var(--accent); }
    ul{ margin:.3rem 0 .2rem 1.1rem; }

    .footer{ color: var(--muted); font-size:.85rem; padding:1.5rem 0 2rem; }
    .anchor{ text-decoration: none; color: inherit; }
    .anchor:hover{ color: var(--accent); }

    .role{ font-weight: 600; }
    .pill{ font-size:.75rem; text-transform: uppercase; letter-spacing: .02em; opacity:.9; }

    /* Print */
    @media print{
      header, .toolbar, .toc{ display:none; }
      .card{ break-inside: avoid; page-break-inside: avoid; }
      body{ background:#fff; color:#000; }
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <h1>SafeZone Pets · Historias de Usuario</h1>
      <p class="subtitle">Aplicación de Seguridad y Rastreo para Mascotas</p>
      <div class="toolbar" role="region" aria-label="Filtros y búsqueda">
        <input id="q" type="search" placeholder="Buscar por texto, #número, rol o palabra clave… (p. ej. GPS, veterinario, premium)" aria-label="Buscar historias" />
        <div class="chips" aria-label="Filtrar por prioridad">
          <label class="chip"><input type="checkbox" data-filter-prio="alta" checked> Alta</label>
          <label class="chip"><input type="checkbox" data-filter-prio="media" checked> Media</label>
          <label class="chip"><input type="checkbox" data-filter-prio="baja" checked> Baja</label>
        </div>
        <div class="legend">
          <span class="dot high"></span>Alta
          <span class="dot medium" style="margin-left:.6rem"></span>Media
          <span class="dot low" style="margin-left:.6rem"></span>Baja
        </div>
      </div>
    </div>
  </header>

  <main class="wrap">
    <nav class="toc" aria-label="Tabla de contenidos">
      <h2>Índice</h2>
      <ul>
        <li><a href="#usuario-principal">Usuario principal: Dueño de mascota</a></li>
        <li><a href="#usuario-secundario-comunidad">Usuario secundario: Miembro de la comunidad</a></li>
        <li><a href="#usuario-secundario-vet">Usuario secundario: Veterinario</a></li>
        <li><a href="#usuario-secundario-cuidador">Usuario secundario: Cuidador/Paseador</a></li>
        <li><a href="#funcionalidades-premium">Funcionalidades Premium</a></li>
        <li><a href="#funcionalidades-tecnicas">Funcionalidades Técnicas</a></li>
        <li><a href="#prioridades">Prioridad de historias tomadas</a></li>
      </ul>
    </nav>

    <!-- Usuario principal -->
    <section id="usuario-principal">
      <h2>Usuario principal: Dueño de mascota <a class="anchor" href="#usuario-principal" aria-label="enlace permanente">#</a></h2>
      <div class="grid" id="grid-owner"></div>
    </section>

    <!-- Miembro de la comunidad -->
    <section id="usuario-secundario-comunidad">
      <h2>Usuario secundario: Miembro de la comunidad <a class="anchor" href="#usuario-secundario-comunidad">#</a></h2>
      <div class="grid" id="grid-community"></div>
    </section>

    <!-- Veterinario -->
    <section id="usuario-secundario-vet">
      <h2>Usuario secundario: Veterinario <a class="anchor" href="#usuario-secundario-vet">#</a></h2>
      <div class="grid" id="grid-vet"></div>
    </section>

    <!-- Cuidador/Paseador -->
    <section id="usuario-secundario-cuidador">
      <h2>Usuario secundario: Cuidador/Paseador <a class="anchor" href="#usuario-secundario-cuidador">#</a></h2>
      <div class="grid" id="grid-caretaker"></div>
    </section>

    <!-- Premium -->
    <section id="funcionalidades-premium">
      <h2>Funcionalidades Premium <a class="anchor" href="#funcionalidades-premium">#</a></h2>
      <div class="grid" id="grid-premium"></div>
    </section>

    <!-- Técnicas -->
    <section id="funcionalidades-tecnicas">
      <h2>Funcionalidades Técnicas <a class="anchor" href="#funcionalidades-tecnicas">#</a></h2>
      <div class="grid" id="grid-tech"></div>
    </section>

    <!-- Prioridades -->
    <section id="prioridades">
      <h2>Prioridad de historias tomadas <a class="anchor" href="#prioridades">#</a></h2>
      <div class="grid">
        <div class="card">
          <h3>Prioridad Alta</h3>
          <p>Historias: <strong>#1, #2, #4, #6, #7, #17</strong></p>
          <p class="pill">Registro, rastreo básico, alertas de zona, red comunitaria básica</p>
        </div>
        <div class="card">
          <h3>Prioridad Media</h3>
          <p>Historias: <strong>#3, #5, #8, #12, #14</strong></p>
          <p class="pill">Detección de compañía, historial, gamificación</p>
        </div>
        <div class="card">
          <h3>Prioridad Baja</h3>
          <p>Historias: <strong>#10, #11, #13, #15, #16, #18</strong></p>
          <p class="pill">Integraciones avanzadas, planes premium completos</p>
        </div>
      </div>
    </section>

    <div class="footer">
      <p>Documento para Wiki de GitHub · Última edición: <span id="lastEdited"></span></p>
    </div>
  </main>

  <script>
    const stories = [
      // Dueño de mascota
      {id:1, prio:'alta', role:'Dueño de mascota', section:'owner', title:'Registro y Configuración', desc:'Crear un perfil completo de la mascota con información básica, médica y de contacto de emergencia para centralizar datos en caso de emergencia.', criteria:[
        'Dado que soy un nuevo usuario',
        'Cuando registro mi mascota',
        'Entonces puedo ingresar nombre, edad, raza, información médica, veterinario y contactos de emergencia'
      ]},
      {id:2, prio:'alta', role:'Dueño de mascota', section:'owner', title:'Rastreo GPS en Tiempo Real', desc:'Visualizar la ubicación exacta de la mascota en tiempo real en un mapa.', criteria:[
        'Dado que mi mascota tiene un collar GPS conectado',
        'Cuando abro la aplicación',
        'Entonces veo la ubicación actual de mi mascota en un mapa interactivo'
      ]},
      {id:3, prio:'media', role:'Dueño de mascota', section:'owner', title:'Detección de Compañía', desc:'Recibir notificaciones cuando la mascota esté con personas desconocidas.', criteria:[
        'Dado que mi mascota está con una persona no registrada como conocida',
        'Cuando el sistema detecta compañía desconocida',
        'Entonces recibo una alerta push inmediata'
      ]},
      {id:4, prio:'alta', role:'Dueño de mascota', section:'owner', title:'Zonas Seguras', desc:'Establecer zonas seguras para recibir alertas solo si la mascota sale de estas áreas.', criteria:[
        'Dado que quiero definir zonas seguras',
        'Cuando selecciono un área en el mapa',
        'Entonces puedo establecer un perímetro de seguridad y recibir alertas si mi mascota lo abandona'
      ]},
      {id:5, prio:'media', role:'Dueño de mascota', section:'owner', title:'Historial de Ubicaciones', desc:'Acceder al historial de ubicaciones para analizar patrones y rutinas.', criteria:[
        'Dado que soy usuario premium',
        'Cuando accedo al historial',
        'Entonces veo las ubicaciones de los últimos 30 días con fechas y horas'
      ]},
      {id:6, prio:'alta', role:'Dueño de mascota', section:'owner', title:'Cámara de Evidencia', desc:'Activar remotamente la cámara del collar inteligente para capturar evidencia visual.', criteria:[
        'Dado que detecto una situación anormal',
        'Cuando activo la cámara remotamente',
        'Entonces puedo capturar fotos/videos que se guardan en la nube'
      ]},

      // Comunidad
      {id:7, prio:'alta', role:'Miembro de la comunidad', section:'community', title:'Reportar Mascota Perdida', desc:'Reportar el avistamiento de una mascota perdida para ayudar a reunirla con su dueño.', criteria:[
        'Dado que veo una mascota perdida',
        'Cuando subo una foto y ubicación',
        'Entonces el sistema notifica a dueños de mascotas similares en el área'
      ]},
      {id:8, prio:'media', role:'Miembro de la comunidad', section:'community', title:'Red Comunitaria Gamificada', desc:'Ganar puntos por ayudar a encontrar mascotas para motivar la participación.', criteria:[
        'Dado que ayudo a encontrar una mascota perdida',
        'Cuando mi reporte lleva a una reunión exitosa',
        'Entonces gano puntos y badges en mi perfil comunitario'
      ]},
      {id:9, prio:'baja', role:'Miembro de la comunidad', section:'community', title:'Mapa de Zonas Peligrosas', desc:'Reportar zonas con incidentes para alertar a otros dueños.', criteria:[
        'Dado que conozco de un incidente con mascotas',
        'Cuando marco la ubicación y tipo de incidente',
        'Entonces otros usuarios ven alertas en esas zonas'
      ]},

      // Veterinario
      {id:10, prio:'baja', role:'Veterinario', section:'vet', title:'Directorio Veterinario', desc:'Registrar la clínica para que los dueños puedan contactar en emergencias.', criteria:[
        'Dado que soy un veterinario registrado',
        'Cuando completo mi perfil profesional',
        'Entonces aparezco en el directorio de veterinarios cercanos'
      ]},
      {id:11, prio:'baja', role:'Veterinario', section:'vet', title:'Acceso a Información Médica', desc:'Acceder (con autorización) al perfil médico de la mascota para brindar mejor atención.', criteria:[
        'Dado que el dueño me autoriza acceso',
        'Cuando escaneo el QR del collar o ingreso el código',
        'Entonces veo el historial médico, alergias y medicamentos de la mascota'
      ]},

      // Cuidador/Paseador
      {id:12, prio:'media', role:'Cuidador/Paseador', section:'caretaker', title:'Acceso Temporal', desc:'Acceso temporal al rastreo durante el servicio para demostrar responsabilidad.', criteria:[
        'Dado que el dueño me asigna temporalmente el cuidado',
        'Cuando acepto la responsabilidad en la app',
        'Entonces puedo ver la ubicación y recibir alertas durante mi turno'
      ]},
      {id:13, prio:'baja', role:'Cuidador/Paseador', section:'caretaker', title:'Reporte de Actividades', desc:'Generar reportes automáticos de actividades para enviar resumen al dueño.', criteria:[
        'Dado que finalizo mi turno de cuidado',
        'Cuando genero el reporte',
        'Entonces el dueño recibe un resumen con ubicaciones visitadas, tiempo de ejercicio y fotos'
      ]},

      // Premium
      {id:14, prio:'media', role:'Usuario Premium', section:'premium', title:'Alertas Inteligentes', desc:'Alertas basadas en patrones de comportamiento para reducir falsas alarmas.', criteria:[
        'Dado que soy usuario premium',
        'Cuando el sistema detecta un patrón inusual (no rutinario)',
        'Entonces recibo alertas personalizadas basadas en el comportamiento histórico de mi mascota'
      ]},
      {id:15, prio:'baja', role:'Usuario Plan Familia', section:'premium', title:'Múltiples Mascotas (Plan Familia)', desc:'Gestionar hasta 5 mascotas en una sola cuenta y verlas en un mapa conjunto.', criteria:[
        'Dado que tengo el plan familia',
        'Cuando agrego mascotas adicionales',
        'Entonces puedo alternar entre diferentes mascotas y ver todas en un mapa conjunto'
      ]},
      {id:16, prio:'baja', role:'Usuario Premium', section:'premium', title:'Soporte Prioritario', desc:'Acceso a soporte técnico prioritario para resolver problemas críticos rápidamente.', criteria:[
        'Dado que soy usuario premium con una emergencia',
        'Cuando contacto soporte',
        'Entonces recibo respuesta en menos de 30 minutos'
      ]},

      // Técnicas
      {id:17, prio:'alta', role:'Dueño de mascota', section:'tech', title:'Integración con Collares GPS', desc:'Conectar fácilmente diferentes marcas de collares GPS (Bluetooth/WiFi).', criteria:[
        'Dado que tengo un collar GPS compatible',
        'Cuando sigo el proceso de emparejamiento',
        'Entonces mi dispositivo se conecta automáticamente via Bluetooth/WiFi'
      ]},
      {id:18, prio:'baja', role:'Dueño de mascota', section:'tech', title:'Funcionamiento Offline Limitado', desc:'Acceso a información básica sin conexión: datos médicos, contactos y última ubicación.', criteria:[
        'Dado que no tengo conexión a internet',
        'Cuando abro la aplicación',
        'Entonces puedo ver información médica, contactos de emergencia y última ubicación conocida'
      ]}
    ];

    const containers = {
      owner: document.getElementById('grid-owner'),
      community: document.getElementById('grid-community'),
      vet: document.getElementById('grid-vet'),
      caretaker: document.getElementById('grid-caretaker'),
      premium: document.getElementById('grid-premium'),
      tech: document.getElementById('grid-tech')
    };

    function prioClass(p){ return p==='alta'?'prio-high': p==='media'?'prio-medium':'prio-low'; }
    function prioLabel(p){ return p.charAt(0).toUpperCase()+p.slice(1); }

    function render(list){
      // Limpiar
      Object.values(containers).forEach(c => c.innerHTML='');
      // Pintar
      list.forEach(s => {
        const card = document.createElement('article');
        card.className = 'card';
        card.dataset.prio = s.prio; // para filtrado
        card.dataset.role = s.role.toLowerCase();
        card.dataset.title = `${s.title.toLowerCase()} ${s.desc.toLowerCase()}`;
        card.id = `story-${s.id}`;
        card.innerHTML = `
          <div class="meta">
            <div>
              <span class="role">#${s.id}</span> · <span class="role">${s.role}</span>
            </div>
            <span class="badge ${prioClass(s.prio)}">Prioridad ${prioLabel(s.prio)}</span>
          </div>
          <h3>${s.title} <a class="anchor" href="#story-${s.id}">#</a></h3>
          <p>${s.desc}</p>
          <details>
            <summary>Criterios de Aceptación</summary>
            <ul>
              ${s.criteria.map(c => `<li>${c}</li>`).join('')}
            </ul>
          </details>
        `;
        containers[s.section].appendChild(card);
      });
    }

    // Búsqueda + filtros por prioridad
    const input = document.getElementById('q');
    const prioChecks = Array.from(document.querySelectorAll('[data-filter-prio]'));

    function applyFilters(){
      const q = (input.value || '').trim().toLowerCase();
      const allowed = new Set(prioChecks.filter(ch => ch.checked).map(ch => ch.getAttribute('data-filter-prio')));
      stories.forEach(s => {
        const el = document.getElementById(`story-${s.id}`);
        const matchText = q === '' || el.dataset.title.includes(q) || el.dataset.role.includes(q) || `#${s.id}`.includes(q);
        const matchPrio = allowed.has(s.prio);
        el.style.display = (matchText && matchPrio) ? '' : 'none';
      });
    }

    input.addEventListener('input', applyFilters);
    prioChecks.forEach(ch => ch.addEventListener('change', applyFilters));

    // Inicializar
    render(stories);
    applyFilters();
    document.getElementById('lastEdited').textContent = new Date().toLocaleString();
  </script>
</body>
</html>
