# GIMA — Configuración de idioma y región

Módulo de **configuración regional** dentro de GIMA, un panel administrativo para gestionar activos y órdenes de mantenimiento.

La pantalla permite elegir idioma, formato de fecha, zona horaria y formato de hora, y guarda las preferencias para que se conserven al volver a entrar.

![Pantalla de configuración de idioma y región](docs/idiomas.png)

---

## Mi rol

Trabajé en el **frontend en equipo**. Mi parte:

- **Vistas de activos y mantenimiento**: tablas, filtros y estados.
- **Configuración regional**: idioma, formato de fecha, zona horaria y formato de 12/24 horas.
- **Componentes reutilizables**: menús, modales, badges y layouts que sostienen el resto del panel.
- **Sidebar responsive**: colapso a iconos, overlay en móvil y navegación por teclado.

> Este repositorio contiene el módulo de configuración regional montado sobre el esqueleto del proyecto. El resto del panel es trabajo del equipo y no se publica aquí.

---

## Qué hace la pantalla

| Ajuste | Opciones |
| --- | --- |
| **Idioma** | Español (latinoamérica) · Inglés · Japonés |
| **Formato de fecha** | `DD/MM/AAAA` · `MM/DD/AAAA` · `YYYY-MM-DD` |
| **Zona horaria** | América/Caracas · America/New_York · Europe/Madrid |
| **Formato de hora** | 12 h (`2:30PM`) · 24 h (`14:30`) |

- Las preferencias se guardan en `localStorage` y se recuperan al montar la página.
- El guardado muestra confirmación en pantalla, sin `alert()`.
- La sidebar se colapsa a iconos en escritorio y se abre como overlay en móvil.
- Los controles tienen foco visible y etiquetas asociadas.

---

## Stack

`Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS 4` · `react-icons`

---

## Correrlo en local

Requiere Node 20+.

```bash
npm install
npm run dev
```

Abre `http://localhost:3000/configuracion/idiomas`.

---

## Autor

**Carlos Zorrilla** — [GitHub](https://github.com/Aleja-DevYP) · [Portafolio](https://aleja-devyp.github.io)
