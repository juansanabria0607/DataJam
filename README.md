# Semáforos y siniestros viales en Bogotá — DataJam 2026

Análisis exploratorio que cruza la **red semafórica de Bogotá** con los **siniestros viales registrados entre 2003 y 2026** para responder:

> ¿Hasta qué punto inciden los semáforos de las principales vías de la ciudad en la predicción de siniestros viales?

Proyecto del equipo **JaveDatos 3** (Ciencia de Datos, Pontificia Universidad Javeriana) para el **Bogotá DataJam: Datos y Usabilidad (Edición 1, 2026)**, construido con datos del [Portal de Datos Abiertos de Bogotá](https://datosabiertos.bogota.gov.co/).

## Resultado principal

Por localidad, el número de semáforos y el número de accidentes tienen una **correlación de Spearman de ρ = 0,866 (p < 0,001)**: una relación positiva, fuerte y significativa.

Eso **no** significa que más semáforos causen más accidentes. Lo más probable es que ambos dependan de una tercera variable: en las zonas con más tráfico de vehículos y peatones ocurren más siniestros y, por lo mismo, se han instalado más semáforos. El número de semáforos funciona como un buen indicador de qué tan transitada es una zona.

| Localidad | Semáforos | Accidentes |
|---|---:|---:|
| Kennedy | 194 | 104.701 |
| Engativá | 136 | 95.739 |
| Suba | 174 | 91.736 |
| Usaquén | 124 | 89.722 |
| Fontibón | 78 | 69.648 |

*(Las 20 localidades están en [`Analisis_Jasp.csv`](Analisis_Jasp.csv).)*

## Datos

| Archivo | Fuente | Contenido |
|---|---|---|
| [`ACCIDENTE.csv`](ACCIDENTE.csv) | Datos Abiertos Bogotá | 904.146 siniestros viales: coordenadas, fecha, gravedad, clase, localidad y vía (`MVINOMBRE`). 234 MB, guardado con Git LFS |
| [`Red_Semaforica_Bogota.csv`](Red_Semaforica_Bogota.csv) | Datos Abiertos Bogotá | 1.735 semáforos: coordenadas, dirección, localidad, fecha de instalación (desde 1978) y estado de funcionamiento |
| [`Analisis_Jasp.csv`](Analisis_Jasp.csv) | Elaboración propia | Número de semáforos y de accidentes por localidad, usado para la correlación |
| Mapa base (servicio web) | [IDECA – UAECD](https://www.ideca.gov.co/recursos/mapas/mapa-de-referencia-para-bogota-dc), licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) | Fondo del mapa de `Mapa Semáforos` (Mapa de Referencia de Bogotá, versión gris); se carga en línea, no se guarda en el repositorio |

Los dos datasets se integran por coordenadas (X, Y) y por localidad.

## Análisis

| Archivo | Qué hace | Abrir |
|---|---|---|
| [`Mapa Semáforos.ipynb`](Mapa%20Sem%C3%A1foros.ipynb) | Mapa interactivo (folium) con los 1.735 semáforos de la ciudad; cada punto muestra dirección, localidad y estado | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/juansanabria0607/DataJam/blob/main/Mapa%20Sem%C3%A1foros.ipynb) |
| [`TablaZonasConMasAccidentes.ipynb`](TablaZonasConMasAccidentes.ipynb) | Filtra los accidentes ocurridos en avenidas y grafica las 15 con más siniestros (encabezan la Av. Boyacá y la Av. Ciudad de Cali) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/juansanabria0607/DataJam/blob/main/TablaZonasConMasAccidentes.ipynb) |
| [`Correlacion Spearman.docx`](Correlacion%20Spearman.docx) | Correlación de Spearman entre semáforos y accidentes por localidad (hecha en JASP), con su interpretación | |
| [`Integracion de datos.docx`](Integracion%20de%20datos.docx) | Extracción y limpieza de los datos: duplicados, nulos y formato | |
| [`7. FORMULARIO_CARACTERIZACIÓN_FORMULACIÓN_PROBLEMAS.docx`](7.%20FORMULARIO_CARACTERIZACI%C3%93N_FORMULACI%C3%93N_PROBLEMAS.docx) | Formulación del problema: pregunta, hipótesis, delimitación, fuentes y variables clave | |

## Cómo ejecutarlo

### En Google Colab (recomendado)

1. Abre el notebook con su botón **Open in Colab** (tabla de arriba).
2. Ve a **Entorno de ejecución → Ejecutar todas**.

No hay que descargar ni subir nada: la primera celda de cada notebook descarga el CSV que necesita directamente desde este repositorio (`ACCIDENTE.csv` pesa 234 MB y tarda unos segundos).

`Mapa Semáforos` además guarda el mapa como `semaforos_bogota.html` y lo descarga a tu computador.

### En tu computador

```bash
git lfs install            # necesario para descargar ACCIDENTE.csv
git clone https://github.com/juansanabria0607/DataJam.git
cd DataJam
pip install -r requirements.txt
jupyter notebook
```

En local, salta la primera celda de cada notebook (los CSV ya están en la carpeta). La última celda de `Mapa Semáforos` usa `google.colab` para descargar el mapa y solo funciona en Colab; el archivo `semaforos_bogota.html` igual queda guardado en la carpeta.

### Correlación en JASP

1. Abre [`Analisis_Jasp.csv`](Analisis_Jasp.csv) en [JASP](https://jasp-stats.org/).
2. Ve a **Regresión → Correlación clásica** y marca **Rho de Spearman** como coeficiente.
3. Activa **Reportar significancia** y **Gráficos de dispersión**.

## Equipo — JaveDatos 3

- Juan Andrés Sanabria Prieto ([@juansanabria0607](https://github.com/juansanabria0607))
- Tomás Zambrano Brochero
- Samuel Correa Morales
