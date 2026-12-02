# Labs · proyectos en exploración

![Estado](https://img.shields.io/badge/estado-recién%20empezados-d29922) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

> Prototipos rápidos de diciembre de 2026: una idea, unos días de trabajo y un veredicto con números. Si alguno se consolida, tendrá su propio showcase.

| Proyecto | Qué es | Estado |
|---|---|---|
| [📡 Antena evolutiva](#-antena-evolutiva--dejé-que-la-evolución-diseñara-una-antena) | Algoritmo genético que diseña antenas de hilo sobre el simulador NEC2 | 🧪 Prototipo funcional |
| [🔎 Pico](#-pico--asistente-de-escritorio-que-explica-lo-que-ves) | Selecciona una zona de la pantalla y una IA te la explica | 🧪 Prototipo, falta probarlo con API real |
| [🍽️ Calorías on-device](#️-calorías-on-device--estudio-de-viabilidad) | Estimar las calorías de un plato con una foto, en el móvil | 🧪 Estudio de viabilidad terminado |

---

## 📡 Antena evolutiva · dejé que la evolución diseñara una antena

Inspirado en la antena evolutiva ST5 de la NASA: un **algoritmo genético** dobla un hilo de cobre en 8 tramos dentro de un cubo de **6 cm** y lo evalúa con el simulador electromagnético **NEC2** hasta encontrar una antena que funcione en la banda ISM de **868 MHz**.

![Evolución de la antena](assets/antena_evolucion.gif)

**Resultados (simulación NEC2, sin medir todavía en laboratorio):**

| | **Evolucionada** | Monopolo λ/4 clásico | Hilo recto de 6 cm |
|---|---|---|---|
| ¿Cabe en el cubo de 6 cm? | ✅ sí | ❌ no (81 mm) | ✅ sí |
| Altura | **59,4 mm** | 81,3 mm | 60,0 mm |
| ROE en 868 MHz | **1,75** | 1,39 | 18,09 |
| Ancho de banda con ROE < 2 | **10,1 %** | 13,1 % | 0 % |
| Ganancia realizada (0–30°) | **4,15 dBi** | 4,45 dBi | −2,61 dBi |

En resumen: **casi el rendimiento de un monopolo de un cuarto de onda en un 27 % menos de altura**, donde un hilo recto del mismo tamaño ni siquiera sirve.

![Comparativa](assets/antena_comparativa.png)

El programa también exporta un **plano 1:1 en PDF/SVG** para doblar el hilo, un STL de soporte y un análisis de robustez frente a errores de fabricación.

*Stack:* Python, PyNEC (NEC2), NumPy, matplotlib y ffmpeg. Ejecución completa en unos 4 minutos con 24 núcleos.

---

## 🔎 Pico · asistente de escritorio que explica lo que ves

Pulsas **Ctrl+Alt+Espacio**, arrastras sobre cualquier zona de la pantalla y una ventanita siempre encima te la explica en streaming, con bloques de código que se copian con un clic.

![Demo de Pico](assets/pico_demo.gif)

<sub>GIF renderizado con la ventana real de Pico sobre un escritorio sintético y una respuesta simulada.</sub>

- Varios proveedores: Anthropic, Gemini y NVIDIA. Las claves se guardan en el almacén seguro de Windows.
- **Apps excluidas**: si un gestor de contraseñas está en primer plano, Pico se niega a capturar, y si está de fondo, sale tapado en negro.
- Compatible con monitores de distinto DPI, conversación de seguimiento y arranque con Windows.

*Resultados:* 5 bloques completos, **46 tests en verde** y un `.exe` que pasa su autoprueba. *Pendiente:* probarlo contra las APIs reales.

*Stack:* Python, PySide6, keyring, PyInstaller y pytest.

---

## 🍽️ Calorías on-device · estudio de viabilidad

¿Se puede estimar con una foto las calorías de un plato **dentro del móvil**, sin enviarla a la nube? Investigué y construí un prototipo para responder con datos.

**Medido en Nutrition5k:**

| Método | Error medio (kcal) | Platos con error < 30 % |
|---|---|---|
| Predecir siempre la media | 167,5 | 27 % |
| **Mi mejor pipeline on-device** (segmentación + kNN con CLIP) | **76,4** | **55 %** |
| El mismo, usando un tenedor del usuario como escala | 87,2 | 50 % |

- Segmentador propio (LRASPP-MobileNetV3, **3,2 M de parámetros**) con un **IoU de 0,921** en FoodSeg103.
- El eslabón débil es el cubierto que da la escala: un detector estándar solo encuentra el **43 %**.
- **Veredicto:** cabe en un móvil y el error (~30 %) es comparable al de una persona "a ojo", pero no basta para contar calorías con rigor. **Recomendación: un modelo híbrido** (móvil primero, nube si la confianza es baja).

*Stack:* Python, PyTorch, ONNX, YOLO11, CLIP y Depth Anything V2.

---

## Estado actual

🧪 **Recién empezados.** Son exploraciones rápidas para decidir en qué invertir más tiempo.

## ¿Por qué no está el código?

Es un proyecto propio, en desarrollo o con posibilidades comerciales, así que el repositorio de código es privado.
Este repo es solo un **escaparate**: qué hace, cómo está construido y qué resultados ha dado.

Estoy abierto a **colaborar, licenciarlo o hacer una demo en directo**.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
