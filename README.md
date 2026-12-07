# Simulador Vaca Muerta: Disparo Secuencial de Lanzas de 30 cm con Nitrógeno ($N_2$)

Consola interactiva de estilo industrial **SCADA** y motor físico-matemático en **Python** diseñados para modelar, simular y visualizar la completación neumática secuencial mediante disparo de lanzas rígidas de 30 cm impulsadas por nitrógeno ($N_2$) a alta presión en la formación no convencional **Vaca Muerta**.

---

## Descripción Técnica del Sistema

El proyecto modela una herramienta de fondo de pozo basada en un **perno valvular bicono con sellos dinámicos** que se desplaza axialmente a lo largo del liner para aislar de forma secuencial **3 estaciones de completación** (a 2.5 m, 5.5 m y 8.5 m).

En cada estación, la inyección controlada de gas nitrógeno ($N_2$) a alta presión despliega radialmente **4 lanzas rígidas de 30 cm** dispuestas en configuración ortogonal en cruz ($0^\circ, 90^\circ, 180^\circ, 270^\circ$), perforando casing, cemento y lutita para conformar **pseudocavidades drenantes de hasta ~80 cm de diámetro** con bloqueo mecánico por trinquete unidireccional.

---

## Características Principales

* **Consola SCADA en Tiempo Real (HTML5 + Canvas + Tailwind CSS):**
  * **Corte Longitudinal Animado:** Visualización del desplazamiento del perno bicono, presurización de cámara $N_2$, despliegue de lanzas en las 3 estaciones, generación de fracturas en lutita y flujo de hidrocarburos hacia boca de liner[cite: 1].
  * **Zoom Transversal en Cruz ($0^\circ, 90^\circ, 180^\circ, 270^\circ$):** Inspección radial detallada de la penetración en casing, anillo de cemento, formación Vaca Muerta, trinquetes de bloqueo y halo de pseudocavidad[cite: 1].
  * **Verificación Estructural de Pandeo de Euler ($P_{cr}$):** Comparación dinámica entre la carga crítica de pandeo de la lanza de 30 cm ($\varnothing$ 22 mm, acero AISI 4340 templado con ojiva de carburo de tungsteno) y la fuerza de impacto neumático del pulso $N_2$[cite: 1].
  * **Modos de Operación:** Secuencia automática completa (`Etapa 1 → Etapa 2 → Etapa 3 → Retiro y Producción`), disparos individuales por estación y retiro de herramienta para producción plena[cite: 1].
  * **Alarma Sonora SCADA Opcional:** Síntesis de pulsos acústicos mediante Web Audio API para eventos de presurización, disparo, encastre de trinquete y producción[cite: 1].
* **Parámetros Operativos Ajustables en Vivo:**
  * Presión de inyección de Nitrógeno ($N_2$): `3,000 – 12,000 psi`[cite: 1].
  * Resistencia a la compresión uniaxial de roca Vaca Muerta (UCS): `18,000 – 34,000 psi`[cite: 1].
  * Ángulo de bolsillo / rampa deflectora: `25° – 45°`[cite: 1].
* **Motor Físico-Matemático Integrado en Python (`.py`):**
  * Incluye pestaña dedicada con código fuente estructurado (`LanzaRigida30cm`, `EstacionCruz4Lanzas`, `SistemaCompletacionN2VacaMuerta`), salida de telemetría sincronizada en vivo y botón de copiado rápido[cite: 1].

---

## Modelo Físico-Matemático

1. **Carga Crítica de Pandeo de Euler:**
   $$P_{cr} = \frac{\pi^2 \cdot E \cdot I}{(K \cdot L)^2}$$
   Al reducir la longitud de la lanza a $L = 0.30\text{ m}$ ($E = 205\text{ GPa}$, $K = 0.7$), $P_{cr} \approx 684.5\text{ kN}$, superando en más de un orden de magnitud la fuerza de impacto del pulso neumático y evitando el pandeo durante la perforación[cite: 1].

2. **Balística Interna y Penetración Multicapa:**
   * Evalúa la eficiencia de transferencia en la rampa deflectora según el ángulo del bolsillo ($\theta$) y coeficiente de fricción ($\mu = 0.12$)[cite: 1].
   * Calcula velocidad de impacto ($m/s$), penetración total ($cm$), penetración neta en roca intacta (descontando $5.0\text{ cm}$ de casing + cemento), diámetro efectivo de pseudocavidad y caudal estimado ($bbl/d$)[cite: 1].

---

## Estructura y Uso

### 1. Ejecutar el Simulador Web (SCADA)
No requiere instalación ni dependencias locales:
1. Descarga o clona este repositorio[cite: 1].
2. Abre el archivo `simulador_de_lanzas.html` (o `simalodor de lanzas.html`) directamente en cualquier navegador web moderno (Chrome, Edge, Firefox)[cite: 1].
3. Utiliza **Secuencia Automática Completa** o dispara cada pulso $N_2$ de forma individual mientras ajustas los deslizadores de presión, UCS y ángulo de rampa[cite: 1].

### 2. Ejecutar el Motor de Cálculo en Python
El código Python incluido en la pestaña **Motor Python (.py)** utiliza únicamente la librería estándar de Python 3 (`dataclasses`, `typing`, `math`)[cite: 1]:

```bash
python disparo_n2_lanzas30cm_vaca_muerta.py
