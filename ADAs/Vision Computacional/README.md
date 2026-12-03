# Reporte — Ejercicio 1: cambiar la imagen de predicción en YOLO

**Notebook:** `13 YOLO ultralytics - Ejercicio 1.ipynb` (copia de `13 YOLO ultralytics.ipynb`)
**Enlace de Colab:** [https://colab.research.google.com/drive/1ZZjE9L900TwgCOvAStF4OCgDznAp_kXA]

---

## Datos de la ejecución

Se ejecutó en **Google Colab con GPU Tesla T4**, como muestra la salida de `!nvidia-smi`. El log de Ultralytics 8.4.226 lo confirma: `CUDA:0 (Tesla T4, 14913MiB)`, con rutas bajo `/content/`, el directorio de trabajo de Colab.
Se usó `yolov8n.pt`, `epochs=3` y `coco128.yaml` sin cambios. El único cambio de código fue la fuente de la imagen en las dos predicciones (CLI y `model(...)`).

La imagen propia es una foto de un escritorio con laptop, tomada de Wikimedia Commons (*Anchorage laptop and cola on desk*).

![Entorno con GPU Tesla T4](ejercicio-01-captura-gpu.png)

---

## 1. ¿Qué clases detectó YOLO en las fotos de Ultralytics y cuáles en la mía?

| Imagen | Clases detectadas | Cajas |
|---|---|---|
| `zidane.jpg` | person (0.84, 0.82), tie (0.29) | 3 |
| `bus.jpg` | bus (0.78), person (0.84, 0.81, 0.77, 0.27) | 5 |
| Mi foto | laptop (≈0.93), keyboard, bottle ×2, book, remote | 6 |

En las fotos de Ultralytics detecta personas, una corbata y un autobús. En la mía detecta objetos de escritorio. La laptop tiene la confianza más alta; el resto queda entre 0.27 y 0.45, cerca del umbral por defecto (0.25).

**Zidane**

![Predicción sobre zidane.jpg](ejercicio-01-captura-zidane.jpg)

**Bus**

![Predicción sobre bus.jpg](ejercicio-01-captura-bus.jpg)

**Mi foto — celda CLI** (`!yolo predict model=yolov8n.pt source=...`)

![Predicción CLI sobre mi foto](ejercicio-01-captura-mi-foto-cli.jpg)

**Mi foto — celda Python** (`model(..., save=True)`)

![Predicción model() sobre mi foto](ejercicio-01-captura-mi-foto-model.jpg)

**Carpetas de resultados** (las que imprimió Ultralytics, bajo `/content/runs/detect/`):

| Predicción | Celda | Carpeta |
|---|---|---|
| `zidane.jpg` | CLI original | `predict` |
| `bus.jpg` | `model(...)` original | `predict-2` |
| `mi_foto.jpg` | CLI con mi imagen | `predict-3` |
| `mi_foto.jpg` | `model(...)` con mi imagen | `predict-2` |

Nota: la predicción con `model(...)` sobre mi foto se guardó en `predict-2`, la misma carpeta que `bus.jpg`. Esto pasa porque el objeto `model` reutiliza su carpeta de salida entre llamadas, así que esa carpeta contiene tanto `bus.jpg` como `mi_foto.jpg`.

---

## 2. ¿Algún objeto evidente de mi foto no salió etiquetado? ¿Por qué podría pasar?

Sí, hubo varios casos. Las dos latas de Coca-Cola se etiquetaron como bottle, porque COCO no tiene la clase "lata" y el modelo usa la más parecida. La libreta amarilla se etiquetó a la vez como book y como remote; la segunda es un error, con confianza baja (0.27 en el CLI y 0.43 en model(...)). Las dos latas del reflejo en el espejo no se detectaron, probablemente por ser pequeñas, estar parcialmente cortadas y verse deformadas por el reflejo. La lámpara, los cargadores y los cables tampoco tienen etiqueta, ya que son objetos que no existen en COCO. La silla del fondo derecho tampoco se detectó, a pesar de que COCO sí conoce esa clase, y lo más probable es que haya fallado por estar cortada en el borde de la imagen y verse a contraluz. En resumen, las causas posibles son que la clase no esté en COCO, que el objeto sea pequeño o esté parcial, el recorte de la imagen y el umbral de confianza (0.25 por defecto).

---

## 3. ¿La predicción de la celda CLI y la de `model(...)` coinciden sobre mi misma imagen?

Casi. Detectan las **mismas clases y prácticamente las mismas cajas**, pero cambian las confianzas:

| Objeto | CLI (`yolov8n.pt`) | `model(...)` (tras 3 épocas) |
|---|---|---|
| laptop | 0.93 | 0.94 |
| keyboard | 0.40 | 0.35 |
| bottle (lata izquierda) | 0.45 | 0.43 |
| bottle (lata derecha) | 0.36 | 0.39 |
| book | 0.31 | 0.34 |
| remote | 0.27 | 0.43 |

La causa es que el CLI carga `yolov8n.pt` tal cual, mientras que `model(...)` usa el modelo que ya se ajustó 3 épocas en coco128. Ese ajuste cambia ligeramente los pesos y por eso se mueven los puntajes, sin alterar lo que se detecta.