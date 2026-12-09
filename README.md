# Sensor virtual de oxígeno disuelto en estanques acuapónicos

**¿Pueden los sensores de bajo costo suplir la sonda de oxígeno disuelto?** Clasificación de la clase de oxígeno disuelto (OD) con modelos supervisados y métodos combinados de aprendizaje, a partir de datos IoT de estanques acuapónicos.

- **Autora:** Juliana Cuartas
- **Curso:** Introducción a la Ciencia de los Datos, Maestría en Ingeniería Eléctrica, Universidad Tecnológica de Pereira (UTP)
- **Profesor:** Julián David Echeverry Correa
- **Fecha:** diciembre de 2026

- **Video de presentación (5 min):** [ENLACE DEL VIDEO DE YOUTUBE]

---

## Contenido del repositorio

```
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_taller1_eda_preprocesamiento.ipynb     # Taller 1: calidad de datos, limpieza, EDA y aprendizaje no supervisado
│   └── 02_proyecto_final_sensor_virtual_od.ipynb # Proyecto final: aprendizaje supervisado, evaluación y métodos combinados
└── data/
    ├── raw/          # CSV originales de Kaggle (IoTPond7 va comprimido, ver abajo)
    └── processed/
        └── df_hora_limpio.csv                     # Base del proyecto final (salida del taller 1)
```

Los dos cuadernos se ejecutan en orden: el taller 1 limpia los datos crudos y genera `data/processed/df_hora_limpio.csv`, que es la entrada del proyecto final.

## Problema

La sonda de OD fue uno de los sensores con más fallas del conjunto de datos: valores pegados, lecturas fuera de rango y ceros exactos. El proyecto evalúa si un **sensor virtual**, es decir, un modelo que use la temperatura, el pH, la turbidez y la hora del día, puede identificar en qué rango de OD está un estanque cuando la sonda falla.

**Pregunta principal:** ¿hasta qué punto se puede identificar la clase de oxígeno disuelto (bajo < 4, aceptable 4–6, alto ≥ 6 mg/L, rangos de la FAO) de un estanque en una hora dada a partir de la temperatura, el pH, la turbidez y la hora del día?

- **P1.** ¿Los modelos supervisados (k-NN, árbol de decisión) superan a un clasificador sin información en días no vistos?
- **P2.** ¿Los métodos combinados (bagging, random forest, boosting, stacking) mejoran a los modelos individuales?
- **P3.** ¿Qué tan bien se detecta la hipoxia (OD < 4 mg/L) y cuánto cambia con aprendizaje costo-sensitivo?

## Datos

- **Fuente:** *Sensor Based Aquaponics Fish Pond Datasets*, Kaggle: https://www.kaggle.com/datasets/ogbuokiriblessing/sensor-based-aquaponics-fish-pond-datasets (DOI 10.34740/KAGGLE/DSV/3748790), licencia **CC BY 4.0**.
- **Artículo:** Udanor, C. N. et al. (2022). An internet of things labelled dataset for aquaponics fish pond water quality monitoring system. *Data in Brief*, 43, 108400. https://doi.org/10.1016/j.dib.2022.108400
- **Sistema:** estanques bajo techo con bagre africano (*Clarias gariepinus*) en la Universidad de Nigeria (Nsukka); sensores de bajo costo con un ESP32, lecturas cada 5 s.
- **Base del proyecto:** `df_hora_limpio.csv`, 8.059 filas × 22 columnas. **Cada fila es un estanque en una hora** (mediana de al menos 30 lecturas), de 6 estanques tras la limpieza del taller 1. La descripción de cada variable está en la sección 3 del cuaderno del proyecto.

> **Nota sobre `IoTPond7.csv`:** pesa 27 MB y la carga desde el navegador de GitHub admite archivos de hasta 25 MB, así que se sube comprimido como `data/raw/IoTPond7.zip`. **Antes de ejecutar el taller 1, descomprímelo en la misma carpeta `data/raw/`.** También se puede descargar el conjunto completo desde Kaggle y descomprimirlo en `data/raw/`.

## Metodología (proyecto final)

- 3.513 horas completas de 68 días. Se reserva el 20 % de los **días** como prueba y se usa validación cruzada agrupada por días (`GroupKFold`, 5 folds), para que horas del mismo día no queden en entrenamiento y prueba.
- Línea base con clasificadores dummy; k-NN y árbol de decisión; bagging, random forest, AdaBoost, gradient boosting y stacking (con validación interna también agrupada por días).
- Métricas: accuracy, macro-F1 e índice Kappa. Comparación con t de Student pareada (clásica y con la corrección de Nadeau y Bengio). Intervalos de confianza con la fórmula de clase y con bootstrap por días. Análisis costo-sensitivo para la hipoxia.

## Resultados principales

| Modelo | Kappa en validación cruzada (media ± desv.) |
|---|---|
| Dummy (estratificado) | 0,030 ± 0,032 |
| k-NN | 0,157 ± 0,065 |
| Árbol de decisión | 0,176 ± 0,071 |
| Stacking | 0,182 ± 0,060 |
| **Random forest** | **0,191 ± 0,067** |

- **Información limitada:** los modelos superan al azar en todos los folds, pero con un Kappa de 0,16–0,19, un grado de acuerdo *insignificante* según la escala usada en el curso. En el conjunto de prueba, el random forest obtiene Kappa = 0,164 (IC 95 % bootstrap por días: 0,074–0,265).
- **Los métodos combinados no mejoran de forma significativa** a los modelos individuales (t pareada corregida, p > 0,3).
- **Hipoxia:** sin ajuste se detecta el 33 % de las horas de hipoxia; con decisión costo-sensitiva, el 57 %, con una precisión de las alarmas del 37 %.
- **Conclusión:** con estos sensores, un sensor virtual **no puede reemplazar** a la sonda de OD; como mucho, puede servir de alerta complementaria.
- **Lección metodológica:** separar horas al azar en lugar de días infla el desempeño, y en el stacking produjo un Kappa engañoso de −0,018 (0,182 con la validación corregida).

## Cómo ejecutarlo

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows  (Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
```

1. Descomprime `data/raw/IoTPond7.zip` en `data/raw/`.
2. Ejecuta `notebooks/01_taller1_eda_preprocesamiento.ipynb` (genera `data/processed/df_hora_limpio.csv`; el CSV ya está incluido en el repositorio).
3. Ejecuta `notebooks/02_proyecto_final_sensor_virtual_od.ipynb`.

Todos los resultados usan la semilla `RANDOM_STATE = 42`. Probado con Python 3.11 o superior.

## Uso de inteligencia artificial

Se usó Claude (Anthropic) como asistente para escribir y explicar el código, explicar conceptos y redactar textos. La autora ejecutó todo el código, tomó las decisiones de análisis y revisó los textos. El detalle está en la última sección de cada cuaderno.

## Licencia de los datos

Los datos originales son de Udanor et al. (2022) y se redistribuyen bajo la licencia CC BY 4.0, con atribución a sus autores.
