# Clase 01 — Datos que no mienten
### Calidad, Auditoría y Confianza

**Ciclo Magistral 2026 · Inteligencia de Datos: Análisis e IA Aplicada**  
Mara Destéfanis · [maradestefanis.com](https://maradestefanis.com) · [clases.maradestefanis.com](https://clases.maradestefanis.com)

---

## De qué trata esta clase

Auditoría completa de un dataset de e-commerce real, siguiendo el flujo lógico de una auditoría de producción: profiling exploratorio, validación automática y pipeline de limpieza documentado paso a paso.

Las **6 dimensiones de calidad de datos** (DAMA UK / ISO 8000) aplicadas sobre ~100.000 órdenes reales del dataset Olist Brazilian E-Commerce — un dataset que tiene problemas naturales: duplicados, nulos, outliers de precio, typos en categorías y sesgo geográfico. No se fabricaron errores. Los problemas estaban ahí.

La clase trabaja en paralelo con dos perfiles:

| Perfil | Herramientas |
|--------|-------------|
| Python Básico-Intermedio | Jupyter Lab · pandas · ydata-profiling · Great Expectations |
| Profesional / IA No-Code | Excel · Power Query |

La lógica de auditoría es la misma para los dos. Las herramientas difieren, el razonamiento no.

---

## Estructura del repositorio

```
clase01-calidad-datos/
│
├── Python/
│   ├── 01_calidad_datos_olist.ipynb             # Notebook completa
│   └── 01_calidad_datos_olist_ALUMNO.ipynb      # Notebook para trabajar en clase
│
├── Excel_query/
│   └── 01_calidad_datos_olist - Original.xlsx   # Workbook con Power Query documentado
│
├── Datos/
│   └── olist_trabajo.parquet                    # DataFrame analítico pre-procesado
│
├── Metadata/
│   └── brazilian-ecommerce-metadata.json        # Diccionario de datos oficial Olist
│
└── Guia_Cheatseet/
    ├── Clase01_GuiaE_Calidaddedatos.pdf          # Guía de estudio completa (13 secciones)
    └── cheatsheet_python_powerquery_clase01.pdf  # Referencia rápida Python vs Power Query
```

---

## Contenido de la clase

### Las 6 dimensiones de calidad

| Dimensión | Pregunta que responde | Señal típica |
|-----------|----------------------|-------------|
| Completitud | ¿Están todos los valores? | Columnas con % de nulos alto |
| Unicidad | ¿Hay duplicados? | order_id repetido |
| Validez | ¿Los valores están en rango? | Precio = 0 o negativo |
| Consistencia | ¿Se cumplen las reglas de negocio? | Entregado sin fecha de entrega |
| Exactitud | ¿Los valores representan la realidad? | Typos: 'electornics' |
| Representatividad | ¿Los datos cubren bien el fenómeno? | SP sobrerrepresentado |

### Herramientas

**ydata-profiling** — genera un reporte HTML con estadísticas descriptivas, distribuciones, correlaciones y alertas de calidad en una sola línea de código. Es la herramienta del analista que necesita entender un dataset nuevo rápido.

**Great Expectations** — implementa contratos de datos en código. Permite definir expectativas y validarlas automáticamente en cada carga nueva. Es la herramienta del ingeniero que garantiza calidad en producción. La diferencia es importante: ydata-profiling te dice qué encontró. GE te dice si los datos cumplen o no cumplen lo que esperabas.

### Pipeline de limpieza — 5 pasos

| Paso | Operación | Acción | Justificación |
|------|-----------|--------|--------------|
| 1 | Duplicados exactos | Eliminar | Toda fila completamente idéntica es un error de carga |
| 2 | Precios inválidos | Eliminar | Precio menor o igual a 0 es imposible en e-commerce |
| 3 | Puntajes fuera de [1-5] | Eliminar | La escala Olist es Likert 1-5. Los nulos se conservan |
| 4 | Normalizar categorías | Transformar | lower + strip unifica escrituras distintas del mismo valor |
| 5 | Flete = 0 en órdenes activas | Marcar como nulo | Dato desconocido es más honesto que un cero incorrecto |

---

## Dataset

**Olist Brazilian E-Commerce** — datos reales de transacciones 2016-2018, publicados en Kaggle con fines de investigación y educación. Aproximadamente 100.000 órdenes, 9 tablas, esquema normalizado.

Este repositorio incluye únicamente el archivo `olist_trabajo.parquet` — el DataFrame analítico pre-procesado con las 10 columnas de trabajo y las 99.441 filas. Para acceder al dataset completo con las 9 tablas originales:

- Fuente oficial: [kaggle.com/datasets/olistbr/brazilian-ecommerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- La notebook incluye el código para descargarlo directamente desde Kaggle con la API.

---

## Cómo usar este repositorio

### Python

```bash
pip install pandas ydata-profiling great-expectations thefuzz
jupyter lab Python/01_calidad_datos_olist_ALUMNO.ipynb
```

Abrir la notebook de alumno. El dataset se carga desde `Datos/olist_trabajo.parquet`. Las celdas incluyen comentarios explicativos y espacios para completar durante la clase.

### Excel

Abrir `Excel_query/01_calidad_datos_olist - Original.xlsx`. Cada hoja corresponde a un paso del flujo de auditoría. Los pasos de Power Query están documentados en el panel Pasos aplicados — es el equivalente del log de limpieza en Python.

---

## Una aclaración sobre el dataset

`customer_id` en Olist no identifica a la persona — identifica la transacción. Cada orden genera un `customer_id` nuevo, aunque sea la misma persona comprando por segunda vez. Para análisis de comportamiento de clientes — retención, tasa de recompra, valor de vida — usar `customer_unique_id`. Esta es una decisión de diseño documentada por Olist, no un error.

---

## Ciclo completo

Esta es la **Clase 01 de 11** del Ciclo Magistral 2026 · Inteligencia de Datos: Análisis e IA Aplicada.  
Clases, materiales y calendario: [clases.maradestefanis.com](https://clases.maradestefanis.com)

---

*Mara Destéfanis · Mgter. Ciencia de Datos · Lic. Comunicación Social*  
*contacto@maradestefanis.com*
