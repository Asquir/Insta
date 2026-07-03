# ¿Quién no me sigue?

App móvil (PWA) en español para descubrir **quién no te sigue de vuelta en Instagram** y limpiar tu lista de seguidos **sin poner en riesgo tu cuenta**.

## Por qué esta app no es baneable

Las apps que piden tu usuario y contraseña y dejan de seguir gente automáticamente usan la API privada de Instagram. Eso **viola las condiciones de uso de Instagram** y es exactamente lo que sus sistemas detectan: acaban en bloqueos de acciones, *shadowbans* o suspensión de la cuenta. Ninguna app puede automatizar unfollows y ser a la vez "no baneable".

Esta app hace lo mismo de forma segura:

1. **No pide tu contraseña.** Nunca se conecta a Instagram.
2. Usa la **exportación oficial de datos** que Instagram te entrega a ti mismo.
3. Todo se procesa **en tu móvil** (JavaScript local): tus datos no se suben a ningún servidor.
4. Los unfollows los haces **tú, a mano, con un toque por perfil** — para Instagram es actividad 100% normal.

## Cómo se usa

1. En Instagram: **Perfil → ☰ → Tu actividad → Descargar tu información → Descargar o transferir información**.
2. Elige **Parte de tu información → Seguidores y seguidos**, formato **JSON**, periodo **Desde el principio**. El archivo suele llegar en pocos minutos.
3. Abre la app y **carga el ZIP** (o los archivos `followers_1.json` y `following.json` sueltos; también acepta la exportación en HTML).
4. Verás cuatro listas:
   - **No te siguen** — cuentas que sigues y no te siguen de vuelta. Toca cualquier fila para abrir su perfil en Instagram y dejar de seguir a mano; márcala como hecha ✓.
   - **Fans** — gente que te sigue y tú no sigues.
   - **Solicitudes** — solicitudes de seguimiento que enviaste a cuentas privadas y **nunca te aceptaron**; cancelarlas también limpia tu perfil.
   - **Protegidos** 🛡️ — cuentas que quieres conservar aunque no te sigan (famosos, marcas, amigos).

## Modo limpieza 🧹

La forma más fácil de dejar de seguir: repasa las cuentas **una a una** con botones grandes.

1. Toca **Modo limpieza**: verás la primera cuenta pendiente (las más antiguas primero).
2. **Abrir en Instagram** → dejas de seguir allí → vuelves y tocas **«Sí, dejado de seguir»**.
3. ¿Quieres conservarla? **🛡 Mantener**. ¿No lo tienes claro? **Saltar**.
4. Un **anillo contador diario (0/50)** te avisa cuando llegas al límite seguro del día, para que Instagram nunca vea un comportamiento raro.

## Otras funciones

- Tarjeta de **salud de tu cuenta**: qué porcentaje de la gente que sigues te corresponde.
- El progreso (hechos y protegidos) se guarda en el dispositivo.
- Buscador, ordenación por antigüedad y modo claro/oscuro automático.

## Cómo instalarla en el móvil

Es una **PWA**: se sirve como web estática y se instala desde el navegador.

1. Publica este repositorio con **GitHub Pages**: en GitHub, *Settings → Pages → Deploy from a branch*, elige la rama y la carpeta `/ (root)`.
2. Abre la URL en el móvil.
3. **Android (Chrome):** menú ⋮ → *Añadir a pantalla de inicio* / *Instalar app*.
   **iPhone (Safari):** botón compartir → *Añadir a pantalla de inicio*.

Una vez instalada funciona sin conexión.

## Estructura

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app (HTML + CSS + JS, sin dependencias) |
| `manifest.webmanifest` | Manifiesto PWA (nombre, icono, colores) |
| `sw.js` | Service worker para uso sin conexión |
| `icons/` | Iconos SVG (normal y maskable) |

Sin *build*, sin dependencias, sin analítica, sin servidores.
