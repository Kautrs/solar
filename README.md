# 🟪 RUMPGESTKERLAGT // PROYECTOR CELESTE TRI-MARCO (`UNEX-360` · `KVANT-VERK`)

> **PROTOCOLO DE CANON ABIERTO (CC0 — DOMINIO PÚBLICO):**  
> *Base histórica fija de Rumptkgest (1890–1929); libre expansión a partir de 1930. Código y documentación liberados bajo Dominio Público (CC0 1.0).*

## 🧭 Propósito Ideológico y Técnico (Invariancia Cinemática y Tiempo `UNEX-360`)
**«La realidad orbital es una sola; cambiar el punto fijo del observador no altera las distancias reales, solo transforma la geometría de las trazas.»**  
En las escuelas técnicas de Rumptkgest se prohíbe enseñar el geocentrismo, el sistema ticónico y el heliocentrismo como teorías enemigas. Este planisferio compuesto de 360° superpone simultáneamente las tres lecturas bajo las leyes de Kepler (J2000) y el reloj continuo **UNEX-360**, demostrando que la física no depende de dogmas históricos sino de elegir el marco de referencia óptimo para cada cálculo.

* **Demostración en vivo:** [https://kautrs.github.io/solar/](https://kautrs.github.io/solar/)
* **Folio de Referencia:** `DOC-AST-03.0` · Estándar de Ingeniería de Cero Error.

---

# 🔭 Radar Orbital Náutico · Proyector Celeste Tri-Marco

Reconstrucción interactiva en un **único archivo HTML autónomo** (~12 KB) que materializa el **Proyector Celeste Tri-Marco** del universo ucrónico de *Rumptkgest (1890–1929)*, diseñado como un instrumento real de orientación astronómica y navegación marítima.

En lugar de presentar los sistemas históricos de la astronomía como modelos incompatibles, el simulador resuelve las posiciones orbitales reales bajo las leyes de Kepler y perturbaciones planetarias (época `J2000.0`), permitiendo alternar o superponer tres marcos de referencia sobre una brújula náutica graduada de `360°`:

---

## 🧭 Capas y Modos de Visualización

* **1. Listón Geocéntrico (Ancla Terrestre en `0,0`):** Mantiene al observador (la Tierra/barco) inmóvil en el centro del radar. Proyecta el recorrido aparente del Sol, la órbita circular de la Luna, el **listón rojo de Venus** (configurable entre `30` y `120` días) y el **listón naranja de Júpiter** (`120` días), cambiando automáticamente a **dorado/ámbar (`⚠ RETRO`)** cuando alguno entra en bucle retrógrado, junto con el **arco morado de elongación solar**.
* **2. Órbita Solar / Ticónica (Capa Violeta):** Traza las órbitas elípticas reales de Venus (`0.723 UA`) y Júpiter (`5.203 UA`, escalada visualmente conservando su ángulo eclíptico real) desplazándose dinámicamente alrededor del Sol, ilustrando geométricamente por qué Venus nunca supera una elongación máxima de `~47.2°`.
* **3. Marco Heliocéntrico:** Traslada suavemente el origen `(0,0)` hacia el Sol con su resplandor ámbar central, mostrando el movimiento orbital real de la Tierra (`1.000 UA`), la Luna, Venus y Júpiter.

---

## 🔭 Visores Telescópicos Integrados

En la esquina inferior derecha incluye tres instrumentos ópticos en tiempo real:

1. **Fase de la Luna:** Renderizado esférico 3D píxel a píxel con porcentaje de iluminación y estado (*Creciente / Menguante*).
2. **Fase de Venus:** Simulación de fase iluminada y diámetro aparente variable según su distancia real a la Tierra en Unidades Astronómicas (`UA`).
3. **Júpiter + Lunas Galileanas (`I E G C`):** Disco planetario con bandas ecuatoriales y las posiciones orbitales en tiempo real de **Ío, Europa, Ganímedes y Calisto** (el histórico reloj astronómico de navegación).

---

## ⚙️ Arquitectura Técnica y Precisión

* **Cero dependencias externas:** Todo el motor astronómico, la interfaz y el renderizado en `<canvas> 2D` viven en un solo archivo `.html` sin librerías, compiladores ni conexión a internet.
* **Efemérides 3D + Perturbaciones de Meeus:**
  * Solver numérico de la ecuación de Kepler ($M = E - e \sin E$) mediante Newton-Raphson con proyección 3D a la eclíptica ($\Omega, i, \omega$).
  * Corrección lunar con términos principales de **Evección, Variación y Ecuación Anual** (*Jean Meeus*), más ajuste de Tiempo Terrestre ($\Delta T \approx 69.5\text{ s}$).
* **Sincronización `● EN VIVO 1:1` y Simulación Futura:** Arranca sincronizado al segundo exacto con el reloj UTC del sistema. Permite adelantar el tiempo con **`⏩ AVANZAR`** (con deslizador de velocidad y zoom interactivo) y regresar instantáneamente al tiempo real `1:1` reconstruyendo el historial.

---

## 🚀 Instalación y Uso

No requiere servidor ni instalación:

1. Descarga o clona este repositorio (`radar_superpuesto.html`).
2. Haz doble clic sobre el archivo para abrirlo en cualquier navegador moderno.
3. Usa los controles superiores (`1. LISTÓN GEOCÉNTRICO`, `2. ÓRBITA SOLAR`, `3. MARCO HELIOCÉNTRICO`, `● EN VIVO 1:1` y `⏩ AVANZAR`) o la rueda del ratón para hacer zoom e inspeccionar las trayectorias.

![Vista previa del Radar Orbital](captura.png)

---

## 📜 Licencia (CC0 1.0 Universal)

Este código y el marco conceptual de **Rumptkgest / Kvant-Verk** se publican bajo **Dominio Público (CC0)**. Puedes copiarlo, modificarlo, integrarlo en tus propias clases, artículos o simulaciones sin pedir permiso ni atribución.
