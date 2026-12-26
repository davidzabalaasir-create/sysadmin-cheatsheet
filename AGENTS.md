# AGENTS.md — Sysadmin

Instrucciones para agentes de código (Codex, Claude Code…) que continúen este proyecto.

## Qué es

Web estática que funciona como biblioteca y cheat sheet de comandos para administradores de sistemas y redes: Linux, Windows, Active Directory, contenedores, Git, virtualización, Microsoft 365 y equipos de red (Cisco/MikroTik). El idioma principal es el **español**; la interfaz y el contenido están también **en inglés** (botón ES/EN).

- Web publicada: https://davidzabalaasir-create.github.io/sysadmin-cheatsheet/
- Repositorio: https://github.com/davidzabalaasir-create/sysadmin-cheatsheet (público, rama `main`)
- Despliegue: GitHub Pages publica automáticamente la raíz de `main` en 1–2 minutos tras cada push. No hay paso de compilación.

## Estructura

```
index.html                         Maquetación (clases de Tailwind compiladas en assets/tailwind.css)
assets/src/input.css               Entrada y configuración de Tailwind 4 (fuentes, colores y ajustes base); no hay tailwind.config.js
assets/styles.css                  Variables de color de los temas claro y oscuro y estilos complementarios
assets/theme.js                    Fija el tema (<html data-theme>) antes del primer pintado; se carga en <head>
assets/app.js                      Lógica en JavaScript vanilla: filtros, búsqueda, ficha, copiar, favoritos/recientes, práctica, PDF, idioma
assets/data.js                     Dataset: window.CHEATSHEET = { categories, commands }
assets/data-en.js                  Traducción al inglés del contenido: window.CHEATSHEET_EN[id] = { n?, d, f[], x, r? }
assets/i18n.js                     Textos de la interfaz: window.I18N.es / .en (mismas claves)
assets/terminal.js                 Terminal simulada: motor (sin dependencias); API window.SysTerminal
assets/terminal-data.js            Datos de la terminal: window.SYS_TERMINAL_DATA = { env, fs, commands }
assets/terminal.css                Estilos de la terminal (web y docs/terminal/prototype)
docs/terminal/HANDOFF.md           Especificación de la terminal (arquitectura, datos, seguridad, a11y)
docs/seguridad/AUDITORIA.md        Auditoría de seguridad de la web (CSP, XSS, CI, dependencias)
tests/app.spec.js                  Pruebas de interfaz (Playwright) · playwright.config.js
.github/workflows/ci.yml           CI: validación, CSS al día y pruebas en cada push/PR
.github/dependabot.yml             PR semanales de actualización (npm y Actions); revísalos y fusiónalos si la CI pasa
data/commands.example.json         Ejemplo documentado del modelo de datos
docs/auditoria-ubuntu-apache-mariadb.md   Informe de auditoría del stack web del usuario
scripts/validate.js                Validador del dataset, traducciones e i18n
scripts/serve.js                   Servidor estático local (lo usan las pruebas)
```

Sin frameworks ni bundler. Las únicas dependencias npm son de desarrollo (Tailwind CLI y fuentes @fontsource); en tiempo de ejecución la web no carga nada externo. **No vuelvas a usar el CDN de Tailwind ni Google Fonts.**

Archivos generados que SÍ se suben al repositorio (GitHub Pages no compila): `assets/tailwind.css`, `assets/fonts/*`, `assets/icons/*`.

## Ejecutar y validar

```bash
npm run serve                  # http://127.0.0.1:5500
node scripts/validate.js       # obligatorio tras tocar data.js, data-en.js o i18n.js (también lo ejecuta la CI)
npm test                       # pruebas Playwright (en local usa el Edge/Chrome instalado)
npm run build:css              # obligatorio tras añadir o cambiar clases en index.html o assets/app.js
node scripts/make-icons.js     # iconos y assets/og-image.png (scripts/icon.html, scripts/og.html)
```

- **Sin conexión (PWA):** `sw.js` guarda en caché los archivos de `ASSETS` (con conexión siempre pide JS/CSS/datos a la red). Si añades un archivo que la web necesita, añádelo a esa lista.
- **Capas de CSS:** las clases de Tailwind 4 van en `@layer` y `assets/styles.css` no, así que sus reglas siempre ganan a una clase que toque la misma propiedad. No dupliques una propiedad en los dos sitios.
- **Al publicar una versión:** sube a la vez `VERSION` en `sw.js`, `version` en `assets/data.js` y `APP_VERSION` en `assets/version-guard.js` (estas dos últimas deben coincidir; la validación lo comprueba). Si no coinciden en el navegador, la página limpia la caché antigua y recarga una vez.
- **Idioma:** todo texto de interfaz nuevo va en `assets/i18n.js` (en `es` y `en`) y se usa con `t("clave")`; en HTML con `data-i18n`, `data-i18n-html` o `data-i18n-attr="atributo:clave"`. Todo comando nuevo necesita su traducción en `data-en.js` o la validación falla.
- **Seguridad:** `index.html` tiene una CSP estricta (`script-src 'self'`, sin `'unsafe-inline'`): **no añadas scripts, estilos ni manejadores `on*=` en línea**; usa archivos en `assets/`. Escapa con `esc()` todo dato que vaya a `innerHTML`. Las GitHub Actions van fijadas por SHA. Informe: `docs/seguridad/AUDITORIA.md`.
- **Terminal simulada:** para que una ficha tenga botón «Probar», añade un comando a `assets/terminal-data.js` con `libraryId` igual al `id` de la ficha: las fichas `win-` van en `windows.commands` (PowerShell, sin distinguir mayúsculas, con `aliases`) y el resto en `commands` (bash). Esquema y reglas en `docs/terminal/HANDOFF.md`. Textos traducibles como `{ es, en }`. **Nunca** uses `innerHTML` en la terminal: toda salida va por `Screen` (textContent). La validación comprueba los datos.
- **Favoritos y recientes:** se guardan en localStorage (`mc.favs`, `mc.recent`) y son pseudo-categorías `fav` y `recent`.
- **Variables de usuario:** `VARS` en `assets/app.js` sustituye valores de ejemplo (jlopez/aruiz, corp.local, empresa.com/tu-dominio.com, srv01, srv02, 192.168.10.0/24). Usa esos mismos valores en los ejemplos nuevos para que sean personalizables.

Abrir `index.html` con doble clic también funciona.

## Modelo de datos (assets/data.js)

```js
{
  id: "linux-ejemplo",        // único; prefijos: linux-, win-, web- (stack Ubuntu+Apache+MariaDB), net- (equipos de red), pt- (Cisco IOS · Packet Tracer)
  name: "comando",            // un paréntesis final aclaratorio está permitido: "nc (transferir archivos)"
  os: "linux" | "windows" | "network",
  shell: "bash" | "powershell" | "cmd" | "ios" | "routeros",   // Linux → bash; network → ios/routeros
  category: "users" | "filesystem" | "network" | "processes" | "security" | "automation" | "storage" |
            "packages" | "containers" | "git" | "virtualization" | "m365" | "netdevices" | "packettracer" | "ad",
  risk: "safe" | "caution" | "danger",
  description: "Qué hace, en una o dos frases.",
  syntax: "comando [opciones] argumentos",
  requires: "sudo apt install x",          // opcional: qué hay que instalar o activar
  flags: [{ flag: "-x", description: "…" }],
  example: { command: "comando real y completo", explanation: "Escenario real de un sysadmin." },
  tags: ["palabras", "clave", "sin tildes", "para la búsqueda"]
}
```

Las categorías se definen en `categories` (id, label, labelEn, icon, os). El orden del array determina su numeración (§01, §02…).

## Convenciones de contenido

- **Español neutro** en descripciones, explicaciones y etiquetas, con su traducción al inglés británico en `data-en.js`. Los nombres de comandos y parámetros se dejan tal cual.
- Cada `example.command` debe ser un **comando real, completo y listo para copiar**, con un escenario profesional en `explanation`. Nada de `foo`/`bar`.
- Nivel de riesgo:
  - `safe`: solo lectura.
  - `caution`: cambia configuración o estado.
  - `danger`: puede destruir datos o cortar el acceso (rm -rf, format, diskpart clean, fsck, reinicios…).
- Si la herramienta no viene instalada por defecto, rellena `requires`.
- Ejemplos de Cisco IOS / Packet Tracer: topología R1/R2 y SW1/SW2, VLAN 10 Ventas, 20 Contabilidad, 99 Gestión (192.168.99.0/24); bloques de configuración completos con `configure terminal` … `end`.
- Los logs de Apache se asumen en formato **combined** de Ubuntu (`$1` IP, `$4` fecha, `$6` método, `$7` ruta, `$9` código HTTP).
- En cadenas JS escapa bien: `\\` para la barra invertida de Windows y `\\n` cuando el comando necesite un `\n` literal. Para un ejemplo de varias líneas usa `\n` real.
- Comprueba la sintaxis de los ejemplos bash, por ejemplo con `bash -n`.

## Convenciones de interfaz

- Nombre de la web: **Sysadmin** (título «Sys» + «admin» en el color de acento).
- **Logo**: el prompt de la terminal, `>` en el color de acento y `_` en el color del texto, sobre un cuadrado redondeado. El original está en `assets/icons/favicon.svg`; `scripts/icon.html` (iconos PNG), `scripts/og.html` (imagen al compartir) y la cabecera de `index.html` repiten el mismo dibujo. Si lo cambias, cámbialo en los cuatro y ejecuta `node scripts/make-icons.js`.
- Diseño de **documentación moderna** (desde v1.8.0, elegido por el usuario en sustitución del diseño editorial ámbar): limpio, IBM Plex Sans para todo el texto e IBM Plex Mono para comandos y etiquetas. **No vuelvas al estilo terminal neón** ni a la tipografía serif.
- Paleta **«Esmeralda»** (elegida por el usuario): fondos verde muy oscuro o casi blanco y acento esmeralda. Para cambiarla basta con editar los dos bloques de variables de `assets/styles.css` y los colores de `THEME_COLOR` (`assets/app.js`), `theme-color` (`index.html`) y `manifest.webmanifest`; comprueba el contraste AA.
- **Tema claro y oscuro** con botón (`#btnTheme`); sin elección guardada (`mc.theme`) sigue al sistema. Los colores de Tailwind salen de variables CSS definidas en `assets/styles.css` (`--c-paper`, `--c-bone`, `--c-accent`…): **no escribas colores hexadecimales** en clases ni en CSS; usa los tokens `paper`, `bone`, `accent` (marca), `warn` (precaución y Linux), `sky` (Windows y parámetros), `sage` (seguro y red), `blood` (peligro) y `code` (bloques de código). Comprueba siempre los dos temas. La terminal simulada (`assets/terminal.css`) usa las mismas variables y también sigue el tema; sus valores de reserva son los del tema oscuro, para el prototipo que no carga `styles.css`.
- Distribución en escritorio (≥1024 px): barra lateral fija con la marca y las categorías en vertical, barra superior fija con el buscador y el sistema, índice y ficha. En móvil hay una sola columna, las categorías son un carril horizontal y la ficha se abre como hoja a pantalla completa. Es un único DOM: `contents` + `order-N` recolocan los bloques.
- Cada fila del índice tiene un botón «Copiar» que copia el ejemplo. En la ficha se puede copiar el comando, la sintaxis y el ejemplo.
- Orden de la ficha: 01 ejemplo («En el mundo real»), 02 sintaxis, 03 parámetros, 04 etiquetas. El ejemplo va primero porque es lo que más se copia.
- En móvil el buscador (`#searchBar`) queda fijo arriba al desplazarse; por eso la barra de control está fuera de `<header>`. Los filtros de riesgo llevan texto también en móvil.
- Tamaño mínimo de letra: 11 px (no uses `text-[10px]`, salvo la insignia circular de variables).
- Enlaces directos `#id-del-comando`, navegación con ↑ ↓, `Ctrl+K` o `/` para buscar y `Alt+1–4` para elegir sistema (Todo, Linux, Windows, Red).
- Accesibilidad: botones reales (nunca controles anidados), `aria-label` en los botones de solo icono, foco visible, contraste AA (el texto más tenue es `bone-mute`, que cumple AA en los dos temas). Las pruebas lo comprueban.
- Prueba en escritorio (1440 px) y en móvil (360–375 px) sin errores en la consola; `npm test` en verde.

## Git

- Mensajes de commit en español, en imperativo y con un resumen en la primera línea.
- Haz push a `main` solo cuando el usuario lo pida o lo haya autorizado para la tarea.
- Antes de hacer commit: `npm run validate` y `npm test` en verde, y `npm run build:css` si cambiaste clases.

## Ideas pendientes (backlog)

- Tema claro opcional, manteniendo la identidad editorial.
- Exportar también a Markdown.
- Más contenido: AWS/Azure CLI, Terraform, Ansible, PostgreSQL, Nginx, Proxmox, FortiGate, Juniper.
- Modo práctica con respuesta escrita (además de opciones) y repaso de los fallos.
