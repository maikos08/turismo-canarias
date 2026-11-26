# Turismo en Canarias

Proyecto de la asignatura **Analítica Visual y Visualización de Información** (Máster Universitario en Sistemas Inteligentes).

Herramientas: Jupyter en VS Code + Vega-Altair, con un entorno de conda.

## Estructura del proyecto

```
.
├── datos/
│   ├── crudos/        ← descargas originales, no se tocan nunca
│   └── procesados/    ← CSV limpios en formato tidy
├── notebooks/         ← notebooks de Jupyter
├── capturas/          ← pX_vN.png (pregunta X, versión N)
├── registro/          ← registro de prompts, diario de decisiones, diccionario de datos
├── web/               ← herramienta final
├── entregas/          ← seguimientos, informe, presentación
├── temario/           ← apuntes de la asignatura
├── environment.yml    ← requisitos del entorno de conda
├── .gitignore
└── README.md
```

Los archivos `.gitkeep` solo sirven para que Git conserve las carpetas vacías.

### Temario

| Archivo | Contenido |
|---|---|
| [tema1.md](temario/tema1.md) | Visualización de datos: introducción |
| [tema2.md](temario/tema2.md) | Fundamentos de la visualización de datos |
| [tema3.md](temario/tema3.md) | Percepción visual y color |
| [tema4.md](temario/tema4.md) | Gramática de los gráficos |
| [tema5.md](temario/tema5.md) | Interacción |

## Puesta en marcha

### 1. Requisitos previos

- **Anaconda** o **Miniconda**.
- **VS Code** con las extensiones *Python* y *Jupyter* (ambas de Microsoft).
- **Git** (opcional, recomendado).

Todos los comandos se ejecutan desde la raíz del proyecto.

### 2. Preparar la terminal (solo si no reconoce `conda`)

En Windows, la opción directa es abrir **Anaconda Prompt** y moverse a la carpeta del proyecto.

Para usar `conda` en PowerShell (también en el terminal de VS Code), ejecuta una sola vez y abre una terminal nueva:

```powershell
& "$env:USERPROFILE\anaconda3\Scripts\conda.exe" init powershell
```

Cambia `anaconda3` por la carpeta de tu instalación si es otra (por ejemplo, `miniconda3`). Si PowerShell bloquea el script de inicio:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 3. Crear y activar el entorno

```bash
conda env create -f environment.yml
conda activate turismo-canarias
```

Con el entorno activo, la línea de comandos empieza por `(turismo-canarias)`.

### 4. Requisitos del entorno

Están definidos en [environment.yml](environment.yml) y se instalan desde el canal `conda-forge`.

| Paquete | Versión | Para qué |
|---|---|---|
| `python` | 3.12 | Intérprete |
| `altair` | 5.5 o superior | Las visualizaciones (gramática de gráficos, tema 4) |
| `pandas` | 2.2 o superior | Leer y transformar los CSV |
| `ipykernel` | cualquiera | Usar el entorno como kernel de Jupyter en VS Code |
| `vl-convert-python` | 1.7 o superior, anterior a 2.0 | Guardar gráficos como PNG/SVG con `chart.save()` |

Comprobar la instalación:

```bash
python -c "import altair, pandas, vl_convert; print('altair', altair.__version__, '| pandas', pandas.__version__)"
```

### 5. Abrir en VS Code y elegir el kernel

1. Abre la carpeta del proyecto: `code .` (o *File → Open Folder*).
2. Abre o crea un notebook en `notebooks/`.
3. Arriba a la derecha, pulsa **Select Kernel → Python Environments** y elige `turismo-canarias`.
4. Si no aparece: `Ctrl+Shift+P` → *Developer: Reload Window* y repite el paso 3.

### 6. Notebook de prueba

Crea `notebooks/00_prueba.ipynb` y pega estas celdas una a una.

```python
import altair as alt
import pandas as pd

alt.__version__
```

```python
datos = pd.DataFrame({
    "isla": ["Lanzarote", "Fuerteventura", "Gran Canaria", "Tenerife", "La Palma"],
    "turistas": [3, 2, 4, 6, 1],   # valores inventados solo para probar
})

grafico = alt.Chart(datos).mark_bar(tooltip=True).encode(
    x=alt.X("turistas:Q", title="Turistas (millones, ficticio)"),
    y=alt.Y("isla:N", sort="-x", title=None),
)
grafico
```

```python
grafico.save("../capturas/prueba_v1.png")
grafico.save("../capturas/prueba_v1.html")
```

Todo funciona si se ven las barras, aparece el tooltip al pasar el ratón y se crean los dos archivos en `capturas/`.

Si el gráfico no se ve, actualiza la extensión Jupyter de VS Code. Como último recurso, ejecuta `alt.renderers.enable("mimetype")` en una celda anterior al gráfico.

## Gestión del entorno

**Añadir un paquete:** inclúyelo en `environment.yml` y actualiza el entorno.

```bash
conda env update -f environment.yml --prune
```

**Guardar las versiones exactas instaladas** (borra la línea `prefix:` del archivo generado antes de compartirlo, porque contiene una ruta local):

```bash
conda env export --no-builds --file environment.lock.yml
```

**Eliminar el entorno** (por ejemplo, para recrearlo desde cero):

```bash
conda deactivate
conda env remove -n turismo-canarias
```

### Datos de más de 5000 filas

Altair da error con más de 5000 filas. Hay dos salidas:

1. Agregar los datos antes con pandas.
2. Usar VegaFusion: añade `- vegafusion` a las dependencias de `environment.yml`, actualiza el entorno y activa el transformador en el notebook:

```python
alt.data_transformers.enable("vegafusion")
```

## Convenciones de trabajo

- `datos/crudos/` es de solo lectura: toda transformación genera un archivo en `datos/procesados/`.
- Las capturas se nombran `pX_vN.png`: pregunta X, versión N (por ejemplo, `p3_v2.png`).
- Haz un commit con cada versión nueva de una visualización, por ejemplo `"p3 v2: mapa de calor con esquema secuencial"`. El historial documenta el proceso.

### Organización de los notebooks (por decidir)

| Opción A, por fase | Opción B, por pregunta |
|---|---|
| `01_datos.ipynb` | `00_limpieza.ipynb` |
| `02_exploracion.ipynb` | `p1_evolucion.ipynb` |
| `03_interaccion.ipynb` | `p2_origen.ipynb` |
| `04_herramienta.ipynb` | `p3_temporada.ipynb` |
| | `p4_dependencia.ipynb` |
| | `p5_alojamiento.ipynb` |
| | `99_herramienta.ipynb` |

## Git

El [.gitignore](.gitignore) ya está creado. Para iniciar el repositorio:

```bash
git init
git add .
git commit -m "Estructura inicial del proyecto"
```

## Lista de comprobación

- [x] Carpetas creadas
- [ ] Entorno `turismo-canarias` creado y activo
- [ ] Kernel `turismo-canarias` seleccionado en VS Code
- [ ] El notebook de prueba muestra el gráfico y guarda PNG y HTML
- [ ] Organización de notebooks elegida (A o B)
- [ ] (Opcional) `git init` y primer commit
