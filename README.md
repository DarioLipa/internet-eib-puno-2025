<p align="center">
  <img src="assets/pacman-banner.svg" alt="Fundamentos de Ciencia de Datos" width="100%">
</p>

# Factores asociados a la disponibilidad de internet en locales educativos interculturales bilingües de Puno, 2025

Proyecto integrador de la asignatura **Fundamentos de Ciencia de Datos** — Universidad Privada de Trujillo (UPRIT).

**Equipo 7:**
- Dario Solano Lipa Sacaca
- Juan Ccopa Gallegos

**Docente:** Ing. Gomez Hurtado Heber

---

## Estructura del repositorio

```text
proyecto/
├── data/
│   ├── raw/                  # Fuentes originales (RNIIEE EIB 2025 y Censo Educativo 2025 comprimido)
│   └── processed/            # Base depurada, bitácora de limpieza y locales excluidos
├── notebooks/                # Notebooks por entrega (E2 y E3)
├── reports/                  # Propuesta (E1) e informe técnico final
├── requirements.txt          # Dependencias de Python
└── README.md
```

---

## Avance actual publicado

| Entrega | Producto | Ubicación / Enlace |
| :--- | :--- | :--- |
| **E1 · Propuesta** | Documento de propuesta, fuentes, diccionario inicial, OSEMN y contrato | [reports/E1_Propuesta_Equipo7.pdf](reports/E1_Propuesta_Equipo7.pdf) |
| **E2 · Datos limpios** | Limpieza, consolidación por `CODLOCAL`, integración y bitácora | [notebooks/E2_Limpieza_Equipo7.ipynb](notebooks/E2_Limpieza_Equipo7.ipynb) · [Abrir en Google Colab](https://colab.research.google.com/drive/1ampjK7q-6a-W6bcPZvJPbyeXMg2-OJjX?usp=sharing) |
| **E3 · Análisis exploratorio** | Transformación, descriptivos, gráficos, correlaciones y 3 hipótesis | [notebooks/E3_EDA_Equipo7.ipynb](notebooks/E3_EDA_Equipo7.ipynb) · [Abrir en Google Colab](https://colab.research.google.com/drive/18m3FpTO7fwq8Z9Q4q4B6ICRHpS_VyRVr?usp=sharing) |

### Salidas generadas en E2 (`data/processed/`)
- `datos_limpios.csv`: 3,453 locales educativos EIB de Puno (inicial jardín/cuna-jardín, primaria y secundaria) y 22 variables.
- `bitacora_limpieza.csv`: registro de problemas detectados, filas afectadas, decisiones tomadas y justificación.
- `locales_excluidos.csv`: relación de 100 locales excluidos por falta de correspondencia censal o respuesta inválida en `P3230`.

### Principales hallazgos de E3 (`notebooks/E3_EDA_Equipo7.ipynb`)
- De los 3,453 locales EIB analizados, **451 cuentan con internet (13.06 %)** y **3,002 no disponen del servicio (86.94 %)**.
- **Brecha territorial:** 40.35 % en Área 1 frente a 8.25 % en Área 2; por provincias destacan San Román (30.74 %) y Puno (20.57 %) frente a Sandia (5.23 %).
- **Servicios del entorno:** cuando el centro poblado cuenta con electricidad e internet, la conectividad del local sube a 54.50 % (frente a 1.53 % sin ambos servicios), con correlación de Pearson `0.454` y Spearman `0.463` (sin implicar causalidad).

---

## Fuentes de datos

1. **MINEDU – ESCALE:** Registro Nacional de Instituciones Educativas EIB 2025 (`data/raw/RNIIEE EIB_2025.xlsx`).
2. **MINEDU – ESCALE:** Censo Educativo 2025 – Ficha Unificada de Infraestructura Educativa (`data/raw/51_Loc_lineal_1.zip`).

> **Nota sobre archivos grandes:** El archivo `loc_lineal_1.dbf` descomprimido pesa ~155 MB (supera el límite de 100 MB de GitHub), por lo que se versiona únicamente el archivo comprimido `51_Loc_lineal_1.zip` (~8.4 MB) y se excluyen los `.dbf` en `.gitignore`. El notebook `E2_Limpieza_Equipo7.ipynb` extrae el `.dbf` automáticamente al ejecutarse.

---

## Cómo ejecutar

### Opción 1: Google Colab
Abrir el notebook directamente en Colab mediante los enlaces de la tabla superior:
- Para **E2**, subir los archivos de `data/raw/` (`RNIIEE EIB_2025.xlsx` y `51_Loc_lineal_1.zip`) a `/content`.
- Para **E3**, subir `data/processed/datos_limpios.csv` a `/content`.

### Opción 2: Entorno local
1. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Copiar los archivos de `data/raw/` al directorio de ejecución del notebook (o ejecutar desde la raíz del proyecto) y correr **Reiniciar y ejecutar todo**.
