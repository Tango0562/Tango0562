# Tango0562

Hago herramientas que resuelven problemas de negocios: **automatización, inteligencia artificial y aplicaciones web para el teléfono**. Trabajo con ayuda de asistentes de IA para programar y revisar.

## Proyectos

### Bot de gastos por Telegram

**El problema:** anotar gastos en una hoja de cálculo desde el teléfono es incómodo y se termina abandonando.

**La solución:**
- Se escribe el gasto en un mensaje normal y queda anotado en Google Sheets.
- Si falta un dato, el bot lo pregunta.
- Da resúmenes del día, la semana o el mes.

| Registrar y borrar | Resúmenes |
|---|---|
| <img src="https://raw.githubusercontent.com/Tango0562/bot-gastos-vitrina/main/capturas/telegram-registro.png" width="280" alt="Registro y borrado de un gasto"> | <img src="https://raw.githubusercontent.com/Tango0562/bot-gastos-vitrina/main/capturas/telegram-resumen.png" width="280" alt="Resumen de gastos"> |

<img src="https://raw.githubusercontent.com/Tango0562/bot-gastos-vitrina/main/capturas/flujo-make.png" width="800" alt="Flujo en Make">

[Ver el proyecto completo](https://github.com/Tango0562/bot-gastos-vitrina)

---

### Reservas y caja para una barbería

**El problema:** un barbero solo no puede atender y contestar mensajes a la vez.

**La solución:**
- El cliente reserva por su cuenta desde una página web, sin crear cuenta.
- La base de datos impide que dos personas tomen la misma hora.
- El dueño ve sus citas, cobra y cierra la caja desde el teléfono.

| Página de reservas | Confirmación | Panel: hoy | Panel: caja |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Tango0562/barberia-reservas-vitrina/main/capturas/pagina.png" width="200" alt="Página de reservas"> | <img src="https://raw.githubusercontent.com/Tango0562/barberia-reservas-vitrina/main/capturas/confirmacion.png" width="200" alt="Confirmación"> | <img src="https://raw.githubusercontent.com/Tango0562/barberia-reservas-vitrina/main/capturas/panel-hoy.png" width="200" alt="Panel: hoy"> | <img src="https://raw.githubusercontent.com/Tango0562/barberia-reservas-vitrina/main/capturas/panel-caja.png" width="200" alt="Panel: caja"> |

[Ver el proyecto completo](https://github.com/Tango0562/barberia-reservas-vitrina)

---

### App de reparto de agua en botellón

**El problema:** hay que recordar quién pidió, quién pagó, quién quedó debiendo y cuánto se gastó.

**La solución:**
- Registrar entregas y pedidos en pocos toques.
- Llevar los fiados y cobrarlos.
- Ver la caja del día: vendido, cobrado, gastos y ganancia.

| Entrega | Fiados | Caja | Historial |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Tango0562/agua-app-vitrina/main/entrega.webp" width="200" alt="Entrega"> | <img src="https://raw.githubusercontent.com/Tango0562/agua-app-vitrina/main/fiados.webp" width="200" alt="Fiados"> | <img src="https://raw.githubusercontent.com/Tango0562/agua-app-vitrina/main/caja.webp" width="200" alt="Caja"> | <img src="https://raw.githubusercontent.com/Tango0562/agua-app-vitrina/main/historial.webp" width="200" alt="Historial"> |

[Ver el proyecto completo](https://github.com/Tango0562/agua-app-vitrina)

---

### Agentes "Recordar" y "Volver" (prototipo)

**El problema:** hay que acordarse de avisar a quien tiene cita y a quien dejó de venir.

**La solución:** dos programas en Python donde las reglas deciden a quién escribir y la IA redacta el mensaje. Todavía no están conectados a datos reales ni envían mensajes.

[Ver el proyecto completo](https://github.com/Tango0562/agentes-ia-vitrina)

---

## Herramientas que aparecen en estos proyectos

Make, Telegram, Google Sheets, HTML, CSS, JavaScript, Python, Supabase (PostgreSQL), Cloudflare y GitHub Actions.

Las capturas de la barbería y del agua usan datos inventados; las del bot son de sus pruebas, con datos personales difuminados. El código y la configuración de los proyectos son privados.
