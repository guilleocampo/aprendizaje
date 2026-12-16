# Progreso de Guillermo

> El profesor actualiza este archivo al cierre de cada sesión.
> Después de cada sesión: reemplazar en el conocimiento del Proyecto de Claude y hacer commit en GitHub.

## Objetivo
Ser desarrollador full-stack y tener un portafolio de 3 a 5 proyectos que resuelvan problemas reales, publicados en GitHub y en línea, para buscar trabajo en 3 a 5 meses (marzo–mayo 2027).

## Dónde estoy
- **Proyecto actual:** 🚧 **Proyecto 2 · Cotizador de presupuestos para un técnico de celulares** (arrancó en la sesión 11). Proyecto 1 (portafolio) terminado 🏁.
- **Cotizador:** carpeta `C:\Users\guill\proyectos\cotizador` (con `css/` y `js/`), repo público https://github.com/guilleocampo/cotizador con README y primer commit `f7cc769` "Crea la estructura inicial del cotizador". **Sesión 12:** `index.html` tiene el formulario completo de la v1 (5 bloques: Taller, Cliente, Equipo, Trabajo, Condiciones), validado sin errores, enlazado a `css/styles.css` y `js/app.js` (todavía vacíos). Unido a `main` con el **pull request #1 del cotizador** (merge `7c9fda8`), hecho desde casa a la noche.
- **Hecho:** Proyecto 0 terminado. Portafolio en `C:\Users\guill\proyectos\portafolio` y en GitHub: https://github.com/guilleocampo/portafolio. Propósito definido: **portafolio** (no blog) para clientes pyme y reclutadores.
- **🌐 Publicado:** https://guilleocampo.github.io/portafolio/ (GitHub Pages, rama `main`, carpeta raíz). Cada `push` a `main` actualiza la página en 1 o 2 minutos.
- **Todo subido a GitHub**, con README. Ojo: desde la red del trabajo no se puede hacer `push` (firewall); hacerlo desde casa.
- **Forma de trabajo nueva (pedida por Guillermo):** cada cambio real va en **su propia rama** y después se une a `main`. Se usan la terminal **y** el panel Source Control de VS Code, viendo a qué comando equivale cada botón.
- **📱 Responsive terminado (sesión 8):** rama `fix/responsive` unida a `main` con el **pull request #1** (merge 4aedb06). La página online ya se ve bien en el celular (probado en su teléfono).
- **✉️ Formulario real (sesión 9):** conectado a **Formspree** (`action` = su *endpoint*, `method="post"`). Rama `feature/formulario` unida a `main` con el **pull request #2** (merge cc00afb). Probado online desde el celular: los mensajes llegan a su mail. Plan gratis: 50 mensajes por mes.
- **♿ Accesibilidad (sesión 10):** contorno visible con `:focus-visible` + `outline` + `outline-offset` en links, campos y botón. Rama `fix/accesibilidad` unida a `main` con el **pull request #3** (merge 7ee7595). Rama borrada en GitHub y en la compu, `fetch --prune` hecho. Pendiente: confirmar con Tab en la página **publicada**.
- **Próximo paso:** Sesión 13 → **primer JavaScript del cotizador**: leer los precios del formulario y calcular el total. Desde el trabajo se puede hacer todo menos `push`.
- **Mejora futura (cuando sepa JS):** que al enviar el formulario la persona **no se vaya** a la página de Formspree (enviar con JavaScript y mostrar un mensaje de gracias en la misma página).
- **Borrador de contenido:** `portafolio/contenido-borrador.md` (archivos del proyecto).
- **Importante:** desde ahora se trabaja en `proyectos\portafolio`. La carpeta vieja `OneDrive\Escritorio\Blog guille` queda como respaldo: no editar ahí.

## Nivel por área
Escala: ⬜ sin empezar · 🟨 básico · 🟧 intermedio · 🟩 sólido

| Área | Nivel | Notas |
|---|---|---|
| HTML | 🟨 | Estructura semántica sólida en su portafolio (header, nav, main, section, footer, anclas con id). Entiende `id` (DNI del elemento) vs `for` (apunta al id) vs `name` (etiqueta del dato al enviar). Aprendió que `strong` marca **importancia** (no es solo negrita) y que la jerarquía de títulos pone arriba lo que más importa. Sesión 9: entiende `action` (a **dónde** va la carta), `method` (GET = datos a la vista en la dirección; POST = adentro del sobre) y `name` (la etiqueta de cada dato que llega). Leyó una dirección GET (`?`, `&`, `%40` = @, `+` = espacio). Sesión 12: rutas relativas `./` vs. absolutas `/`; `<link>` en el `head` y `<script>` al final del `body`; `fieldset` + `legend`; `required`, `type="tel"`, `type="text"` + `inputmode="numeric"` para DNI (lo investigó solo), `type="number"` con `min` y `step="0.01"`, `textarea`, `select` + `option` (`value` para el código, texto para el usuario). Usa validator.w3.org. |
| CSS | 🟨 | Flexbox, `gap`, box model, variables en `:root`, `max-width` + `margin: 0 auto`, `transition`. Entendió la herencia (baja a todos los descendientes; color y fuente sí, padding/margin/background no). Sesión 7: primera **media query** (`@media (max-width: 768px)`, al final del archivo); entiende que `flex-direction` solo acomoda a los **hijos directos** (header → h1 y nav; nav ul → los li, "nietos"), y que un cambio solo para celular va **dentro** de la media query. Usa DevTools en modo celular. Sesión 8: distingue elementos **inline** y **block**; formulario con `display: flex` + `column` + `gap` + `max-width` en la **regla general** (no en la media query, porque el problema también estaba en la compu); selectores agrupados con coma sin repetir código; `margin-top` en el footer; lee el diagrama de cajas de DevTools y busca desbordes con `* { outline }`. Sesión 10: `:focus-visible` (solo con teclado, no con clic) vs. `:focus` y `:hover`; **`outline` no ocupa lugar y `border` sí** (lo comprobó viendo cómo se movía el menú); `outline-offset` para separar el contorno. Falta: grid, tipografía. |
| JavaScript | 🟨 | Su punto más fuerte: let/const, reasignación, concatenación y orden de operaciones bien explicados. |
| Git y GitHub | 🟨 | Dos repos hechos (aprendizaje y portafolio). Hace solo el ciclo status → add → commit. Usa `--amend` y `git log --oneline`. Entiende que `add` y `commit` funcionan sin internet y solo `push` necesita conexión. Sesión 6: publicó con GitHub Pages, hizo su primer commit + Sync desde el panel Source Control de VS Code y entiende que Sync = pull + push. Sesión 7: **primera rama** (`git branch`, `git switch`), primer commit en rama con buen mensaje, y **Publish Branch** (= `git push -u origin rama`). Lee `git log --oneline` y ve que `main` no cambia. Sesión 8: commits chicos y separados por tema (CSS por un lado, texto por otro), **primer pull request** (#1), revisión en *Files changed*, merge, Delete branch, `git switch main` + `git pull`. Sesión 9: `git fetch --prune`, `git branch -a`, `git commit --amend` antes de subir, **segundo pull request** (#2) hecho solo. Sesión 10: **tercer pull request** (#3) con descripción profesional (qué, para quién, cómo lo probé), orden correcto de limpieza (Delete branch → `switch main` → `pull` → `branch -d` → `fetch --prune`). Empezó a leer las etiquetas de `git log` (`HEAD ->`, `main`, `origin/main`, `origin/HEAD`). Falta: resolver un conflicto; afirmar *ahead* = push y *behind* = pull leyendo el log. |
| Terminal (PowerShell) | 🟨 | pwd, ls, mkdir, cd, mv, cp, rm. Lee errores y los corrige solo. Usa comillas para nombres con espacios. Le cuestan las rutas relativas vs. completas. Sigue olvidando el destino en `cp`/`mv` y a veces no mira antes de `rm`. |
| VS Code (atajos y extensiones) | 🟨 | Abrir archivos desde la terminal con `code`. Ctrl + S. Ctrl + Ñ (terminal integrada). Tab y flecha ↑ en la terminal. Panel Source Control (U = untracked, M = modified, + = add, Commit, Sync). Ctrl + Shift + V (vista previa de Markdown). Live Server. Esquina inferior izquierda = rama actual (clic para cambiar o crear). |
| Diseño (color, tipografía, espaciado) | 🟨 | Armó una paleta oscura con buen contraste (todas pasan WCAG AA, texto principal 13.9:1). Sesión 5: propuesta de valor (frase de 10 segundos), públicos de la página y CTA. Falta: tipografía, espaciado, jerarquía visual en CSS. |
| Frameworks y bibliotecas | ⬜ | |
| Bases de datos | ⬜ | |
| Backend | 🟨 | Sesión 9: primer contacto con un backend "prestado" (Formspree recibe el formulario y lo reenvía por mail). |
| Inglés técnico | 🟨 | Lee mensajes de Git y GitHub y los traduce ("push an existing repository"). Distingue *warning* de *error*. Conoce *focus* y *outline*. Leyó *working tree clean* y *ahead of origin/main*. Sesión 6: *deploy*, *branch*, *root*, *live*, *up to date*. Sesión 7: *switch*, *merge*, *invalid reference*, *media query*, *publish*, *pull request*. Sesión 8: *overflow*, *inline/block*, *visited*, *base/compare*, *wants to*, *merged*. Sesión 9: *prune*, *all*, *submit*, *endpoint*, *sign up*, *behind*; leyó el *warning* de `git branch -d`. Sesión 10: *focusable*, *outline-offset*, *HEAD*, *only one reference expected*, *able to merge*. |

## Proyectos del portafolio
| # | Proyecto | Estado | Repo | Link publicado |
|---|---|---|---|---|
| 0 | Entorno y repositorio de aprendizaje | ✅ Terminado | [aprendizaje](https://github.com/guilleocampo/aprendizaje) | — |
| 1 | Portafolio personal | ✅ Terminado (sesión 10, 8 de 8) | [portafolio](https://github.com/guilleocampo/portafolio) | [guilleocampo.github.io/portafolio](https://guilleocampo.github.io/portafolio/) |
| 2 | Cotizador de presupuestos (técnico de celulares) | 🚧 Versión 1: formulario hecho y unido a `main` (PR #1, sesión 12), falta el cálculo con JS | [cotizador](https://github.com/guilleocampo/cotizador) | — |
| 3 | Conversor con cotizaciones del dólar | ⬜ | — | — |
| 4 | Catálogo para un comercio local | ⬜ | — | — |
| 5 | Sistema de turnos | ⬜ | — | — |

## Registro de sesiones

### Sesión 0 · 2026-12-12
- Se definió el profesor, la forma de trabajo y el plan de portafolio.
- Preferencias: escalera de pistas (pregunta → concepto → ejemplo → SOLUCIÓN), explicar con sus palabras, tono exigente pero cercano, sesiones de 1 h flexibles, desafíos opcionales.

### Sesión 1 · 2026-12-12 · Diagnóstico + terminal + Git (≈2 h 20 min)
- **Diagnóstico:** HTML y CSS básicos con buena base semántica; JS bien; Git y terminal desde cero.
- **Corrigió solo (con pistas):** teléfono como párrafo en lugar de form, `name` en vez de `nombre`, `<main>`, `align-items`, `gap`, box model.
- **Terminal:** creó la carpeta `C:\Users\guill\proyectos` con `mkdir` y entró con `cd`.
- **Git:** leyó el error "no se reconoce" (command not found), instaló Git con `winget` y lo configuró.
- **Error que resolvió:** usó `¨` en lugar de comillas `"` (Shift + 2). Investigó con `--show-origin`, abrió `.gitconfig` en VS Code y dejó un solo `user.name` y el email limpio. Verificó con `git config --global --list`.
- **Bien hecho:** preguntar antes de borrar algo, y decir "no sé" con honestidad en el diagnóstico.
- **Para precisar:** sus explicaciones a veces repiten la palabra ("global es global"). Practicar explicar *qué pasa concretamente*.

### Sesión 2 · 2026-12-13 · Primer repositorio en GitHub (≈1 h 15 min)
- **Repaso:** `pwd` y `--global` bien explicados ("afecta a todos mis proyectos"): mejoró lo que se le marcó en la sesión 1. Olvidó el nombre `.gitconfig` y lo dijo con honestidad.
- **Decisión:** se queda con PowerShell en lugar de CMD (en CMD no funcionan `ls`, `pwd` ni `$HOME`).
- **Concepto:** repositorio = álbum de fotos; `add` elige quién sale en la foto (stage), `commit` saca la foto y la guarda en tu PC, `push` manda una copia a GitHub.
- **Práctica:** `mkdir aprendizaje`, `git init`, `mv` de `progreso.md` desde Descargas, `git add`, `git commit`, `git remote add origin`, `git push -u origin main`. Repo publicado.
- **Errores que corrigió:** `mkir` (leyó el error y lo arregló solo); la ruta de `mv` (`Download` sin s, y mezcló origen con destino). Lo resolvió en 3 intentos, corrigiendo de a una cosa por vez.
- **Corrección de concepto:** dijo que `add` "añade a la carpeta" y que `commit` "sube al repositorio". Se aclaró: el commit es local y subir es `push`. Lo reexplicó bien.
- **Bien hecho:** preguntar antes de ejecutar un comando dudoso; leer los dos `git status` y ver el cambio de rojo a verde.
- **Para mejorar:** mensajes de commit que empiecen con un verbo ("Agrega...", "Crea..."). Responder todas las partes de una pregunta (a veces se saltea una).
- **Novedad:** ya tiene empezado un portafolio personal en HTML y CSS → pasa a ser el Proyecto 1.

### Sesión 3 · 2026-12-13 · Revisión del portafolio (≈1 h 10 min)
- **Repaso:** commit vs push bien explicado. Se salteó la pregunta 2 (mensaje de commit), la respondió después.
- **Git solo:** subió el `progreso.md` nuevo sin ayuda: `mv`, `git status`, `git add .`, `git status`, `commit`, `push`. Verificó el stage antes de seguir.
- **Correcciones:** `mv` sin destino (en PowerShell funciona, en otras terminales no; escribir las dos partes). `git add .` suma todo lo que cambió: con pocos archivos, mejor nombrarlos. Mensaje "Modificado/Actualizado…" → regla: un verbo en presente que complete "Este commit…" → "Actualiza mis conocimientos del progreso".
- **Portafolio:** se revisó el HTML y el CSS. Bien: semántica, variables CSS, contraste, border-box, centrado del main. Se armó el mapa de 8 pasos (abajo).
- **Arregló:** renombró `textarea` → `texto-idea` en `id`, `for` y `name`. Comprobó que al hacer clic en el texto del label la caja toma el foco. Borró la regla `h1…h6` redundante (herencia).
- **Bien hecho:** preguntó antes de cambiar algo que no entendía ("¿por qué los tres iguales otra vez?") y mandó capturas para mostrar lo que veía.
- **Concepto aclarado:** que `id` y `for` tengan que coincidir no significa que no se puedan cambiar: se cambian juntos (llave y cerradura). Tener los tres atributos iguales es normal.

### Sesión 4 · 2026-12-14 · Portafolio a GitHub (≈1 h, de 0:54 a 1:55)
- **Repaso:** `id` y `for` bien. `name` costó: primero "el nombre del elemento", después "quién envía". Se aclaró con la analogía del formulario del banco: `name` es el **rótulo del dato** que llega al enviar (`texto-idea = "..."`). `git add .` vs. por nombre: bien, pero al principio se salteó el "cuándo conviene".
- **Error resuelto solo:** `cd Blog guille` fallaba porque el espacio parte el nombre en dos. Lo arregló con comillas, trayendo lo que ya sabía de `git commit -m "..."`.
- **Decisión:** el portafolio sale de `OneDrive\Escritorio\Blog guille` a `C:\Users\guill\proyectos\portafolio`. Razones: sin espacios en el nombre, y OneDrive + Git sincronizando la misma carpeta se pisan. Todos los proyectos juntos.
- **Concepto nuevo:** ruta relativa ("a dos cuadras de acá", depende de dónde estés) vs. completa ("Av. 25 de Mayo 450", funciona desde cualquier lado). `cp` copia y deja el original (más seguro que `mv`). `rm` borra sin papelera.
- **Errores en el camino:** copió la carpeta en vez del CSS (se dio cuenta solo con `ls`), `style.css` en vez de `styles.css`, nombre de archivo en el medio de la ruta. Lo borró con `rm` y lo resolvió.
- **Git solo:** `init` → `status` → `add index.html` / `add styles.css` → `status` → `commit`. Leyó `fatal: pathspec ... did not match` y corrigió el nombre. Eligió el bloque "push an existing repository" y descartó `git branch -M main` usando lo que mostraba `git status`. Repo publicado.
- **Bien hecho:** frenar y preguntar antes de ejecutar comandos dudosos; verificar con `ls` y `git status`; usar una prueba para decidir en vez de copiar recetas.
- **Para mejorar:** mensaje de commit en primera persona ("Comienzo… agrego…") → tiene que completar "Este commit…". Siempre escribir destino en `cp`. Mirar adentro antes de `rm`. Un solo tipo de barra en las rutas (`\` en Windows). `git remote add`: al principio lo confundió con "ya tengo un repo"; después lo explicó bien: es **agendar el contacto** de GitHub para que `push` sepa a dónde mandar.
- **No recordó** la segunda razón para mudar la carpeta (el espacio en el nombre, que fue su primer error del día).
- **Sesión a la 1 de la mañana:** se eligió la versión corta y se cumplió el objetivo.

### Sesión 5 · 2026-12-14 · Propósito del portafolio (≈2 h 30 min, de 9:16 a 11:45)
- **Repaso:** dijo las **dos razones** de la mudanza (OneDrive + Git se pisan, y el espacio en el nombre): mejoró respecto de la sesión 4. Precisión: Git trabaja local, el que sincroniza solo es OneDrive; los dos tocan `.git` a la vez.
- **Orden de tareas:** antes de corregir errores de tipeo, decidió que no convenía corregir el párrafo del "blog" porque se iba a reescribir. Bien razonado: primero lo que decide, después los detalles.
- **Propósito decidido:** **portafolio** (no blog). Dos públicos: clientes pyme (CTA: "que coticemos su próximo proyecto") y reclutadores (que miren los proyectos y lo contacten). Los dos terminan en el contacto → el formulario es clave.
- **Frase de 10 segundos (propuesta de valor):** pasó de "Aprendiendo, creando y construyendo mi camino" a ofrecer landing pages, sitios web, tiendas online y automatizaciones para pymes, en 3 versiones. Sumó las automatizaciones (su experiencia real con System IARG). La tienda online es un proyecto real con otro dev: al sumarla, aclarar **qué parte hizo él**.
- **HTML:** header → `Guillermo Ocampo | Junior Developer`; `h2` de Inicio → *"Llevá tu negocio a internet y ahorrá tiempo"*. Eligió ese título comparando 4 opciones y justificando ("ahorrar tiempo es lo más valioso"). Sacó el nombre repetido, pasó servicios a minúscula, corrigió "pequeñas y medianas PyMES" (redundante) y dejó el punto afuera del `strong`.
- **Conceptos:** jerarquía (el título dice lo que importa, como la tapa de un diario); `strong` = importancia, no negrita; propuesta de valor; *call to action*.
- **Depuración real 1:** `git status` decía "nothing to commit" porque VS Code tenía abierto el `index.html` de **OneDrive**. Lo encontró solo revisando dónde estaba parado.
- **Depuración real 2:** `git push` falló con `SEC_E_UNTRUSTED_ROOT`. Probó GitHub en Chrome y encontró la causa: el **firewall de la red del trabajo** (intercepta los certificados). No se desactiva la verificación SSL: se pushea desde casa. Aprendió que Git funciona sin internet salvo `push`.
- **Git:** `--amend` para corregir el mensaje de un commit no pusheado ("Cambios en sobre mí" → "Reemplaza la sección Inicio"). `git log --oneline`.
- **Bien hecho:** decir "no estoy entendiendo" en vez de adivinar; investigar los errores con pruebas; elegir con criterio y explicar por qué; querer seguir y terminar el paso.
- **Para mejorar:** mensajes de commit con verbo (el último fue "Reemplazos…"). Releer lo que pega antes de enviar (dijo "saco mi nombre" y seguía en el código). Contar las preguntas: la traducción del cartel de Chrome quedó sin responder. Escribe sin ñ por cambiar el idioma del teclado: se sugirió `Windows + Espacio` o el teclado "EE. UU. Internacional" (`AltGr + N` = ñ).
- **Detalle pendiente:** el `h2` tiene un espacio y un punto al final ("tiempo .") → los títulos van sin punto. *(Corregido en la continuación.)*

### Sesión 5 (continuación) · 2026-12-14 · Reescribir el contenido (≈2 h más, hasta las 14:05, se terminó la batería)
- **Paso 2 del mapa:** con una tabla de "buscá esto → reemplazalo por" (atajo `Ctrl + F`) corrigió los errores de tipeo y pasó el formulario a voseo. Commit `b776b97` "Corregir errores de tipeo y voseo" (casi: tiene que ser "Corrige").
- **Decisión:** reescribir todo el contenido en tono profesional. Regla: el contenido sale de él y el profe lo ordena; solo palabras técnicas que pueda defender en una entrevista.
- **Honestidad del portafolio:** System IARG todavía sin clientes reales; el sistema de turnos por WhatsApp con n8n para un spa infantil fue un **prototipo**; en la tienda online hace el **frontend** y está **en desarrollo**; se recibió de Técnico en Diseño y Desarrollo de Software (UNaF, 2024); garantía = **30 días de soporte sin costo ante fallas**.
- **Estructura nueva:** Inicio → Sobre mí → **Servicios** (nueva) → Proyectos → Contacto. Eligió poner Sobre mí antes de Servicios con una razón ("primero me presento"). Agregó el link `#servicios` al menú (coincide con el `id`).
- **Reutilizó el patrón** `ul > li > h3 + p` de Proyectos para armar Servicios. 👏
- **Concepto nuevo:** HTML ignora los Enter y los espacios de más; lo único que separa bloques son las etiquetas. Lo aplicó separando etiqueta y descripción en dos `<p>`.
- **Para mejorar:** dijo que cambió cosas que en el código pegado seguían igual → guardar (`Ctrl + S`) y releer antes de pegar. Espacios antes de los puntos (`contacte .`, `</strong> .`). Probar `Shift + Alt + F`.
- **Quedó pendiente para la sesión 6:**
  - Sobre mí: agregar "Soy" al principio; cortar "con herramientas de automatización" (repite la palabra).
  - Proyectos: sacar el "·" del principio de las descripciones; el "Mi" quedó en "HTML y CSS Mi"; en la tienda separar "Me encargo del frontend" de "Catálogo de productos…".
  - Espacios sobrantes: antes de `</h3>`, en `Servicios  </a>`, antes de los puntos y al inicio del `strong`.
  - Contacto: revisar que el texto siga el mismo tono (voseo, CTA "pedí tu cotización").

### Sesión 5 (cierre desde casa) · 2026-12-14 · 20:14 a 20:40
- **Push desde casa:** funcionó → confirmó la hipótesis del firewall del trabajo (cambiar una sola cosa y ver si el resultado cambia). Leyó `c784786..ae54605 main -> main`.
- **Pulido final:** con una lista por número de línea corrigió todo: "Soy", cortó "con herramientas", espacios antes de puntos, quitó los "·", separó "Me encargo del frontend." de la descripción, sacó el "Mi" sobrante. Usó `Shift + Alt + F` y quedó todo con buena sangría.
- **Descubrió solo:** faltaba el link de Servicios en el footer, y cambió el botón a **"Solicitar cotización"** (coincide con su CTA).
- **Commit:** *"Corrige errores de tipeo, sangría"* → primer commit del día que cumple la regla completa. Ahora usa la terminal integrada de VS Code.
- **Explicó con sus palabras:** el link del footer sabe a dónde ir por la relación entre el `href="#servicios"` y el `id="servicios"` de la sección. Correcto. Precisión: el `#` significa "buscá este `id` dentro de esta misma página".
- **Pendientes mínimos:** espacios en `Prototipo `, `comercio. `, dentro del `h1`, al inicio del `strong` y de algunos `<p>`. Menú "Sobre Mí" vs. footer "Sobre mí": elegir uno.

### Sesión 7 · 2026-12-14 · Primera rama y header responsive (≈1 h 25 min, de 22:43 a 00:07)
- **Repaso:** respondió las 3 cosas (¡mejoró!). `git push` arregla *ahead of*, esta vez lo dijo al derecho. Faltó decir que `main` es lo que se publica: un CSS a medias en `main` = página rota para el cliente. Investigó *git branch* solo: "una línea independiente de desarrollo".
- **Buena pregunta propia:** "¿una rama para todo o varias?" → regla: **una rama = un objetivo que se puede publicar entero**. Hoy: una sola rama para todo el responsive.
- **Nombre de la rama:** pasó por `css/index.html` → `fix/css-index` → `fix/css-responsive` → eligió **`fix/responsive`**. Aprendió: el nombre dice **qué problema** resuelve, no qué archivo toca; `fix/` y `feature/` son categorías; sin puntos.
- **Leyó un error y lo arregló solo:** `fatal: invalid reference: fix/resposive` (faltaba una n).
- **DevTools modo celular** (F12 + Ctrl + Shift + M con el foco en DevTools; si no, abre el menú de perfiles de Chrome). Diagnóstico: "los links se desbordan". Propuso hamburguesa (queda para JS) o uno abajo del otro.
- **Media query:** primero puso `column` al `nav ul` y **se dio cuenta solo** de que afectaba al ul y no al header. Después reemplazó la regla en vez de sumarla (los links volvieron a desbordarse); con una pregunta lo encontró. Probó `flex-wrap` (no sirve en columna → se borra). Cambió `align-items` en la regla general en vez de la media query; lo corrigió y **revisó compu y celular** antes de decir "quedó".
- **Explicó con sus palabras:** "el header contiene a sus hijos directos, el h1 y el nav; los elementos del nav son nietos del header". 👏
- **Primer commit en una rama** desde Source Control, con `git status` antes y después del `+`. Primero puso un nombre de rama como mensaje (`fix/responsive/header-nav`) → lo cambió a **"Corrige el responsive del header y el nav"** (893eeb6). **Publish Branch**: creyó que hacía merge; en realidad sube la rama a GitHub. Verificó en GitHub: 2 branches.
- **Para mejorar:** a veces sigue salteando una parte de lo que se pide (pasó 2 veces), y confunde "reemplazar" con "agregar" una regla.

### Sesión 6 · 2026-12-14 · Portafolio publicado en internet (≈1 h 30 min, de 20:58 a 22:30)
- **Repaso:** explicó bien *ahead of origin/main*, pero no dijo qué comando lo arregla (`git push`). Probó `git log --oneline` en vez de contestar de memoria. 👏
- **Desafío de la sesión 5 hecho:** espacios sobrantes y "Sobre mí". Investigó GitHub Pages solo: "hosting gratuito para sitios estáticos (HTML, CSS, JS)".
- **Buena pregunta propia:** "¿Es momentáneo? El formulario no llega a ningún lado." → GitHub Pages es gratis y permanente. Sitio **estático** = folleto impreso (todos reciben lo mismo); **dinámico** = mozo que arma el pedido. Formulario: un servicio como Formspree o Web3Forms ahora (paso 4); backend propio más adelante.
- **GitHub Pages:** verificó que `index.html` estuviera en la raíz (la "puerta de entrada"). Primero entró a los Settings de su **cuenta** en lugar de los del **repo** → truco: mirar la URL para saber *de quién* es la página. Activó Pages (rama `main`, `/ (root)`). **Página online.**
- **Probó en el celular** y diagnosticó solo "falta responsive". Se vio: el header se desborda (hay que deslizar hacia el costado), el formulario está amontonado, los links del footer quedan azules y casi no se leen, y el menú todavía dice "Sobre **M**í".
- **README:** pidió que se lo entregara hecho (decisión suya). Cambió la descripción con sus palabras ("sitios corporativos", "PyMEs"). Commit "Creo el archivo README.md" (tendría que ser "Crea…").
- **Primer commit desde VS Code:** panel Source Control, `+` = `git add archivo` (no `git add .`), Commit y **Sync Changes** = `git pull` + `git push`.
- **Explicó con sus palabras:** "git push sube mis cambios a GitHub y actualiza la rama principal, y eso afecta a mi página". Correcto. Precisión: no es en tiempo real (tarda 1 o 2 minutos) y **solo `main`** actualiza la página. Por eso conviene trabajar en ramas: lo que está a medio hacer no se publica.
- **Para mejorar:** sigue respondiendo solo una parte de lo que se le pregunta (pasó 3 veces). Dio vuelta *ahead of*: la que está **atrás** es GitHub, no tu compu.

### Sesión 8 · 2026-12-15 · Responsive terminado y primer pull request (mañana desde el trabajo 9:10 a 11:06 + tarde en casa 16:29 a 17:40)
- **Repaso:** contestó **las dos** preguntas completas (venía salteando partes). Publish Branch sube la rama; el merge a `main` cambia la página. Media query = "solo si la pantalla es angosta" (mira el **ancho**, no el alto).
- **Formulario:** diagnosticó con DevTools. Precisión: no estaba *encimado*, estaba *pegado* (leer bien el problema). Se dio cuenta solo de que el problema también estaba en la compu → el arreglo va en la **regla general**. Sabía inline vs. block y que la propiedad es `display`. Eligió `form { display: flex; flex-direction: column; gap: 10px; max-width: 500px; }` (probó 300 px y pasó a 500). Entendió `gap` = "el mueble decide el espacio entre estantes" vs. `margin` = cada libro trae su espacio. Commit d71bd75.
- **Footer:** eligió `margin-top` en el footer (no `margin-bottom` en el form) "por si mañana agrego algo abajo del form". 👏 Entendió que los links azules/violetas son el color **por defecto del navegador** (*visited*). Primero agrupó `nav ul, footer ul a` (lista con link) → lo corrigió a `nav ul, footer ul` y `nav ul a, footer ul a`. En la media query volvió a apuntar al `a` en vez del `ul` → **la caja flex es el padre, y el padre acomoda**. Terminó con `nav ul, footer ul { flex-direction: column; }` en la media query.
- **Scroll horizontal:** creyó que "no está mal"; aprendió que **scroll de costado en el celular = desborde**. Usó `* { outline: 1px solid red; }` e Inspeccionar. Culpó al header por el padding verde → leyó el diagrama: 295 + 20 + 20 = 335 < 375, inocente. Al final era una "foto vieja" del navegador: se arregló reiniciando → truco **Ctrl + Shift + R** antes de buscar errores.
- **Commits separados por tema:** ec18105 "Corrige error de tipeo en nav y footer" (Sobre mí), 1e3e612 "Corrige responsive en footer", f51ca04 "Actualiza la sangria del archivo css" (revisión antes del merge).
- **Primer pull request (#1 "Fix/responsive y tipeo"):** leyó `base: main ← compare: fix/responsive`, revisó *Files changed*. Pensó que "2 files changed" eran 2 pull requests → son 2 **archivos**; el commit nuevo se sumó solo al PR abierto. **Merge** hecho (4aedb06), `git switch main` + `git pull`. **Lo probó en su celular: funciona.** 🎉
- **Pregunta propia:** "¿por qué la terminal se queda trabada después de `git log`?" → es el paginador (`:`), se sale con **q**.
- **Para mejorar:** confundir a quién va cada propiedad (al padre o al hijo) pasó 3 veces hoy. A veces todavía saltea el "por qué".

### Sesión 9 · 2026-12-15 · El formulario envía mensajes de verdad (≈1 h 25 min, de 18:47 a 20:15, desde casa)
- **Repaso:** contestó las dos preguntas. Le faltó el "quién acomoda a quién": el **`form` (padre)** acomoda a sus **hijos directos** (`label`, `input`, `textarea`, `button`). `name` = la **etiqueta del frasco**: sin `name`, el dato no se envía.
- **Desafío de la sesión 8:** borró `fix/responsive` y definió Formspree ("un servidor que actúa como backend para formularios"). Aprendió que `git branch` solo muestra ramas **locales**: con `git fetch --prune` vio `[deleted] -> origin/fix/responsive`, y con `git branch -a` (*all*) ve también las `remotes/origin/...`.
- **Rama:** creó `feature/formulario` solo (`git branch` + `git switch`). Explicó bien **feature** (agrega algo nuevo) vs. **fix** (arregla algo roto). Atajo visto: `git switch -c`.
- **Cómo viaja un formulario (analogía de la carta):** `action` = **a dónde** va el sobre (no "de dónde"), `method` = cómo viaja (GET a la vista, POST adentro del sobre), `name` = etiqueta de cada dato. Experimento: con POST no se veía nada en la dirección y **dedujo solo que era por el `method`** 👏. Con GET vio `?nombre=...&email=...%40...` y entendió por qué POST para un contacto.
- **Formspree:** creó la cuenta y el formulario, puso el *endpoint* en el `action`, probó con Live Server: página de "gracias" de Formspree y **el mail llegó**. Explicó la cadena (le faltó el eslabón de Formspree reenviando por mail).
- **Commit y PR:** commit desde VS Code, lo mejoró con `--amend` antes de subir ("Conecta el formulario de contacto con Formspace", quedó el typo *Formspace*). **Pull request #2** hecho solo: leyó `base: main ← compare: feature/formulario`, revisó que solo cambió el `action`, merge (cc00afb). **Probado online desde el celular: funciona.** 🎉
- **Tropiezo:** hizo `git switch main` y borró la rama **sin `git pull`** → Git avisó *behind by 2 commits* y un *warning* al borrar. Lo arregló con **Sync**. Orden correcto: `git switch main` → `git pull` → recién ahí borrar la rama.
- **Al cierre contestó lo pendiente:** la página online funciona porque GitHub Pages usa el `main` **de GitHub**, no el de su compu; Git sugería `git pull`. Limpieza: primero borrar la rama en GitHub, después `git fetch --prune`.
- **Para mejorar:** sigue salteando partes de las preguntas (las completó cuando se le marcó). Copiar nombres propios en vez de escribirlos de memoria (Formspace/Formspree).

### Sesión 10 · 2026-12-15 · Accesibilidad: Proyecto 1 terminado 🏁 (≈1 h 30 min, de 20:58 a 22:30, desde casa)
- **Repaso:** `action` = a dónde van los datos, `method="post"` = cómo viajan (adentro del sobre) ✅. `git switch main` + `git pull` ✅. Le faltaron las partes del "qué pasa si…" y del "por qué": sin `action` el formulario se envía a la misma página; el merge pasó en GitHub y la compu no se entera sola.
- **Desafío de la sesión 9 (Tab):** recorrió la página con Tab y describió el orden exacto. Aprendió que Tab solo se detiene en elementos **focusable** (links, campos, botones), no en párrafos. Con capturas vio que el recuadro de Chrome se nota en el menú pero **casi no en los inputs blancos**.
- **Rama:** `fix/accesibilidad` (bien justificado: el foco ya existía, se mejora). Leyó el error `only one reference expected` y lo corrigió solo con `git switch -c`. Se salteó el `pull` antes de crear la rama, pero verificó con `git log --oneline -3` que arrancaba de `cc00afb`.
- **CSS:** adivinó `:focus-visible` por el nombre del paso. Primero usó `border` → con el experimento **vio que el menú se movía** y entendió por qué (border es parte de la caja; outline es "línea de tiza en el piso"). Regla final, agrupada con coma: `outline: 2px solid var(--color-acento)` + `outline-offset: 2px` (eligió 2px "para que sea más sutil"). Probó: con clic no aparece, con Tab sí.
- **Explicación propia ✅:** outline no ocupa espacio; focus-visible solo para quien usa teclado y no molesta al del mouse; ayuda a quien no puede usar el mouse y a personas con baja visión.
- **Commit:** "Arregla accesibilidad outline a links e inputs" (3 intentos: de 90 letras a 46). Molde para la próxima: **verbo + qué agregaste + cuándo pasa** ("Agrega contorno visible al navegar con teclado").
- **Pull request #3:** descripción con qué / para quién / cómo lo probé. Merge 7ee7595. Limpieza en el orden correcto. Aprendió que `fetch --prune` **no borra en GitHub**, solo tacha la copia de referencia en la compu.
- **Leer `git log`:** commits = fotos (la de arriba es la más nueva); lo que está entre paréntesis = post-its. `HEAD ->` = "usted está aquí", `main` = tu rama local, `origin/main` = dónde estaba `main` en GitHub la última vez que hablaste con él, `origin/HEAD` = la rama principal de GitHub. En el ejercicio copió mal el log y dijo *pull* cuando era *push* → **repasar en la sesión 11**.
- **Para mejorar:** sigue salteando partes de las preguntas y leyendo rápido (copió el log de ejemplo distinto). Truco: contar las preguntas antes de responder y copiar/pegar en vez de reescribir.

### Sesión 11 · 2026-12-16 · Arranque del Proyecto 2: el cotizador (≈55 min, de 0:50 a 1:45, desde casa)
- **Repaso `git log`:** caso A (`main` arriba) = push ✅. Caso B: primero dijo "están sincronizados", pero su explicación era correcta (el merge del PR quedó solo en GitHub). Releyendo el dibujo: `origin/main` arriba = *behind* = `git pull` ✅. Regla: post-it más arriba = el que va adelante; misma línea = sincronizados.
- **El problema real:** eligió a un **técnico de celulares** de Formosa que presupuesta en papel o por WhatsApp. Dolores: (1) errores de cálculo y pérdida de plata, (2) conflictos con clientes por no tener historial. Aprendió la diferencia entre **característica** del negocio y **dolor** (lo que sale mal).
- **Datos de un presupuesto:** quién lo emite (nombre, dirección), cliente (nombre, DNI o razón social, teléfono), equipo (marca, modelo, falla), repuestos (cantidad y precio), mano de obra, total, tiempo estimado, garantía, política de abandono a los 30 días, **fecha de emisión y validez** (se las marcó el profe: la inflación). El **precio de compra** es un dato interno: no va en el papel del cliente.
- **MVP (*Minimum Viable Product*):** sus 3 ideas se ordenan en versiones. V1: datos + total automático + imprimir. V2: historial con localStorage. V3: estados (pendiente, aprobado, en reparación, entregado). Aprobado por él.
- **Estructura desde PowerShell:** `cotizador/` con `index.html`, `README.md`, `css/styles.css`, `js/app.js`. Escribió `README.md` sin `New-Item`, **lo detectó con `ls`** y lo corrigió. Explicación propia ✅: separar carpetas para entender qué hace cada archivo; sin `New-Item` falta el verbo (la acción).
- **Repo:** README escrito por el profe a pedido suyo. `git init` → `status` → `add .` → commit → `--amend` para mejorar el mensaje (antes del push ✅) → `remote add origin` → `push -u`. Leyó solo dos errores: `gid` no se reconoce (tipeo) y *did you mean `--amend` (with two dashes)?*
- **Para mejorar:** releer el dibujo antes de responder (en el caso B respondió rápido y se contradijo). `git branch -M main` no hacía falta (ya estaba en `main`): está bien copiar las instrucciones de GitHub, pero saber qué hace cada línea.

### Sesión 12 · 2026-12-16 · El formulario del presupuesto (de 9:13 a 17:30, con cortes, desde el trabajo)
- **Repaso:** leyó bien el log (`HEAD -> main` arriba de `origin/main` = falta `push`) ✅. `--amend`: no solo cambia el mensaje, **reemplaza** el último commit; si ya estaba en GitHub, el `push` lo rechaza porque los historiales no coinciden.
- **Esqueleto y enlaces:** `link` en el `head`, `script` al final del `body` (el JS tiene que encontrar el formulario ya cargado). Error de ruta: puso `/css/styles.css` (raíz) y lo corrigió a `./css/styles.css` (carpeta del `index.html`). En GitHub Pages, `/` apuntaría a `guilleocampo.github.io/` y no a `/cotizador/`.
- **Formulario con `fieldset` + `legend`** (5 bloques). Corrigió con pistas: `requerid` mal escrito (el navegador ignora en silencio lo que no conoce), `for`/`id` distintos, `textarea` sin `name`, teléfono como `number` → `tel`. **Investigó solo** `inputmode="numeric"` para el DNI. 
- **Validador W3C:** primero pegó el código en la pestaña de URL (leyó el error *URL scheme not supported*); después usó *Direct Input* y corrigió `required` duplicado y `required` en un `label`.
- **Trabajo y Condiciones:** `min="1"` en cantidad, `min="0"` + `step="0.01"` en precios (step = de a cuánto sube el número, por defecto 1). Usó `select` por su cuenta para la forma de pago y después para la garantía (su idea: la garantía son opciones fijas). Nombres completos (`cantidad-repuesto`, no `cant-repuesto`).
- **Git:** creó la rama primero en `aprendizaje` por no mirar el prompt; la borró y la creó en `cotizador` ✅. Commits `f63977f` "Crea el formulario" y `7b2ab9f` "Agrega campos de Trabajo y Condiciones al formulario" en `feature/formulario`, sin push. Usó `git add` + `--amend` para corregir `nombre-repuesto` dentro del último commit (el código cambió de `fb3cba4` a `7b2ab9f`: es una foto nueva).
- **Explicación propia ✅:** cantidad sin `required` porque si el cliente trae el repuesto solo se cobra mano de obra; el `value` de una `option` es para el JavaScript y el texto es lo que ve el usuario.
- **Desde casa (18:40 a 18:55):** `git push -u origin feature/formulario` (entendió que `remote add` es una vez por repo y `-u origin rama` una vez por rama), **PR #1 del cotizador** con descripción (qué campos, validado con W3C, probado en Live Server), merge `7c9fda8`, rama borrada en GitHub y `fetch --prune`. `main` y `origin/main` en la misma línea ✅. Pendiente: el log todavía mostraba la rama local `feature/formulario` (falta `git branch -d`). El título del PR quedó "Feature/formulario" (el nombre de la rama): para el próximo, un título que diga qué hace.
- **Pendiente:** No explicó con sus palabras los 3 errores del validador. Mensaje "Crea el formulario" muy genérico (ya no se puede `--amend` porque no es el último commit; queda así).
- **Para mejorar:** mirar el prompt de la terminal antes de cada comando de Git; responder todas las preguntas (se salteó dos explicaciones).

## Mapa del Proyecto 1 · Portafolio
| # | Paso | Estado |
|---|---|---|
| 1 | Propósito: portafolio para clientes pyme y reclutadores. Header y sección Inicio reescritos. | ✅ |
| 2 | Texto: tipeo, voseo y reescritura profesional (Servicios nueva, Sobre mí, Proyectos, botón "Solicitar cotización") | ✅ |
| 3 | Nombres claros (`textarea` → `texto-idea`) | ✅ |
| 4 | Formulario que envíe de verdad: conectado a Formspree. Unido a `main` con el pull request #2 | ✅ |
| 5 | CSS sin repetir (regla `h1…h6` borrada por herencia) | ✅ |
| 6 | Responsive: header, menú, formulario y footer. Unido a `main` con el pull request #1 | ✅ |
| 7 | Accesibilidad: foco visible (`:focus-visible` + `outline`) para quien navega con teclado. Unido a `main` con el pull request #3 | ✅ |
| 8 | Repo `portafolio` en GitHub + README + publicado en GitHub Pages | ✅ |

## Dificultades a seguir
- A veces se traba y abandona → achicar problemas, marcar el proceso, proponer pausas.
- Leer con atención el enunciado (en la pregunta 1 respondió algo distinto a lo pedido).
- Teclado: comillas dobles `"` = Shift + 2 (no confundir con `¨`).
- Rutas de archivos: pensar "¿dónde está el archivo AHORA?" (origen) y "¿a dónde lo llevo?" (destino). Verificar con `ls` antes de mover.
- A veces responde solo una parte de lo que se le pregunta (pasó 3 veces en la sesión 3). Truco: releer y contar cuántas preguntas hay antes de enviar.
- Para pegar código en el chat: comillas invertidas ``` (no tildes ´´´).
- Rutas: relativa (depende de dónde estás parado) vs. completa (empieza con `C:\` o `$HOME`). El archivo siempre va al final de la ruta.
- Antes de `rm`, mirar qué hay adentro con `ls`.
- Ojo con tener **dos copias** del proyecto: en VS Code, pasar el mouse por la pestaña para ver la ruta del archivo que estás editando.
- Mensajes de commit: verbo en presente y en tercera persona ("Reemplaza", "Agrega", "Crea"), no sustantivo ("Cambios") ni primera persona ("Creo"). Truco: completa la frase "Este commit…".
- *ahead of origin/main* = tu compu está **adelante** y GitHub está **atrás** (le falta tu commit).
- **Nombre de rama ≠ mensaje de commit.** Rama = etiqueta corta del trabajo entero (`fix/responsive`). Commit = frase que completa "Este commit…".
- **Publish Branch ≠ merge.** Publicar sube la rama a GitHub; el merge la une a `main` (y recién ahí cambia la página).
- CSS: si un cambio es **solo para el celular**, va **dentro** de la media query. Sumar una regla no es reemplazar la anterior.
- Settings de la **cuenta** (`github.com/settings`) ≠ Settings del **repo** (`github.com/usuario/repo/settings`). Mirá la URL.
- **La caja flex es el padre, y el padre acomoda.** `display: flex`, `flex-direction` y `gap` van en el contenedor (`ul`, `form`), no en los hijos (`a`, `input`). Pasó 3 veces en la sesión 8.
- En una regla con coma, **los dos lados apuntan al mismo tipo de elemento** (lista con lista, link con link).
- **Scroll de costado en el celular = algo se desborda.** La página solo tiene que moverse para arriba y abajo.
- Si algo se ve raro y no tiene sentido con tu código: **Ctrl + Shift + R** antes de buscar el error.
- Antes de corregir, **describir bien el problema** ("encimado" no es lo mismo que "pegado").
- **Después de un merge: `git switch main` → `git pull` → recién ahí `git branch -d`.** Si Git dice *behind*, tu compu está atrás.
- `git branch` solo muestra ramas **locales**; para ver también las de GitHub, `git branch -a`.
- Nombres propios (Formspree, GitHub): **copiarlos**, no escribirlos de memoria.
- Precisión en las palabras: `action` es **a dónde** se envía, no "de dónde".
- **`border` ocupa lugar (mueve a los vecinos); `outline` no.** Para el foco, siempre `outline`.
- **Leer `git log`:** `main` más arriba que `origin/main` → **push** (*ahead*). `origin/main` más arriba → **pull** (*behind*). En la misma línea → sincronizados.
- `git fetch --prune` **no borra nada en GitHub**: solo limpia en tu compu las copias de ramas que ya se borraron allá. El que borra en GitHub es el botón *Delete branch*.
- Mensaje de commit: **verbo + qué agregaste + cuándo pasa**, menos de 50 letras. Evitar "Arregla problemas" (no dice qué cambió).
- **Característica ≠ dolor.** "Usa muchos repuestos" describe el negocio; "se equivoca al sumar y pierde plata" es el problema que resolvés.
- Un archivo solo (`README.md`) no es una orden: la terminal necesita el **verbo** (`New-Item README.md`).
- Opciones largas de Git llevan **dos guiones** (`--amend`); las cortas, uno (`-m`, `-u`).
- **Mirar el prompt antes de cada comando de Git** (`PS C:\...\cotizador>`): en la sesión 12 creó la rama en el repo equivocado.
- Rutas en HTML: `./` = desde la carpeta del archivo; `/` = desde la raíz del sitio (en GitHub Pages rompe todo).
- Un atributo mal escrito (`requerid`) **no da error**: el navegador lo ignora. Por eso validar en validator.w3.org.
- `type="number"` solo para **cantidades** (se suman). Teléfono y DNI no son cantidades.
- Repetir un atributo o ponerlo donde no va (`required` en un `label`) es error.

## Glosario de inglés técnico
| Término | Pronunciación aprox. | Significado | Ejemplo |
|---|---|---|---|
| body | bódi | cuerpo (parte visible de la página) | *Put the content inside the body* |
| repository | ripósitori | repositorio, carpeta que Git vigila | *Create a new repository* |
| directory | dairéctori | carpeta | *make directory* → `mkdir` |
| not found | not fáund | no encontrado | *command not found* |
| install | instól | instalar | *Install Git before you start* |
| quotes | cuóuts | comillas | *Wrap the name in double quotes* |
| show origin | shou órigin | mostrar el origen | `git config --list --show-origin` |
| commit | kómit | confirmar; guardar una "foto" en el historial | *Commit your changes* |
| stage | stéich | escenario; área de cambios preparados | *Changes to be committed* |
| track / untracked | trak / antrákt | seguir / sin seguimiento (Git nunca lo vio) | *Untracked files* |
| initialize | iníshalais | inicializar, arrancar | `git init` |
| move | muv | mover | `mv` |
| downloads | dáun-louds | descargas | `$HOME\Downloads` |
| message | mésich | mensaje | `git commit -m "..."` |
| working tree clean | uórking tri clin | área de trabajo limpia (todo guardado) | después de un commit |
| warning / error | uórning / érror | aviso (no frena) / error (frena) | *warning: LF will be replaced by CRLF* |
| remote | rimóut | remoto: el repo que está en GitHub | `git remote add` |
| origin | órichin | apodo del repo remoto | `git push origin main` |
| push | push | empujar, subir a GitHub ("pushear") | `git push` |
| existing | eksísting | existente | *push an existing repository* |
| outline | áutlain | contorno; la línea que marca el foco | *The button has a blue outline* |
| layout | léiaut | disposición de los elementos en la página | *The layout breaks on mobile* |
| viewport | viúport | parte de la pantalla donde se ve la página | `<meta name="viewport">` |
| focus | fóukus | foco: el elemento activo (donde escribís o al que llegás con Tab) | *The textarea has focus* |
| inherit | inhérit | heredar | *Color is inherited from body* |
| fatal | féital | error grave: Git frena todo | *fatal: pathspec did not match any files* |
| pathspec … did not match any files | páz-spek, did not mach éni fáils | la ruta que escribiste no coincide con ningún archivo | `git add style.css` (era `styles.css`) |
| root-commit | rut kómit | commit raíz, la primera foto del álbum | `[main (root-commit) c784786]` |
| typo | táipo | error de tipeo | *There is a typo on line 30* |
| call to action (CTA) | col tu ákshon | llamado a la acción: el botón o texto que dice qué hacer | *"Pedí tu presupuesto" is the CTA* |
| amend | amén(d) | enmendar, corregir | `git commit --amend` |
| unable to access | anéibol tu ákses | no se pudo acceder / conectar | *fatal: unable to access 'https://github.com/...'* |
| untrusted | antrásted | no confiable | *SEC_E_UNTRUSTED_ROOT* |
| certificate | sertífiket | certificado: el "DNI" de un sitio web | *NET::ERR_CERT_AUTHORITY_INVALID* |
| ahead of | ajéd of | adelante de (tenés commits que GitHub todavía no tiene) | *Your branch is ahead of 'origin/main' by 2 commits* |
| debugging | dibáguing | depurar: buscar y arreglar errores | *I spent the morning debugging* |
| frontend / backend | frónt-end / bák-end | la parte que ve el usuario / la parte del servidor y los datos | *I'm in charge of the frontend* |
| whitespace | uáit-spéis | espacios en blanco (HTML junta varios en uno) | *HTML collapses whitespace* |
| deploy / deployed | diplói / diplóid | desplegar, publicar un sitio / publicado | *Last deployed by guilleocampo* |
| branch | branch | rama | *Deploy from a branch* |
| root | rut | raíz, la carpeta principal del proyecto | `/ (root)` |
| live | láiv | en vivo, publicado y funcionando | *Your site is live at…* |
| up to date | ap tu déit | al día (tu compu y GitHub tienen lo mismo) | *Your branch is up to date with 'origin/main'* |
| pull | pul | tirar, traer: bajar de GitHub lo que no tenés | `git pull` |
| untracked / modified (U / M) | antrákt / módifaid | sin seguimiento / modificado | letras al lado del archivo en VS Code |
| switch | suich | cambiar, pasar a otra cosa | `git switch fix/responsive` |
| merge | merch | unir, fusionar ramas | *Merge the branch into main* |
| invalid reference | inválid réferens | referencia inválida: no existe algo con ese nombre | *fatal: invalid reference: fix/resposive* |
| fix / feature | fiks / fíchur | arreglo / funcionalidad nueva (categorías de ramas) | `fix/responsive`, `feature/carrito` |
| media query | mídia kuíri | consulta al dispositivo: reglas CSS con condición de tamaño | `@media (max-width: 768px)` |
| wrap | rap | envolver, pasar a la línea siguiente | `flex-wrap: wrap` |
| DevTools | dev tuls | herramientas de desarrollador del navegador | F12 |
| publish branch | páblish branch | publicar la rama en GitHub | botón de Source Control |
| pull request | pul ricuést | pedido para unir una rama a `main`, con revisión | *Compare & pull request* |
| overflow | óuver-flou | desbordar: algo se sale de su caja | *The footer overflows on small screens* |
| inline / block | ín-lain / blok | en línea (uno al lado del otro) / bloque (ocupa todo el ancho) | *Inputs are inline elements by default* |
| visited | vísited | visitado (link que ya abriste) | `a:visited { color: ... }` |
| base / compare | béis / kompér | rama de destino / rama que traés | `base: main ← compare: fix/responsive` |
| wants to | uónts tu | quiere | *guilleocampo wants to merge 5 commits into main* |
| merged | merchd | unido, fusionado | *Pull request successfully merged and closed* |
| prune | prun | podar (cortar ramas secas) | `git fetch --prune` |
| all | ol | todas | `git branch -a` (*all*) |
| submit | sab-MIT | enviar un formulario | `<button type="submit">` |
| endpoint | ÉND-point | dirección a donde llegan los datos | *Your form's endpoint is https://formspree.io/f/...* |
| sign up / log in | sain AP / log IN | registrarse / entrar con tu cuenta | *Sign up for free* |
| behind | bi-JÁIND | atrás (lo contrario de *ahead*) | *Your branch is behind 'origin/main' by 2 commits* |
| focusable | FÓU-kus-a-bol | que puede recibir el foco (links, campos, botones) | *Links and inputs are focusable, paragraphs are not* |
| outline-offset | ÁUT-lain Ó-fset | separación entre el elemento y su contorno | *Add outline-offset so the focus ring doesn't touch the text* |
| HEAD | jed | "la punta": dónde estás parado ahora | *HEAD is now at 7ee7595* |
| only one reference expected | ÓN-li uán RÉ-fe-rens eks-PÉK-ted | se esperaba una sola referencia (le pasaste de más) | *fatal: only one reference expected* |
| able to merge | ÉI-bol tu merch | se puede unir (sin conflictos) | *Able to merge. These branches can be automatically merged* |
| quote | kuóut | presupuesto, cotización | *The client asked for a quote* |
| feature | FÍ-cher | función o característica de un programa | *Version 2 adds the history feature* |
| MVP (*Minimum Viable Product*) | em-vi-PI | producto mínimo viable: la versión más chica que ya sirve | *Let's build the MVP first* |
| root-commit | rut kó-mit | el primer commit del repo (la raíz) | *[main (root-commit) e74506d]* |
| path | paz | ruta (relativa o absoluta) | `href="./css/styles.css"` es un *relative path* |
| fieldset / legend | FÍLD-set / LÉ-yend | conjunto de campos / su título | `<legend>Cliente</legend>` |
| required | ri-CUÁIRD | obligatorio | `<input required>` |
| attribute | Á-tri-biut | atributo | *Duplicate attribute required* |
| duplicate | DIÚ-pli-keit | duplicado, repetido | *Duplicate attribute required* |
| not allowed | not a-LÁUD | no permitido | *Attribute required not allowed on element label* |
| scheme | squím | esquema (el comienzo de una URL, `https`) | *this type of URL scheme is not supported* |
| upload | ÁP-loud | subir un archivo | *Validate by File Upload* |
| step / min | step / min | de a cuánto sube / valor mínimo | `step="0.01" min="0"` |
| dropdown / select / option | DRÓP-daun / si-LÉCT / ÓP-shon | lista desplegable / seleccionar / opción | `<select>` con varias `<option>` |
| naming | NÉI-ming | cómo nombrás las cosas en el código | *Good naming makes code easy to read* |
| did you mean | did iú min | ¿quisiste decir…? (te sugiere la corrección) | *did you mean `--amend` (with two dashes)?* |

## Atajos de VS Code aprendidos
| Atajo | Qué hace |
|---|---|
| Ctrl + S | Guardar el archivo (el puntito en la pestaña = cambios sin guardar) |
| `code archivo` (desde la terminal) | Abrir un archivo en VS Code |
| Ctrl + Ñ | Abrir o cerrar la terminal integrada de VS Code (en teclado en inglés: Ctrl + `) |
| Ctrl + K, Ctrl + C / Ctrl + K, Ctrl + U | Comentar / descomentar las líneas seleccionadas |
| Tab (en la terminal) | Autocompleta nombres de carpetas y archivos, y pone comillas si hay espacios |
| Flecha ↑ (en la terminal) | Recupera el comando anterior para editarlo |
| Ctrl + G | Ir a una línea (escribís el número y Enter) |
| `!` + Tab (en un `.html` vacío) | Emmet arma el esqueleto HTML solo. Cambiar `lang="en"` por `lang="es"` (atajo de la sesión 12) |
| Ctrl + F | Buscar un texto en el archivo |
| Shift + Alt + F | Formatear documento (acomoda la sangría sola) |
| Pasar el mouse por la pestaña | Muestra la ruta completa del archivo abierto |
| Windows + Espacio (Windows) | Cambia el idioma del teclado rápido |
| Ctrl + Shift + V | Vista previa de un archivo Markdown (README.md) |
| Panel Source Control (ícono de ramitas) | `+` = add · caja de mensaje + Commit = commit · Sync Changes = pull + push · **Publish Branch** = `git push -u origin rama` |
| Esquina inferior izquierda | Muestra la rama actual; clic para cambiar o crear una rama |
| F12 (en Chrome) | Abre DevTools (herramientas de desarrollador) |
| Ctrl + Shift + M (con el foco en DevTools) | Modo celular: ver la página con el tamaño de un teléfono |
| Ctrl + P | Abrir un archivo por nombre (escribís "sty" + Enter) |
| Ctrl + Shift + R (en Chrome) | Recarga a fondo, sin usar lo guardado |
| Alt + ↑ / Alt + ↓ | Mueve la línea (o las líneas seleccionadas) hacia arriba o abajo, sin copiar y pegar (atajo de la sesión 10) |
| Clic derecho → Inspeccionar (en Chrome) | Ver las reglas y el diagrama de cajas (contenido, padding, border, margin) de un elemento |

## Comandos de terminal y Git aprendidos
| Comando | Qué hace |
|---|---|
| `pwd` | Muestra en qué carpeta estás (*print working directory*) |
| `ls` | Lista el contenido de la carpeta |
| `mkdir nombre` | Crea una carpeta (*make directory*) |
| `cd nombre` / `cd ..` | Entra a una carpeta / sube a la de arriba (*change directory*) |
| `$HOME` | Atajo a tu carpeta de usuario (`C:\Users\guill`) |
| `winget install --id Git.Git -e --source winget` | Instala Git desde la terminal |
| `git --version` | Muestra la versión de Git (sirve para saber si está instalado) |
| `git config --global user.name "..."` | Define tu nombre para todos tus proyectos |
| `git config --global user.email "..."` | Define tu email para todos tus proyectos |
| `git config --global init.defaultBranch main` | La rama principal de los repos nuevos se llama `main` |
| `git config --global --list` | Muestra tu configuración de usuario |
| `git config --list --show-origin` | Muestra toda la configuración y de qué archivo sale cada línea |
| `cd $HOME\proyectos` | Ir directo a una carpeta en un solo paso (`\` separa carpetas) |
| `mv origen destino` | Mueve un archivo. `.` = "acá, donde estoy" |
| `ls -Force` | Lista también los archivos ocultos (como `.git`) |
| `git init` | Convierte la carpeta en un repositorio (abre el álbum vacío) |
| `git status` | Muestra el estado de los archivos: sin seguimiento, preparados o todo limpio |
| `git add archivo` | Pone el archivo en el stage (elige quién sale en la foto) |
| `git commit -m "mensaje"` | Saca la foto y la guarda en el historial local |
| `git log` | Muestra el historial de commits (autor, fecha, mensaje) |
| `git remote add origin URL` | Agenda el repo de GitHub con el apodo `origin` |
| `git push -u origin main` | Sube los commits a GitHub y deja la conexión recordada (después alcanza con `git push`) |
| `git add .` | Pone en el stage **todo** lo que cambió en la carpeta (con pocos archivos, mejor nombrarlos) |
| `cd "Blog guille"` | Las comillas hacen que un nombre con espacios llegue como una sola cosa |
| `cp origen destino` | Copia un archivo y deja el original donde estaba |
| `rm nombre` | Borra (sin papelera). Mirar antes con `ls` |
| `git commit --amend -m "..."` | Reemplaza el mensaje del último commit (solo si todavía no lo pusheaste) |
| `git log --oneline` | Historial de commits, uno por línea. `HEAD -> main` = dónde estás; `origin/main` = lo que tiene GitHub |
| `New-Item README.md` | Crea un archivo vacío (*new item* = elemento nuevo) |
| `git pull` | Trae de GitHub los commits que tu compu no tiene (lo contrario de `push`) |
| `git branch` | Lista las ramas; el `*` marca en cuál estás |
| `git branch nombre` | Crea una rama (pero **no** te mueve a ella) |
| `git switch nombre` | Te mueve a esa rama |
| `git push -u origin nombre-rama` | Sube una rama nueva a GitHub (= Publish Branch) |
| **q** (cuando ves `:` al final) | Sale del paginador de `git log` y te devuelve la terminal |
| `git log --oneline -10` | Muestra solo los últimos 10 commits (no abre el paginador si entran) |
| `git switch main` + `git pull` | Volver a `main` y traer el merge que se hizo en GitHub |
| `git branch -d nombre` | Borra una rama local **solo si ya está unida** (si no, te frena) |
| `git fetch --prune` | Trae novedades de GitHub y limpia las ramas `origin/...` que ya se borraron allá |
| `git branch -a` | Lista **todas** las ramas: las locales y las copias de GitHub (`remotes/origin/...`) |
| `git switch -c nombre` | Crea la rama **y** te mueve a ella en un solo paso (*c* = *create*) |
| `git log --oneline -3` | Últimos 3 commits: sirve para ver si `main`, `origin/main` y `HEAD` están en la misma línea (sincronizados) |
| `git branch -h` | Ayuda: muestra todas las opciones de `git branch` (*h* = *help*) |
| `git branch -M main` | Renombra la rama actual a `main` (GitHub lo sugiere; si ya estás en `main`, no cambia nada) |

## Desafíos propuestos
| Fecha | Desafío | ¿Hecho? |
|---|---|---|
| 2026-12-12 | Desde PowerShell: dentro de `proyectos`, crear la carpeta `prueba`, entrar, volver con `cd ..` y verificar con `ls`. Investigar qué hace `rmdir` y borrar `prueba`. | ⬜ |
| 2026-12-13 | Reemplazar `progreso.md` en `aprendizaje` por esta versión y subirla sola: `git status`, `add`, `commit` con un mensaje que empiece con verbo, y `push`. Ver en GitHub que hay 2 commits. | ✅ |
| 2026-12-13 | En el portafolio: encontrá y corregí los errores de tipeo (paso 2 del mapa). Pista: hay al menos 8. Se suben a GitHub en la sesión 4, cuando armemos el repo `portafolio`. | ⬜ |
| 2026-12-14 (s4) | En `proyectos\portafolio`: corregí los errores de tipeo del portafolio (sigue pendiente el de la sesión 3) y subilos a GitHub con `status`, `add` por nombre, un `commit` que complete "Este commit…" y `push` (sin `-u origin main`: ya quedó agendado). | ⬜ |
| 2026-12-14 (s5) | Desde casa: `git push` de los commits y verificá en GitHub. Extra: pasá el formulario a voseo y sacale el " ." al `h2`. | ✅ |
| 2026-12-14 (s5, cierre) | Arreglá los espacios sobrantes y unificá "Sobre Mí"/"Sobre mí". Investigá qué es **GitHub Pages** (en inglés: *"GitHub Pages documentation"*) y traé una pregunta para la sesión 6. | ✅ |
| 2026-12-14 (s6) | Mandale el link de tu portafolio a una persona de confianza y pedile que lo abra en su celular y te diga **una** cosa que no se entiende. Extra: buscá en inglés *"git branch"* y traé con tus palabras qué es una rama. | 🟨 Extra hecho (rama) |
| 2026-12-15 (s7) | En la rama `fix/responsive`: pasá "Sobre Mí" a "Sobre mí" en el menú **y** en el footer, hacé commit con buen mensaje y Sync. Extra: buscá en inglés *"what is a pull request"* y traé con tus palabras para qué sirve. | ✅ (hecho en la sesión 8, y el PR lo hizo en vivo) |
| 2026-12-15 (s8) | Limpieza: si `fix/responsive` sigue en GitHub, borrala (pestaña *Branches*); después `git fetch --prune` y `git log --oneline -10` para ver que desapareció `origin/fix/responsive`. Extra: buscá en inglés *"Formspree"* y traé con tus palabras qué hace y cuánto cuesta. | ✅ (faltó el costo) |
| 2026-12-15 (s9) | Mandale el link de tu portafolio a alguien de confianza y pedile que te escriba **por el formulario** desde su celular. ¿Te llegó? Extra: navegá tu portafolio **solo con la tecla Tab** (sin mouse) y anotá dónde no se ve en qué parte estás parado. Es la entrada a la sesión 10. | 🟨 Extra hecho (Tab) |
| 2026-12-15 (s10) | En Chrome, abrí tu portafolio publicado → F12 → pestaña **Lighthouse** → marcá solo *Accessibility* → *Analyze page load*. Traé el **puntaje** y **un** problema que te marque (en inglés, tal cual). Extra: agregá al README una línea que diga que el sitio se puede navegar con teclado. | ⬜ |
| 2026-12-16 (s11) | Mostrale el README de `cotizador` a alguien que arregle celulares (o pensá en uno que conozcas) y preguntale: **¿qué dato le falta a un presupuesto tuyo?** Traé la respuesta. Extra: en `index.html` escribí solo el esqueleto (`<!DOCTYPE html>`, `head` con `title`, `body` vacío), commit y verificá con `git log --oneline` si estás *ahead*. | ⬜ |
| 2026-12-16 (s12) | ✅ Push, PR y merge hechos en la misma noche. Extra pendiente: buscá en inglés *"MDN document.querySelector"* y traé con tus palabras qué hace: es lo primero que vamos a usar en JS. | ⬜ |
