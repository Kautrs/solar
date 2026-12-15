# 🟣 PROYECTOR CELESTE TRI-MARCO (`UNEX-360` / `KVANT-VERK`)

> **ARTEFACTO KVANT-VERK // PROYECTOR CELESTE TRI-MARCO (ESTÁNDAR UNEX-360)**  
> *En las escuelas técnicas de Rumptkgest se prohíbe enseñar el geocentrismo, el modelo ticónico y el heliocentrismo como teorías enemigas. En su lugar, los estudiantes operan un único planisferio compuesto de 360° donde los tres marcos se superponen en tiempo real: la lectura terrestre para la balística y el calendario, la esfera móvil de Venus para la óptica celeste, y el marco solar para la mecánica gravitacional.*

![Licencia](https://shields.io)
![Peso](https://shields.io)
![Dependencias](https://shields.io)
![Motor](https://shields.io)

---

## 🔭 ¿Qué es este repositorio?

Este proyecto es una reconstrucción interactiva en **un único archivo HTML autónomo (~11.5 KB)** que materializa el *Proyector Celeste Tri-Marco* del universo ucrónico de **Rumptkgest** (1890–1929). 

En lugar de mostrar los sistemas históricos de la astronomía como modelos incompatibles, el simulador resuelve las posiciones orbitales reales bajo las **leyes de Kepler (época J2000)** y superpone simultáneamente tres capas de referencia sobre una brújula de **360°**:

1. **Capa 1 — Marco Geocéntrico (Ancla Terrestre):** Mantiene la Tierra fija en el origen `(0,0)`, proyectando los bucles aparentes de Venus, el recorrido anual del Sol (`1.000 UA`) y la órbita elíptica de la Luna con precesión apsidal real.
2. **Capa 2 — Esfera Ticónica (Híbrido Observacional):** Proyecta el anillo orbital de Venus (`0.723 UA`) desplazándose dinámicamente alrededor del Sol en movimiento, demostrando geométricamente por qué Venus jamás se aleja más de `~47.2°` del Sol en el cielo terrestre.
3. **Capa 3 — Holograma Heliocéntrico (Capa Fantasma):** Superpone las órbitas fijas centradas en el Sol (indicado mediante un resplandor dual ámbar en el origen) con vectores de traslación conectando el sistema Tierra-Luna y Venus.

---

## ⚙️ Arquitectura Técnica y Precisión

* **Cero dependencias externas:** Todo el motor físico, la interfaz y el renderizado en `<canvas>` 2D viven dentro de un solo archivo `.html` sin librerías ni conexión a internet.
* **Solver Numérico de Kepler:** En cada cuadro resuelve iterativamente la ecuación $M = E - e \sin E$ mediante el método de Newton-Raphson para la Tierra, Venus y la Luna.
* **Reloj Astronómico `UNEX-360`:** Sincroniza la fecha gregoriana con ciclos continuos de 360 días y una retícula polar graduada cada 30°.
* **Trazas de Memoria Difuminadas:** Sistema de estelas con decaimiento exponencial y control de opacidad en tiempo real para observar patrones orbitales (como la *Rosa de Venus*) sin saturar la pantalla.

---

## 🚀 Instalación y Uso

No requiere compilación ni servidor:

1. Descarga o clona este repositorio (`radar_superpuesto.html`).
2. Haz doble clic sobre el archivo para abrirlo en cualquier navegador moderno.
3. Usa los botones superiores (`1. GEOCÉNTRICO`, `2. ESFERA TICÓNICA`, `3. FANTASMA HELIO`) para aislar o combinar las capas en tiempo real.

*(Sugerencia: sube una captura de pantalla de tu simulador a la carpeta del repo y enlázala aquí usando `![Vista previa](captura.png)`).*

---

## 📜 Licencia (CC0 1.0 Universal)

Este código y el marco conceptual de **Rumptkgest / Kvant-Verk** se publican bajo **Dominio Público (CC0)**. Puedes copiarlo, modificarlo, integrarlo en tus propias clases, artículos o simulaciones sin pedir permiso ni atribución.
