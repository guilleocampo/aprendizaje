# Progreso de Guillermo

> El profesor actualiza este archivo al cierre de cada sesión.
> Después de cada sesión: reemplazar en el conocimiento del Proyecto de Claude y hacer commit en GitHub.

## Objetivo
Ser desarrollador full-stack y tener un portafolio de 3 a 5 proyectos que resuelvan problemas reales, publicados en GitHub y en línea, para buscar trabajo en 3 a 5 meses (marzo–mayo 2027).

## Dónde estoy
- **Proyecto actual:** Proyecto 0 · Preparar el entorno
- **Hecho:** Git instalado (2.56.1) y configurado (nombre, email, rama `main`). Primeros comandos de terminal.
- **Próximo paso:** Sesión 2 → repaso de terminal + qué es un repositorio, crear el repo `aprendizaje` desde la terminal (`git init`, `git status`, `git add`, `git commit`) y subirlo a GitHub con este `progreso.md`.

## Nivel por área
Escala: ⬜ sin empezar · 🟨 básico · 🟧 intermedio · 🟩 sólido

| Área | Nivel | Notas |
|---|---|---|
| HTML | 🟨 | Usa etiquetas semánticas (header, ul, footer, main, label+input). Ojo: elegir la etiqueta según el propósito (mostrar un dato ≠ pedirlo con un form). |
| CSS | 🟨 | Conoce flexbox (display, justify-content, align-items) y encontró `gap`. Box model entendido tras corrección (content-box vs border-box). Falta: media queries y responsive. |
| JavaScript | 🟨 | Su punto más fuerte: let/const, reasignación, concatenación y orden de operaciones bien explicados. |
| Git y GitHub | 🟨 | Instalado y configurado. Entiende `--global` y el archivo `.gitconfig`. Falta: repos, commits, GitHub. |
| Terminal (PowerShell) | 🟨 | pwd, ls, mkdir, cd, cd .. Sabe leer un error básico (primera línea + palabra clave en inglés). |
| VS Code (atajos y extensiones) | 🟨 | Abrir archivos desde la terminal con `code`. Ctrl + S. |
| Diseño (color, tipografía, espaciado) | ⬜ | |
| Frameworks y bibliotecas | ⬜ | |
| Bases de datos | ⬜ | |
| Backend | ⬜ | |
| Inglés técnico | ⬜/🟨 | Empezó glosario. Buscó en MDN en inglés. |

## Proyectos del portafolio
| # | Proyecto | Estado | Repo | Link publicado |
|---|---|---|---|---|
| 0 | Entorno y repositorio de aprendizaje | 🔄 En curso | — | — |
| 1 | Portafolio personal | ⬜ | — | — |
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

## Dificultades a seguir
- A veces se traba y abandona → achicar problemas, marcar el proceso, proponer pausas.
- Leer con atención el enunciado (en la pregunta 1 respondió algo distinto a lo pedido).
- Teclado: comillas dobles `"` = Shift + 2 (no confundir con `¨`).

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

## Atajos de VS Code aprendidos
| Atajo | Qué hace |
|---|---|
| Ctrl + S | Guardar el archivo (el puntito en la pestaña = cambios sin guardar) |
| `code archivo` (desde la terminal) | Abrir un archivo en VS Code |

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

## Desafíos propuestos
| Fecha | Desafío | ¿Hecho? |
|---|---|---|
| 2026-12-12 | Desde PowerShell: dentro de `proyectos`, crear la carpeta `prueba`, entrar, volver con `cd ..` y verificar con `ls`. Investigar qué hace `rmdir` y borrar `prueba`. | ⬜ |
