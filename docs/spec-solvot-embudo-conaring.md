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
| **G1** | Termina sin respuesta, **después de haber respondido** alguna vez | `Finalizo sin Exito` | — (ya quedó `Contactado` en C; no se pisa por si el asesor lo cambió) | — |
| **G2** | Termina sin respuesta, **nunca respondió** | `Finalizo sin Exito` | **`ilocalizable`** | — |
| **H** | Falla técnica: no se pudo arrancar o enviar | `Error` | **`Error`** | — |

"—" significa **no escribir esa propiedad** en ese paso.

### Qué cambia respecto a hoy

| Paso | Hoy | Cambio |
|---|---|---|
| A | `fuente = WEB CONARING`, `punto_de_contacto = WHATSAPP` | fuente y punto según la tabla (`proyecto` ya sale del embudo que atiende el chat; no se toca) |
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

## Implementación (17-dic) — en el repo `solvot_mcm_salud`

Rama `claude/conaring-embudo-hubspot`, commit `3f954ef`, subida y al día con `main` (17-dic).
Pruebas del bot sobre el `main` actual: 3440/3440. **Falta desplegar y correr el SQL.**

**Notas (agregado el 17-dic):** Solvot no estaba dejando ninguna nota (0 notas en los 8 leads
más recientes de Tatika). Ahora, cada vez que escribe `automatizacion`, deja una nota en la
ficha con los mismos textos que usaba n8n, con este formato: *"Título - Detalle / Fecha /
Origen: Solvot / embudo …"*. Las fallas de bienvenida y los leads sin celular llevan el motivo
en la nota. Los textos viven en `hubspot.notas` de la definición (los pone el SQL).

Despliegue (desde el equipo que tiene la llave SSH del VPS y los webhooks):

```bash
git fetch origin && git checkout claude/conaring-embudo-hubspot && git pull
scripts/desplegar.sh bot-conaring --simular   # pruebas, sin subir nada
scripts/desplegar.sh bot-conaring             # sube a main y despliega solo Conaring
```

1. **Código del motor** (`apps/bot/src/services/embudoBotones.js`), compatible con los demás
   embudos: dos llaves nuevas y opcionales en la definición.
   - `crm_bienvenida_fallida` → paso **H** cuando la bienvenida no se puede enviar (antes no se
     escribía nada en HubSpot).
   - `sin_respuesta.crm_si_respondio` → paso **G1**; `sin_respuesta.crm` queda para **G2**.
   - Pruebas: 3417/3417 del bot en verde.
2. **Definición del embudo** (vive en la BD, no en el repo):
   `tenants/conaring/ajuste-embudo-hubspot.sql`. Hace respaldo, por defecto sólo muestra la
   vista previa (`-v aplicar=1` para guardar), sólo toca Tatika y Colina, y se puede correr dos
   veces. Probado en un Postgres en memoria con una definición armada con lo que se ve en el
   historial: 11 `crm` cambiados, segunda corrida 0, otro embudo intacto.

**Orden obligatorio:** primero desplegar el código, después correr el SQL. Al revés, el embudo
ignora las llaves nuevas y G1 quedaría marcando `ilocalizable` a leads que sí respondieron.

---

## Validación del 22-dic

Medido en el historial de HubSpot (181 leads de Tatika y Colina desde el 5-dic):

- **El código del 17-dic está en `main`; la configuración nunca se aplicó.** Desde el 18-dic,
  Solvot sigue escribiendo `WEB CONARING` / `WHATSAPP` (5 leads), gestión comercial (16 veces)
  y ninguna nota (34 leads tocados).
- **Leads del formulario web (plugin de WordPress) en `Error`:** 20 de 23 errores de Tatika desde
  el 17-nov. El plugin guarda el celular en `fax` y Solvot no lo leía. Los otros 3 traían el
  móvil incompleto y el teléfono bien.
- **El cierre habría pisado al asesor:** en 72 de 111 cierres sin respuesta el asesor ya había
  puesto `Contactado` o `Pendiente` a mano (o `ilocalizable`, 7 más). Ahora se respeta.
- La fuente y el punto de los leads del formulario web los pone un **workflow de HubSpot**
  (`WEB CONARING` / `DIGITAL`), no Solvot.

Aplicar: desplegar `bot-conaring` y después `tenants/conaring/aplicar-ajuste.sh` (vista previa)
y `tenants/conaring/aplicar-ajuste.sh --aplicar`.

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
