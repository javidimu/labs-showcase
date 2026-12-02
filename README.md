# Labs: prototipos de investigación

![Estado](https://img.shields.io/badge/estado-fase%20exploratoria-d29922) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

Prototipos desarrollados en diciembre de 2026 para evaluar la viabilidad técnica de una idea en pocos días, con resultados cuantitativos. Los que se consoliden tendrán su propio repositorio de presentación.

| Proyecto | Descripción | Estado |
|---|---|---|
| [Antena evolutiva](#antena-evolutiva-diseño-de-antenas-mediante-algoritmos-genéticos) | Algoritmo genético que diseña antenas de hilo sobre el simulador NEC2 | Prototipo funcional |
| [Pico](#pico-asistente-de-escritorio-para-explicar-contenido-en-pantalla) | Asistente que explica mediante IA una zona seleccionada de la pantalla | Prototipo; pendiente de validar con APIs reales |
| [Estimación calórica en el dispositivo](#estimación-calórica-en-el-dispositivo-estudio-de-viabilidad) | Estimación de calorías de un plato a partir de una fotografía, en el móvil | Estudio de viabilidad concluido |

---

## Antena evolutiva: diseño de antenas mediante algoritmos genéticos

Inspirado en la antena evolutiva ST5 de la NASA. Un **algoritmo genético** dobla un hilo de cobre en 8 tramos dentro de un cubo de **6 cm**. Cada diseño se evalúa con el simulador electromagnético **NEC2**, hasta obtener una antena funcional en la banda ISM de **868 MHz**.

![Evolución de la antena](assets/antena_evolucion.gif)

**Resultados (simulación NEC2; pendiente de medición en laboratorio):**

| | **Evolucionada** | Monopolo λ/4 de referencia | Hilo recto de 6 cm |
|---|---|---|---|
| Cabe en el cubo de 6 cm | Sí | No (81 mm) | Sí |
| Altura | **59,4 mm** | 81,3 mm | 60,0 mm |
| ROE a 868 MHz | **1,75** | 1,39 | 18,09 |
| Ancho de banda con ROE < 2 | **10,1 %** | 13,1 % | 0 % |
| Ganancia realizada (0–30°) | **4,15 dBi** | 4,45 dBi | −2,61 dBi |

La antena evolucionada ofrece **prestaciones cercanas a las de un monopolo de cuarto de onda con un 27 % menos de altura**. Un hilo recto de las mismas dimensiones no resulta utilizable.

![Comparativa](assets/antena_comparativa.png)

El programa genera además un **plano a escala 1:1 en PDF/SVG** para el doblado del hilo, un STL del soporte y un análisis de sensibilidad frente a tolerancias de fabricación.

**Stack:** Python, PyNEC (NEC2), NumPy, matplotlib y ffmpeg. Una ejecución completa tarda unos 4 minutos en 24 núcleos.

---

## Pico: asistente de escritorio para explicar contenido en pantalla

Con **Ctrl+Alt+Espacio** se selecciona cualquier zona de la pantalla. Una ventana flotante muestra la explicación generada por IA en streaming, con bloques de código copiables.

![Demostración de Pico](assets/pico_demo.gif)

<sub>Animación generada con la ventana real de Pico sobre un escritorio sintético y una respuesta simulada.</sub>

- Admite varios proveedores (Anthropic, Gemini y NVIDIA). Las claves se guardan en el almacén seguro de credenciales de Windows.
- **Protección de aplicaciones sensibles**:
  - Si un gestor de contraseñas está en primer plano, Pico no captura la pantalla.
  - Si está en segundo plano, su ventana se oculta en la captura.
- Admite monitores con distinto DPI, conversaciones de seguimiento e inicio automático con Windows.

**Resultados:** 5 bloques funcionales completos, **46 tests superados** y un ejecutable `.exe` que supera su autoprueba. Falta validarlo con las APIs reales.

**Stack:** Python, PySide6, keyring, PyInstaller y pytest.

---

## Estimación calórica en el dispositivo: estudio de viabilidad

El estudio responde a una pregunta: ¿se pueden estimar con precisión suficiente las calorías de un plato a partir de una fotografía, **procesándola íntegramente en el móvil** y sin enviarla a la nube? Para responderla con datos, construí un prototipo.

**Evaluación sobre Nutrition5k:**

| Método | Error medio (kcal) | Platos con error < 30 % |
|---|---|---|
| Referencia: predecir siempre la media | 167,5 | 27 % |
| **Mejor pipeline en el dispositivo** (segmentación + kNN con CLIP) | **76,4** | **55 %** |
| El mismo pipeline, usando un cubierto del usuario como escala | 87,2 | 50 % |

- Segmentador propio (LRASPP-MobileNetV3, **3,2 M de parámetros**) con un **IoU de 0,921** en FoodSeg103.
- El punto débil es el objeto de referencia para la escala: un detector estándar solo localiza el cubierto en el **43 %** de los casos.
- **Conclusión:** el modelo cabe en un móvil y su error, en torno al 30 %, es comparable a la estimación visual de una persona, pero no basta para un recuento calórico riguroso. **Recomendación: una arquitectura híbrida** que procese en el dispositivo y recurra a la nube cuando la confianza sea baja.

**Stack:** Python, PyTorch, ONNX, YOLO11, CLIP y Depth Anything V2.

---

## Estado

**Fase exploratoria.** Estos prototipos sirven para decidir en qué líneas invertir más tiempo de desarrollo.

## ¿Por qué no está el código?

El código fuente de estos proyectos es privado. Este repositorio documenta su funcionamiento, su arquitectura y los resultados obtenidos.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
