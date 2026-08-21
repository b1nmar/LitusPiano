# CLAUDE.md — Memoria del proyecto Candle Night Piano

Contexto esencial para retomar el trabajo en futuras sesiones.

## Qué es

Landing de una sola página que promociona **Candle Night Piano**: actuación de
piano de 45 min a la luz de las velas por **Litus** (Barcelona), 300 € sin
impuestos/desplazamientos/material. Público europeo. Tono de copy: evocador y
"clickbait" elegante. **El usuario habla español; responderle siempre en español.**
Le gusta que le sorprendan con propuestas ("sorpréndeme") y decisiones tomadas
con criterio propio.

## Producción

- **Web viva**: https://candlenightpiano.com (+ redirección desde www).
- **Hosting**: GitHub Pages, source **GitHub Actions**
  (`.github/workflows/deploy-pages.yml`). Cada push a `main` despliega en ~1 min.
  El entorno `github-pages` **solo acepta deploys desde `main`**, así que el
  workflow se dispara SOLO en `main`. ⚠️ **No empujar ninguna otra rama con este
  workflow activo**: por el `concurrency: cancel-in-progress`, un push a otra
  rama cancela el run de `main` y la web se queda sin actualizar (pasó tres
  veces seguidas al sincronizar `claude/candle-night-piano-site-f9ux06`;
  arreglado quitándola de los triggers).
- **Qué se publica**: el workflow sube el repo entero SIN Jekyll salvo un paso
  `rm -rf docs CLAUDE.md scripts package.json package-lock.json` que borra esos
  ficheros de la copia del runner (no del repo). Todo lo demás SÍ se sirve en el
  dominio: `index.html`, `assets/`, `README.md`, `CNAME` y los `IMG_*.jpeg`.
  **Al añadir un fichero que no deba ser público, meterlo en esa lista.**
  Ojo: el repo de GitHub es público, así que excluirlo del sitio no lo oculta.
- **Dominio**: registrado por el usuario en **Cloudflare**. DNS ya configurado
  (4×A + 4×AAAA de GitHub Pages en el apex, CNAME www→b1nmar.github.io, todo
  "DNS only"/nube gris). Fichero `CNAME` en el repo. HTTPS emitido por GitHub.
  El token de Cloudflare usado se revocó; pedir uno nuevo si hiciera falta tocar DNS.

## Git / versiones

- Repo público `b1nmar/LitusPiano`, rama de trabajo original
  `claude/candle-night-piano-site-f9ux06` (histórica; el trabajo real va a `main`).
- **El proxy de git bloquea push de tags (403)** → usamos **ramas de versión**
  como puntos de rollback: `release/v1.0.0` … `release/v1.5.1`.
  Rollback = `git checkout -B main release/vX.Y.Z && git push origin main`
  (con permiso del usuario). Crear una `release/vX.Y.Z` nueva tras cada entrega
  y seguir versionando igual.
- El usuario a veces sube ficheros por la web de GitHub ("Add files via upload")
  → si un push a main es rechazado, `git fetch origin main && git rebase origin/main`.

## Estructura

- `index.html` — página única; textos con `data-i18n`.
- `assets/js/i18n.js` — diccionario completo en **10 idiomas**
  (es en fr de it nl sv da no fi). ~80 claves por idioma.
- `assets/js/main.js` — i18n + selector idiomas, parallax hero, escena
  scroll-driven (3 fondos), galería acordeón + lightbox, mapa de rutas SVG
  animado (Barcelona→20 ciudades), precio "clic para revelar", email "clic para
  revelar", formulario mailto, vídeo teaser, brasas flotantes, dúo del
  artista animado (initArtistPhotos: turnos de primer plano + tap).
- `assets/css/styles.css` — sistema visual: fondo #0d0a07, dorado #e8b463,
  Fraunces (display) + Hanken Grotesk (texto) vía Google Fonts.
- `assets/img/` — imágenes YA procesadas (las que sirve la web). Ojo:
  `venue-hall/artist-2/audience-2` siguen usándose como fondos de la escena
  scroll aunque ya no estén en la galería; `audience-1` ya no se usa.
- `assets/video/candle-teaser.mp4|candle-poster.jpg` — teaser 7,5 s "candelizado".
- `scripts/` — herramientas Node (sharp instalado en node_modules):
  `process-images.js` (galería v1), `process-new.js` (lote v1.5: sala con velas,
  duotonos, retrato "candelizado" con bokeh), `process-artist.js` (retrato),
  `gen-fonts.js`, `build-artifact.js`, `shoot.js` (screenshots Playwright).

## ⚠️ Originales de fotos/vídeo

Los originales estaban en `/root/.claude/uploads/<session>/` — **desaparecen al
cerrar la sesión**. En la raíz del repo quedan como fuente reprocesable:
`IMG_0777.jpeg` (retrato piano), `IMG_0772.jpeg` (sala vacía con velas) y
`IMG_5090.jpeg` (primer plano Litus) — sin personas ajenas, pueden servirse.
**Los originales con público (IMG_0775/0776) se borraron del repo tras
procesarlos**: el workflow despliega el repo salvo la lista de exclusión (ver
"Qué se publica"), y un original sin tratar quedaría público — y de todos modos
el repo es público (pasó y se corrigió en v1.5.0; siguen en el historial git —
purgarlo requeriría reescribir main). Si el usuario sube fotos de público por
la web de GitHub: procesarlas y hacer `git rm` del original en el mismo push.

## Reglas de contenido

- **Privacidad del público**: irreconocible. Fotos de público → duotono ámbar
  (`tint`) + median/blur fuerte (borra caras Y colores de ropa/pelo).
- **El artista (Litus) SÍ puede aparecer** reconocible (retrato aprobado por él).
- **Email**: `bGl0dXNwaWFub0BnbWFpbC5jb20=` (base64). **NUNCA escribirlo en
  claro** en ningún fichero servido (HTML/JS/CSS/README): solo ensamblado en
  runtime con atob + botón "Mostrar el email".
- Tarifa 300 € oculta tras botón "Descubrir la tarifa".
- Nav fija: Conciertos (#cobertura) · Tarifas (#tarifas) · Reservar · idiomas.

## ⏳ Pendiente

- **WhatsApp**: username "En_Litos" AÚN NO ACTIVO (rollout gradual de Meta;
  su app dice "pronto disponibles"). Botón actual = copiar usuario.
  Cuando el usuario diga "username activo": cambiar `#waBtn` a enlace
  `https://wa.me/<handle exacto confirmado>` (y quitar initWhatsApp de copia).
  Eligió opción A (no exponer teléfono).
- Ideas ofrecidas no hechas: testimonios, SEO/tarjeta OG al compartir,
  Google Analytics, más audio.
- **Bandera de Max Richter** en el cartel A3: puesta 🇬🇧 (compositor británico,
  nacido en Alemania); pendiente confirmación del usuario por si la prefiere 🇩🇪.

## 📄 Cartel A3 B75 (fuera del repo, en scratchpad — efímero)
Actuación de Litus en el campus deportivo **B75**: **Vie 24 + Sáb 25 julio,
19:15–20:00** ("Day 2" y "Day 3" en su calendario de semanas de 5 días). Sin
cobrar (contribución voluntaria), sin velas ni oscuridad. Ya envió email a
Thomas (encargado) y lo aceptaron. Hice un **póster A3 imprimible** (PDF vía
HTML+Playwright `page.pdf` A3): fondo oscuro cálido con **foto de piano de cola
real** (Pexels id 18238120, uso libre) arriba, título "Live Piano", fechas
centrales, **repertorio 1 columna** con banderas SVG de **igual tamaño**
(caja fija; México lleva escudo para no confundir con Italia), Clayderman en
una fila flexible, QR a la web, marca "Litus Piano · Barcelona · Spain".
Fuentes Fraunces+Hanken embebidas en base64. **No está en el repo** (era
entrega puntual); si lo pide otra vez, regenerar. Repertorio (16 piezas) y
autores completos con bandera están en el historial de la conversación.

## 🎬 Google AI Pro / Veo (contexto audiovisual)
El usuario tiene **1 mes gratis de Google AI Pro (5TB)**. Genera vídeos con
**Veo 3.1 en Flow** (flow.google): bonus de 50 créditos/día hasta 31-ago;
Fast ~20 cr, Quality ~100 cr. Así se hicieron los clips del hero (dron cenital
+ saludo). Ofrecido y NO hecho aún: **reels verticales 9:16 para TikTok/YouTube**
y tarjeta OG con Nano Banana. Consejo dado: el audio de la web debe ser SU piano
real, no música IA. Yo integro los .mp4 que él genere (bucle/póster/encuadre).

## 💳 Cobros online y comercio agéntico

Litus es **cliente consolidado de SumUp** (no abrir otra pasarela). SumUp sí
ofrece Apple Pay online: enlaces de pago sin código (app SumUp Business, ~2,5 %,
Apple/Google Pay incluidos, requiere perfil verificado), Hosted Checkout y
Payment Widget embebible (estos dos exigen backend para crear el checkout con la
API key en secreto → Cloudflare Worker, cuenta ya existente por el DNS). Apple
Pay embebido necesita registrar dominio + fichero en
`/.well-known/apple-developer-merchantid-domain-association`; el workflow sube el
repo entero sin Jekyll, así que se serviría bien. SumUp intermedia con Apple → NO
hace falta cuenta de Apple Developer ni certificados.

Estimación dada: enlace de pago + botón en la web e i18n ×10 ≈ **2 h**; widget
embebido ≈ 1 día; botón Apple Pay nativo propio ≈ 2 días.

**Spec completo en [`docs/spec-comercio-agentico.md`](docs/spec-comercio-agentico.md)**
(MPP / x402 / MCP para que un hotel lo contrate desde ChatGPT). Resumen: OpenAI
retiró Instant Checkout en mar-2026 → el agente descubre, el pago vuelve a la web
del comerciante. Plan en 4 capas; recomendado hacer solo capas 0 y 1 (JSON-LD +
robots/llms.txt + JSON de precios y disponibilidad, ~medio día) y esperar a ver
tráfico de GPTBot/ClaudeBot antes de invertir en el servidor MCP. x402/MPP: no
todavía (SumUp no recibe USDC). **Nada implementado aún**; bloqueado por
decisiones de negocio (tarifa de desplazamiento pública, fuente de verdad del
calendario, importe de la señal, IVA).

## Desarrollo / verificación

- Servir: `python3 -m http.server 8099` (a veces se cae; relanzar).
- Playwright: `require('/opt/node22/lib/node_modules/playwright')`, browser en
  /opt/pw-browsers. **El Chromium del sandbox no decodifica H.264** (el vídeo
  da "no supported sources" en tests: es normal, en navegadores reales va).
- El sandbox no resuelve dominios externos en el navegador; testear contra
  localhost (código idéntico a producción).
- ffmpeg instalable con `apt-get update && apt-get install -y ffmpeg`.
- Verificar producción con curl (grep de marcadores) tras cada deploy;
  esperar con `until curl ... | grep -q X; do sleep 10; done` en background.

## Historial de versiones

- v1.0.0 web inicial + dominio · v1.1.0 5 idiomas + mapa + repertorio
- v1.1.1 animación mapa visible · v1.2.0 sección Escucha (vídeo)
- v1.3.0 artista + galería acordeón + formulario + 10 idiomas
- v1.3.1 "Conciertos" + WA copiar · v1.4.0 email protegido + fotos enderezadas
  (retrato sin extintor + spotlight; artist-2 recta sin cartel)
- v1.5.0 galería renovada con 3 fotos nuevas (sala con velas, concierto en
  directo, público lleno; fuera "Entre velas" por repetitiva) + doble retrato
  en El artista (primer plano candelizado con bokeh delante, piano detrás,
  abanico al hover) + extintor fuera de artist-1 + originales de público
  eliminados del repo (privacidad)
- v1.5.1 dúo del artista animado: diagonal sin apenas solape, flotación suave
  y turnos de primer plano cada 5 s (tap/clic también intercambia)
- v1.6.0 barra "Sígueme" SOLO móvil (≤760px, descartable con localStorage
  `cnp_follow`, aparece tras scroll): YouTube @LitusPiano + TikTok
  @litus_piano (https://www.tiktok.com/@litus_piano). TikTok también en footer.
- v1.7.0 HERO ANIMADO: vídeo Veo 3.1 (Litus saludando) en boucle bajo el velo.
- v1.8.0 (superado por v1.8.1) hero con 2 `<video>` apilados y cross-fade JS →
  FALLABA EN iOS (Safari/WebKit bloquea 2 vídeos inline simultáneos + faltaba
  autoplay nativo): en iPhone se quedaba en imagen fija.
- v1.8.1 HERO iOS-SAFE: **un solo** `<video id="heroVid">` con `autoplay muted
  loop playsinline` NATIVOS. Los dos clips Veo (dron cenital + saludo) van
  UNIDOS con el fundido horneado en ffmpeg (xfade 0.8s), en DOS versiones ya
  encuadradas: `hero-landscape.mp4` (16:9, escritorio: dron nativo + saludo
  recortado a 16:9) y `hero-portrait.mp4` (9:16, móvil: dron recortado a 9:16 +
  saludo nativo). JS `initHero` elige la versión por ancho (≤760px → portrait) y
  da un play() de refuerzo. Póster+`.hero-bg` = `assets/img/hero-litus.jpg`
  (fotograma dron). prefers-reduced-motion → foto fija. Regla iOS: NO usar 2
  vídeos reproduciéndose a la vez; un solo elemento con autoplay nativo.
  Originales Veo en uploads (efímeros); regenerables en Flow (flow.google).
