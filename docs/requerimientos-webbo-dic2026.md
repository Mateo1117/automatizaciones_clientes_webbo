# Requerimientos del correo de Yessica (16-dic) — análisis verificado

Correo *"Ajustes de Solvot Tatika"*, de Webbo, con el export
`todos-contactos-2026-12-11.xlsx` adjunto (10 contactos).

Todo lo de abajo se verificó el 17-dic **directo contra la API de HubSpot** (portal 5352539),
con el historial de cada propiedad (`propertiesWithHistory`: quién escribió qué y cuándo).

> **Cambio de contexto:** la automatización ya no corre en n8n. Quien escribe hoy en HubSpot
> es la integración **`INTEGRATION 62280247`** (n8n era `13577433`). Las correcciones de
> octubre se hicieron en n8n y **no se trasladaron** a la integración nueva — por eso
> reaparecen problemas que ya estaban resueltos.

---

## Respuesta a la pregunta de Yessica

> *"por favor confirmar si en el excel se encuentra este lead … 266640018451"*

**Sí.** Es **Jessica Fajardo**, creada el 1-dic 12:04. Está en el Excel.

---

## Hallazgos

### 1. Los 10 del Excel sí se activaron

El correo dice *"si no logra activarse"*, pero el historial muestra lo contrario. Los 10
siguieron el mismo camino:

| Cuándo | Qué | Quién |
|---|---|---|
| día de creación | `automatizacion = Iniciada` | integración 62280247 |
| ~5 días después, 16:0x | `automatizacion = Finalizo sin Exito` | integración 62280247 |
| mismo instante | **`gesti_n_comercial = Descalificado`** | integración 62280247 |
| — | `hs_lead_status`: **no lo escribe** | — |
| 13 y 14-dic | estado del lead y gestión | **el asesor, a mano** (`userId 7535221`) |

O sea: la automatización **sí arrancó y mandó mensajes**; el cliente no respondió; y al
cerrar, la integración **descalificó el lead y no le puso estado**. Exactamente lo que se
había prohibido en la especificación de octubre (caso 6: `Finalizo sin Exito` +
`ilocalizable`, sin tocar gestión comercial).

**El Excel es una foto vieja (11-dic).** Hoy los 10 ya tienen estado del lead — se lo puso el
asesor el 13 y 14-dic. Sobrescribirlos ahora borraría ese trabajo.

| | Estado del lead hoy | Gestión comercial hoy | ¿Quién la dejó así? |
|---|---|---|---|
| 8 de los 10 | Contactado / Ilocalizable | Descalificado / Seguimiento Tibio | el asesor |
| **Jenny Porras, Jessica Fajardo** | Contactado (asesor) | **Descalificado** | **la integración — nadie lo ha tocado** |

### 2. No son 10: son 97

Contactos creados en los últimos 30 días con `Finalizo sin Exito` + `Descalificado`: **166**.
De esos, **97 conservan el `Descalificado` que puso la integración sin que ninguna persona lo
haya tocado.** Esos son los que el asesor ve descalificados sin haberlos gestionado.

### 3. `Error` ya existe en Estado del lead

No hay que crear nada. `hs_lead_status` tiene la opción `Error` (valor y etiqueta iguales).

### 4. Colina del Viento: se violó la exclusión, pero ya se corrigió

Entre el 17-nov y el 1-dic la integración procesó **47 leads de Colina** (`Iniciada` → les
mandó WhatsApp), contra la instrucción explícita del cliente. A 36 los dejó `Descalificado`.

**Desde el 2-dic ya no:** de 70 leads de Colina creados desde esa fecha, ninguno fue tocado.
Alguien lo corrigió. Quedan los 36 marcados.

### 5. Leads del chat web (requerimiento de "Google")

- **196** contactos con `fuente = WEB CONARING` + `punto_de_contacto = WHATSAPP`; **109** de
  los últimos 30 días.
- Todos creados por la integración 62280247.
- **HubSpot no puede confirmar que vengan de Google**: su fuente de tráfico es `OFFLINE /
  INTEGRATION` en los 109. El origen Google lo sabe el negocio, no el CRM.

**Valores internos exactos** — la etiqueta no es el valor, y HubSpot rechaza un valor que no
esté en la lista:

| Lo que pide el correo | Valor interno a escribir |
|---|---|
| Punto de contacto "digital" | `DIGITAL` |
| Fuente "WhatsApp" | **`Facebook - Whatsapp`** (su etiqueta es `Whatsapp `) |

Escribir `WhatsApp` a secas **falla**.

---

## Cambios en el código de la integración 62280247

El código de esa integración **no está en este repositorio**. Estos cambios hay que hacerlos
donde viva:

1. **Al finalizar sin éxito:**
   - **no escribir `gesti_n_comercial`** — en ningún caso;
   - **escribir `hs_lead_status`**: `Error` según el correo, o `ilocalizable` según la
     especificación de octubre (ver decisión abajo).
2. **Al crear un lead del chat web:** `fuente = 'Facebook - Whatsapp'`,
   `punto_de_contacto = 'DIGITAL'`.
3. **Si la app filtra por `fuente`** para decidir a quién hacerle seguimiento, agregar
   `Facebook - Whatsapp` al filtro. En n8n existía ese filtro (sólo dejaba pasar
   `FACEBOOK ADS`, `WEB CONARING` y `TikTok`); si la app nueva copió la lógica, cambiar la
   fuente sin tocar el filtro **saca a esos leads del seguimiento en silencio**.
4. **Mantener la exclusión de Colina** que se puso el 1-dic.

---

## Correcciones de datos que se pueden hacer desde acá

Pendientes de decisión:

| Lote | Cambio | Tamaño |
|---|---|---|
| A | Vaciar `gesti_n_comercial` donde el último valor es el `Descalificado` de la integración y ninguna persona lo tocó | 97 (incluye a Jenny y Jessica) |
| B | Estado del lead en los que no tengan uno puesto por una persona | a definir con la decisión de `Error` vs `ilocalizable` |
| C | `fuente`/`punto_de_contacto` en los del chat web ya existentes | 196 (o sólo los 109 recientes) |

**No se toca nada que haya escrito el asesor.** El filtro es por historial: sólo se revierte
lo que la integración escribió y quedó intacto.

---

## Decisiones (17-dic) y lo aplicado

| Tema | Decisión | Estado |
|---|---|---|
| Gestión comercial | Revertir **sólo Jenny Porras y Jessica Fajardo** | ✅ aplicado y verificado: `gesti_n_comercial` vacía; su estado del lead (`Contactado`, del asesor) intacto |
| Estado del lead al cerrar | **`Error`** si la automatización falla al arrancar; **`Ilocalizable`** si arrancó y el cliente no respondió. Nunca escribir gestión comercial | regla para la automatización — pendiente de dónde aplicarla |
| Chat web | **Sólo leads nuevos**: `fuente = 'Facebook - Whatsapp'`, `punto_de_contacto = 'DIGITAL'`. Los 196 existentes no se tocan | regla para la automatización — pendiente de dónde aplicarla |

### La integración 62280247 sigue viva

Según el equipo, esa integración "era el n8n, pero ya no existe". Los datos dicen otra cosa:
**escribió en HubSpot el 17-dic a las 11:49** (Colombia), y los leads de Tatiká creados del
13 al 17-dic tienen `Iniciada` puesto por ella. El n8n de `flow.mcmasociados.tech` está
caído (502), así que no es ese.

Algo con el token de esa app privada sigue procesando leads — y con las reglas viejas: es lo
que descalifica y no pone estado del lead. Mientras no se identifique, **las dos reglas de
arriba no tienen dónde aplicarse** y el problema del correo se repetirá con cada lead nuevo.

Cómo identificarla: HubSpot → **Desarrollo → Aplicaciones privadas → Ir a aplicaciones
antiguas** → buscar la de **ID 62280247**. El nombre de la app y su pestaña de **registros
(logs)** muestran desde dónde llegan las llamadas.

## Seguridad

El token de HubSpot (`pat-na1-…`) se pegó en el chat. **Hay que rotarlo al terminar**:
HubSpot → Desarrollo → Aplicaciones antiguas → la app → *Rotar token*. La sesión lo usa
desde el almacén seguro del entorno, no desde el texto del chat.
