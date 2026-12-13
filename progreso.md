# Progreso de Guillermo

> El profesor actualiza este archivo al cierre de cada sesión.
> Después de cada sesión: reemplazar en el conocimiento del Proyecto de Claude y hacer commit en GitHub.

## Objetivo
Ser desarrollador full-stack y tener un portafolio de 3 a 5 proyectos que resuelvan problemas reales, publicados en GitHub y en línea, para buscar trabajo en 3 a 5 meses (marzo–mayo 2027).

## Dónde estoy
- **Proyecto actual:** Proyecto 1 · Mi portafolio personal (ya tiene HTML y CSS empezados por su cuenta)
- **Hecho:** Proyecto 0 terminado. Git configurado. Repo `aprendizaje` creado desde la terminal y publicado en GitHub: https://github.com/guilleocampo/aprendizaje
- **Próximo paso:** Sesión 3 → subir este `progreso.md` actualizado (add, commit, push) y revisar juntos el HTML y CSS del portafolio.

## Nivel por área
Escala: ⬜ sin empezar · 🟨 básico · 🟧 intermedio · 🟩 sólido

| Área | Nivel | Notas |
|---|---|---|
| HTML | 🟨 | Usa etiquetas semánticas (header, ul, footer, main, label+input). Ojo: elegir la etiqueta según el propósito (mostrar un dato ≠ pedirlo con un form). |
| CSS | 🟨 | Conoce flexbox (display, justify-content, align-items) y encontró `gap`. Box model entendido tras corrección (content-box vs border-box). Falta: media queries y responsive. |
| JavaScript | 🟨 | Su punto más fuerte: let/const, reasignación, concatenación y orden de operaciones bien explicados. |
| Git y GitHub | 🟨 | Hizo su primer repo, commit y push. Entiende el ciclo carpeta → stage → commit → push (con la analogía del álbum de fotos). Falta: mensajes de commit con verbo, ramas, README. |
| Terminal (PowerShell) | 🟨 | pwd, ls, mkdir, cd, mv. Lee errores y los corrige solo (`mkir`). Le costó armar rutas: origen vs. destino. Eligió PowerShell en lugar de CMD. |
| VS Code (atajos y extensiones) | 🟨 | Abrir archivos desde la terminal con `code`. Ctrl + S. Ctrl + Ñ (terminal integrada). |
| Diseño (color, tipografía, espaciado) | ⬜ | |
| Frameworks y bibliotecas | ⬜ | |
| Bases de datos | ⬜ | |
| Backend | ⬜ | |
| Inglés técnico | 🟨 | Lee mensajes de Git y GitHub y los traduce ("push an existing repository"). Distingue *warning* de *error*. |

## Proyectos del portafolio
| # | Proyecto | Estado | Repo | Link publicado |
|---|---|---|---|---|
| 0 | Entorno y repositorio de aprendizaje | ✅ Terminado | [aprendizaje](https://github.com/guilleocampo/aprendizaje) | — |
| 1 | Portafolio personal | 🔄 En curso (HTML y CSS propios) | — | — |
| 2 | Cotizador de presupuestos | ⬜ | — | — |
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

## Dificultades a seguir
- A veces se traba y abandona → achicar problemas, marcar el proceso, proponer pausas.
- Leer con atención el enunciado (en la pregunta 1 respondió algo distinto a lo pedido).
- Teclado: comillas dobles `"` = Shift + 2 (no confundir con `¨`).
- Rutas de archivos: pensar "¿dónde está el archivo AHORA?" (origen) y "¿a dónde lo llevo?" (destino). Verificar con `ls` antes de mover.
- A veces responde solo una parte de lo que se le pregunta.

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

## Atajos de VS Code aprendidos
| Atajo | Qué hace |
|---|---|
| Ctrl + S | Guardar el archivo (el puntito en la pestaña = cambios sin guardar) |
| `code archivo` (desde la terminal) | Abrir un archivo en VS Code |
| Ctrl + Ñ | Abrir o cerrar la terminal integrada de VS Code (en teclado en inglés: Ctrl + `) |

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

## Desafíos propuestos
| Fecha | Desafío | ¿Hecho? |
|---|---|---|
| 2026-12-12 | Desde PowerShell: dentro de `proyectos`, crear la carpeta `prueba`, entrar, volver con `cd ..` y verificar con `ls`. Investigar qué hace `rmdir` y borrar `prueba`. | ⬜ |
| 2026-12-13 | Reemplazar `progreso.md` en `aprendizaje` por esta versión y subirla sola: `git status`, `add`, `commit` con un mensaje que empiece con verbo, y `push`. Ver en GitHub que hay 2 commits. | ⬜ |
