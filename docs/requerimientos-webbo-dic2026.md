# Requerimientos del correo de Yessica (16-dic) — análisis

Correo *"Ajustes de Solvot Tatika"*, de yessica.mendigana@webbo.com.co, con el export
`todos-contactos-2026-12-11.xlsx` adjunto (10 contactos).

---

## ⛔ Antes que nada: n8n está caído

Revisado el 17-dic. **`flow.mcmasociados.tech` devuelve 502 en todas las rutas**, no sólo en
la API:

| Ruta | Respuesta |
|---|---|
| `/` | 502 Bad Gateway |
| `/healthz` | 502 |
| `/api/v1/workflows` | 502 |
| `/webhook/respuesta_cliente_tatika` | 502 |

No es de este lado: el DNS resuelve (`5.161.191.154`), el túnel TLS se establece (`CONNECT`
responde 200) y el proxy no registra fallos. El 502 lo emite el servidor — es el proxy inverso
del hosting diciendo que **el contenedor de n8n no responde**.

Mientras siga así:

- ningún lead se procesa ni recibe WhatsApp;
- los 13 webhooks del bot devuelven 502, así que **aunque el cliente conteste, no se registra
  nada** en HubSpot;
- no puedo aplicar ninguno de los dos requerimientos, ni leer HubSpot (sólo llego a HubSpot
  a través de n8n; el host `api.hubapi.com` está bloqueado para esta sesión).

**Hay que levantar n8n primero.** En Easypanel: reiniciar el servicio y mirar los logs del
contenedor. Si se cayó por memoria o disco, conviene saberlo antes de reiniciar a ciegas.

> Esto es independiente de la caída del Solvot viejo de noviembre. Son dos servicios distintos
> y ahora están los dos abajo.

---

## Respuesta a la pregunta de Yessica

> *"por favor confirmar si en el excel se encuentra este leads … record/0-1/266640018451"*

**Sí.** Es **Jessica Fajardo** (`jessifajol@hotmail.com`), creada el 1-dic 12:04. Está en el
Excel, fila 9 de 10.

---

## Los 10 contactos del Excel

Los diez son **idénticos** en lo que importa:

| Campo | Valor en los 10 |
|---|---|
| Proyecto | Tatiká |
| Fuente | Facebook Ads |
| Punto de Contacto | DIGITAL |
| Automatización | `Finalizo sin Exito` |
| Gestión Comercial | `Descalificado` |
| **Estado del lead** | **vacío** |
| Creados | 1 – 5 de diciembre |

| ID | Nombre | Creado |
|---|---|---|
| 267735232642 | Jenny Porras | 05-dic 17:29 |
| 267716829548 | Lizedt Guillen | 05-dic 13:25 |
| 267288377700 | Javier Enrique Medina Gómez | 03-dic 22:25 |
| 267158760626 | Yineth | 03-dic 11:36 |
| 266847457189 | Germán Ríos | 02-dic 08:16 |
| 266832498102 | Alfredo Ramírez | 02-dic 07:15 |
| 266760733204 | Leonardo Luna | 01-dic 20:28 |
| 266640018451 | **Jessica Fajardo** | 01-dic 12:04 |
| 266540613297 | Arturo Berrío | 01-dic 06:51 |
| 266545255838 | Félix Andrés Vargas | 01-dic 04:54 |

Vienen de **Facebook Lead Ads**, no del chat web: traen `Conversión más reciente =
"Facebook Lead Ads: …"` y 1 envío de formulario.

### Hay algo que no cuadra y hay que verificarlo

En octubre se **quitó la escritura de `gesti_n_comercial` de 16 nodos**: la automatización no
debía volver a escribir `Seguimiento`, `Seguimiento Tibio` ni `Descalificado` en ningún caso
(ver `validacion-hubspot-contactos.md`, "Tabla final aplicada").

Y sin embargo estos 10, **creados en diciembre**, tienen `Gestión Comercial = Descalificado`.

Las posibilidades son tres y no se pueden distinguir sin HubSpot:

1. quedó algún nodo de la rama de Tatiká escribiéndola, que no entró en los 16;
2. lo escribe un workflow del propio HubSpot, no n8n;
3. lo puso una persona.

**Se resuelve en un minuto** consultando el historial de la propiedad
(`batch/read` con `propertiesWithHistory`): ahí sale `sourceType` y `sourceId`, y
`INTEGRATION 13577433` es n8n. Es la misma técnica con la que se atribuyeron los 85 de Colina.
**Requiere n8n arriba.**

Esto importa porque decide si el requerimiento 2 es un arreglo de código o un tema de proceso.

---

## Requerimiento 1 — leads de Google

> *"los Leads q llegan de Google que actualmente tienen punto de contacto WhatsApp hay que
> dejarle digital. Y en fuente actualmente tienen web conaring hay que dejarle WhatsApp."*

### Qué escribe hoy la automatización

En `Normalizar Datos3`, la rama que entra por el webhook `conaring-lead` (el chat web):

```js
fuente: 'WEB CONARING',
punto_de_contacto: 'WHATSAPP',
```

Coincide exactamente con lo que describe Yessica, así que el requerimiento apunta a esa rama.

### Lo pedido

| Propiedad | Hoy | Pedido |
|---|---|---|
| `punto_de_contacto` | `WHATSAPP` | **`DIGITAL`** |
| `fuente` | `WEB CONARING` | **`WhatsApp`** |

### ⚠️ Tal cual está pedido, esto rompe el flujo

Las puertas por fuente del poller — **`Contact Exists?8`, `9` y `10`** — sólo dejan pasar
`FACEBOOK ADS`, `WEB CONARING` y `TikTok`. Todo lo demás **se descarta en silencio**.

Si a esos leads se les pone `fuente = WhatsApp` y no se toca nada más, en el siguiente ciclo
**dejan de pasar la puerta**: no reciben WhatsApp, no entran a seguimiento, y no queda ningún
error en ninguna parte. Es exactamente el patrón que produjo los "leads sin ninguna
interacción" que se investigaron en noviembre.

**El cambio completo son dos cosas, no una:**

1. cambiar los dos valores en `Normalizar Datos3`, y
2. **agregar `WhatsApp` a las tres puertas** `Contact Exists?8/9/10`.

Si sólo se hace lo primero, se apaga la entrada de leads del chat web.

### Y una ambigüedad que hay que resolver

El payload que llega a `conaring-lead` trae sólo `name`, `email`, `phone_number` y `proyecto`.
**No viene ningún campo que diga de dónde salió el lead**, así que la automatización no puede
distinguir hoy un lead de Google de cualquier otro del chat web.

Dos caminos:

| | Qué implica |
|---|---|
| **A · Todos los del chat web** | Un cambio de dos líneas. Pero si por ese chat entran leads que *no* son de Google, también quedan marcados `WhatsApp`/`DIGITAL`. |
| **B · Sólo los de Google** | Solvot tiene que mandar un campo más en el POST (por ejemplo `"origen": "google"`), y la automatización decide con eso. Es lo correcto, pero depende de que Solvot lo agregue. |

Antes de aplicar hace falta saber también si **`WhatsApp` existe como opción de la propiedad
`fuente`** en HubSpot. Si no existe, hay que crearla — HubSpot rechaza un valor que no esté
en la lista.

---

## Requerimiento 2 — marcar ERROR en estado del lead

> *"Si es que no logra activarse, es importante que en estado del lead lo marquemos como ERROR
> así el asesor sabe que debe intentar el contacto, y preferiblemente no ponerle gestión
> comercial así el asesor lo gestiona y descalifica si no se puede."*

Son dos peticiones:

### 2a · Escribir `Estado del lead = ERROR` cuando falla

Hoy, cuando un lead falla, los nodos `Crear y Actualizar Contacto`, `6` y `11` escriben
**sólo** `automatizacion = Error`. El estado del lead queda como estaba — y en estos 10,
vacío. Por eso el asesor no ve nada en la columna que mira.

El cambio es agregar `hs_lead_status = 'ERROR'` a esos tres nodos.

**Falta confirmar que `ERROR` exista como opción de `hs_lead_status`.** Las opciones conocidas
son `Nuevo lead`, `Contactado`, `Doble conversión`, `Agendamiento visita`,
`Agendamiento Llamada`, `Descartado`, `ilocalizable`. **`ERROR` no está entre ellas**, así que
muy probablemente hay que crearla primero en HubSpot. Es un cambio de esquema: lo hago si se
me autoriza, o lo hace el cliente desde la configuración de propiedades.

### 2b · No escribir gestión comercial

**Esto ya está hecho desde octubre** — ver el apartado de arriba. Que estos 10 la tengan en
`Descalificado` es justamente lo que hay que verificar contra el historial de HubSpot antes de
tocar nada más.

### 2c · Los 10 del Excel

Una vez decidido lo anterior, quedan por corregir a mano:

- `Estado del lead` → `ERROR` en los 10
- `Gestión Comercial` → vaciar, **si** se confirma que lo puso la automatización

Son 10 registros, un `batch/update` y queda.

---

## Lo que falta decidir

| # | Decisión | Por qué bloquea |
|---|---|---|
| 1 | Levantar n8n | sin eso no se aplica nada, y además no entra ni sale un solo lead |
| 2 | Req. 1: ¿todos los del chat web (A) o sólo Google con campo nuevo de Solvot (B)? | cambia el alcance del código |
| 3 | ¿Autorizo crear la opción `ERROR` en `hs_lead_status`? | es un cambio de esquema en HubSpot |

## Orden de aplicación, cuando n8n vuelva

1. Leer el historial de propiedades de los 10 → quién escribió `Descalificado`.
2. Leer el esquema de `fuente` y `hs_lead_status` → confirmar/crear `WhatsApp` y `ERROR`.
3. `Normalizar Datos3`: los dos valores nuevos.
4. `Contact Exists?8/9/10`: agregar `WhatsApp` a las puertas. **No omitir este paso.**
5. `Crear y Actualizar Contacto`, `6`, `11`: agregar `hs_lead_status = ERROR`.
6. Si la verificación del punto 1 lo confirma, quitar la escritura de `gesti_n_comercial` que
   haya quedado.
7. Corregir los 10 del Excel.
8. Probar con un lead de prueba antes de dar por bueno.
