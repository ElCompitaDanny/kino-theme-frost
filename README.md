# Frost — Tema para Kino TV (`v1.2.0`)

Tema claro blanco hielo y vidrio esmerilado inspirado en **Apple TV+ Light** diseñado para **Kino TV** en **Móvil** y **Android TV**.

> **Aviso:** Este tema es una creación independiente inspirada en la estética de Apple TV+ Light. No es un producto oficial ni está afiliado a Apple Inc.

---

## Características principales

- **Paleta Blanco Hielo & Azul Acero:** Fondo claro degradado (`#F8FAFC` → `#F0F4F8` → `#E2E8F0`), superficies nítidas (`#FFFFFF` / `#E6ECF3`), acento principal azul acero (`#026AA7`) y resaltados celeste (`#38BDF8` / `#0EA5E9`).
- **Logotipo `kino+` con silueta e isotipo `+`:** Incluye el símbolo estilo Apple, la palabra `kino` y el signo `+` en `#026AA7`, acompañado del isotipo `mark` para el riel lateral contraído.
- **Optimizado para Móvil y Android TV (`apiVersion: 26`):** Paridad completa entre `tv.surfaces` y `phone.surfaces`, esquinas redondeadas (`cardRadius: 16`, `buttonRadius: 22`) y borde refinado en el banner principal (`#94A3B8`).
- **Personalización segura (`adjustable`):** Permite ajustar el radio de tarjetas (`6` a `20`), la escala tipográfica (`0.9` a `1.12`) y el fondo.

---

## Instalación en Kino TV

1. Abre **Kino TV** en tu teléfono o Android TV.
2. Ve a **Plugins** → **Instalar desde URL / GitHub** (o pega el enlace del manifiesto).
3. Introduce la URL del repositorio o del archivo `kino-plugin.json`:
   ```text
   https://raw.githubusercontent.com/ElCompitaDanny/kino-theme-frost/main/kino-plugin.json
   ```
4. Activa **Frost** dentro de **Ajustes → Apariencia / Temas**.

---

## Archivos del repositorio

- `kino-plugin.json` — Manifiesto completo del tema (`apiVersion: 26`).
- `plugin.js` — Punto de entrada del plugin.
- `icon.png` — Ícono del tema en `256×256 px`.
- `README.md` — Documentación e instrucciones de instalación.

---

**Autor:** [ElCompitaDanny](https://github.com/ElCompitaDanny)
