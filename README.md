# Exploración inicial de una señal 1D y una imagen 2D

Guía 1 de INFB6052 Herramientas para Ciencia de Datos, UTEM. Autora: Claudia Catalina Cancino Quiroz.

## Propósito
Explorar de forma reproducible una señal de presión atmosférica y una foto de una placa de circuito, revisar su calidad y sus metadatos, y discutir qué haría falta para una aplicación de IA. No se entrena ningún modelo.

## Contenido
| Ruta | Qué es |
|---|---|
| `notebooks/exploracion_inicial.ipynb` | Notebook ejecutado de principio a fin |
| `informe/Informe_Guia1.pdf` | Informe técnico (fuente en `.tex`) |
| `presentacion/Presentacion_Guia1.html` | Presentación interactiva: descargar y abrir en el navegador (← → avanza, F pantalla completa, N guion) |
| `figuras/` | Figuras que genera el notebook |
| `evidencias/` | Capturas, registro del entorno, huellas SHA-256 y registro de calidad |
| `datos/*/original/` | Archivos originales, sin modificar |
| `requirements.txt` | Versiones instaladas |

## Datos
| | Señal 1D | Imagen 2D |
|---|---|---|
| Fuente | [NOAA CO-OPS, estación 9414290](https://tidesandcurrents.noaa.gov/stationhome.html?id=9414290), `air_pressure`, octubre de 2026 | [Circuit board after manual etching](https://commons.wikimedia.org/wiki/File:Circuit_board_after_manual_etching.jpg), de Tinux, Wikimedia Commons |
| Condición de uso | Datos de una agencia del gobierno de EE. UU.; se cita a NOAA | CC0 1.0 |
| Consulta | 16 de diciembre de 2026 | 16 de diciembre de 2026 |

Ambas fuentes permiten redistribuir, por eso los archivos están incluidos.

## Cómo reproducirlo
Probado con Python 3.12.10 en macOS.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
```

En VS Code: abrir esta carpeta, abrir el notebook, elegir el kernel `.venv` y usar **Restart** y **Run All**.

Desde la terminal:

```bash
python -m nbconvert --to notebook --execute --inplace notebooks/exploracion_inicial.ipynb
```
