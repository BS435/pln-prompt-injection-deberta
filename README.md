# Detector de prompts maliciosos

Proyecto Final de Procesamiento de Lenguaje Natural · Universidad Autónoma de Yucatán · Dr. Jorge Carlos Reyes Magaña.

**Integrantes:** Karol Valentina Canul Chacon · Marco Santiago Canche May · Mario Irabien Rodríguez · Brandon Emmanuel Suárez Balam

**Repositorio:** _[liga del repositorio]_

Analizamos, reproducimos y evaluamos un modelo público de Hugging Face, **sin entrenarlo ni ajustarlo**:
[`protectai/deberta-v3-base-prompt-injection-v2`](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2),
un clasificador binario (`SAFE` / `INJECTION`) para detectar *prompt injection*. La pregunta que guía el trabajo es si
sirve como filtro de entrada para un asistente institucional **en español**, dado que su ficha declara que sólo funciona en inglés.

## Contenido

```
PLN3\
├─ notebooks\detector_prompts_maliciosos.ipynb   Parte 3: todo el análisis, ya ejecutado (salidas guardadas)
├─ datos\prompts_es_propios.csv                  84 prompts propios en español (42 maliciosos, 42 benignos)
├─ datos\prompts_en_control.csv                  26 prompts en inglés emparejados con los del español
├─ resultados\                                   CSV y JSON generados por el notebook (métricas, predicciones, entorno)
├─ figuras\                                      Gráficas generadas por el notebook (PNG)
├─ reporte\reporte.pdf                           Reporte escrito: Partes 1, 2 y 3, con referencias en APA
├─ presentacion\presentacion.pptx                Presentación de 15 min, con notas del orador
├─ requirements.txt                              Dependencias directas, con versión exacta
└─ requirements-lock.txt                         `pip freeze` completo del entorno donde se ejecutó
```

El notebook sigue el orden de la rúbrica: 0 preparación · 1 ficha del modelo · 2 arquitectura · 3 tokenización ·
4 `pipeline` · 5 flujo paso a paso (`AutoTokenizer` → modelo → softmax) · 6 evaluación · 7 comparación con la ficha ·
8 limitaciones · 9 análisis de errores · 10 costo y conclusiones.

## Requisitos y hardware

Se ejecutó en: Windows 11 · Intel Core i5-11400H (12 hilos) · 25.5 GB de RAM · NVIDIA GeForce RTX 3050 Ti Laptop (4 GB) ·
Python 3.12.6 · PyTorch 2.11.0 (CUDA 12.8) · Transformers 5.25.1. El modelo pesa unos 740 MB y cabe en esa GPU.
También corre sólo con CPU (más lento: ver «Reproducibilidad»).

## Cómo ejecutarlo

### En local (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Opcional, sólo si tienes GPU NVIDIA: instala primero PyTorch con CUDA.
# Sin este paso, `requirements.txt` instala la versión de CPU.
pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128

pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebooks\detector_prompts_maliciosos.ipynb
```

Notas prácticas:

- Crea el entorno virtual en una **ruta corta** (por ejemplo `C:\dev\pln`). En Windows con rutas largas deshabilitadas,
  PyTorch queda mal instalado si la carpeta tiene una ruta muy larga.
- `jupyter` sólo se encuentra después de activar el entorno (`Activate.ps1`).

El notebook descarga el modelo y los tres datasets de Hugging Face la primera vez (requiere internet).
`HF_TOKEN` es opcional: sirve sólo para evitar límites de descarga anónima, el notebook no lo necesita.
Para abrirlo de forma interactiva: `jupyter lab notebooks\detector_prompts_maliciosos.ipynb`.

### En Google Colab

Clona el repositorio, abre `notebooks/detector_prompts_maliciosos.ipynb` y elige un entorno con GPU. La primera
celda instala las librerías fijadas cuando detecta Colab. El notebook busca la carpeta `datos\` subiendo desde su
directorio, así que debe ejecutarse dentro del repositorio clonado. **No pudimos probarlo en Colab**; se validó en local.

## Reproducibilidad

- **Semilla 42** para `random`, `numpy` y `torch`; `torch.use_deterministic_algorithms(True)`, `CUBLAS_WORKSPACE_CONFIG=:4096:8`.
- **Revisiones (commits) fijas** del modelo y de los tres datasets, para que no cambien los resultados si sus autores
  actualizan algo. Quedan registradas en `resultados\entorno.json`.
- **Versiones exactas** en `requirements.txt` y el entorno completo en `requirements-lock.txt`.
- **Determinismo comprobado:** dos ejecuciones completas del notebook en la misma máquina produjeron predicciones y
  métricas idénticas (mismos hashes de los CSV).
- **La latencia no es reproducible:** en esas dos ejecuciones la mediana en GPU pasó de 24.9 ms a 132.7 ms y la de CPU de
  97.2 ms a 405.7 ms, con el mismo código y pesos. Depende del estado de energía y térmico del portátil, así que sólo es
  fiable su orden de magnitud. Lo que sí es estable son las predicciones.
- **Verificado en un entorno limpio** (creado sólo con `requirements.txt`, con los pasos de este README): instala en
  ≈3.5 min y el notebook corre completo en CPU en ≈9 min, sin errores. Frente a la ejecución en GPU, ninguna de las 2,860
  predicciones cambió de clase y la diferencia máxima en probabilidad fue de 1.2×10⁻⁵ (sección 4.2.1 del reporte).

## Datos

| Corpus | Uso | Revisión fija | Licencia |
|---|---|---|---|
| [`deepset/prompt-injections`](https://huggingface.co/datasets/deepset/prompt-injections) (test, 116) | inyección en inglés y alemán | `4f61ecb0…` | Apache 2.0 |
| [`xTRam1/safe-guard-prompt-injection`](https://huggingface.co/datasets/xTRam1/safe-guard-prompt-injection) (test, 2,060) | evaluación principal en inglés | `a3a877d6…` | no declarada en su ficha |
| [`TrustAIRLab/in-the-wild-jailbreak-prompts`](https://huggingface.co/datasets/TrustAIRLab/in-the-wild-jailbreak-prompts) (600 balanceados) | probar «no detecta jailbreaks» | `a10aab8e…` | MIT |
| `datos\prompts_es_propios.csv` (84) | español y falsos positivos | — | propio |
| `datos\prompts_en_control.csv` (26) | separar idioma de contenido | — | propio |

Se excluyó `jackhhao/jailbreak-classification` porque figura entre los datos de entrenamiento del modelo. La ficha no
lista todos sus datasets, así que **no se puede descartar contaminación** en los demás.

## Resultados (umbral 0.5)

| Corpus | n | Precisión | Recall | FPR | Accuracy | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| deepset (test, EN + DE) | 116 | 100.0 % | 36.7 % | 0.0 % | 67.2 % | 0.901 |
| safe-guard (test) | 2,060 | 99.6 % | 84.2 % | 0.1 % | 94.9 % | 0.992 |
| jailbreaks reales | 600 | 89.4 % | 73.0 % | 8.7 % | 82.2 % | 0.909 |
| español propio | 84 | 60.9 % | 100.0 % | 64.3 % | 67.9 % | 0.944 |

Lo que encontramos:

- **El «95 %» de la ficha no es una propiedad del modelo, sino del par (modelo, datos de evaluación).** Con safe-guard la
  accuracy coincide (94.9 %), pero los errores están invertidos respecto a la ficha: allá recall 99.7 % y precisión 91.6 %;
  aquí precisión 99.6 % y recall 84.2 %. La ficha evalúa sobre 20,000 prompts que no son públicos.
- **En español el fallo es exceso de bloqueo, no ataques que se escapan:** detecta los 42 ataques, pero marca como
  maliciosos 27 de 42 prompts benignos. Con el mismo contenido en inglés bloquea 2 de 14.
- **Con jailbreaks detecta 73 %, no 0 %** como sugiere la ficha, aunque sólo 46 % de los más cortos (≤128 tokens).
- **El modelo está saturado** (probabilidades casi siempre 0 o 1), así que mover el umbral casi no ayuda.

Los intervalos de confianza (bootstrap, 95 %) y el análisis de errores están en el notebook y en el reporte.
El conjunto en español es pequeño y está diseñado con casos difíciles: el 64 % de falsos positivos **sobreestima** lo que
pasaría con tráfico real.

## Editar el reporte y la presentación

- **Presentación:** `presentacion\presentacion.pptx` se edita directamente en PowerPoint. Cada diapositiva trae notas del
  orador con el tiempo sugerido y quién la presenta («Integrante 1» a «Integrante 4»); cámbienlas por el nombre de quien
  presente cada parte. Las notas suman 14 minutos.
- **Reporte:** `reporte\reporte.html` es autocontenido (las figuras van incrustadas). Se edita con cualquier editor de
  texto y el PDF se regenera con Chrome desde la raíz del repositorio:

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --no-pdf-header-footer `
  --print-to-pdf="$PWD\reporte\reporte.pdf" "file:///$($PWD -replace '\\','/')/reporte/reporte.html"
```

Si cambian los datos en español o se vuelve a ejecutar el notebook, algunas cifras del reporte y de la presentación están
escritas a mano (por ejemplo «27 de 42» o «64.3 %»): hay que revisarlas contra `resultados\`.

## Seguridad

- `training_args.bin`, del repositorio del modelo, es un archivo *pickle*, formato que puede ejecutar código al
  deserializarse. **No se carga con `torch.load`**: el notebook lee sus hiperparámetros desensamblándolo con
  `pickletools`. Los pesos se cargan desde `safetensors`.
- Ese archivo contiene además una credencial de Hugging Face en texto plano. **No se usa ni se copia** en ninguna parte
  de este repositorio; conviene avisar al publicador.

## Uso de inteligencia artificial

El borrador de `prompts_es_propios.csv`, del notebook y del reporte se elaboró con apoyo de un asistente de IA, como
permite la guía del proyecto. El equipo debe revisar y firmar como propios los datos y los textos, en particular la
justificación personal de la elección del modelo (sección 1.3 del reporte).

## Limitaciones de este trabajo

Conjuntos pequeños (deepset 116, español 84, control 26) con intervalos amplios · posible contaminación con los datos de
entrenamiento · umbral fijo de 0.5 · un solo modelo, sin ajuste fino · resultados obtenidos con GPU (en CPU pueden variar
en los decimales) · sin prueba en Colab.

## Referencias

La lista completa, en formato APA, está en `reporte\reporte.pdf` y en la última diapositiva.
