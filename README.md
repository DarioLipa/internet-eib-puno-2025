<p align="center">
  <img src="assets/pacman-banner.svg" alt="Fundamentos de Ciencia de Datos" width="100%">
</p>

# Factores asociados a la disponibilidad de internet en locales educativos interculturales bilingües de Puno, 2025

Proyecto integrador de **Fundamentos de Ciencia de Datos** — Universidad Privada de Trujillo (UPRIT).

**Equipo 7**
- Dario Solano Lipa Sacaca — coordinador y documentador.
- Juan Ccopa Gallegos — analista.

**Docente:** Ing. Gomez Hurtado Heber.

## Objetivo del proyecto

Identificar los factores territoriales, educativos y de infraestructura asociados con la disponibilidad de internet en locales educativos EIB de Puno durante 2025. El análisis es correlacional y no establece causalidad. La unidad de análisis es el local educativo con servicios EIB activos de inicial (jardín y cuna-jardín), primaria o secundaria. Se integra la información por `CODLOCAL`.

## Entregas publicadas

| Entrega | Producto | Archivo y ejecución |
|---|---|---|
| E1 · Propuesta | Contexto, preguntas, fuentes, diccionario inicial, OSEMN y contrato | [PDF](reports/E1_Propuesta_Equipo7.pdf) · [Word](reports/E1_Propuesta_Equipo7.docx) |
| E2 · Datos limpios | Diagnóstico, limpieza, integración y bitácora | [Notebook](notebooks/E2_Limpieza_Equipo7.ipynb) · [Colab desde GitHub](https://colab.research.google.com/github/DarioLipa/internet-eib-puno-2025/blob/main/notebooks/E2_Limpieza_Equipo7.ipynb) · [Colab del equipo](https://colab.research.google.com/drive/1ampjK7q-6a-W6bcPZvJPbyeXMg2-OJjX?usp=sharing) |
| E3 · Análisis exploratorio | Transformación, descriptivos, gráficos, Pearson, Spearman y tres hipótesis | [Notebook](notebooks/E3_EDA_Equipo7.ipynb) · [Colab desde GitHub](https://colab.research.google.com/github/DarioLipa/internet-eib-puno-2025/blob/main/notebooks/E3_EDA_Equipo7.ipynb) · [Colab del equipo](https://colab.research.google.com/drive/18m3FpTO7fwq8Z9Q4q4B6ICRHpS_VyRVr?usp=sharing) |

Las entregas E4, E5 y la entrega final todavía no están publicadas en este repositorio.

## Resultados

| Indicador | Resultado |
|---|---:|
| Locales EIB analizados | 3 453 |
| Variables de la base depurada | 22 |
| Locales con internet | 451 (13,06 %) |
| Locales sin internet | 3 002 (86,94 %) |
| Locales cuyo centro poblado dispone de internet | 551 (15,96 %) |
| Locales excluidos de la integración | 100 |
| Códigos de local duplicados | 0 |

- El porcentaje de conectividad alcanzó el 40,35 % en el área 1 frente al 8,25 % en el área 2. Se conservan las denominaciones censales por código.
- San Román registró el 30,74 %, Puno el 20,57 % y Sandia el 5,23 % de locales con internet.
- Entre los locales cuyo entorno cuenta con electricidad e internet, el 54,50 % dispone de internet, frente al 1,53 % cuando faltan ambos servicios.
- La relación entre cantidad de servicios del entorno e internet del local fue positiva: Pearson = 0,454 y Spearman = 0,463.

### Hipótesis del análisis exploratorio

1. La disponibilidad de internet difiere según el área geográfica.
2. Los locales ubicados en centros poblados con electricidad e internet presentan mayor disponibilidad del servicio.
3. Las características territoriales, educativas y de infraestructura podrían mejorar la predicción frente a la categoría mayoritaria.

La evidencia de E3 es descriptiva; las hipótesis requieren contrastación posterior. El desempeño predictivo todavía no se ha validado.

## Estructura del repositorio

```text
internet-eib-puno-2025/
├── assets/
│   └── pacman-banner.svg
├── data/
│   ├── raw/
│   │   ├── RNIIEE EIB_2025.xlsx
│   │   └── 51_Loc_lineal_1.zip
│   └── processed/
│       ├── datos_limpios.csv
│       ├── bitacora_limpieza.csv
│       └── locales_excluidos.csv
├── notebooks/
│   ├── E2_Limpieza_Equipo7.ipynb
│   └── E3_EDA_Equipo7.ipynb
├── reports/
│   ├── E1_Propuesta_Equipo7.docx
│   └── E1_Propuesta_Equipo7.pdf
├── .gitignore
├── requirements.txt
└── README.md
```

### Archivos de salida (E2)

- [datos_limpios.csv](data/processed/datos_limpios.csv): una fila por local educativo y 22 variables.
- [bitacora_limpieza.csv](data/processed/bitacora_limpieza.csv): problemas, filas afectadas, decisiones y justificación.
- [locales_excluidos.csv](data/processed/locales_excluidos.csv): 64 locales sin correspondencia censal y 36 sin respuesta válida en `P3230`.

## Fuentes de datos

| Fuente | Dimensiones originales |
|---|---:|
| [MINEDU–ESCALE: Registro Nacional de Instituciones Educativas EIB 2025](https://escale.minedu.gob.pe/registros-eib) | 29 188 filas × 17 columnas |
| [MINEDU–ESCALE: Censo Educativo 2025 – FUIE](https://escale.minedu.gob.pe/censo-escolar) | 67 145 filas × 188 columnas |

[Diccionario de datos de locales educativos 2025](https://escale.minedu.gob.pe/documents/inicio/Bases%20de%20datos/A.%20Censo%20Educativo/2025/00_Diccionario%20de%20datos_LE_2025.pdf).

El acceso es público, pero la licencia específica de reutilización y redistribución está pendiente de confirmar. La conectividad indica existencia del servicio, no velocidad ni calidad.

El DBF original se conserva comprimido en el ZIP; E2 lo extrae automáticamente. Se excluyen archivos DBF descomprimidos mediante `.gitignore`.

## Reproducibilidad

### Google Colab

1. Abrir E2 desde el enlace de la tabla de entregas.
2. Cargar únicamente `RNIIEE EIB_2025.xlsx` y `51_Loc_lineal_1.zip` de `data/raw/` en la carpeta `/content`. Ejecutar todas las celdas de arriba abajo.
3. E2 genera los tres archivos CSV. Para E3, abrir su notebook y cargar `datos_limpios.csv` de E2 o utilizar la copia publicada en `data/processed/` en `/content`.
4. Ejecutar todas las celdas de E3 y comprobar los resultados.

### Entorno local

Clonar el repositorio e instalar las dependencias de Python:

```bash
git clone https://github.com/DarioLipa/internet-eib-puno-2025.git
cd internet-eib-puno-2025
python -m pip install -r requirements.txt
python -m pip install jupyterlab
```

Crear una carpeta de trabajo fuera del repositorio y copiar allí los notebooks E2 y E3, el Excel EIB y el ZIP censal. Abrir JupyterLab desde esa carpeta (`python -m jupyter lab`). Ejecutar E2 primero, luego E3 en la misma carpeta. Si solo se ejecuta E3, copiar también `data/processed/datos_limpios.csv` a la carpeta de trabajo.

Los notebooks buscan sus archivos en el directorio de ejecución local o en `/content` de Colab. No es suficiente ejecutarlos desde la raíz del repositorio sin preparar los archivos.

## Ética y limitaciones

Se utilizaron datos institucionales. No se imputaron respuestas de conectividad ni se modificaron los registros originales. Se conservaron los atípicos plausibles. La separación entre internet del local (`P3230`) e internet del entorno (`P311_5`) es fundamental para interpretar los resultados. El apoyo de inteligencia artificial se declara en los notebooks.
