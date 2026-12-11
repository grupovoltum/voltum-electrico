# voltum-electrico

Planificador 3D de instalaciones eléctricas — **Grupo Voltum**.

App web (una sola página, `index.html`) que toma un plano 2D y lo arma en 3D:

- **Importar plano**: subís una imagen del plano (paredes en rojo, bocas por color) y la app detecta todo sola.
- **Bocas** por tipo y color: luz de techo (celeste), dicroica (rosa), tomacorriente (violeta), llave de luz (naranja).
- **Instalación**: tablero, cajas de paso y **caños** entre cajas (aéreos por el techo o subterráneos por el piso), agrupados por color de circuito y filtrables.
- **Edición**: mover, agregar, borrar, cambiar tipo/número, altura y posición (X/Z) a mano.
- **Medidas**: distancia de cada boca a las paredes y medidas generales; calibración de escala real.
- **Vista 2D** cenital tipo plano y **3D** navegable.
- **Exportar** las posiciones (bocas, caños, grupos) en JSON.

## Convenciones de color del plano (para importar)

| Color | Elemento |
|---|---|
| Rojo | Paredes |
| Celeste | Luz de techo |
| Rosa | Dicroica |
| Violeta | Tomacorriente |
| Naranja | Llave de luz |

## Deploy

GitHub Pages desde `main` (raíz). Three.js se carga por CDN (jsDelivr), no hay build.

Parte del ecosistema Voltum (`voltum`, `voltum-caja`, `voltum-presupuestos`).
