# Spec · Comercio agéntico para Candle Night Piano

> **Objetivo**: que un cliente potencial (p. ej. el responsable de eventos de un
> hotel) que busca un pianista usando ChatGPT / Claude / Perplexity encuentre a
> **Litus Piano**, obtenga un presupuesto correcto sin intervención humana, y
> pueda dejar la reserva pagada con **SumUp**.

| | |
|---|---|
| **Estado** | 📋 Propuesta — nada implementado |
| **Fecha** | 2026-08-21 |
| **Autor** | Redactado con Claude Code a petición de Litus |
| **Cobra dinero por** | SumUp (cliente consolidado). No se abre otra pasarela. |
| **Prerrequisito bloqueante** | Las decisiones de negocio de la sección 7 |

⚠️ **`docs/` no se publica en la web.** El workflow borra este directorio antes
de subir el artefacto, así que `candlenightpiano.com/docs/...` devuelve 404. Pero
**el repositorio de GitHub es público**: cualquiera puede leer este fichero en
github.com/b1nmar/LitusPiano. No incluir aquí email en claro (ver regla del
proyecto), claves de API, tarifas internas ni datos de clientes.

---

## 1. Contexto: qué funciona y qué no, a agosto de 2026

Dos hechos condicionan todo el diseño:

1. **Descubrimiento y pago son problemas distintos.** Los protocolos de pago
   agéntico (MPP, x402, ACP, AP2) resuelven *cobrar*. No hacen absolutamente
   nada para que un agente te *encuentre*. El cuello de botella real de Candle
   Night Piano es el descubrimiento.
2. **OpenAI retiró Instant Checkout en marzo de 2026**, unos seis meses después
   de lanzarlo, y con especial énfasis en viajes y reservas por su complejidad.
   El modelo vigente es: **el agente descubre y cualifica, el pago vuelve a la
   web del comerciante**. El caso canónico es Eurostar: tiene app oficial en
   ChatGPT, pero el billete se compra en eurostar.com.

Es decir: la arquitectura que la industria ha convergido es exactamente la que
se puede montar con SumUp, sin pasarela nueva.

### 1.1 Los cuatro protocolos

| Protocolo | Qué es | Rail de liquidación | Encaje con este proyecto |
|---|---|---|---|
| **MPP** — Machine Payments Protocol (Stripe + Tempo, 18-mar-2026) | HTTP 402 + capa de sesión, extendido a transportes MCP. Intents de cargo y de sesión con vouchers firmados | Stablecoin en Tempo, **y** Visa/Mastercard, Klarna, Lightning (rail-agnostic) | Pensado para pagos **sin humano**: APIs, compute, datos. Va por **Stripe**, no SumUp |
| **x402** (Coinbase → x402 Foundation, Linux Foundation) | El servidor responde `402 Payment Required`, el cliente paga y reintenta | **Solo stablecoin** (USDC en Base/Solana) | Permissionless y gratis, pero **SumUp no puede recibir USDC** |
| **ACP** — Agentic Commerce Protocol (OpenAI + Stripe) | Checkout de comercio con humano presente | Fiat | Es el caso de uso que se retiró en marzo 2026 |
| **AP2** (Google) | Capa de *prueba de autorización*, no de pago | Agnóstico | Complemento futuro, no alternativa |

### 1.2 Por qué ningún protocolo de pago sirve "tal cual"

- Un hotel europeo **no tiene wallet con USDC**, y si la tuviera, el importe no
  puede entrar en SumUp: haría falta wallet propia, off-ramp a euros y una
  conversación fiscal desproporcionada para 300 €.
- Contratar a un pianista **exige humano en el bucle**: confirmar fecha,
  comprobar si hay piano en la sala o hay que llevarlo, cuadrar desplazamiento,
  firmar y emitir **factura con IVA**. Ningún protocolo resuelve eso.

**Conclusión**: x402 y MPP no son un canal de ingresos para este negocio. Son,
como mucho, señalización y preparación. Ver capa 3.

---

## 2. Alcance

### En alcance

- Hacer el sitio legible e interrogable por máquinas (capas 0 y 1).
- Un servidor MCP que cotice y genere enlace de pago SumUp (capa 2).
- Dejar preparado el hueco para x402 / MPP sin implementarlo (capa 3).

### Fuera de alcance

- Abrir cuenta en Stripe o cualquier otra pasarela.
- Calendario con sincronización bidireccional (Google Calendar, CalDAV).
- Contratos electrónicos, firma digital, facturación automática.
- Cobro del importe total online. Solo **señal**.
- Pagos autónomos sin humano. Siempre habrá una persona que pulsa "pagar".

---

## 3. Arquitectura: cuatro capas

```
Capa 3  x402 / MPP  ......  experimental, NO hacer todavía
Capa 2  Servidor MCP  ....  cotiza, pre-reserva, devuelve enlace SumUp
Capa 1  Datos JSON  ......  precios y disponibilidad, fuente de verdad
Capa 0  Legibilidad  .....  JSON-LD, robots.txt, llms.txt, sitemap
        └─ sin esta capa, todo lo de arriba es decorado
```

---

## 4. Capa 0 — Legibilidad por máquinas

**Estado actual: cero.** El sitio no tiene ni una línea de JSON-LD, ni
`robots.txt`, ni `llms.txt`, ni `sitemap.xml`. Solo `<meta description>` y cuatro
etiquetas Open Graph. Un agente que aterriza en candlenightpiano.com tiene que
inferir precio, ciudad base, radio de desplazamiento y duración leyendo párrafos
en uno de diez idiomas.

Esta capa es **la que mueve la aguja** y tiene el mejor ratio esfuerzo/impacto.
Efecto colateral: mejora también el SEO clásico en Google.

### 4.1 JSON-LD en `index.html`

Un único bloque `<script type="application/ld+json">` con un `@graph` que
contenga:

| Tipo | Contenido |
|---|---|
| `Person` / `MusicGroup` | Litus Piano, `sameAs` → YouTube `@LitusPiano` y TikTok `@litus_piano`, `image` → retrato del artista |
| `Service` | Candle Night Piano, `serviceType`, `provider` → el `Person`, `areaServed` → los países del mapa de Europa ya existente, `termsOfService` |
| `Offer` | `price: 300`, `priceCurrency: EUR`, `eligibleDuration: PT45M`, `availability`, `priceValidUntil` |
| `FAQPage` | Las preguntas que un hotel hace de verdad: ¿traes el piano? ¿cuánto dura? ¿velas reales o LED? ¿cómo se calcula el desplazamiento? ¿qué necesitas de la sala? |
| `VideoObject` | Los clips del hero, para que se indexen |

**Reglas**:
- El email **nunca** en claro (regla del proyecto). Usar `contactPoint` con la
  URL del formulario, no `mailto:`.
- Los textos del JSON-LD en **inglés**, que es el idioma que los rastreadores
  cruzan mejor entre mercados. La web sigue siendo multilingüe.
- El precio del JSON-LD y el de `pricing.json` (capa 1) **deben coincidir**;
  cualquier divergencia hace que el agente cotice mal.

### 4.2 `robots.txt`

Permitir explícitamente los rastreadores de IA, que hoy no están declarados:
`GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-User`,
`PerplexityBot`, `Google-Extended`, `Bingbot`. Referenciar el sitemap.

### 4.3 `llms.txt`

Markdown en la raíz: H1 con el nombre, blockquote con el resumen del servicio
(45 min, 300 €, base Barcelona, cobertura europea), y secciones H2 con enlaces a
las páginas y ficheros útiles — incluidos los endpoints de la capa 1.

### 4.4 `sitemap.xml` y `/.well-known/agent-card.json`

El sitemap es trivial (una sola página + los JSON). El *agent card* es convención
emergente, **no un estándar consolidado**: se incluye porque cuesta diez minutos,
no porque haya garantía de que alguien lo lea.

### 4.5 Verificación

Aceptación de la capa 0:
- El JSON-LD pasa el validador de schema.org sin errores.
- En los logs / analítica de Cloudflare aparecen visitas de `GPTBot`,
  `ClaudeBot` y `PerplexityBot`. **Esta es la señal que decide si merece la pena
  invertir en la capa 2.**
- Preguntando a ChatGPT y Claude "cuánto cuesta contratar a Litus Piano", la
  respuesta cita 300 €, 45 minutos y Barcelona, sin inventarse nada.

**Esfuerzo estimado: 3–4 h.**

---

## 5. Capa 1 — Datos consultables

Dos ficheros JSON servidos estáticos desde GitHub Pages, generados por un script
en `scripts/` a partir de **un único fichero fuente** que edita Litus. Objetivo:
eliminar el peor riesgo del canal agéntico — que un agente se invente el precio
o prometa una fecha ocupada.

### 5.1 `/api/pricing.json`

Debe contener, como mínimo: precio base, moneda, duración, qué incluye y qué no,
tarifa de desplazamiento **por franjas** (misma ciudad / provincia / península /
Europa), si el IVA está incluido, importe de la señal, política de cancelación y
un `valid_until`.

### 5.2 `/api/availability.json`

Fechas ocupadas y libres de los próximos 6 meses, con `generated_at` y un
`disclaimer` de que la disponibilidad es orientativa hasta confirmación.

### 5.3 Reglas

- Ambos ficheros con `Access-Control-Allow-Origin: *` (GitHub Pages ya lo hace
  para ficheros estáticos) y enlazados desde `llms.txt`.
- **Fuente de verdad única**: si el calendario real vive en otro sitio, este
  fichero miente. Ver decisión 7.2.
- Versionado: `"schema_version": 1` en ambos.

**Esfuerzo estimado: 2–3 h** (+ ~2 min de Litus cada vez que cierre una fecha).

---

## 6. Capa 2 — Servidor MCP + SumUp

Un servidor MCP desplegado en **Cloudflare Workers** (plan gratuito; la cuenta ya
existe para el DNS). Un mismo servidor sirve para tres canales: app de ChatGPT,
conector de Claude, y un chat en la propia web.

### 6.1 Herramientas expuestas

| Herramienta | Entrada | Salida | Notas |
|---|---|---|---|
| `check_availability` | `date`, `city` | libre / ocupado / requiere confirmación | Lee la capa 1 |
| `quote_performance` | `city`, `date`, `guests` | Desglose: base + desplazamiento + IVA + señal | Determinista, sin LLM |
| `create_provisional_booking` | Datos de contacto, fecha, sede | `booking_id`, caduca en 48 h | **No vinculante**; notifica a Litus |
| `get_payment_link` | `booking_id` | URL de pago | Llama a **SumUp Hosted Checkout** |
| `get_artist_info` | — | Bio, repertorio, enlaces, requisitos técnicos | Para que el agente redacte bien |

### 6.2 Integración SumUp

- `POST` a la API de SumUp creando un checkout con
  `hosted_checkout.enabled: true` y `redirect_url` de vuelta a la web.
- La **API key vive solo en los secretos del Worker**. Nunca en el repo ni en el
  cliente.
- La página de pago de SumUp ya ofrece **Apple Pay, Google Pay y tarjeta**,
  sin verificación de dominio (corre en dominio de SumUp). Requiere perfil
  verificado en SumUp para que aparezcan los wallets.
- Comisión: ~2,5 % según la web pública de SumUp (algunas fuentes citan 1,95 %
  en pago-por-uso). **Verificar la tarifa real de la cuenta.**
- Alternativa de coste cero para arrancar: un **enlace de pago reutilizable**
  creado a mano en la app SumUp Business, devuelto tal cual por
  `get_payment_link`. Pierde el importe dinámico, gana simplicidad.

### 6.3 Publicación como app de ChatGPT

Requisitos conocidos: endpoint `/mcp` **público** (localhost no vale) para que
OpenAI escanee las herramientas y verifique el dominio; verificación de
identidad individual o de empresa en el dashboard de OpenAI bajo el nombre de
publicación; nombre, logo, descripción, política de privacidad, prompts de
prueba con **5 casos positivos y 3 negativos**, y países de disponibilidad.

Implica escribir una **política de privacidad** publicable — hoy no existe en el
sitio. Contarlo en el esfuerzo.

### 6.4 Flujo completo esperado

1. El responsable de eventos pregunta en ChatGPT por un pianista para una cena
   en un hotel de Barcelona el 14 de noviembre.
2. ChatGPT encuentra candlenightpiano.com y, gracias a la capa 0, entiende con
   certeza el servicio, la duración, el precio y la cobertura.
3. Invoca `check_availability` y `quote_performance`; responde en el chat con el
   presupuesto desglosado.
4. El cliente acepta → `create_provisional_booking` → aviso a Litus y
   `get_payment_link` para la señal.
5. El cliente paga con Apple Pay. Litus confirma la fecha y factura como siempre.

El humano sigue decidiendo y sigue pagando con tarjeta. Lo que se automatiza es
el descubrimiento, la cualificación y el presupuesto — a las 23:40 de un
domingo. **Ese es el valor, no el protocolo de pago.**

### 6.5 Aceptación

- Las cinco herramientas responden correctamente desde ChatGPT y Claude.
- `quote_performance` nunca devuelve un precio distinto al de `pricing.json`.
- Una pre-reserva genera aviso a Litus **antes** de que el cliente pague.
- Una fecha ocupada nunca produce enlace de pago.

**Esfuerzo estimado: 3–5 días** (servidor, herramientas, integración SumUp,
política de privacidad, submission a OpenAI y su revisión).

---

## 7. Decisiones de negocio pendientes (bloquean el desarrollo)

Esto, y no la tecnología, es lo que impide empezar.

1. **¿Tarifa de desplazamiento pública?** Si no se publica cómo se calcula,
   ningún agente puede cotizar y todo acaba en "contacta con el artista", que es
   el statu quo.
2. **¿Cuál es la fuente de verdad del calendario?** Sin una respuesta, la capa 1
   promete fechas que no existen.
3. **¿Qué es vinculante?** Propuesta: pre-reserva **no vinculante, 48 h**, y
   compromiso firme solo al cobrar la señal.
4. **Importe de la señal.** Propuesta: 100 €, descontable del total.
5. **IVA y facturación**, especialmente en actuaciones en otros países de la UE.
   Requiere consulta con el gestor. No es una decisión técnica.
6. **Política de cancelación**, visible antes de pagar (SumUp lo agradece para
   evitar disputas).

---

## 8. Capa 3 — x402 / MPP: preparado, no implementado

Lo que *se podría* hacer y cómo quedaría el hueco:

- Un endpoint de la capa 1 detrás de **x402**: por ejemplo un "bloqueo
  prioritario de fecha" por céntimos en USDC, o acceso premium a la
  disponibilidad. Técnicamente sitúa a Litus Piano en el mapa agéntico.
- **MPP** el día que SumUp lo soporte: al ser rail-agnostic (incluye
  Visa/Mastercard vía Stripe), es el candidato más plausible a largo plazo, pero
  hoy pasa obligatoriamente por Stripe.

**Recomendación: no hacerlo todavía.** Requiere wallet, off-ramp a euros y una
conversación fiscal incómoda por importes ridículos. El retorno hoy es
aprendizaje y titular, no ingresos. Se entra cuando un cliente real lo pida.

---

## 9. Plan recomendado

| Fase | Contenido | Esfuerzo | Cuándo |
|---|---|---|---|
| **1** | Capa 0 + capa 1 | ~medio día | Ya. Barato y mejora también Google |
| **2** | Revisar logs de rastreadores IA | — | 4–6 semanas después de la fase 1 |
| **3** | Capa 2 (MCP + SumUp) | 3–5 días | **Solo si** la fase 2 muestra tráfico de bots |
| **4** | Capa 3 (x402 / MPP) | — | Solo a petición de un cliente real |

## 10. Riesgos

- **El principal**: hoy nadie busca pianistas en ChatGPT en volumen relevante.
  Los clientes siguen llegando por wedding planners, hoteles a puerta fría y
  boca a boca. Esto es una apuesta a 12–18 meses con coste bajo, no un grifo que
  se abre el mes que viene. Presentarlo de otra forma sería engañarse.
- **Volatilidad del ecosistema**: ACP nació y murió en seis meses. Cualquier
  inversión en la capa 2 o 3 debe asumir que el protocolo de moda cambia.
  La capa 0 es la única que no caduca.
- **Precio público**: publicar la tarifa de desplazamiento reduce margen de
  negociación. Decisión de negocio, no técnica.
- **Alucinación de disponibilidad**: mitigado por la capa 1 y por que ninguna
  pre-reserva es vinculante.
- **Divergencia de datos**: precio en `index.html`, en el JSON-LD, en
  `pricing.json` y en el MCP. Deben generarse todos de una única fuente o
  acabarán contradiciéndose.

## 11. Fuentes

- [Introducing the Machine Payments Protocol — Stripe](https://stripe.com/blog/machine-payments-protocol)
- [MPP, x402, ACP y AP2 comparados — Openfort](https://www.openfort.io/blog/agentic-payments-landscape)
- [x402 whitepaper](https://www.x402.org/x402-whitepaper.pdf)
- [Buy it in ChatGPT: Instant Checkout and the ACP — OpenAI](https://openai.com/index/buy-it-in-chatgpt/)
- [Key concepts – Agentic Commerce — OpenAI Developers](https://developers.openai.com/commerce/guides/key-concepts)
- [ChatGPT Tried to Replace Your Booking Engine. It Failed.](https://www.tourismtribe.com/chatgpt-instant-checkout-travel-operators/)
- [Eurostar Opens ChatGPT App for Train Search](https://deeparrival.com/news/eurostar-chatgpt-app-august-2026/)
- [Submitting apps to the ChatGPT app directory — OpenAI](https://help.openai.com/en/articles/20001040-submitting-apps-to-the-chatgpt-app-directory)
- [Hosted Checkout — SumUp Developer](https://developer.sumup.com/online-payments/checkouts/hosted-checkout)
- [Apple Pay — SumUp Developer](https://developer.sumup.com/online-payments/apm/apple-pay)
- [Enlaces de pago — SumUp](https://www.sumup.com/es-es/enlaces-pago/)
