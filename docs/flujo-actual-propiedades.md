# Qué propiedades marca hoy el flujo — detalle

Fuente: historial de propiedades de HubSpot (`propertiesWithHistory`), filtrando las
escrituras de la integración **62280247**. Muestra: **274 contactos** con automatización,
creados del 17-nov al 17-dic, sobre las **238 propiedades escribibles** de contacto.
Total: **1.908 escrituras**. Extraído el 17-dic.

No sale de leer código — sale de lo que el flujo efectivamente escribió.

---

## 1. Las 14 propiedades que toca

| Propiedad | Nombre interno | Contactos | Valores que escribe |
|---|---|---|---|
| Automatización | `automatizacion` | 274 | `Iniciada` 251 · `Finalizo sin Exito` 176 · `En proceso` 75 · `Error` 23 · `Llamar` 23 · `Agendar Cita` 14 · `Finalizada` 11 |
| **Gestión Comercial** | `gesti_n_comercial` | **167** | `Descalificado` 127 · `Seguimiento` 75 · `Seguimiento Tibio` 37 |
| Lead Status | `hs_lead_status` | 145 | `Nuevo lead` 109 · `Contactado` 84 |
| Proyecto | `proyecto` | 110 | `Tatika` 110 |
| Fuente | `fuente` | 109 | `WEB CONARING` 109 |
| Punto de Contacto | `punto_de_contacto` | 109 | `WHATSAPP` 109 |
| Lifecycle Stage | `lifecyclestage` | 110 | `lead` |
| Pipeline | `hs_pipeline` | 110 | `contacts-lifecycle-pipeline` |
| Nombre / Apellido | `firstname` / `lastname` | 110 / 61 | el del contacto |
| Teléfono móvil | `mobilephone` | 110 | el del contacto |
| Tipo de compra | `tipo_de_compra` | 60 | `Vivienda` 51 · `Inversión` 12 |
| **Motivos Descalificación** | `motivos_descalificaci_n` | 9 | `DESINTERES O EQUIVOCADO` |

**Nunca escribe** `Agendamiento Llamada`, `Agendamiento visita`, `Descartado`, `Ilocalizable`
ni `Error` en el Lead Status.

---

## 2. El flujo paso a paso

Cada fila es un **momento del flujo**: las propiedades que se escriben juntas, en la misma
llamada.

| # | Momento | Lo que escribe | Veces |
|---|---|---|---|
| A | **Entra un lead por el chat web** | `firstname`, `lastname`, `mobilephone`, `proyecto=Tatika`, `fuente=WEB CONARING`, `punto_de_contacto=WHATSAPP`, `hs_lead_status=Nuevo lead`, `lifecyclestage=lead`, `hs_pipeline` | 109 |
| B | **Arranca** (primer WhatsApp) | `automatizacion=Iniciada` | 251 |
| C | **El cliente responde** | `automatizacion=En proceso` + `hs_lead_status=Contactado` + **`gesti_n_comercial=Seguimiento`** | 75 |
| C2 | El cliente elige tipo de compra | `tipo_de_compra=Vivienda/Inversión` | 63 |
| D | **Pide llamada** | `automatizacion=Llamar` + **`gesti_n_comercial=Seguimiento Tibio`** | 23 |
| E | **Pide cita** | `automatizacion=Agendar Cita` + **`gesti_n_comercial=Seguimiento Tibio`** | 14 |
| F | **No le interesa** | `automatizacion=Finalizada` + **`gesti_n_comercial=Descalificado`** + **`motivos_descalificaci_n=DESINTERES O EQUIVOCADO`** (+ a veces `hs_lead_status=Contactado`) | 11 |
| G | **No responde nunca** (~5 días después, lote diario ~11:00) | `automatizacion=Finalizo sin Exito` + **`gesti_n_comercial=Descalificado`** | 119 |
| G2 | No responde (variante) | `automatizacion=Finalizo sin Exito` sola | 57 |
| H | **Falla técnica** | `automatizacion=Error` sola | 23 |

---

## 3. Comparado con lo acordado

La especificación de 6 casos se aplicó en octubre. **El flujo que corre hoy no la tiene**:
es la versión anterior.

| Momento | Hoy escribe | Debería escribir | |
|---|---|---|---|
| B · arranca | `Iniciada` | `Iniciada` | ✅ |
| C · responde | `En proceso` + `Contactado` + **Seguimiento** | `En proceso` + `Contactado` | ❌ sobra gestión |
| D · pide llamada | `Llamar` + **Seguimiento Tibio** | `Llamar` + **`Agendamiento Llamada`** | ❌ sobra gestión, falta estado |
| E · pide cita | `Agendar Cita` + **Seguimiento Tibio** | `Agendar Cita` + **`Agendamiento visita`** | ❌ sobra gestión, falta estado |
| F · no le interesa | `Finalizada` + **Descalificado** + **motivo** | `Finalizada` + **`Descartado`** | ❌ sobran gestión y motivo, estado equivocado |
| G · no responde | `Finalizo sin Exito` + **Descalificado** | `Finalizo sin Exito` + **`Ilocalizable`** | ❌ **es el caso del correo** |
| H · falla | `Error` | `Error` + **Lead Status `Error`** | ❌ falta estado (decisión 17-dic) |
| A · chat web | `WEB CONARING` + `WHATSAPP` | **`Facebook - Whatsapp`** + **`DIGITAL`** | ❌ (decisión 17-dic, sólo nuevos) |

**7 de 8 momentos no cumplen.** Y el patrón es uno solo: el flujo **escribe Gestión Comercial
en cada paso** (167 contactos), que es justo lo que el cliente pidió que no hiciera — esa
columna es del asesor.

### Otras señales de que es una versión vieja

- **`proyecto = Tatika` en los 110 leads del chat web.** La versión corregida en octubre
  tomaba el proyecto real que manda el formulario; la vieja lo fijaba en Tatika. Si por el
  chat entra algún lead de otro proyecto, hoy queda mal clasificado.
- **Escribe `motivos_descalificaci_n`**, que en octubre se dejó de escribir.

---

## 4. Qué significa

El que corre hoy es **una copia del flujo anterior a octubre**, ejecutándose con el token de
la app privada **62280247**. No es el n8n de `flow.mcmasociados.tech` (caído, 502).

Corregir los datos de HubSpot sin corregir ese flujo no sirve: **cada lead nuevo vuelve a
salir descalificado** al quinto día. Hay que encontrar dónde corre:

> HubSpot → **Desarrollo → Aplicaciones privadas → Ir a aplicaciones antiguas** → la app con
> **ID 62280247** → pestaña de **registros (logs)**: muestra cada llamada que hace y desde
> dónde.

Si no se encuentra, la alternativa drástica es **rotar o revocar el token de esa app**: el
flujo deja de poder escribir en HubSpot y aparece quien lo administra. Ojo, eso **detiene
también los mensajes** a los leads nuevos hasta que se reemplace.
