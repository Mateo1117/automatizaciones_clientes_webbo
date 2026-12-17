# Especificación para "Solvot embudo Conaring"

Qué debe escribir en HubSpot el embudo de Solvot en cada paso. Lista para aplicar en la
configuración del embudo (o en el código de la app, si es código).

**Quién es:** la integración de HubSpot **"Solvot embudo Conaring"**, ID **62280247**.
Confirmado el 17-dic por `hs_object_source_detail_1` en los contactos que crea.

**Por qué hace falta:** hoy el embudo replica la lógica **anterior a octubre**. En 7 de sus 8
pasos escribe propiedades que el cliente pidió no tocar, o no escribe el estado del lead que
corresponde. El detalle medido está en `flujo-actual-propiedades.md`.

> Todos los valores de abajo son **valores internos** de HubSpot, no etiquetas. HubSpot
> rechaza un valor que no esté en la lista de opciones, aunque se parezca a la etiqueta.

---

## Reglas generales

1. **Nunca escribir `gesti_n_comercial`** (Gestión Comercial), en ningún paso. Esa columna es
   del asesor.
2. **Nunca escribir `motivos_descalificaci_n`** (Motivos Descalificación).
3. **No procesar contactos de `proyecto = Colina Del Viento`.** Ya se respeta desde el 2-dic;
   hay que mantenerlo.

---

## Paso a paso

| Paso | Cuándo | `automatizacion` | `hs_lead_status` | Otras |
|---|---|---|---|---|
| **A** | Entra un lead nuevo por el chat | — | `Nuevo lead` | `fuente = Facebook - Whatsapp` · `punto_de_contacto = DIGITAL` · `lifecyclestage = lead` · nombre, apellido, móvil, proyecto |
| **B** | Se envía el primer WhatsApp | `Iniciada` | — (no tocar) | — |
| **C** | El cliente responde | `En proceso` | `Contactado` | `tipo_de_compra` si lo elige |
| **D** | Pide llamada | `Llamar` | **`Agendamiento Llamada`** | — |
| **E** | Pide visita | `Agendar Cita` | **`Agendamiento visita`** | — |
| **F** | No le interesa | `Finalizada` | **`Descartado`** | — |
| **G1** | Termina sin respuesta, **después de haber respondido** alguna vez | `Finalizo sin Exito` | `Contactado` | — |
| **G2** | Termina sin respuesta, **nunca respondió** | `Finalizo sin Exito` | **`ilocalizable`** | — |
| **H** | Falla técnica: no se pudo arrancar o enviar | `Error` | **`Error`** | — |

"—" significa **no escribir esa propiedad** en ese paso.

### Qué cambia respecto a hoy

| Paso | Hoy | Cambio |
|---|---|---|
| A | `fuente = WEB CONARING`, `punto_de_contacto = WHATSAPP`, `proyecto` siempre `Tatika` | fuente y punto según la tabla; **`proyecto` = el que llega del formulario**, no fijo |
| C | además escribe `gesti_n_comercial = Seguimiento` | quitar |
| D | escribe `gesti_n_comercial = Seguimiento Tibio`, no escribe estado | quitar gestión; agregar `Agendamiento Llamada` |
| E | escribe `gesti_n_comercial = Seguimiento Tibio`, no escribe estado | quitar gestión; agregar `Agendamiento visita` |
| F | escribe `Descalificado` + motivo `DESINTERES O EQUIVOCADO` | quitar ambos; estado `Descartado` |
| G | escribe `gesti_n_comercial = Descalificado`, no escribe estado | quitar gestión; estado `Contactado` o `ilocalizable` |
| H | sólo `automatizacion = Error` | agregar estado `Error` |

### Ojo con `fuente`

Si el embudo usa `fuente` para decidir a quién hacerle seguimiento —el n8n anterior sólo dejaba
pasar `FACEBOOK ADS`, `WEB CONARING` y `TikTok`—, hay que **agregar `Facebook - Whatsapp` a ese
filtro**. Si no, los leads nuevos del chat dejan de recibir seguimiento y no queda ningún error
a la vista.

### Alcance

- Los cambios aplican **sólo a leads nuevos**. Los existentes no se reescriben (decisión del
  17-dic).
- Los leads del chat web que crea el **plugin de WordPress** ("CRM Perks Wordpress Plugin",
  también con `WEB CONARING`) **no** entran en este cambio: no son de Solvot.

---

## Cómo verificar que quedó bien

Después de aplicar, con el primer lead nuevo que pase por el embudo, en HubSpot → contacto →
cada propiedad → *Ver historial*:

- `Gestión Comercial` **no** tiene ningún cambio de "Solvot embudo Conaring".
- `Fuente` = Whatsapp, `Punto de Contacto` = DIGITAL.
- Al cerrarse (5 días si no responde): `Lead Status` = Ilocalizable, no vacío.

Yo también puedo verificarlo desde acá con el historial, igual que se hizo este diagnóstico.

---

## Limpieza recomendada, aparte

La app privada **N8N WhatsApp Integration** (la del n8n anterior) sigue con **6 suscripciones
de webhook activas** apuntando a `https://190.24.47.209:5678/webhook/…`. Cada contacto nuevo
genera intentos fallidos ("Conexión denegada"). No hace daño hoy, pero **si ese servidor
vuelve a encenderse, ese n8n viejo empezaría a procesar leads otra vez, en paralelo con
Solvot**: mensajes duplicados y estados pisados. Conviene desactivar esas suscripciones
(app → Webhooks → cada evento → desactivar).
