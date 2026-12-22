# Ideary — CONTEXTO

**Última actualización:** 2026-11-10 (versión 1.13.0, escritorio 0.2.0)

Este archivo sirve para entender Ideary sin haber leído las charlas en las que se construyó. Ideary es una app independiente: no comparte datos con las otras apps del autor (Receater, el inventario de casa). Solo va a aparecer como una entrada más en el futuro hub común.

---

## 1. Qué es y qué hace

Ideary (*idea + diary*) es un cuaderno para ideas creativas, como un corto animado, una receta, un mueble o un juego. Sirve para anotarlas, convertirlas en un plan paso a paso con ayuda de una IA que actúa como mentor experto en ese rubro, y seguir el avance hasta terminarlas.

Es pública y gratuita, sin backend, y puede usarla cualquiera. Antes se llamaba "Artdeas".

**Funciones actuales**
- **Ideas**: título, categoría, estado, descripción, notas, fases con pasos (checkboxes) y "cosas a resolver".
- **Estados**: Idea, In progress, Paused, Discarded, Completed. Además está la Papelera, que permite restaurar.
- **Develop idea**: la IA arma o mejora el plan con fases y pasos. Cada paso dice qué hacer y cómo.
- **Brain dump**: pegás texto desordenado y la IA lo ordena en fases. Después muestra un resumen de qué cambió.
- **I'm stuck**: la IA explica un paso de otra manera.
- **Help por paso (tutor)**: cada paso tiene un espacio de trabajo con un chat que guía como un profesor, sin decidir por vos. Ayuda a redactar textos y el trabajo queda guardado en el paso.
- **Proyectos y capítulos**: una idea grande se convierte en un proyecto donde cada fase pasa a ser un capítulo, que es una idea completa. El proyecto tiene:
  - una página resumen con los capítulos como post-its;
  - un "Next up" con lo siguiente a hacer;
  - las cosas a resolver.

  La conversión se puede deshacer.
- **Key decisions**: cada proyecto tiene una lista de decisiones ya tomadas ("Software: Blender", "Duración: 1 minuto"). Todas las funciones de IA las reciben como reglas fijas. Si el proyecto no tiene ninguna, el director propone las primeras y el usuario elige cuáles guardar.
- **Filtro de la Home**: All / Projects / Ideas. Se recuerda la última opción. En los proyectos se muestra el avance de capítulos.
- **Talk to your mentor** (botón en el header del proyecto): chat libre con la IA sobre todo el proyecto. Recibe todos los capítulos con sus pasos y avance, About + Key decisions, notas, cosas a resolver y lecciones. Si sugiere agregar algo (capítulo, decisión, cosa a resolver, nota) lo manda en un bloque ```actions``` y el usuario toca Add/Skip en cada una. La charla se guarda en `chat` del proyecto (últimos 30 mensajes).
- **Voz (micrófono)**: botón 🎤 en los chats de IA (mentor, tutor, Develop idea, I'm stuck), en "Your work" del paso y en Brain dump. Con key: graba audio y Gemini lo transcribe (mezcla español/inglés, con puntuación, máx. 5 min); sin key: reconocimiento de voz del navegador si existe. Mientras graba, el campo se reemplaza por barras de audio en vivo (nivel real del micrófono) y no se puede escribir; ■ para y transcribe, y Send/Enter para, transcribe y envía. Si no llega sonido o no se entienden palabras, avisa con un mensaje claro.
- **Esperas de IA visibles:** todos los chats muestran puntitos animados, segundos transcurridos y Cancel; el campo y Send quedan bloqueados mientras la IA responde o mientras se transcribe la voz. Si cerrás el chat del mentor y lo reabrís, la respuesta en curso se sigue viendo. Si falla, el error se muestra y la pregunta vuelve a la caja.
- **Header de ideas/proyectos:** no se achica al scrollear (preferencia del autor). Muestra "Last edited …" como texto (no botón). "Turn back into a single idea" y "💬 Talk to your mentor" van a la derecha de la fila de etiquetas del header del proyecto (visibles sin scrollear).
- **Bloques colapsables** (columna derecha: Things to figure out, Notes, Sketches, References): clic en el título; colapsado muestra un resumen (barra "x/y figured out", cantidad de notas/bocetos/links). Arrancan plegados; se recuerdan los que abrís, por dispositivo (`ideary_expanded_v1`).
- **Sort notes** ("Sort into the project/plan"): elegís a dónde va cada nota (Key decision, What it is/Description, Things to figure out, borrar o dejarla). Con key, "Suggest" propone destinos en streaming: cada nota muestra debajo del selector un "* por qué" breve de la IA (se tacha si cambiás el destino); se ven ordenándose una por una con contador ("Sorted 3 of 30") y barra; el usuario confirma.
- **Help me decide** (en cada cosa a resolver): abre el chat del mentor (sirve en proyectos, capítulos e ideas) pidiendo 3–5 opciones con pros/contras. Cuando elegís, el mentor ofrece "Settle …": marca la cosa como resuelta, guarda la elección (`decision` en el ítem) y la suma a Key decisions del proyecto (en ideas sueltas, como nota "Decided: …").
- **Velocidad de IA:** para tareas rápidas (ordenar notas, transcribir, chats) se pide poco "thinking" al modelo (`thinkingConfig`); si el modelo no lo acepta, se reintenta sin. Ordenar notas va en tandas de 6 con progreso real y filas bloqueadas hasta que se ordenan.
- **Check chapter order** (antes "Check chapter order"): el director revisa el orden de los capítulos y propone mover o agregar capítulos, además de avisos. El usuario aplica o ignora cada sugerencia. La app valida la coherencia del orden (ver la sección 7).
- **Explain this stage**: en cada capítulo, la IA escribe una explicación de esa etapa con tono de profesor.
- **Change log con Undo**: un historial de los cambios hechos por la IA en cada idea. Los últimos 5 cambios de IA tienen un botón "↶ Undo" que devuelve la idea (y los capítulos, si es un proyecto) a como estaba antes. Los bocetos no se tocan.
- **Bocetos**: se puede dibujar en la app o subir una foto.
- **Notas fechadas**: funcionan como bitácora del proceso.
- **Cierre**: al terminar una idea se completa qué funcionó, qué no y qué harías distinto.
- **Sincronización con Google Drive** (opcional), con combinación de cambios entre dispositivos. Los guardados se agrupan: se suben ~2,5 s después del último cambio (o al salir de la app) y un chip muestra "Saving… / ✓ Saved". Si cerrás con algo pendiente, avisa.
- **References**: links por idea/capítulo/proyecto (`referencias: [{url, titulo, fecha}]`), con miniatura si es YouTube. "What should I look for?" pide a la IA búsquedas concretas (chips que abren YouTube/Google).
- **Lecciones de proyectos terminados**: lo escrito en el cierre (`cierre`) de ideas terminadas (misma categoría primero, hasta 3) se manda a Develop idea y al director para que avisen si repetís un error.
- **Share**: Print/Save as PDF, descargar una página .html autónoma, o copiar como texto. No hay link en vivo (no hay servidor): se comparte una copia.
- **Contador de uso de IA** en Settings (pedidos de hoy y tokens, por dispositivo; `ideary_ai_usage_v1`).
- **Today** (Home): los 1–3 próximos pasos de lo que está In progress (uno por proyecto), primero lo que vence antes y después lo último trabajado. Tocar uno abre ese paso con el tutor.
- **Fechas**: fecha objetivo opcional (`fechaObjetivo`, "YYYY-MM-DD") en ideas, proyectos y capítulos (badge 📅, avisa "soon"/"overdue"). Se elige con un calendario propio con estilo cuaderno que abre pegado a la píldora (atajos: In a week / In a month / End of month); la × en la píldora borra la fecha. "Last worked on" automático (`actualizado`, ISO) y 💤 en ideas sin cambios hace 3+ semanas.
- **Botón "Next step →"** flotante en celular: abre directo el próximo paso sin terminar con el tutor.
- **Tour guiado (coach marks)**: oscurece la app y deja iluminada solo la parte que explica, con una notita al lado (Back/Next/Skip, flechas del teclado, Esc). Tour de Home (9 pasos; el último pide tocar "+ New idea" de verdad) y tours cortos la primera vez que abrís una idea con plan y un proyecto. Se recuerdan los vistos (`ideary_tours_seen_v1`); "?" y "How it works" lo repiten. Reemplaza a la bienvenida en modals.
- **Intensidad del fondo** (0,25–1, por defecto 0,75): suaviza el mármol de la tapa y los renglones/márgenes. Se ajusta deslizando el cierre de la cartuchera: la posición del cierre ES la intensidad (izquierda del todo 25%, derecha del todo 100%), o con el slider de Settings, que tiene la misma pinta del cierre y va de 1 en 1 (`ideary_bg_intensity_v1`).
- **(Anterior) Bienvenida en 3 pasos** (qué es, cómo usar la IA con o sin key —con guía para sacar la key gratis— y conectar Drive). Se abre la primera vez y desde "?".
- **Ayudas "?"** al lado de Production plan, Brain dump/I'm stuck y Check chapter order.
- **Personalización**: tema Day/Night (Day por defecto; Night es una paleta marrón oscuro con letra crema), color de tapa del cuaderno y cartuchera, que es el header en celular.
- **Exportar e importar** respaldos en JSON.
- **Aviso de nueva versión y changelog** público ("What's new").

## 2. Cómo se usa

**Pantallas**
- **Home**: es la tapa del cuaderno, de mármol con el logo. Tiene:
  - un buscador;
  - las pestañas All / Projects / Ideas, que filtran las tarjetas de estado;
  - las tarjetas de estado con la cantidad de ideas de cada uno;
  - el botón "Create new idea" justo debajo del buscador (ya no hay post-it "How it works": el tour se repite con "?");
  - un aviso para conectar Drive si no hay sesión.
- **Sidebar**: es el índice del cuaderno. Incluye:
  - Home, "+ New idea", "?" (guía), Connect Google Drive y Settings;
  - las categorías, con sus ideas debajo;
  - los proyectos con un ícono ▤. Sus capítulos se despliegan con ▸/▾ y solo se abren solos los del proyecto en el que estás;
  - Trash;
  - la versión y "What's new".

  En celular la sidebar es un menú lateral.
- **Header**: es una cartuchera con cierre. El tirador del cierre funciona como slider de intensidad del fondo.
- **Vista de idea**:
  - **Arriba**, una tarjeta fija con cinta y lomo de color. Muestra el título y los botones Edit (lápiz), Develop idea (marcador) y Erase (goma). Al scrollear se achica.
  - **En desktop hay dos columnas**:
    - a la izquierda, Progress, Production plan (fases y pasos), Brain dump e I'm stuck;
    - a la derecha, Description, Notes, Things to figure out, Sketches y Change log.
  - **En celular**, todo va apilado en una sola columna.
- **Vista de proyecto**:
  - About dividido en "What it is" (la descripción) y "Key decisions" (lista editable: Enter para agregar, clic para editar, × para borrar). Un solo "View more / View less" pliega las dos columnas juntas (plegado tiene una altura fija, la misma que el bloque con poco contenido, con fundido abajo; el botón solo aparece si hay más contenido);
  - Next up;
  - el muro de capítulos (post-its que se pueden reordenar con ← →, más "New chapter");
  - Check chapter order;
  - a la derecha, Things to figure out, Notes, Sketches y Change log;
  - el link "Turn back into a single idea".
- **Vista de capítulo**: es igual a una idea. Además tiene:
  - el link para volver al proyecto;
  - la etiqueta "Chapter X of N";
  - la navegación al capítulo anterior y al siguiente;
  - el bloque "What this stage is about".
- **Modales**: New idea, Edit (con campos o con JSON), Develop idea (chat o prompt para copiar), el asistente para convertir en proyecto, Settings, How it works y What's new.

**Flujos principales**
1. **Crear una idea:** +, completar los datos y Develop idea. La IA arma el plan y el usuario va tildando pasos.
2. **Pasos:** el checkbox tiene tres estados: vacío, empezado (medio lleno) y hecho.
3. **Convertir una idea en proyecto:**
   1. Turn into project abre el asistente.
   2. Se ve una animación de los post-its y la estrella.
   3. El director revisa el orden y el usuario aplica u omite cada sugerencia.
   4. Se abre la página del proyecto.
4. **Sin key de Gemini:** todas las funciones de IA arman un prompt para copiar en cualquier IA. El usuario pega la respuesta en JSON y la app la repara si viene mal formada.

## 3. Diseño

**Estética:** un cuaderno escolar tipo *composition notebook*:
- papel crema con renglones y línea roja de margen;
- tapa marmolada en la home;
- sidebar como índice, con espiral;
- superficies como fichas, post-its y cinta washi;
- botones con forma de lápiz, marcador y goma;
- en celular, el header es una cartuchera con cierre.

Todo tiene un aire hecho a mano y algo rotado.

**Tipografías**
- **Patrick Hand** (`--hand`, `--serif`): títulos y textos manuscritos.
- **Henny Penny** (`--logo-font`): logo.
- **Inter / sistema** (`--sans`): texto de lectura.
- **JetBrains Mono** (`--mono`): JSON y metadatos.

**Paleta (Day)**
- tinta `#1f2430`;
- birome azul `--pen #2b4fa8`;
- papel `#fbf9f1`;
- ficha `#fffefa`;
- líneas `#e4dfcf`;
- renglón `rgba(84,130,190,.22)`;
- margen `rgba(220,90,90,.55)`;
- post-it `#fff3a8` (y rosa `#ffd9df`);
- cinta `rgba(236,214,150,.72)` (y celeste `rgba(160,196,232,.72)`);
- tapa `#121212`.

**Paleta (Night, "lámpara de escritorio")**
- tinta crema `#f1e6d2`;
- papel nogal `#241b14`;
- ficha `#2f241b`;
- líneas `#463627`;
- birome ámbar `#e6b47c` (con cartuchera de color, una versión clara de ese color);
- post-it `#5a4a24`.

**Color principal:** `--pen` sale de `--brand`, que depende de la cartuchera elegida (`html[data-case]`): mint, checker, stripes, polka, pencils, coral, black o leather. Las tapas pueden ser black, white, blue, green, red, purple o yellow.

**Reglas a respetar**
- Toda UI nueva sigue la estética del cuaderno y funciona en Day y Night.
- Tiene que funcionar a 390px de ancho sin scroll horizontal.
- La vista de idea en desktop mantiene las dos columnas.
- El texto de la UI está en inglés. La IA responde en el idioma de cada idea.
- Los contenidos se alinean a la izquierda con los bordes de los bloques. El autor es exigente con esto.
- Nada de scrolls anidados que dejen contenido inaccesible. La columna derecha queda fija solo si entra en pantalla.

## 4. Datos

**Sin cuenta:** todo queda en el `localStorage` del navegador.

**Con Google Drive:** las ideas viven solo en el Drive del usuario y en memoria. Se usa el permiso `drive.file`, así que la app solo ve los archivos que crea ella misma.

| Qué | Dónde / clave |
|---|---|
| Ideas sin cuenta | `localStorage` → `ideary_cache_v1` |
| Ideas con cuenta | Drive → `ideary-data.json` |
| Ajustes con cuenta (tapa, cartuchera, key de Gemini) | Drive → `ideary-settings.json` |
| Caché de Drive (para seguir funcionando mientras se renueva el token) | `ideary_drive_cache_v1` (guarda ideas, base de sincronización y pendientes) |
| Sesión de Drive y token | `ideary_drive_session_v1`, `ideary_gtoken_v1` |
| Key y modelo de Gemini | `ideary_gemini_key_v1`, `ideary_gemini_model_v1` |
| Tapa, cartuchera, tema | `ideary_cover_v1`, `ideary_case_v1`, `ideas_producciones_tema` |
| Varios | `ideary_tours_seen_v1`, `ideary_bg_intensity_v1`, `ideary_expanded_v1`, `ideary_ai_usage_v1`, `ideary_home_filter_v1`, `ideary_view`, `ideary_howto_seen_v1`, `ideary_install_banner_dismissed`, `ideary_zip_x` (posición del cierre) |

Las claves viejas `artdeas_*` y los archivos `artdeas-*` se migran solos la primera vez que se carga la app.

**Sincronización entre dispositivos:** cada dispositivo recuerda cómo estaba Drive la última vez que sincronizó. Al guardar, vuelve a leer Drive y combina los cambios: ganan las ideas que cambió ese dispositivo y el resto se toma de Drive. Al volver a la app, trae los cambios de los otros dispositivos.

**Estructura:** un array de ideas. Los nombres de campo están en español y **no se pueden renombrar**, porque los datos existentes dependen de ellos.

```json
[
  {
    "id": "i_1712345678",
    "titulo": "Silla de madera",
    "categoria": "Carpintería",
    "estado": "en-curso",
    "descripcion": "Una silla simple de pino para el balcón.",
    "notas": [{ "texto": "Comprar lija 120", "fecha": "2026-10-10T14:00:00.000Z" }],
    "fases": [
      {
        "nombre": "Diseño",
        "estado": "done",
        "pasos": [
          { "texto": "Medir la altura del asiento", "explicacion": "Unos 45 cm desde el piso.", "hecho": 2 },
          { "texto": "Dibujar el plano", "hecho": 1, "trabajo": "Boceto en hoja A4", "chat": [] }
        ]
      }
    ],
    "cosasAResolver": [{ "texto": "¿Qué barniz uso?", "resuelto": false }],
    "bocetos": [{ "src": "data:image/png;base64,...", "fecha": "2026-10-11T10:00:00.000Z" }],
    "referencias": [{ "url": "https://www.youtube.com/watch?v=xxxx", "titulo": "Tutorial de ensamblado", "fecha": "2026-10-12T09:00:00.000Z" }],
    "fechaObjetivo": "2026-11-30",
    "actualizado": "2026-10-12T09:00:00.000Z",
    "historial": [{ "fecha": "2026-10-12T09:00:00.000Z", "fuente": "Brain dump", "cambios": ["Added phase \"Lijado\""] }]
  },
  {
    "id": "p_1",
    "tipo": "proyecto",
    "titulo": "Corto animado",
    "categoria": "Animación",
    "estado": "en-curso",
    "descripcion": "…",
    "decisiones": [{ "texto": "Software: Blender" }],
    "sugerencias": [],
    "_fasesOriginales": []
  },
  {
    "id": "c_1",
    "proyectoId": "p_1",
    "orden": 1,
    "titulo": "Guion",
    "categoria": "Animación",
    "estado": "idea",
    "fases": []
  }
]
```

**Valores de los campos**
- **`estado`:** `idea` | `en-curso` | `pausada` | `descartada` | `completada` | `eliminada`. Este último significa que está en la papelera, con `_deletedAt` y `_prevEstado`.
- **`hecho`:** 1 = empezado, 2 = hecho.
- **Otros campos opcionales:** `cierre: {funciono, noFunciono, distinto, fecha}`.
- **Proyectos y capítulos:**
  - un proyecto tiene `tipo: "proyecto"`;
  - un capítulo es una idea con `proyectoId` y `orden`;
  - al borrar un proyecto, sus capítulos se van a la papelera marcados con `_trashedWithProject`.

## 5. IA

- **Qué usa:** Google Gemini, con la key de cada usuario. El modelo se elige al usarla: el "flash" más nuevo que tenga habilitado esa key.
- **Para qué la usa:** Develop idea (chat), Brain dump, I'm stuck, el tutor de cada paso, el director de proyectos y "Explain this stage". En todas, si la idea pertenece a un proyecto, se envían las Key decisions como reglas que no se pueden contradecir (`projAbout()`).
- **Dónde está la key:** en el navegador (`ideary_gemini_key_v1`) y, si hay sesión, en `ideary-settings.json` dentro del Drive del usuario. Nunca se registra en logs ni se manda a otro lugar que no sea la API de Google.
- **Sin key:** cada función arma un prompt para copiar en cualquier IA y acepta la respuesta en JSON. `parseJsonLenient()` la repara, así que el usuario nunca tiene que arreglar JSON a mano.
- **Robustez:**
  - timeout de 90 s;
  - si el servicio está saturado (503), reintenta con la variante `-flash-lite`;
  - muestra mensajes claros si se agotó la cuota (429) o si la key es inválida.
- **Rol de la IA:** actúa como un veterano del rubro, por ejemplo un director en un corto o un chef en una receta. Guía como un profesor y no decide por el usuario.

## 6. Publicación

- **Repo:** `ideary-app/ideary-app.github.io`, en la organización de GitHub `ideary-app`, rama `main`.
- **Hosting:** GitHub Pages en **https://ideary-app.github.io/**.
- **Archivos:** `index.html`, que es toda la app con HTML, CSS y JS inline, más `privacy.html`, `terms.html` y este `CONTEXTO.md`.
- **Cómo se publica:** editar `index.html`, actualizar `DEPLOY_TIMESTAMP` y hacer push a `main`. GitHub Pages lo publica solo. La app compara `DEPLOY_TIMESTAMP` con el archivo publicado para mostrar el aviso "New version available".
- **Changelog:** los cambios visibles para el usuario se agregan a `CHANGELOG_DATA` y se sube la versión que se ve en la sidebar.
- **Google OAuth:** el client ID de Google está en el código (`GOOGLE_CLIENT_ID`), con permiso `drive.file` y email.

## 7. Decisiones tomadas (y por qué)

- **Day es el tema por defecto** (no se sigue el modo oscuro del sistema). El autor prefiere Day y pidió el Night en tonos marrones cálidos, no violeta/azul.
- **Guardado agrupado en vez de inmediato:** menos subidas del archivo entero; mientras tanto se guarda una copia en la caché local de Drive.
- **Todo en un solo archivo de datos** (`ideary-data.json`, bocetos incluidos): el autor prefiere no partirlo en varios archivos para evitar complicaciones.

- **Un solo archivo HTML y sin backend:** es simple de publicar en Pages y no junta datos de nadie.
- **Campos en español que no se renombran:** los datos guardados por los usuarios dependen de esos nombres.
- **Con Drive conectado, las ideas no se guardan en `localStorage`:** así no quedan visibles para la próxima persona que use el mismo navegador.
- **Sincronización con combinación de cambios, no "el último guarda todo":** antes, un celular con una copia vieja pisaba cambios hechos en la compu y un proyecto volvía a ser una idea.
- **El director valida el orden en la app, no solo en la IA:** el orden incoherente arruinaría el propósito de la app (por ejemplo, tapizar una silla antes de hacerle las patas). Funciona así:
  - la IA tiene que declarar de qué depende cada capítulo;
  - la app reordena lo que esté fuera de orden, corrige agregados mal ubicados y descarta las sugerencias incoherentes;
  - los avisos ("Heads-up") nunca cambian nada solos.
- **Key decisions como reglas fijas para la IA:** evitan que la IA se vaya por las ramas o contradiga lo ya definido. La IA puede proponerlas, pero solo se guardan si el usuario las acepta.
- **La IA sugiere y el usuario decide:** cada cambio del director se aplica o se ignora uno por uno. Los cambios de la IA quedan en el Change log.
- **Los capítulos no aparecen sueltos en la Home:** solo se ven dentro de su proyecto o en la sidebar debajo del proyecto.
- **La lista de ideas por defecto (`IDEAS_DEFAULT`) queda vacía:** la app es pública y no debe traer datos personales de nadie.
- **Los mensajes de error de la IA son claros, y la conversión a proyecto no depende de la IA:** el proyecto se crea igual aunque Gemini esté saturado.
- **Commits de Claude:** llevan el trailer `Co-Authored-By` y `Claude-Session`.

## 8. Pendientes e ideas a futuro

- **Integración con el hub:** solo como acceso desde el hub común. Sin compartir datos.
- **Respaldo automático** en Drive (descartado por ahora por el autor).
- **Link en vivo para compartir:** requeriría un servidor; hoy se comparte una copia (PDF, página .html o texto).
- **Regla de diseño de superficies:** fichas (bloques con cinta) para información; post-its (amarillo/rosa) para lo que escribe el usuario (notas, cosas a resolver, capítulos); cinta solo en elementos destacados. Respetarla en UI nueva.
- **Regla de mantenimiento:** cada cambio de la app tiene que actualizar este `CONTEXTO.md` en el mismo commit.

- **Home:** el aviso "Keep your ideas safe" (sin Drive) va a la derecha de la tarjeta del logo, que queda centrada; en pantallas angostas va debajo del logo, arriba del buscador.
- **Sidebar:** el anillado del cuaderno va a la izquierda.

- **Cartucheras (rediseño):** Pencils con lápices enteros (sin cortes); Coral con dibujitos sueltos en un patrón largo poco repetitivo; Brown leather y Low-profile black con textura de cuero en relieve; Checker, Mint stars y Rainbow con patrón más grande en desktop (Rainbow con franjas más gruesas).

- **Mobile:** los "?" de ayuda se abren con un toque y su globo se posiciona por JS para no salirse de la pantalla. "Description"/"What this stage is about" no se pliegan. Hay un script de auditoría (Playwright, 360/390px) que recorre todas las pantallas y modales buscando elementos fuera de pantalla, botones cortados y títulos rotos; correrlo antes de publicar cambios de UI.

- **Adjuntos (imágenes y archivos de texto):** en cada paso, pestaña "My work" → "📎 Add image or file" (imágenes achicadas a 1600px JPEG; texto .txt/.md/.csv/.json/.srt/.fountain hasta 120 KB) guardados en el paso (`adjuntos: [{tipo:"img"|"texto", nombre, src|texto, fecha}]`), dentro del archivo único. El tutor recibe el texto y hasta 4 imágenes (Gemini multimodal). En el chat del mentor hay 📎: la IA ve lo adjuntado y puede ofrecer "archivar" (`{"tipo":"archivar","archivo","paso"}`) para guardarlo en el paso que corresponde; si no encuentra paso, va a Images (imagen) o Notes (texto). Formatos propietarios (ej. PureRef .pur) no se leen: exportar una imagen.
- **Images** (antes "Sketches"): dibujos e imágenes propias de la idea + las imágenes adjuntas a sus pasos (marcadas 📎 con el nombre del paso; tocar abre la imagen en el visor, con botón "Keep working on this step →"). Regla para el usuario: subí la imagen donde estés trabajando (el paso); aparece también en Images.
- **Workspace del paso:** dos pestañas, "✏️ My work" (texto + adjuntos + Save / Save & mark done) y "💬 Ask the tutor" (chat; "+ Add to my work" pasa la respuesta a My work).
- **Header en desktop:** logo a la izquierda; buscador y "+" en el centro; "?" (tour) y Settings a la derecha (en desktop esos botones salen de la sidebar).
- **Tour vs. Drive:** el tour espera a que Drive termine de cargar (y no aparece con el banner de reconexión). Los tours vistos y la intensidad del fondo se guardan también en `ideary-settings.json`, así no se repiten en otros dispositivos.

- **Visor de imágenes:** header arriba con nombre y aviso de calidad ("Preview · 4096×… px — the original is 20000×11000 px"), a la derecha los controles (− % + Fit), "⬇ Download full res" (baja el original), Erase si corresponde y la ✕ a la derecha de todo. Abajo a la derecha flota "Keep working on this step →" cuando la imagen viene de un paso. Zoom con rueda / pellizco / doble toque, arrastrar para moverse, Esc cierra.

- **Almacenamiento de imágenes (desde 1.4.0):** las imágenes ya NO van dentro del JSON. Cada imagen es un objeto `{ref, driveId?, fecha, ...}` (en `bocetos`, `adjuntos` de pasos y `adj` del chat).
  - Con Drive: carpeta **`Ideary/`** en el Drive del usuario con `ideary-data.json`, `ideary-settings.json` y la subcarpeta **`images/`** (un archivo por imagen, `<ref>.jpg|png`). Se cachean en IndexedDB.
  - Sin Drive: los archivos van a IndexedDB (`ideary_images`), con lugar para cientos de MB; el JSON en localStorage queda liviano.
  - Al conectar Drive, las imágenes locales se suben solas. Las imágenes viejas guardadas como data URL (`src`) se migran automáticamente.
  - Calidad: si la imagen mide hasta 4096px (y pesa hasta 15 MB) se guarda tal cual. Si es más grande, la app usa una **preview de 4096px** (JPEG 0,9) y guarda además el **original intacto** (`origRef` en IndexedDB / `origDriveId` en `Ideary/images`, con `origW`/`origH`). A la IA se le manda una copia de 1280px.
  - Al borrar una imagen se borra también de IndexedDB y de Drive (con reintentos; si se borró mientras se subía, se borra al terminar la subida). Además hay una **limpieza automática**: cada ~10 min (tras sincronizar) se borran de `Ideary/images` los archivos que ninguna idea usa y que tienen más de 15 min (cubre ideas borradas, papelera vaciada, borrados fallidos).
  - Imágenes de más de 4,5 MB se suben a Drive con subida "resumable" (la simple corta en 5 MB).
- **Backups:** "Backup / Import" ofrece **ZIP** (`ideas.json` + carpeta `images/`, calidad completa) o **un solo JSON** con las imágenes adentro como texto (data URL). Import acepta los dos (o pegar el JSON).

- **Gemini ocupado (503):** `geminiGenerate` reintenta hasta 3 veces con espera (2s, 5s, 9s), alternando con el modelo `-lite` **solo si existe** para esa key (`geminiAvailable`, de ListModels; si igual da 404 vuelve al modelo normal); si igual falla, el mensaje muestra lo que respondió Google.

- **Mentor más involucrado:** cuando contás una idea suelta, el mentor propone dónde va: acción `nota` con `paso` (se agrega al "trabajo" de ese paso con 💡) o `capitulo` (nota del capítulo). Las key decisions quedan para cosas decididas.
- **Respuestas en streaming:** `geminiGenerate(..., onChunk)` usa `streamGenerateContent?alt=sse`; el mentor muestra el texto mientras llega y usa thinking `minimal` en modelos flash 3+.
- Si el streaming falla por red, `geminiGenerate` reintenta una vez sin streaming; el error muestra el motivo técnico.
- **Gemini ocupado:** si un modelo responde 'high demand' se marca ocupado 2 min (`geminiBusy`) y se prueba otro modelo flash/flash-lite disponible para la key (`geminiAltModel`, más nuevo primero), hasta 4 intentos.
- **Cuota (429):** la cuota gratis es por modelo; si uno da 429 se evita 1 hora y se prueba otro modelo disponible. El aviso de cuota solo sale si se agotaron todos.
- **Notas de voz:** la transcripción ahora pasa por `geminiGenerate` (antes tenía su propio fetch sin reintentos ni cambio de modelo); el audio va como `inlineData`.

## Regla: la IA tiene que estar siempre usable
Pedido de Tomas: todo lo que usa IA tiene que adaptarse solo a los cambios de Gemini y, si de verdad no hay forma, decirlo claro.
- **Todas** las llamadas a Gemini pasan por `geminiGenerate` (chat, mentor, voz, ordenar notas…). Nunca hacer un `fetch` propio a Gemini: se pierden los fallbacks.
- El modelo se re-elige solo: `geminiResolveModel` revisa la lista de modelos de Google **una vez por día** (toma el flash más nuevo) y enseguida si el modelo da 404 / "not found".
- Modelo saturado (503) → otro modelo; sin cuota (429) → otro modelo; error 400 raro (Google cambió un parámetro) → reintenta con el pedido más simple; cualquier otro error del modelo → refresca la lista y prueba otro.
- Si no queda nada que funcione, el mensaje dice qué contestó Google y que es del lado de Google, en vez de un error críptico.
- Al agregar una función nueva con IA: usar `geminiGenerate` y probarla con un mock de 503/429/404.
- **Nada se queda colgado:** cada intento a un modelo tiene 40s para empezar a responder; si no, se marca trabado 5 min y se prueba otro. Toda la cadena de reintentos tiene un tope de ~150s y después muestra un mensaje claro.
- **Chat (mentor y tutor del paso):** composer tipo píldora (📎 · texto · 🎤 · enviar ↑), en mobile el modal ocupa toda la pantalla; abre abajo de todo y tiene botón ↓ (`jumpBottom`/`watchJump`). Las sugerencias del mentor tienen botones en orden **Add · Edit · Skip**. Edit vuelve editable el mismo texto de la sugerencia (contenteditable, sin campo duplicado abajo); Enter o "Save & add" lo guarda, Esc cancela (`pcEdit`, `pcSaveEdit`).
- **Elección de modelo (estructural):** `geminiCandidates()` arma la lista completa de modelos de texto de la key, en orden: flash estable más nuevo → `gemini-flash-latest` → flash-lite → previews → **Gemma** (cuota gratis aparte y mucho más grande; sin system instruction ni thinking, las reglas van en el primer mensaje). El modelo que respondió último queda guardado (`ideary_gemini_lastgood`) y se usa primero durante 30 min. Hasta 8 modelos por pedido.
- **Respaldo opcional Groq:** Settings → AI → "Backup AI (optional)". `geminiGenerate` es ahora un wrapper: prueba `geminiCore` (todo lo de Gemini) y si falla y hay `groqKey`, usa `groqGenerate` (chat completions OpenAI-compatible; visión con Llama 4 si hay imágenes; voz con Whisper vía `/audio/transcriptions`). Si todos los Gemini ya están marcados ocupados, va directo a Groq. La key se guarda en localStorage y en el settings de Drive (`groqKey`).
- **Mentor = asistente:** además de notas/decisiones/etc., puede proponer `renombrar`, `descripcion`, `agregar_paso`, `estado_paso`, `fecha`. Regla en el prompt: nunca dice "lo hice"; los cambios solo pasan por acciones que el usuario confirma (Add / Edit / Skip).
- **Pendientes:** `pendientes: [{texto, fecha, hecho?}]` en la raíz (proyecto o idea suelta; los capítulos usan el del proyecto, `pendRoot`). Se agregan/tachan desde el mentor (acciones `pendiente` / `pendiente_hecho`) y van en el contexto como PENDING. Sin sección propia por ahora (decisión de Tomas: si se acumulan, se hace una).
- Fix: después de mandar una nota de voz el botón del mic quedaba deshabilitado (el unlock de `lockComposer` restauraba un `disabled` viejo). `micUi` ahora bloquea/desbloquea antes de tocar el botón.
- **Formato de respuestas IA:** `mdLite()` renderiza markdown simple (títulos, negrita, cursiva, listas, ---) en los chats del mentor y del tutor, de forma segura (escapa todo antes).
- **Botones que faltaban:** `splitActions` acepta el bloque de acciones en cualquier lugar (y ```json con "tipo"). Si el mentor habla de "tocá Agregar" pero no mandó acciones, se hace un segundo pedido corto solo por el bloque.
- **Mentor = compañero de trabajo completo (v1.6.0):** acciones nuevas `mover_capitulo`, `borrar_capitulo`, `editar_paso`, `borrar_paso`, `mover_paso`, `editar` / `borrar` (objeto nota | decision | resolver | pendiente). Hasta 25 acciones por respuesta. El prompt le dice que puede reestructurar todo y que si el usuario aclara ("no me refería a eso") corrija lo que agregó antes. Desde un capítulo ve el proyecto entero.
- **Deshacer del mentor:** antes del primer cambio aplicado de una respuesta se guarda una foto del proyecto entero (raíz + capítulos, sin chat/historial/imágenes) en `chat[k].undo` (`mentorSnapshot`). "↶ Undo these changes" (`pcUndo`) restaura todo; si hubo cambios del mentor posteriores, avisa que se deshacen también. Se guardan fotos de las últimas 5 respuestas. "Add all N" (`pcAddAll`) aplica todo de una.
- **Regla: los botones del mentor tienen que aparecer siempre.** Tres capas: (1) el prompt dice que sin bloque de acciones no hay botones y que es obligatorio si menciona agregar; (2) si la respuesta habla de cambios (`MENTOR_PROPOSES`) y no trae acciones (o el JSON vino roto/cortado — `salvageActions` rescata los objetos completos), se hace un segundo pedido solo de acciones (`mentorExtractActions`); (3) si una respuesta habla de cambios y aun así quedó sin botones, se muestra un botón grande "👉 Tap here to see the changes and add them" (`pcFetchActions`); las respuestas de charla normal no muestran nada. Así nunca hay que copiar y reenviar lo que dijo.
- **Cajas de chat (mentor, tutor del paso, chat de idea nueva, "stuck"):** son `textarea.chat-ta`; **Enter hace salto de línea**, se manda con el botón (o Ctrl/⌘+Enter) y la caja crece con el texto hasta ~160px (`growChat`).
- **Scroll mientras escribe el mentor:** el chat sigue el texto solo si estás abajo de todo; si subís para leer, se queda donde estás y aparece la ↓ para volver (como en Claude). Al mandar un mensaje sí baja.

## Cuadernos (v1.7.0)
- Idea de Tomas (inspirada en GoodNotes): un **cuaderno** agrupa proyectos e ideas (ej. su serie de cortos). Las categorías siguen existiendo.
- Datos: item en `IDEAS` con `tipo:"cuaderno"`, `estado:"cuaderno"`, `titulo`, `descripcion`, `color`, `decisiones` (= reglas del cuaderno), `secciones:[{id,nombre}]`, `notas`, `chat`. Los proyectos/ideas apuntan con `cuadernoId` (+ `seccionId`). Así se sincroniza con Drive sin cambios. `isNotebook()` los excluye de listas, categorías, contadores y búsqueda.
- Vista `view="cuaderno"` (`renderNotebookView`): tapa con color, nombre y descripción editables, reglas, secciones (separadores visuales: renombrar, ↑↓, borrar), tarjetas con progreso y menú ⋯ (mover de sección / sacar), "+ Add a project or idea", "+ Add a section".
- Home: estante de tapas arriba (`notebookShelfHtml`), sidebar con sección Notebooks. Categoría → "📓 Turn into a notebook" (`categoryToNotebook`). En cada proyecto/idea hay un badge para elegir/cambiar cuaderno o crear uno.
- Mentor: el del cuaderno ve todo lo de adentro (`notebookContextText`); el de cada proyecto recibe nombre, descripción, reglas y los otros proyectos del cuaderno (`notebookContextFor`).
- Borrar un cuaderno NO borra lo de adentro. `showPrompt()` nuevo para pedir textos.
- **Deshacer una sola sugerencia del mentor:** cada acción aplicada guarda su foto (`a.snap`, `a.seq`; solo las 15 más recientes). "↶ Undo" al lado de "✓ Added" (`pcUndoOne`) vuelve el proyecto a antes de ese cambio; si después se agregaron otros, avisa y los deshace también. Lo deshecho vuelve a quedar pendiente (Add / Edit / Skip) para poder re-agregarlo.
- **Varias categorías por item:** `categoria` sigue siendo la principal; `categoriasExtra: []` suma otras (`itemCats`, `hasCat`). En el detalle: badges de cada categoría (tocás y abrís la categoría), × para sacar las extra y "＋ category" (`addExtraCat`, `showPrompt` con sugerencias). El item aparece en la página de cada una de sus categorías y en la búsqueda.
- **Sidebar:** lo que está dentro de un cuaderno ya NO aparece bajo su categoría en el sidebar; aparece bajo el cuaderno. Categorías que quedan vacías se ocultan del sidebar. La página de la categoría y la búsqueda sí lo siguen mostrando (la búsqueda también encuentra por nombre de cuaderno).
- **Look de cuadernos:** tapa con el elástico a la derecha (lomo a la izquierda). Adentro de un cuaderno el fondo de la página es el color de la tapa, oscuro y desaturado (`--nb-page` en body, `body[data-view="cuaderno"]`), y cada proyecto/idea es un pedazo de hoja apenas girado con sombra.
- **Estante de cuadernos (home):** es una biblioteca de madera en colores lisos, sin textura (pedido de Tomas): marco, fondo oscuro, los cuadernos parados sobre una tabla, y la etiqueta "Notebooks" como un papelito pegado.
- Tapas de cuadernos: el título nunca corta una palabra; si una palabra no entra, se achica la letra (`fitCoverTitles`, corre después de cada render).
- **Crear con la IA (v1.8.0):** en "New idea" arriba de todo hay un botón grande "💬 Just tell the AI about it" que abre `nc-overlay`. Es un chat (misma caja que el mentor, con mic) donde contás la idea; la IA pregunta lo justo y propone con un bloque ```crear {titulo, categoria, descripcion, proyecto, capitulos|fases, decisiones, resolver, notas, cuaderno}```. Se muestra como tarjeta con "✓ Create it"; si pedís cambios manda la tarjeta actualizada (las viejas quedan atenuadas). `ncCreate` arma la idea o el proyecto con capítulos y copia la conversación al chat del mentor de ese proyecto. El borrador se guarda en localStorage (`ideary_newchat_v1`) para no perderlo; "Start over" lo limpia. Si la IA habla del plan sin mandarlo aparece "👉 Show me how it would look" (`ncAskPlan`).
- **Cancelar grabación:** la barra de grabación tiene una × (`cancelMic`) que corta y descarta el audio; si ya se estaba transcribiendo, el resultado se ignora.
- Fix: las cajas de chat que son `form-input` ("I'm stuck", chat de Gemini) quedaban aplastadas porque `growChat` medía altura 0 con el modal cerrado. Ahora si está vacía o escondida deja la altura del CSS (mínimo 42px). Revisados todos los modales en celu y compu.
- **Cartuchera "Your color":** estilo `custom`, liso como la negra pero del color que elijas (8 presets + selector libre). Color en `--cc` (localStorage `ideary_case_color_v1` y settings de Drive `caseColor`). Se calcula si es claro u oscuro (`data-cc-tone`) para el contraste del header en celu; el color de acento de la app (`--brand`) sale del mismo color.
- **Del tutor del paso al plan:** en "Ask the tutor" hay un botón "🛠 Update the plan with this conversation" (`stepToMentor`; resaltado cuando la última respuesta habla de cambios). Pasa la conversación al mentor del capítulo/idea como contexto oculto (`pcSend(text, extra)` → `chat[k].ctx`) y el mentor propone todos los cambios con Add / Edit / Skip / Undo. El tutor sabe que no puede cambiar el plan y avisa que se use ese botón.
- **Settings:** header fijo (sticky) con la ×; se cierra tocando afuera. Regla general de modales: solo cierra si el toque EMPIEZA y termina en el fondo (arrastrar un slider fuera de la caja no lo cierra). El "Any color" es un selector propio (no el nativo, que en iPhone/Android se cerraba al arrastrar): 3 sliders (color, intensidad, claro/oscuro) con vista previa (`ccPanelHtml`, `ccSlide`), que no re-renderizan mientras arrastrás.
- **References = un solo lugar para links (tuyos y de la IA):** "🔎 Find for where I am" (`findResources`) busca recursos para dónde estás y los suma a `referencias` con `ai:true`, `paso`, `porque` (se ven con ✨ "For “paso” — por qué"). Los que pegás vos se muestran igual, como píldoras con miniatura/título/autor. El bloque "Resources" separado ya no existe; lo viejo (`recursos`) se migra solo (`migrateResToRefs`). Solo se confía en una URL de la IA si su sitio salió en la búsqueda real de Google; si no, abre una búsqueda.
- **Develop idea:** "Or talk to your mentor here" ahora abre el chat del mentor (el mismo de todos lados: streaming, formato, botones Add/Edit/Undo, conversación guardada). El chat viejo "Chat with Gemini" ya no se usa. Si la idea no tiene plan, el mentor arranca con chips: "Build the full plan from scratch", "Interview me…", etc.
- **Conversations (hub):** en el sidebar "💬 Conversations" abre `chats-overlay` con todas las charlas (mentor de cada idea/capítulo/proyecto, mentor del cuaderno, tutor de cada paso), ordenadas por la última actividad (los mensajes nuevos guardan `t`). Buscador que mira dentro de los mensajes y muestra el fragmento resaltado; tocás y vuelve a esa conversación.
- **Cuota de búsqueda web:** la búsqueda de Google (grounding) tiene una cuota gratis aparte y mucho más chica. Si da 429/403/400 por la búsqueda, se repite el pedido SIN búsqueda (no marca el modelo como sin cuota para el resto de la app) y se deja de intentar buscar por 3 h (`geminiSearchOffUntil`). Sin búsqueda, los recursos salen como links a búsquedas de Google/YouTube y se avisa.
- **Conversations filtradas:** en el header de cada cuaderno, proyecto, idea y capítulo hay "🗂 Conversations N" (`chatsBtnHtml`, solo si hay charlas) que abre el mismo hub filtrado a ese lugar y todo lo que tiene adentro (`openChats(scopeId)`, `inScope`): cuaderno → sus proyectos, capítulos y pasos; proyecto → capítulos y pasos; idea/capítulo → sus pasos. Link "see all" para ver todas. Las ideas y capítulos sueltos también tienen ahora "💬 Talk to your mentor" en el header.
- **Previews de links en References:** al pegar un link se busca título, autor/canal, sitio y miniatura (`fetchLinkPreview`: YouTube/Vimeo/etc. vía noembed.com, el resto vía api.microlink.io gratis con límite diario). Se muestra como píldora clickeable (miniatura + título + autor · sitio) que abre el link; ✎ agrega una nota propia (queda como título, con el título original abajo), × borra. Los links viejos se completan solos al mostrarse (una vez; `r.meta`).
- **Foco de Find resources:** busca solo para dónde estás ahora: el capítulo actual (el que tiene un paso en curso, o el primero con pasos sin hacer) y sus próximos 3 pasos. El prompt prohíbe recursos de etapas posteriores (ej. texturas cuando estás diseñando personajes).
- **References acepta de todo:** links (píldora con preview), **texto** (un párrafo: Enter agrega, Shift+Enter baja de renglón; ✎ edita en un cuadro grande), **imágenes** (miniatura, abre el visor con descarga full res) y **cualquier archivo/PDF** hasta 25 MB (📎; se guardan como las imágenes: IndexedDB + `Ideary/images` en Drive, `allImageObjs` incluye `referencias` con `ref`). Al borrar uno se borra el archivo (`forgetImage`).
- **"💡 What should I research?"** (vuelve, junto a "🔎 Find links for me" en References): propone búsquedas concretas para los pasos actuales; quedan guardadas (`idea.busquedas`) en un recuadro "Worth searching", cada una con × y un "Clear" para borrarlas todas.
- **Miniatura de respaldo en References:** si un link o archivo no tiene imagen de preview, ocupa el mismo lugar un dibujito monocromo sutil según qué es (video, artículo, imagen, curso, herramienta, libro, búsqueda, PDF, archivo, web; `refKind`, `refThumbPlaceholder`) con el ícono del sitio en una esquina (favicon de Google, gratis). Sin gastar créditos.
- Links de búsqueda de la IA: muestran el dibujo de lo que se busca (video, libro, curso, consejo de reclutador, ejemplos…) con una lupita en la esquina, y abajo "Video · YouTube · search on YouTube". La lupa grande queda solo si no se sabe qué es.
- **Inicio más limpio:** un solo buscador (el del header; se sacó el del cartel). Los tableros de estado solo aparecen si tienen algo (nada de "0 · No ideas yet"), y el filtro All/Projects/Ideas se esconde si no hay ideas.

## App instalable (PWA, v1.11.0)
- Archivos nuevos en la raíz: `manifest.webmanifest` (nombre, colores, íconos), `sw.js` (service worker), `icon-192.png`, `icon-512.png`, `icon-maskable-*.png`, `apple-touch-icon.png`.
- `sw.js`: la página va **network first** (las versiones nuevas llegan enseguida; sin internet usa la copia guardada); los archivos propios estáticos, cache first. **Nada de otros dominios** (Drive, Gemini, fuentes, previews) pasa por el cache. Si se cambia `sw.js`, subir `CACHE` (ideary-v1 → v2).
- Instalar: Android muestra el botón "Install" del banner (`beforeinstallprompt` → `installApp`); iPhone explica Compartir → Agregar a inicio. Instalada (`display-mode: standalone`) no muestra el banner.
- **Botón atrás:** cada capa abierta (modal, chat, visor de imagen, diálogo) suma un paso al historial (`navSync` vía MutationObserver) y atrás la cierra (`LAYER_CLOSE`); cada página (idea, cuaderno, categoría) también (`navPage` al final de `render`), así atrás vuelve a la página anterior en vez de salir de la app.
- **Primera pantalla (sin ideas):** `renderWelcome`: "Got an idea? Let's make it real." + botón grande "💬 Tell me your idea" (chat de crear con IA), "or write it down yourself", 3 ejemplos (`EXAMPLES`: corto animado = proyecto con capítulos, mesa de luz, pasta) y "1·2·3" de cómo funciona. Los ejemplos quedan con `ejemplo:true` y una franja amarilla "This is an example… Delete example".
- **Inicio con ideas:** sin el cartel grande; arriba va el trabajo (Today, cuadernos, tableros). Drive se pide con una franja chica "Save your ideas in Google Drive…" en vez del cartel.
- **Tour del inicio:** 3 pasos (New idea, Today, Settings) y solo cuando ya hay al menos una idea (no al abrir por primera vez).
- **Barra de navegación abajo (celu, ≤860px):** Home · Search · ＋ (botón grande central, color de la cartuchera) · Chats · More (abre el menú). Toma el color de la cartuchera. En el header del celu quedó solo el buscador (☰ y ＋ se mudaron abajo). Los botones flotantes (Next step, subir, banner de instalar) se corren arriba de la barra; la barra se esconde cuando hay un modal o el visor de imágenes abierto.
- **iPhone instalada:** como la barra de estado va encima de la página (`black-translucent`), el header del celu, el menú y los modales a pantalla completa usan `env(safe-area-inset-top)` para quedar debajo del reloj/notch.
- Fix: la lupa de la barra de abajo no hacía nada en iPhone (iOS solo abre el teclado si el foco se da dentro del mismo toque). `navSearch` ahora enfoca el buscador al instante, sube arriba y hace un destello en el buscador.
- **Groq de respaldo con chats largos:** el plan gratis de Groq acepta pocos tokens por pedido (ej. 8000). `groqFit` achica el pedido (reglas recortadas, mensajes recientes completos, contexto del proyecto hasta donde entre); si igual es muy grande reintenta más chico. Se prefiere `llama-3.3-70b` (más tokens por minuto gratis). Si fallan Gemini y Groq, el mensaje es corto y en criollo; el detalle técnico va a la consola.

## App de escritorio (Windows, Tauri)
- **Sin marco de Windows (desde 0.2.0):** la ventana principal va con `decorations: false`; el header de Ideary hace de barra de título. Botones propios − □ × (`.win-ctrls`, `winCmd()` en la web, solo en escritorio y no en pop-outs). Arrastrar el header mueve la ventana y doble clic maximiza/restaura (botones, inputs, logo y cierre de la cartuchera no arrastran). Permisos `core:window:allow-minimize/toggle-maximize/close/start-dragging` en `capabilities/default.json`.
- **`desktop-latest.json`** (raíz del sitio): versión e instalador más nuevos; respaldo si la API de GitHub falla (límite de pedidos). **Actualizarlo cada vez que se sube la versión de escritorio.**
- **Permisos de comandos:** como la app carga el sitio remoto, cada comando Rust tiene que estar en `COMMANDS` de `build.rs` y como `allow-<comando>` en `capabilities/default.json`; si no, falla con "not allowed by ACL".
- **Actualizar:** la app revisa al abrir (4 s) y cada 30 min; en el header siempre hay un botón de actualización (dentro de `.hdr-tools`, al lado de ? y Settings, antes de − □ ×): "✓ Up to date" / "⬆ Update to X" (post-it amarillo); se ve aunque no estés logueado. Settings → Desktop app se ve siempre dentro de la app (en la web, solo para el dueño). Cambios de la web llegan solos; cambios de `desktop/` (marco, ícono, comandos) necesitan actualizar.
- **Google Drive en escritorio (0.3.0):** el popup de Google no abre dentro de la app, así que el login es "de app instalada": comando Rust `google_login` abre el navegador normal (OAuth con PKCE y redirect a 127.0.0.1 en un puerto libre), guarda el refresh token en `%APPDATA%/…/google.json`; `google_token` saca un token nuevo sin mostrar nada; `google_logout` lo borra (al desconectar). Client OAuth tipo "Desktop app" del mismo proyecto de Google Cloud (mismo proyecto = ve los mismos archivos `drive.file`). En la web todo sigue con GIS (token de 1 h). La app renueva sola 5 min antes de que venza y al abrir, así que no se "desconecta".
- **Ícono:** `desktop/icon.png` (solo el logo, fondo transparente, sin renglones); el CI genera los íconos desde ahí. El de la web/PWA sigue siendo `icon-512.png`.
- Código en `desktop/` (Tauri 2). Es una cáscara que abre https://ideary-app.github.io/?desktop=1, así que **casi todos los cambios de la web le llegan solos** sin actualizar. Solo hace falta sacar versión nueva si cambia algo de `desktop/`.
- Comandos Rust (`desktop/src-tauri/src/lib.rs`): `popout` (ventana nueva siempre adelante con `?popout=chat|img|notes|steps&id=…`), `set_on_top`, `close_window`, `app_version`, `install_update` (baja el `.exe` del último release de GitHub y lo corre con `/P /R`: se cierra y vuelve a abrir actualizada). Solo acepta URLs de releases de este repo.
- Permiso para que el sitio remoto use esos comandos: `desktop/src-tauri/capabilities/default.json` (`remote.urls`).
- **Sacar versión nueva:** subir `version` en `desktop/src-tauri/tauri.conf.json` (y `Cargo.toml`), commit y push a main (cualquier cambio en `desktop/` dispara el build). El workflow `.github/workflows/desktop.yml` (GitHub Actions, windows-latest, tauri-action) arma el instalador NSIS y crea el release `desktop-v<versión>`. Los íconos se generan en el CI desde `icon-512.png`.
- Web: `IS_DESKTOP` (hay `window.__TAURI__`), `POPOUT` (ventana flotante: muestra solo esa pieza, no sincroniza con Drive; la ventana principal guarda). Las ventanas se sincronizan con `BroadcastChannel("ideary-sync")`. Botones "⧉ Pop out: Mentor · Notes · Plan" en el header de ideas/proyectos, ⧉ en el chat del mentor y en el visor de imágenes (solo en escritorio). En la ventana flotante, 📌 alterna "siempre adelante".
- Settings → "🖥 Desktop app": **solo visible para el dueño** (compara el SHA-256 del mail de la cuenta de Drive con `OWNER_HASH`; el mail no queda en el código). En la web muestra "Download for Windows"; en la app, versión, "Check for updates" y "Update now". La app revisa sola al abrir y muestra un aviso si hay versión nueva.
- Sin certificado pago: Windows muestra "Windows protegió tu PC" → "Más información" → "Ejecutar de todas formas".

## Regla: la IA es un mentor honesto, no un "sí señor" (pedido de Tomas)
- `HONEST_RULES` se suma a las reglas del mentor, del tutor de cada paso, de DIRECTOR y del chat de crear idea: si la persona quiere hacer algo en un orden o de una forma que un profesional no haría (ej. esculpir el personaje antes de tener guion y diseño), se lo dice claro, explica por qué y qué conviene primero; si igual quiere, lo respeta pero aclara que no es lo habitual y qué riesgo tiene. No cambia de opinión solo porque la persona insiste.
- **Memoria entre chats:** cada chat (mentor del proyecto, de cada capítulo, tutor de cada paso) recibe `otherChatsDigest`: lo que la persona dijo en los OTROS chats del mismo proyecto (los más nuevos primero, ~3200 caracteres). Si algo importa y no está en el proyecto, o lo contradice, la IA lo menciona ("en el chat de X dijiste Y, ¿lo dejamos?") y ofrece agregarlo.
- **Tutor del paso:** los botones salen solo cuando corresponden y separados. El tutor termina con marcas ocultas `[WORK: …]` (hay algo para guardar en My work → "📝 Add to my work" con qué es) y `[PLAN: …]` (cambia el plan → tarjeta "🛠 This changes your plan" con el cambio y "Update the plan →"). Abajo queda un link chico por si querés actualizar el plan igual.

## Primera pantalla y la IA (1.13.0)
- La bienvenida (sin ideas) arranca un tour corto (`TOURS.welcome`) la primera vez; "? Show me how it works" y el "?" del header lo repiten.
- Sin key de Gemini: el botón principal es "Write down your idea" (formulario) y debajo "turn on AI" abre Settings → AI. "Tell me your idea" solo aparece con key. En el modal New idea se oculta "Just tell the AI about it" sin key, y `openNewChat()` sin key ofrece "Turn on AI" o "Write it myself".
- El micrófono sin key usa el reconocimiento de voz del navegador/WebView (gratis, no usa ninguna cuenta ni key del usuario).


## Header y sidebar (1.14.0)
- Botón 💬 Conversations en el header (antes de ?): `openChatsHere()` abre solo las conversaciones del ítem abierto (idea, proyecto con sus capítulos, capítulo o cuaderno; usa `openChats(scopeId)`), y en Home todas. En celular el "Chats" de la barra de abajo hace lo mismo.
- En pantallas anchas (>860 px) el sidebar ya no muestra Home, Conversations ni "+ New idea / ?" (clase `.phone-only-nav`): Home = logo, nueva idea = + del header. En celular siguen en el menú.

## Sidebar ocultable y tapas lisas (1.15.0)
- En pantallas anchas el botón ☰ del header (a la izquierda del logo) oculta/muestra el sidebar; el contenido ocupa todo el ancho (`html.sb-hidden`, se recuerda en `ideary_sidebar_hidden_v1`). En celular ☰ sigue abriendo el menú.
- Tapas: cada color tiene su versión lisa sin mármol (`<color>-plain`, `--marble: none`).

- **Fix "Find links for me" / "What should I research?" (nov 2026):** `groqFit` ahora recorta los textos largos por el MEDIO (antes cortaba el final y se perdía el pedido y el formato JSON, entonces el respaldo contestaba charla y no salía nada). Las dos funciones, si la respuesta no trae el JSON, piden una vez más solo el JSON. `suggestSearches` usa pensamiento "minimal" (más rápido).
- **Gratis siempre (regla nº1):** "Find links", "What should I research?" y todos los mentores/tutores recomiendan SOLO recursos gratis (regla en `HONEST_RULES` y en los prompts). `PAID_SITES` filtra Domestika, Udemy, Skillshare, Coursera, etc. Un curso pago solo si la persona se lo pide al mentor.
- **Ojo:** el plan gratis de Gemini ya NO incluye búsqueda web (grounding); por eso los links que trae la IA pueden ser inventados y se abren como búsqueda de Google/YouTube. Groq Compound (que buscaba en la web) fue dado de baja en sept 2026.
- **Búsqueda real de links (v1.16.0):** `findResources` ya no usa la búsqueda de Gemini (no es gratis). Flujo: 1) la IA escribe 5 búsquedas (JSON `busquedas`), 2) `realSearch` busca de verdad: `ytSearch` (YouTube Data API con `xKeys.youtube` o la key de Gemini si sirve → si no, espejos Piped/Invidious), `redditSearch`, `wikiSearch` (sin key), filtra `PAID_SITES`, 3) la IA elige 6–8 con nota (`{"n","paso","nota"}`). Si la IA no anda, busca con el texto de los pasos y agrega los primeros resultados. Si ninguna fuente responde, agrega las búsquedas como links. `suggestSearches` también tiene respaldo sin IA.
- **Keys extra (`xKeys`, `ideary_xkeys_v1`, sincronizadas en el settings de Drive):** `openrouter` (2º respaldo de IA, modelos `:free`, `openrouterGenerate`) y `youtube` (opcional). Settings → AI → "Backup AI" / "YouTube search". Cadena: Gemini → Groq → OpenRouter.
- **YouTube setup en Settings:** la sección "⚠ YouTube videos aren't showing up" (`#yt-setup`) solo aparece si YouTube falló (`ytFailed`, `ideary_yt_failed`) o hay key guardada. Paso simple: activar YouTube Data API en el proyecto "Gemini API" (así sirve la misma key de Gemini); la key aparte es el último recurso.
- **Tutor de paso:** con conversación ya empezada aparecen "💡 Other questions" (vuelve a mostrar las 4 preguntas de inicio, las ya usadas atenuadas) y "↺ Start over" (`stepClearChat`, borra solo el chat; "Your work" queda).
- **Listas por estado (In progress, Paused…):** ahora incluyen también los capítulos de proyectos (`inStatusLists`), con el nombre del proyecto arriba (`.card-proj-of`) y en la tarjeta del home como "▤ Proyecto › Capítulo".
- **Pop-outs por sección (desktop 0.3.2):** cada sección del detalle (Plan, Description, Notes, Things to figure out, Images, References…) tiene un ⧉ arriba a la derecha (`addSectionPopButtons`, `.sec-pop`). Abre `?popout=sec&id=…&sec=<título>`; `renderPopout` dibuja el detalle real y deja solo esa sección. Se sacó la fila "Pop out:" del header. Fix: el comando Rust `popout` ahora es `async` (sincrónico se colgaba en Windows: ventana en blanco que no cerraba).
- **Pop-out de sección = la tarjeta sola (desktop 0.3.3):** ventana sin marco de Windows (`frameless` → `.decorations(false)`), la tarjeta ocupa toda la ventana (`.pop-card`), arriba chiquito "Proyecto › Capítulo" (`.pop-crumb`), y 📌 – ▢ × dentro de la tarjeta (`.pop-ctl`, `popWin`). Se arrastra desde el título (`data-tauri-drag-region`).
- **Tarjeta de estado en el inicio:** ahora lista TODOS los elementos (antes solo 5, por eso no se veían los de notebooks), los más recientes primero, con scroll.
- **Estado efectivo (`effEstado`):** algo marcado "Idea" con pasos empezados (o un proyecto con capítulos empezados) cuenta como "In progress" en las listas y tarjetas de estado.
- **Pop-out del chat (Develop idea / mentor):** también sin marco de Windows; el header del chat es la barra (se arrastra) con 📌 – ▢ × adentro. El botón de pop-out es el ícono sutil (sin recuadro).
- **References → "Not quite what you need?":** cuando hay links de la IA aparece un campo para pedir algo puntual ("un tutorial de X"); llama `findResources(id, btn, hint)` y el pedido manda por sobre todo (búsquedas y elección).
- **Listas de estado agrupadas (`groupStatus`):** si un proyecto y su capítulo están en el mismo estado, aparece una sola tarjeta (el proyecto) con los capítulos adentro ("↳ capítulo", clickeable). 
- **"Searching…" compartido entre ventanas (`refBusy`, `setRefBusy`):** mientras busca links, el botón y el campo "Search this" quedan deshabilitados en la ventana principal y en los pop-outs (se avisa por BroadcastChannel, mensaje `busy`).
- **Links en la app de escritorio (0.3.4):** comando Rust `open_url` (solo http/https) + en la web, si `IS_DESKTOP`, los clicks en links externos y `window.open` van al navegador predeterminado.
- **Página de estado por secciones (`renderStatusSections`):** una sección por proyecto ("▤ Proyecto", con el proyecto y sus capítulos en ese estado) y al final "Other ideas" con las ideas sueltas.
- **Mentor replantea el plan entero:** regla "WHOLE-PLAN CHANGES" en `HONEST_RULES`: al agregar/mover/borrar capítulos o pasos revisa todo el plan y propone las correcciones (editar_paso, mover_paso, borrar_paso…) en la misma respuesta.
- **Respuestas cortadas (`continueCut`):** si el stream de Gemini termina sin `finishReason: STOP` (o MAX_TOKENS), pide la continuación sola (hasta 2 veces) y la pega; si no puede, avisa "se cortó". Groq/OpenRouter `max_tokens` 3000.
- **Botones que no saltan:** `lockBtn` fija el ancho antes de poner "Thinking…"/"Downloading…"; en References, mientras busca solo cambia el ícono (⏳).
- **Nada se pierde al reorganizar:** `borrar_capitulo` acepta `destino` (mueve todo con `moveAllContent`); si el capítulo aún tiene trabajo (`chapterHasWork`) va a la Papelera en vez de borrarse. Nueva acción `mover` (nota/resolver/decision/referencia → otro capítulo). Regla "NEVER LOSE THE PERSON'S WORK" en `HONEST_RULES`: reubicar antes de borrar y, si duda, proponer "yo lo pondría acá" y preguntar.
- **"↻ Try again":** link chico debajo de la última respuesta del mentor (`pcRetry`) y del tutor de paso (`stepRetry`): borra esa respuesta (los cambios ya agregados quedan) y vuelve a mandar la misma pregunta con la app como está ahora.
- **Primero reordenar, después borrar:** al aplicar `borrar_capitulo` sin destino en un capítulo con trabajo, aparece `showChoice`: "🧭 Ask the mentor where each thing goes" (manda el pedido al mentor para que proponga movimientos pieza por pieza) o "→ All of it to <capítulo>". Los capítulos borrados siempre van a la Papelera. "Add all" aplica los borrados al final.
- **Cada cambio del mentor dice por qué:** las acciones llevan `porque` (en el bloque ```actions y en `mentorExtractActions`), se muestra abajo en chico (`.pc-why`). Regla "EXPLAIN BEFORE THE BUTTONS" en `HONEST_RULES`. `mover_capitulo` muestra "right before X" (null = último capítulo, solo si de verdad va último).
- **PDF en la app de escritorio:** `openShare` imprime desde un iframe oculto (WebView2 no abre ventanas nuevas) → "Guardar como PDF".
- **Propuestas por cambio:** cada acción trae `cambio` (explicación de 1–3 oraciones, compartida por las acciones del mismo cambio, puede tocar varios capítulos). El chat muestra cada explicación (`.pc-change`) con sus acciones y botones justo debajo; el texto de arriba queda corto.
- **Estructura de propuestas:** intro corta arriba; después, por cada cambio: título del cambio (`cambio`, qué) → "Why:" (`porque`, por qué) → sus acciones con Add/Edit/Skip → siguiente cambio. Acciones sin `cambio` arman su propio bloque (`actGroupStart`).
- **Mentor que sabe el oficio:** regla "THE WHOLE POINT OF THIS APP" en `HONEST_RULES`: armar en silencio el pipeline profesional real del tipo de proyecto (ej. corto 3D con layout/previs de escenario y cámara antes de modelar), compararlo con el plan y proponer lo que falta / está fuera de orden / duplicado, explicado para principiantes. Pensamiento: mentor "high" si el mensaje habla del plan (`PLAN_TALK`), si no "low"; propuesta del plan al crear un proyecto "high".
- **Modelos retirados:** si Google dice "no longer available / not found", el modelo se guarda en `ideary_gem_retired` y no se vuelve a probar; se pasa al siguiente. El error final muestra la causa real del primer modelo (cupo/ocupado, `history._firstErr`), no la del modelo retirado. Groq: se sacan mensajes vacíos, 400 reintenta más chico y el error muestra el motivo.
- **"👀 See the full plan with these changes" (`pcPreview`):** aplica los cambios pendientes sobre una copia (`window.PREVIEWING` frena guardados y diálogos), muestra el plan completo resultante (capítulos y pasos, "new" en lo nuevo, capítulos que se van) y restaura todo.
- **Quién respondió:** cada respuesta del mentor guarda `by` (`aiLastProvider`, ahora con el modelo). Si fue un respaldo (Groq/OpenRouter) o un modelo lite/gemma, aparece una nota de que puede ser menos completo.
- **Cambios uno por uno, siempre:** si la IA manda acciones sin `cambio`/`porque`, `mentorExplainActions` (llamada rápida) las agrupa en cambios y les pone qué + por qué. Con los cambios explicados, el texto largo del mentor se pliega (`pcTextHtml`: intro + "Read the mentor's full message") y la pregunta final va después de los cambios (`pcClosingQ`). Botón "👀 See the full plan" con el estilo de los botones del chat.
- **Lista de chats al lado del mentor (desktop web y app, ≥1000px):** `#pc-side` / `renderPcSide`: chat principal del proyecto primero, después los capítulos que tienen chat, con sus tutores de paso plegados ("Step tutors"); marca el actual. Tocar uno cambia de chat (`openProjectChat`) o abre el tutor del paso (`pcSideStep`). En celu y en pop-outs no aparece.
- **Chats más anchos en desktop (≥900px):** mentor y tutor de paso hasta 980px de ancho y 92vh de alto (con la lista de chats al lado, se descuenta su ancho); los globos de texto se limitan a 780px para que se lean bien.
- **Sin pasos repetidos:** `agregar_paso` busca el mismo paso en todo el proyecto (`findSameStep`/`sameStep`: ignora mayúsculas, acentos, puntuación y cambios mínimos). Si ya está en ese capítulo no lo agrega; si está en otro, lo mueve (con su trabajo). `capitulo` no crea un capítulo que ya existe. `dedupeSteps` borra copias exactas dentro de un capítulo (nunca las que tienen trabajo/chat/progreso) al abrir el mentor y después de "Add all". Regla "NO DUPLICATES" en `HONEST_RULES`.
- **El mentor arregla pasos repetidos:** `repeatsText` le pasa al mentor la lista de pasos repetidos del proyecto (aunque estén escritos distinto o en otros capítulos, marcando cuáles tienen trabajo). Arriba del chat aparece "🧹 This project has repeated steps — ask the mentor to fix them" (`pcFixRepeats`). `borrar_paso` acepta `capitulo` para elegir la copia; sin capítulo borra la copia sin trabajo; si la borrada tenía trabajo/chat/progreso/archivos, se pasan a la copia que queda.
- **Groq:** `groqPick` nunca elige modelos de seguridad/voz (`prompt-guard` tenía tope de 512 tokens y rompía todo); prefiere llama-3.3-70b, gpt-oss-120b, kimi-k2… Si Groq dice "max_tokens must be ≤ N", reintenta con N.
- **Reorganizar el plan entero (robusto):** si el mensaje al mentor pide reorganizar/revisar/ordenar/qué falta/duplicados (`REORG_TALK`) o se toca "🧭 Review & reorganize the whole plan", la IA devuelve el PLAN COMPLETO en JSON referenciando pasos existentes por id (`planIndex`, `REORG_RULES`, `mentorReorganize`, pensamiento "high", 1 reintento si el JSON falla). `checkReorg` lo valida: ningún paso dos veces, pasos nuevos que ya existían → se reusa el existente, duplicados nuevos fuera, pasos con trabajo/hechos/en curso nunca se pierden (vuelven a su capítulo o a "To place"), solo se borran pasos sin trabajo que la IA justificó. Se muestra el plan completo con etiquetas new/moved/renamed/kept y el porqué, y "Apply this plan" lo aplica de una (`applyReorg`, con Undo); capítulos que desaparecen van a la Papelera.
- **Puente con Claude (sin API) — Settings → "Work with Claude":** con el switch prendido (`ideary_claude_on`) y Drive conectado, después de cada sync `cbExport` escribe en `Ideary/for-claude/`: `ideary-for-claude-README.md` (cómo leer y responder), `ideary-projects.md` (índice) y `ideary-project-<slug>-<id>.md` por proyecto (plan con ids C1.S2, notas, decisiones, referencias, lo último hablado). Crea 8 archivos vacíos `ideary-inbox-N.txt`: Claude escribe sus propuestas en la **descripción** de esos archivos (su conector de Drive puede editar metadatos; Ideary los puede leer porque los creó él, scope drive.file). `cbImport` las lee, junta partes (`chunk`/`part`/`of`), las mete en el chat del mentor del proyecto como mensaje "Claude (your account)" (acciones con Add/Skip o `tipo:"plan"` → `checkReorg` con Apply/Undo; ids viejos se re-ubican por texto), limpia la descripción y avisa. Nada se aplica solo. Cada persona usa su propio Claude y su propio Drive. Settings trae el paso a paso y "📋 Copy the instructions" para el Project de claude.ai.
- **Buzón de Claude:** se revisa solo (`cbCheckSoon`): a los pocos segundos de abrir con Drive conectado, al volver a la app y cada 2 min. Los archivos del puente se buscan por nombre en la carpeta antes de crearlos (`cbFindInFolder`), así otro dispositivo no duplica buzones. El switch "Work with Claude" se guarda en el settings de Drive (`claudeOn`).
- **"Updates from Claude" en el header:** botón (ícono de mensaje con número) visible si el puente está prendido; abre `#cb-overlay` (`openClaudeInbox`/`renderClaudeInbox`) con todo lo pendiente que mandó Claude, de todos los proyectos: plan completo con "Apply this plan"/Skip, y cambios sueltos con Add/Skip por item o "Add all" (`cbDo` aplica usando la lógica del mentor). "↻ Check now" revisa el buzón al toque. Ya no hace falta entrar al mentor. Archivos del puente se suben con charset UTF-8 (se veían caracteres raros).
- **Botón en el proyecto:** en el header del proyecto (junto a "Talk to your mentor") aparece "✨ N updates from Claude" si Claude mandó algo para ese proyecto (`cbProjBtnHtml`); abre el panel filtrado a ese proyecto (`openClaudeInbox(id)`), con link para ver los de otros proyectos. El botón del header general queda para aplicar todo junto.
- **Drive v2: una carpeta por proyecto.** `Ideary/<Proyecto>/ideary-project.json` (`{v:2, root, pos, items}` = el ítem raíz + sus capítulos; appProperties `idearyRoot`), `images/` adentro; proyectos de un notebook van dentro de la carpeta del notebook. Marcador `Ideary/ideary-v2.json`. `driveReadDataFile`/`driveWriteDataFile` ahora delegan en `storeReadAll`/`storeWriteAll` (solo lee/escribe los proyectos que cambiaron; `pos` mantiene el orden; grupos vacíos van a la papelera de Drive). El merge multi-dispositivo es el mismo de siempre.
- **Migración automática (`storeMigrate`, una vez por cuenta):** copia de seguridad `ideary-data-backup-<fecha>.json` → reparte en carpetas → relee todo y compara ítem por ítem → recién ahí escribe el marcador y renombra el archivo viejo a "ideary-data (old, before project folders).json". Si algo no coincide, no cambia nada y sigue con el archivo único (`driveReadDataFileV1`/`driveWriteDataFileV1`). Después mueve las imágenes a `images/` de su proyecto (`storeMoveImages`; los ids no cambian). Si una pestaña vieja recrea `ideary-data.json`, `storeCatchUpLegacy` trae sus cambios más nuevos una vez y lo renombra. Cuentas nuevas arrancan directo en v2. El GC de imágenes recorre todas las carpetas `images/`.
- **Documentos (v1.17.0):** `item.documentos = [{id, titulo, html, paso, fecha, actualizado, gdocId?, gdocAt?}]` (viven en el JSON del proyecto). En "My work" de un paso: (`docFromStep` → `docGenerate`; botón "🗂 Gather my notes into a document": la IA SOLO ordena el material de la persona con sus palabras, no escribe nada nuevo, secciones vacías como "To write:"; junta todo el proyecto con `cbProjectText` + lo escrito en el paso, IA en "high", estructura profesional del tipo de documento, "To decide:" en vez de inventar, Markdown → `docMdToHtml`). Editor propio (`#doc-overlay`, contenteditable con H/B/I/lista, autoguardado). "Save as Google Doc"/"Update the Google Doc" (`docToGoogle`) crea/actualiza un Google Doc en `<Proyecto>/documents/` (Ideary es el original). Bloque "Documents" en el detalle (`docsBlockHtml`, también pop-out). Claude ve el texto de los documentos en el export del proyecto.
- **Un documento para varios pasos:** al tocar "Gather my notes…", una llamada rápida decide si el paso va en un documento existente del capítulo/proyecto y qué otros pasos del capítulo van en el mismo (`d.pasos`, `docSteps`, `docsOfStep`). Si va en uno existente, se reorganiza ese documento conservando TODO lo que ya tiene (incluidas tus ediciones a mano) y sumando lo nuevo; queda "↶ Undo last gather" (`prevHtml`, `docUndoGather`).
- **Gather: progreso y velocidad:** caja de progreso en el paso (`docProgress`: "1/2 Deciding…", "2/2 Putting your notes in order…", segundos, Cancel, y vista previa del texto mientras llega). El documento ahora se pide en streaming y con pensamiento "high" (prioridad: completo antes que rápido; antes fallaba por ser "high" SIN streaming: con mucho contexto pasaba el límite de 40 s y reintentaba otros modelos, parecía que no hacía nada).
- **Aviso al terminar + dónde ver los documentos:** `showToast(msg, acción)` (toast abajo con "Open it"; si la app está en segundo plano y hay permiso, notificación del sistema). Botón "📄 Document / N documents" en el header del proyecto y del capítulo (`docsBtnHtml`, `openDocsList`).
- **Merge por campos (`mergeItem3`/`mergeBoth`):** si el mismo ítem cambió en este dispositivo Y en otro desde la última sync, ya no gana uno entero: se mezcla campo por campo (lo que tocó solo uno, gana ese; listas con id —documentos, referencias, imágenes— se unen quedándose con la versión más nueva y respetando borrados; chats se unen sin duplicar; si los dos cambiaron el mismo valor simple, gana este dispositivo como antes). Arregla documentos que "desaparecían" al editar el mismo capítulo desde el celu.
- **Settings → "Check my data" (`runDataCheck`):** muestra versión, modo de guardado, Drive conectado, cantidad/tamaño, documentos que hay en ESTE dispositivo y en qué ítem, las 10 partes más pesadas del JSON y los últimos errores de sync (`syncLog`). Para diagnosticar desde el celu.
- **Datos más livianos (`compactItem`/`compactAll`, antes de cada escritura a Drive):** el archivo de Speck & Frac llegó a 25 MB porque cada propuesta del mentor guardaba una copia entera del proyecto para deshacer (`a.snap`, `m.undo`) y el historial (`historial[].antes`) guardaba copias de los chats que tenían esas copias. Ahora: el historial no guarda chats, y solo las 2 últimas propuestas con cambios conservan su "deshacer" (las de antes se pueden revertir desde el historial del proyecto). En una prueba bajó de 4 MB a 0,2 MB.
- **Copia local demasiado grande:** si no entra en el almacenamiento del navegador, se borra la copia vieja (en vez de dejar una desactualizada que podía volver y pisar datos) y se guarda solo una marca `tooBig`.
- **Documentos viven en Drive (desde 2026-11-19):** cada documento es un Google Doc en `<Proyecto>/documents/` (appProperties `idearyDoc`). En el JSON solo queda `{id, titulo, pasos, gdocId, gModified}` (nada de texto → no infla los datos). Al abrir, Ideary lee la última versión desde Drive (`docDriveRead`: export a HTML + `docCleanHtml` deja solo títulos/párrafos/listas/negrita/itálica); al editar en Ideary guarda en el Google Doc (`docDriveWrite`, cada 1,5 s); si mientras tanto cambió en Google Docs, pregunta antes de pisar. Copia offline en IndexedDB (`doctext_<id>`), versión anterior para "Undo last gather" en `docprev_<id>`. Borrar manda el Google Doc a la papelera de Drive. Documentos viejos (con `html` local) se suben a Drive al abrirlos. Claude ve la lista de Google Docs del proyecto y los lee por Drive.

## 2026-11-19 — Auditoría de documentos ("🧭 What's missing?")
- Botón en el documento: el mentor lee el Google Doc + pasos del capítulo + contexto del proyecto (thinking "high") y devuelve por paso ✓/◐/○ con qué falta, secciones que tiene una versión profesional completa, y contradicciones.
- Se guarda en `d.audit` (sincroniza por Drive). Pasos que pertenecen al doc y no están cubiertos se vinculan a `d.pasos` → aparecen como pendientes.
- La fila del doc en cada paso muestra su estado. El export para Claude incluye lo que falta.

## 2026-11-19 — Guiones con formato real + abrir documentos
- `openDoc` abre el overlay ya (antes esperaba la copia en IndexedDB, que en algunos celus se cuelga), busca el doc en cualquier ítem y avisa si no lo encuentra.
- Docs de guion (`d.formato="guion"`): DOC_RULES pide Fountain con "FORMAT: screenplay"; `spFormat` clasifica líneas (escena, acción, PERSONAJE, (paréntesis), diálogo, transición, [FALTA: …]) y "Juan: andate" → personaje + diálogo. Estilos inline (Courier, márgenes en pulgadas) para Google Docs; CSS con % en la app. Se reformatea al salir del editor y al guardar.
- Botón "🎬 Format as a script" (SCRIPT_RULES, thinking high): pasa notas sueltas a guion sin inventar, marca lo que falta; se puede deshacer.

## 2026-11-19 — Formato según el tipo de documento (no solo guion)
- DOC_RULES: primero decide qué tipo de documento es y usa la estructura/formato profesional completo de ese tipo (todas las secciones estándar, listas, tablas, guías paso a paso, guion). La IA decide dónde va cada cosa; si puede ir en dos lugares marca "(Could also go in: …)".
- Botón ahora "✨ Put it in proper format" (FORMAT_RULES + SCRIPT_RULES): sirve para cualquier documento; si es guion usa spFormat.
- docMdToHtml/docCleanHtml/docHtmlToText soportan tablas.

## 2026-11-19 — Bug "Can't open it" (doc perdido)
- Causa: "Gather my notes" tarda; si en el medio sincroniza (volver a la app), IDEAS se reemplaza y el doc se agregaba al objeto viejo → se perdía el registro (el Google Doc sí quedaba en Drive).
- Fix: tras la llamada a la IA se vuelve a buscar el ítem en IDEAS (también en docAudit). Nuevo `docRecover()`: lista los Google Docs de la app (appProperties idearyDoc/idearyItem) y re-vincula los que falten; corre después de cada sync y antes de rendirse en openDoc.

## 2026-11-19 — Caja de progreso estable
- El progreso de Gather vivía dentro de #step-docs y cada renderStepDocs (syncs, docRecover) lo recreaba → contador reiniciaba. Ahora en #step-docs-prog, con t0 global y alto fijo.

## 2026-11-19 — Chips de documento en cada paso
- renderStep → stepDocChips: debajo de cada paso del plan, un chip 📄 por documento ligado (abre el doc), con ✓/◐/○ pending según la última auditoría.

## 2026-11-24 — Estabilidad de documentos + layout + arranque
- Editor de documento en celu: pantalla completa, ruta en 1 línea ("N steps", detalle en title), estado en su propia línea (máx 3), botones en una fila con scroll horizontal, cuerpo con min 40vh.
- IA de documentos: thinking "low" (con "high" tardaba minutos y en iPhone se cortaba con "Load failed"). Wake Lock (`keepAwake`) mientras corre gather/format/audit para que la pantalla no se apague y corte la conexión. Format muestra progreso.
- Groq: modelos de razonamiento devolvían respuesta vacía → reasoning_effort low / include_reasoning false (gpt-oss), reasoning_format hidden (qwen/deepseek), se quita <think>.
- Arranque/reconectar Drive: muestra al toque los datos guardados en el dispositivo y "Syncing with your Drive…" (flag `driveConnecting`) en vez del home vacío/deslogueado mientras baja todo.

## 2026-11-24 — Puente Claude: ids para todo + limpieza + fix de plan duplicado
- Export: además de pasos, cada decisión/nota/cosa por resolver/pendiente/referencia lleva id: `[D3]`, `[N1]`, `[T1]`, `[P1]`, `[R1]`; en capítulos `[C2.N1]` (`itemIndex`). Son posicionales: al importar, cada acción se "pinea" al dueño+texto (`itemPin`, campo `actual`) y al aplicar se busca por eso (`itemFind`) → no borra la copia equivocada aunque cambien los ids.
- Nuevas acciones en "cambios": borrar_item, editar_item, mover_item (capítulo o "proyecto"), convertir_item (a decision/nota/resolver/pendiente), editar_about (proyecto o capítulo). `applyItemAction`. Etiquetas en mentor y panel de Claude.
- Bug plan duplicado: cbImport descartaba el id si Claude cambiaba el texto → paso nuevo + el viejo rescatado = duplicados. Ahora un id válido es ese paso (texto nuevo = edición, conserva estado y trabajo); solo ids desconocidos se buscan por texto.
- README para Claude actualizado con todo esto.

## 2026-11-26 — Buzón de Claude por Google Doc
- El conector de Google Drive de Claude ya no puede editar archivos creados por Ideary (scope drive.file de su lado). Además Ideary (drive.file) no podría leer archivos creados por Claude, así que "Claude crea archivos nuevos" no sirve.
- Sí funciona: el conector de **Google Docs** de Claude puede editar Google Docs creados por Ideary (probado con un replaceAllText no-op sobre la Biblia).
- Nuevo buzón: Google Doc "ideary-inbox (Claude writes here)" en Ideary/for-claude (`cbEnsureInboxDoc`). Claude agrega al final bloques `<<<IDEARY {json} IDEARY>>>` con Docs insertText. `cbImport` lo exporta a texto, importa cada bloque completo (`cbDocBlocks`, tolera comillas tipográficas) y reescribe el doc dejando solo lo que no se pudo parsear. Los inbox .txt siguen leyéndose como respaldo.
- README e instrucciones del proyecto de Claude actualizados.

## 2026-11-26 — Botón de Claude en el header mobile + ícono nuevo
- Ícono bandeja de entrada con flecha (propuestas que llegan) en desktop y mobile; en mobile botón amarillo a la derecha del buscador (#cb-hdr-m). Tocar = abre el panel y fuerza actualizar/leer (animación mientras chequea). Badge con cantidad (antes no se mostraba: display '' caía en none).

## 2026-11-26 — Acción adjuntar_doc (Claude adjunta documentos a pasos)
- {tipo:adjuntar_doc, titulo, contenido, pasos:[{id,actual}], reemplaza}. Al importar se resuelven los pasos (id + actual, o por texto). Al aplicar: crea Google Doc (docDriveCreate) en la carpeta documents del proyecto, colgado del proyecto raíz con d.pasos = textos de los pasos (así aparece en pasos de cualquier capítulo); con 'reemplaza' actualiza ese doc (docDriveWrite) y suma pasos.
- d.formato='mono' + monoFormat: cada línea un párrafo Courier 12, sangrías con &nbsp;, conserva saltos; se re-aplica al abrir/guardar.
- Export: debajo de cada paso '📄 [DOCn] título (Google Doc id)'; sección Documents con [DOCn]. README documentado.
- Fix: el encabezado del Google Doc buzón tenía los marcadores <<<IDEARY…IDEARY>>> y se leía como bloque basura; bloques sin '{' se descartan. Export sin emoji (se veía mal codificado).

## 2026-11-26 — Fixes puente Claude: docs en varios pasos, reemplaza, título/desc de pasos
- Causa raíz: `checkReorg` mandaba `stepText` (título + descripción, cortado a 300) como texto del paso y `applyReorg` lo guardaba como título → títulos con la descripción pegada (y truncada). Ahora usa `stepTitle`; si la IA devuelve título+desc pegados se ignora. `repairStepTitles` (en migrateFasesIfNeeded) corta los títulos ya dañados donde empieza la descripción.
- Export: "C1.S4 Título" y abajo "desc: …". Plan y editar_paso aceptan "descripcion".
- adjuntar_doc: confía en el id del paso (antes exigía que "actual" coincida con título+desc → solo quedaba el último); guarda títulos; docsOfStep tolera docs viejos con título+desc.
- reemplaza: busca por DOCn, id de Google Doc o título, sobre IDEAS fresco; mismo título = mismo doc (nunca duplica).
- Nueva acción borrar_doc {doc:"DOC2"|título}: lo quita y manda el Google Doc a la papelera.
- Panel de Claude: sin scroll horizontal en mobile (links/textos largos se cortan).

## 2026-11-26 — Red de seguridad del puente con Claude
- Validación al llegar (`cbValidate`): cada acción que no se puede ubicar (pasos/ids inexistentes, doc a reemplazar que no existe, paso duplicado, texto vacío) muestra ⚠ en el panel antes de aceptar.
- Verificación al aplicar (`cbVerify` + `cbRecord` en cbDo): comprueba que cada cambio quedó de verdad; guarda en el proyecto raíz `cbLog` (últimos 8) con ✓/✗ y un chequeo de salud (`cbHealth`: pasos duplicados, docs con mismo título, títulos con desc pegada). Exporta enseguida.
- Informe por proyecto (no archivo general): sección "Last changes from Claude" dentro de ideary-project-*.md, que Claude ya lee antes de responder. README le pide leerlo primero y corregir lo marcado ✗/⚠.
- Tests: tests/claude-bridge.test.js (proyecto sintético, no datos reales: el repo es público) + GitHub Action .github/workflows/tests.yml que los corre en cada push.

## 2026-11-26 — estado_paso por id + resumen de trabajo por paso
- estado_paso acepta id + actual (se resuelve al importar → a._step), estado "hecho"/"en_curso"/"sin_empezar" (`stepStateNum`; antes "sin_empezar" terminaba en done). Actualiza el estado de la fase. Valida (⚠) y verifica (✓/✗) como las demás.
- Export/planIndex: debajo de cada paso con algo, "work: N images, N files (nombres), notes: '…', N messages with the tutor" (`stepWorkSummary`; cuenta adjuntos del paso).
- Tests nuevos en tests/claude-bridge.test.js.

## 2026-11-26 — Fixes: editar_paso en el paso equivocado, doc que se despega al renombrar, [DOC0], re-chequeo en vivo
- Causa de "✓ pero no cambió": editar_paso buscaba el paso con `near` (difuso) → editaba un vecino parecido, y la verificación aceptaba "algún paso tiene esa desc". Ahora al importar se guarda la ubicación exacta (`a._loc`: capítulo + posición + título) y `stepAtLoc` la usa primero (editar/borrar/mover/estado_paso). Verificación compara título/desc finales en ESE paso.
- Docs enlazan pasos por título: `docRenameStep` mueve el enlace cuando cambia el título (editar_paso y reorganización de plan). Por eso C1.S7 perdió el guion (se renombró después de adjuntar).
- [DOC0]: ids de docs se resuelven por id/gdocId, no por identidad de objeto.
- "Last changes from Claude" re-verifica contra los datos actuales en cada export (el log guarda una copia liviana de cada acción) → si algo se pierde después (p. ej. sync), aparece ✗.

## 2026-12-01 — Crash en iPhone: el proyecto Speck & Frac pesaba 247 MB
- Causa: el informe "Last changes from Claude" (cbLog) guardaba una copia de cada acción incluyendo `a.snap` (snapshot del proyecto para deshacer), y los snapshots incluían root.cbLog → crecimiento exponencial. Safari en iPhone mataba la pestaña ("A problem repeatedly occurred").
- Fix: cbRecord guarda solo campos necesarios (whitelist); mentorSnapshot excluye cbLog; compactItem limpia snaps/undo/contenido dentro de cbLog y cbLog/chat/historial dentro de snapshots (prueba: 1.9 MB → 0.7 KB).
- Archivos >40 MB: en celu no se descargan (error tooBig con aviso "abrí Ideary una vez en una compu"); en compu se descargan, se compactan y se fuerzan a re-escribir (`c.repair`, `storeNeedsRepair` → saveIdeas).
- Test nuevo: el informe nunca guarda snapshots.
- Celu: en vez de abortar todo, salta solo el proyecto gigante (no lo reescribe ni lo borra) y carga el resto, con aviso.
- Compactación también limpia cbLog dentro de historial[].antes; snapForUndo ya no copia cbLog.
- Settings → Check my data → '🧹 Repair & shrink' (repairData): copia de seguridad server-side (files.copy) de archivos >5MB, compacta, compara conteos de contenido antes/después (aborta si algo baja), reescribe todo y lee tamaños de Drive.
- Guardia de tamaño en storeWriteGroup: >8 MB compacta antes de guardar; >15 MB avisa (una vez) y registra en syncLog. Test: 6 propuestas aplicadas no hacen crecer el proyecto.

## 2026-12-22 — Reconectar Drive: datos al instante, sin home vacío
- Causa: la copia local vivía solo en localStorage (~5 MB). Con ~6 MB de datos no entraba → ideas:null → al volver/reconectar no había nada que mostrar y el home quedaba vacío/"deslogueado" con overlay hasta bajar todo de Drive.
- Ahora la copia completa se guarda SIEMPRE también en IndexedDB ("drivecache", `loadDriveCacheIdb`/`driveCacheMem`); readDriveCache usa localStorage o, si no entra, la de IndexedDB.
- Arranque: primero carga la copia de IndexedDB, muestra los datos al toque con "Syncing…" y sincroniza en segundo plano; el overlay bloqueante solo aparece si no hay copia en el dispositivo.
- Panel de Claude en mobile: título en una línea, 'Check now' en su propia fila abajo del texto, el modal se ajusta al contenido (sin hoja vacía gigante).
- Header mobile más bajo: padding-top 6px + safe-area (antes 22px en app instalada), abajo 16px (antes 22px). El cierre sigue entrando.
- Revertido el achique del header (Tomas se refería a la barra de abajo). Barra de navegación inferior más baja (padding 2px, botones 44px, safe-area x0.6). Botón de Claude del header del mismo alto que el buscador.
- Check now con la sesión de Google vencida: en vez de listar 'Session expired' por proyecto, pide Reconectar y reintenta solo.
