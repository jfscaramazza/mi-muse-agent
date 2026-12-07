# Mi Muse Agent — Tu propio agente de IA para tu negocio

> **Crea tu propio agente de IA con Muse:** un solo cerebro que contesta el
> teléfono, responde SMS, WhatsApp y correo, y chatea en tu sitio web — todo
> desde una sola base de conocimiento que editas en un lugar.
>
> Esta es una guía viva, paso a paso. Se actualiza cada vez que cambia el
> stack. Todos los valores son **ejemplos** — reemplázalos con los datos de
> tu negocio. Nada aquí pertenece a una persona o negocio real.
>
> **Negocio de ejemplo usado en toda la guía:** Example Business LLC,
> dominio `example.com`, contacto `agent@example.com`, teléfono del negocio
> `+1 (555) 010-0000`.
>
> **¿Quieres que alguien lo construya por ti?** Escríbenos en
> [jfscaramazza.com](https://jfscaramazza.com).
>
> **¿Eres nuevo?** Empieza en la
> [landing de Mi Muse Agent](https://muse.ai/s/mi-muse-agent-landing-xnxg7kxavxtxip3xj/YUdUN4zWgeLdUerErFidaP-6RGnZ4Yc5qyePkEyQjrI)
> — enlaza todos los canales y herramientas, y el cuestionario de abajo.
>
> *Read this guide in English: [README.md](README.md).*

---

## Lo que vas a construir

Un asistente (tu agente Muse) que atiende a tus clientes en todos los
canales, entrenado desde **una sola base de conocimiento**:

```text
                    ┌──────────────────────────────┐
                    │  UNA BASE DE CONOCIMIENTO    │
                    │  (maestra): servicios,       │
                    │  precios, área, horarios,    │
                    │  enlaces de reserva, reglas  │
                    └──────────────┬───────────────┘
        ┌────────────┬─────────────┼─────────────┬──────────────┐
        ▼            ▼             ▼             ▼              ▼
   Teléfono      SMS         WhatsApp        Correo       Chatbot web
   entrante/                   (Meta /        (tu dominio   (constructor
   saliente                   Telnyx)        vía Resend)   de chatbot)
   (agente
    de voz)
```

Reglas que valen en todas partes:

1. **Un solo documento maestro.** Cambia un dato ahí primero y luego
   sincronízalo a cada canal. Nunca edites los datos del negocio
   directamente dentro de un canal.
2. **Nunca inventes datos.** Si un precio o un dato no está en la base de
   conocimiento, el agente dice que el equipo lo preparará y toma un
   recado (nombre + teléfono + motivo).
3. **Nada se envía, se paga, se borra ni se publica sin tu sí.** Primero
   el borrador, luego la aprobación.
4. **Cada canal es solo transporte.** El cerebro es el mismo en todas
   partes.

## Costos aproximados (ejemplos, verifica los precios actuales)

| Pieza | Costo de ejemplo |
|---|---|
| Número de teléfono (Telnyx) | ~$1/mes + ~$1 único |
| Llamadas de voz (Telnyx + Gemini Live) | ~$0.037/min en total (~$0.007 línea + ~$0.023 IA + cargos Telnyx) — ~$10 ≈ 240 min |
| SMS con tu propia app de teléfono (OpenSMS) | $0/mensaje más allá de tu plan de teléfono |
| SMS vía Telnyx (número dedicado) | ~$0.008/mensaje + registro 10DLC |
| WhatsApp (API de Meta Cloud, directa) | Primeras 1,000 respuestas de servicio/mes gratis, luego ~$0.0034/mensaje (utilidad/servicio en EE. UU.) |
| Envío de correo (Resend) | Plan gratis 3,000/mes, 100/día; Pro $20/mes por 50,000 |
| Chatbot web (BotWeaver o autoalojado) | Según el plan; alternativa open source $0 (ver Paso 6) |
| Cobros (Stripe) | ~2.9% + 30¢ por cobro exitoso |

## Requisitos previos

- Una cuenta de Muse (tu agente de IA).
- Un dominio propio (ejemplo: `example.com`) con el DNS administrado en
  Cloudflare (o tu proveedor de DNS).
- Cuentas: Telnyx, Resend, Google (Gmail + Calendar), Stripe y una cuenta
  de constructor de chatbots (BotWeaver) o un servidor para la alternativa
  open source.
- Un teléfono Android (para la ruta gratis de SMS) o un número Telnyx con
  SMS.

---

## Paso 0 — Cuéntanos de tu negocio (cuestionario)

Antes de instalar nada, responde el
[cuestionario (CUESTIONARIO.md)](CUESTIONARIO.md): 13 secciones cortas,
casi todo de selección simple — qué vendes, tus precios, tu área, tus
horarios, qué canales quieres que atienda el agente y cómo debe hablar con
tus clientes. Puedes responderlo por escrito o **por voz, en conversación
con tu agente Muse**: solo dile que quieres responder el cuestionario de tu
negocio por voz y te hará las preguntas una a una.

Tu agente arma tu **base de conocimiento única** con tus respuestas y la
sincroniza en todos los canales.

## Paso 1 — Consigue un número de teléfono del negocio (Telnyx)

1. Crea una cuenta de Telnyx y agrega saldo en el portal Mission Control
   (la recarga es solo por el portal; no hay API para agregar un método de
   pago).
2. Crea una **API key v2** y guárdala en la bóveda segura de tu agente —
   nunca pegues claves en el chat.
3. Busca un número disponible en tu código de área y cómpralo
   (~$1/mes + ~$1 único, voz + SMS).
   Ejemplo: `+1 (555) 010-0100`, estado activo.
4. Revisa el saldo después de la compra; el cargo puede aparecer unos
   minutos después.

> Guarda el ID del número y el ID de la orden. Necesitarás el ID del
> número para conectarlo a la aplicación de voz en el Paso 2.

## Paso 2 — El agente de voz (llamadas entrantes y salientes)

**Stack:** Pipecat (open source) + Gemini Live + Telnyx.

- **Las llamadas entrantes** usan una aplicación **TeXML** de Telnyx (Call
  Control es solo para salientes — no lo uses para entrantes).
- **Las llamadas salientes** usan la API de marcado / Call Control de
  Telnyx.
- **Cerebro:** Gemini Live (la voz más natural). Modelo de ejemplo:
  `models/gemini-3.8-live`. Alternativa local gratis: Ollama + Whisper +
  Kokoro en tu propia máquina ($0/min, voz notablemente más robótica).

### Estructura del proyecto

```text
voice-agent/
├── bot.py              # Bot Pipecat: frames Telnyx + Gemini Live
├── run.sh              # script de inicio
├── requirements.txt    # pipecat-ai, telnyx, google-genai, ...
├── .env.example        # solo nombres de variables, SIN secretos reales
├── prompts/
│   ├── prompt_es.md    # prompt de recepcionista en español (primero de prueba)
│   └── prompt_en.md    # prompt de recepcionista en inglés
└── README.md           # pasos de instalación y ejecución para tu servidor
```

### Orden de construcción

1. Escribe los prompts **desde tu base de conocimiento** (Paso 7): nombre
   del negocio con su pronunciación exacta, servicios, precios, área de
   atención, horarios, enlace de reservas, contacto humano. Deja huecos
   `[ENTRE CORCHETES]` para lo que aún no sepas; nunca inventes un precio,
   un área o un contacto.
2. Corre el bot en tu servidor, exponlo con un túnel (ejemplo: Cloudflare
   Tunnel) y crea la aplicación TeXML en Telnyx apuntando a la URL pública.
   Conecta tu número a esa aplicación.
3. Prueba con una llamada real al número: saludo, una pregunta sobre
   servicios, una pregunta sobre precios, una pregunta sobre reservas y el
   flujo de toma de recados (nombre + teléfono + motivo).
4. Agrega una API de control frente al agente (o usa la de tu plataforma)
   con al menos:
   - `GET /config` — leer voz y prompts (léelo siempre antes de editar).
   - `PUT /config` — actualizar voz o prompts.
   - `POST /notes` — instrucciones del día a día que se inyectan en la
     próxima llamada (ruta preferida para cambios temporales; nunca
     reescribas el prompt base por una nota de un día).
   - `GET /leads`, `GET /calls` — revisar mensajes e historial de
     llamadas.
   - `GET /availability`, `POST /appointments` — disponibilidad real
     desde tu calendario + sistema de reservas.
   - `POST /message` — envío inteligente: WhatsApp primero, respaldo SMS.

### Errores conocidos

- El agente **nunca debe decir que envió algo que falló**. Informa el
  canal real (WhatsApp o SMS) y el resultado real.
- El envío por WhatsApp necesita un **número remitente válido** en el
  proveedor. Un remitente inválido falla sin aviso del lado del cliente —
  verifícalo antes de prometer entrega por WhatsApp.
- Algunas APIs de control no tienen función de colgar; planifícalo.

## Paso 3 — SMS

**Ruta más barata (recomendada): OpenSMS en tu propio teléfono Android.**

1. Instala la app OpenSMS Bridge en el teléfono Android. Sirve una pequeña
   API HTTP en tu red local (puerto de ejemplo `9293`):
   - `GET /health` (sin autenticación) — estado, operadora, Wi-Fi, batería.
   - `GET /messages` (API key Bearer) — leer la bandeja de entrada.
   - `POST /sms/` con `{"number": "...", "text": "..."}` — enviar.
2. La API key es persistente (formato de ejemplo: `osms_...`). Guárdala en
   la bóveda segura; nunca la pegues en el chat. Los envíos con la clave
   devuelven `{"status": "sent", "id": "..."}`.
3. Mantén el teléfono cargado y con Wi-Fi. Revisa `/health` antes de
   depender de él — una batería muerta significa que no hay SMS.
4. Si la clave guardada en la bóveda alguna vez devuelve
   `403 Invalid API key` mientras la misma clave pegada directa funciona,
   **no la vuelvas a ingresar a ciegas**: diagnostica primero si el valor
   guardado o la ruta de la petición está mal.

**Ruta con número dedicado:** SMS de Telnyx desde tu número del negocio
(~$0.008/mensaje + registro 10DLC). Úsala cuando quieras que los clientes
respondan al número del negocio en vez de a una línea móvil personal.

**SMS entrantes:** nada llega empujado por defecto. O revisas la bandeja
de entrada en un horario acordado, o reenvías cada llegada con un webhook
a un endpoint que construyas.

## Paso 4 — WhatsApp

Ninguna ruta es "solo actívala". Elige una a conciencia:

| Ruta | Costo | Contrapartida |
|---|---|---|
| API de Meta Cloud (directa) | $0 de plataforma; tarifas de Meta por mensaje | La más barata; más configuración (verificación de Meta Business, plantillas) |
| WhatsApp de Telnyx | Tarifas de Meta + ~$0.004/mensaje | Una sola factura; el número debe ser válido en Telnyx |
| Open source (Evolution API / WAHA) | Software $0 | No oficial; riesgo de bloqueo y de mantenimiento — solo con aceptación escrita del riesgo y una ruta oficial de respaldo |

Reglas:

- Las **primeras 1,000 respuestas de servicio por número por mes son
  gratis**; luego ~$0.0034/mensaje para utilidad/servicio en EE. UU.
  (marketing es más caro).
- Escribe libremente solo dentro de la ventana de 24 horas de servicio al
  cliente; fuera de ella, usa una plantilla aprobada por Meta.
- Envío inteligente: intenta WhatsApp primero y cae a SMS automáticamente
  cuando no hay ventana activa.

## Paso 5 — Correo desde tu propio dominio (Resend)

**Meta:** que los clientes vean el correo desde `agent@example.com`, no
desde el buzón de tu asistente. Resend es **solo envío**; la recepción
sigue en Gmail / el buzón de tu asistente.

1. Crea una cuenta de Resend y una API key (panel → API Keys; la clave
   completa se muestra una sola vez). Guárdala en la bóveda segura, nunca
   en el chat.
2. Agrega tu dominio en Resend (ejemplo: `example.com`). Resend devuelve 4
   registros DNS para publicar en Cloudflare:
   - TXT DKIM en `resend._domainkey`
   - MX en `send` → el host SMTP de tu región, prioridad 10
   - TXT en `send` → `v=spf1 include:amazonses.com ~all`
   - CNAME en `rsend` → el host de retorno de Resend
3. **Estos registros viven en subdominios** (`send`, `resend._domainkey`,
   `rsend`). **No** tocan tu MX raíz (Google), tu SPF raíz ni tu DKIM de
   Google. Tu Gmail sigue recibiendo y enviando exactamente igual.
4. Activa la verificación en Resend. El estado pasa de `not_started` a
   `pending` y a `verified` (normalmente minutos, hasta 72 horas).
5. Envía un correo de prueba desde `agent@example.com` a tu propia
   dirección y revisa su estado de entrega. Ejemplo de primer envío:
   `delivered`.
6. **Remitente por defecto:** que todo correo del negocio salga desde
   `agent@example.com` (o la dirección de agente que elijas), salvo que
   nombres otra para un mensaje específico.

> Consejo: si tu cuenta ya tiene un subdominio verificado (ejemplo:
> `lists.example.com`), puedes enviar desde ahí desde el primer día
> mientras se verifica el dominio raíz.

## Paso 6 — Chatbot web

**Recomendado: quédate con el chatbot que ya tienes.** Si ya tienes un
constructor de chatbots en tu propio dominio (ejemplo: BotWeaver), quédate
con él como único chatbot web — no tengas dos. Aliméntalo con la misma base
de conocimiento que el agente de voz (Paso 7) y lleva sus leads al mismo
lugar.

- Entrena con Markdown/archivos y se incrusta con un snippet; permite
  traspaso a humano con transcripción.
- Si la subida del archivo falla, pega el contenido con su propio
  formulario manual de conocimiento — el contenido de entrenamiento es
  idéntico de cualquier forma.
- Si una entrada vieja de conocimiento no se puede borrar (botón de
  borrar sin respuesta), vacíala en su lugar y márcala como reemplazada
  para que no alimente datos desactualizados.

**Alternativa open source / barata ($0):** AnythingLLM + Ollama en tu
propia máquina, o Typebot autoalojado.

## Paso 7 — La base de conocimiento unificada (el corazón del sistema)

Crea **un solo documento maestro** (ejemplo:
`base-conocimiento-unica.md`). Todo lo siguiente vive ahí, y solo ahí:

- Identidad: nombre del negocio, ubicación, **área de atención**, sitio
  web, enlace de reservas, horarios, contacto humano (teléfono, WhatsApp,
  correo).
- Pronunciación: cómo debe decirse el nombre del negocio en las llamadas.
- Servicios (cada uno con lo que incluye).
- Precios y reservas: cada precio que exista, con su enlace de reserva y
  métodos de pago. Si un servicio no tiene precio fijo, escribe
  "cotización por proyecto" — nunca un número inventado.
- Preguntas frecuentes: cuánto toma un proyecto, cómo pedir una cotización
  a medida.
- Reglas de atención: nunca inventar datos; responder solo lo preguntado;
  las reservas van por el enlace de reservas; tomar recados con nombre +
  teléfono + motivo; nunca pedir datos de tarjeta; si el cliente se molesta
  o pide un humano, ofrecer tomarle el mensaje o darle el contacto
  directo.

### Tabla de sincronización

| Canal | Cómo se alimenta desde el documento maestro |
|---|---|
| Agente de voz | Sus prompts ES/EN se generan desde el documento (PUT /config). Los cambios del día a día van como notas, no como reescritura del prompt. |
| Chatbot web | El mismo archivo Markdown se sube como su fuente de entrenamiento; se vuelve a subir en cada cambio. |
| Correo | Tu agente redacta las respuestas consultando el documento, nunca de memoria. |
| SMS / WhatsApp | El mismo cerebro responde por la API de mensajes; el texto sale del documento. |
| Tu asistente | Consulta el documento antes de responder por el negocio en cualquier canal. |

### Datos de ejemplo (reemplázalos con los tuyos)

- Área de atención: el área metropolitana de tu ciudad; más allá, según
  acuerdo con el cliente.
- Sesión de foto (1 hora) y grabación de video (1 hora): **$150 USD cada
  una, por hora completa, sin fraccionar**.
- Consulta (30 min): gratis. Asesoría 1:1 (60 min): $99 USD. Soporte
  técnico (1 hora): $74.99 USD.

## Paso 8 — Space editor + botón de sincronizar

Construye un Space privado (app web) donde edites la base de conocimiento
por secciones — identidad, pronunciación, servicios, precios, preguntas
frecuentes, reglas, registro de cambios — con un botón **"Sincronizar
ahora"**.

- El Space guarda tus ediciones de forma persistente.
- El botón le pide a tu agente Muse que empuje los cambios al agente de
  voz, al chatbot, a los borradores de correo y al documento maestro, e
  informa el resultado por canal.
- Cualquier edición marca sus canales como "cambios sin sincronizar"
  hasta la próxima sincronización.
- El Space en sí se queda privado dentro de Muse (sin enlace público)
  hasta que decidas otra cosa. Publicarlo o llevarlo a tu propio
  Cloudflare con acceso solo por correo es un proyecto aparte — la app
  editora no se puede exportar como archivo estático tal cual.

## Paso 9 — Cobros (Stripe)

Dos pasos, en orden:

1. **Primero sin código:** Stripe Payment Links, uno por plan (planes de
   ejemplo $19 / $39 / $79 — reemplázalos con los tuyos). Los clientes
   pagan por el enlace; no hace falta código.
2. **Después:** Stripe Checkout + suscripciones dentro de tu app, con un
   webhook que acredita lo que el cliente pagó (ejemplo: minutos de
   llamada) solo después de que el pago se confirme.

## Paso 10 — Correo entrante: borrador, no envío

Configura una vigilancia (revisión cada 60 segundos) del correo que llega
a tu dirección de agente (ejemplo: `agent@example.com`, reenviada al buzón
de tu asistente):

1. Cuando llega un correo, lee el mensaje completo y busca ese mismo
   mensaje en tu cuenta de Gmail, para que cualquier respuesta salga en el
   mismo hilo.
2. Redacta la respuesta automáticamente desde la base de conocimiento.
3. Guárdala como un **borrador real de Gmail** en el hilo, desde la
   dirección de agente.
4. Avísate con un resumen corto + el borrador exacto, y pide revisión y
   aprobación.
5. **Nada se envía sin tu sí explícito.** Cuando apruebas, envía el texto
   aprobado (o tu versión editada) desde la dirección de agente como
   respuesta a todos en el mismo hilo.
6. El spam, las notificaciones del sistema y el correo que no necesita
   respuesta se quedan en silencio — sin aviso y sin borrador.

El mismo trato vale para el correo que los clientes envían directo a la
dirección pública de contacto de tu asistente: resumen + borrador + tu
aprobación, nada enviado sin ella. Las solicitudes de cotización o factura
deben listar los datos de precio necesarios (servicio, tamaño, frecuencia)
antes de preparar nada.

## Lista de pruebas de principio a fin

Hazlas en orden antes de llamar "en vivo" al servicio:

- [ ] Llama al número del negocio: saludo, pregunta de servicios,
      pregunta de precio, pregunta de reserva, toma de recado.
- [ ] Llamada saliente de prueba del agente a tu propio teléfono.
- [ ] Envío de SMS desde la app del teléfono a tu propio teléfono;
      responde a la dirección de agente y confirma el flujo de borrador.
- [ ] Correo: envía desde `agent@example.com` a ti mismo (¿entregado?);
      responde a `agent@example.com` y confirma que se crea un borrador
      de Gmail y que te avisan para aprobar.
- [ ] Chatbot web: pregúntale el precio y el área de atención; confirma
      que responde desde la misma base de conocimiento que el agente de
      voz.
- [ ] Cambia un dato en el documento maestro, sincroniza y haz la misma
      pregunta a todos los canales — todos deben dar la misma respuesta.
- [ ] Confirma que nada se envió, se pagó ni se publicó sin tu aprobación
      en ningún momento.

## Mantenimiento — cómo se mantiene actualizada esta guía

Este documento lo mantiene el agente Muse del dueño del negocio:

- Cuando cambia un precio, un área, un servicio o una regla, el documento
  maestro se actualiza primero y luego se vuelven a sincronizar todos los
  canales (tabla del Paso 7).
- Cada cambio queda registrado en el registro de cambios del documento
  maestro, con su fecha.
- La línea de "Última actualización" de abajo se mueve con cada cambio del
  stack, para que quien lea sepa qué tan fresca está.

---

*Última actualización: 2026-12-06. Stack a esa fecha: Telnyx + Gemini Live
+ Pipecat para llamadas, OpenSMS para SMS, Resend para correo desde tu
propio dominio, BotWeaver para el chatbot web, Stripe para cobros.*

*¿Quieres que esto se construya para tu negocio? Escríbenos en
[jfscaramazza.com](https://jfscaramazza.com).*
