# 🎓 Aprende con Notifications / Learn with Notifications

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Notifications** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo avisar siempre, y avisar una sola vez?

## Paso 1: Aceptar que los mensajes se repiten

Una cola promete entregar «al menos una vez». Guardar el identificador de cada aviso convierte eso en «una vez».

> **Aprendizaje clave:** no pidas a la cola lo que puedes resolver al recibir.

## Paso 2: Distinguir dos tipos de fallo

Si el servidor de correo no contesta, se reintenta. Si el mensaje está mal escrito, reintentar no lo arregla.

> **Aprendizaje clave:** antes de reintentar, pregúntate si algo puede cambiar.

## Paso 3: Usar solo lo necesario

No hay rutas de negocio complejas ni sesiones: un proceso sencillo de Node bastaba.

> **Aprendizaje clave:** no usar un framework también es una decisión de arquitectura.

## 🧪 Ejercicios

1. Envía el aviso de ejemplo dos veces y localiza las dos líneas del registro.
2. Quita un campo obligatorio y observa que el mensaje se aparta sin reintentos.
3. Añade una plantilla con su prueba y mira cómo se escapa un apodo con `<b>`.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Notifications** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you always notify, and notify only once?

## Step 1: Accept that messages repeat

A queue promises "at least once" delivery. Storing each alert's identifier turns that into "once".

> **Key takeaway:** do not ask the queue for what you can solve on arrival.

## Step 2: Tell two kinds of failure apart

If the mail server does not answer, retry. If the message is malformed, retrying will not fix it.

> **Key takeaway:** before retrying, ask whether anything can change.

## Step 3: Use only what you need

There are no complex business routes or sessions: a plain Node process was enough.

> **Key takeaway:** not using a framework is an architecture decision too.

## 🧪 Exercises

1. Send the sample alert twice and find both log lines.
2. Remove a required field and see the message set aside with no retries.
3. Add a template with its test and see how a nickname containing `<b>` is escaped.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
