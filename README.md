# SS-TP1: Cell Index Method

Trabajo práctico 1 de Simulación de Sistemas (ITBA, primer cuatrimestre de 2021).

Implementa el Cell Index Method (CIM) para encontrar los vecinos de cada partícula a una distancia `rc`. Soporta
bordes periódicos y compara los tiempos de ejecución contra fuerza bruta (M = 1) variando M y N. La consigna está en
`TP1_Enunciado.pdf`.

Autores (según el historial de git): Agustín Roca ([@AgustinRoca](https://github.com/AgustinRoca)) y
[@gbarbieripederiva](https://github.com/gbarbieripederiva). El repositorio original es
[JulianNeuss/2021-SDS-TP1](https://github.com/JulianNeuss/2021-SDS-TP1).

**Estado:** trabajo práctico terminado, no se mantiene. En 2026 se corrigió el tamaño mínimo de celda (antes se
usaba `rc + r` y se perdían vecinos), así que los resultados no coinciden exactamente con los entregados en 2021.

## Requisitos

- JDK (probado con Temurin 17)
- GNU Make y bash
- Python 3.10 o superior para los gráficos (dependencias fijadas en `requirements.txt`)

## Compilar y correr

Los programas Java leen y escriben en `./data`, así que se corren desde la raíz del repo.

```bash
make compile
make generateFiles N=200 L=20 r=0.25 rc=1    # genera data/static.txt y data/dynamic.txt
make simulationApp                           # calcula vecinos y escribe data/output.txt
```

Parámetros de `simulationApp`: `M` (celdas por lado; por defecto el mayor M con `L/M >= rc + 2r`, ya que dos
partículas son vecinas si sus bordes están a menos de `rc`),
`periodicBorder=true|false`, `staticFilename`, `dynamicFilename` y `outputFilename`.

Mediciones de tiempo:

```bash
make testmns minN=990 maxN=1000      # tiempo para cada par (N, M) -> data/testmns.txt
make timegraph minN=990 maxN=1000    # promedio, máximo y mínimo de 10 corridas -> data/timegraph.txt
make timegraph2                      # N fijo variando M, M fijo variando N y fuerza bruta -> data/timegraph2.txt
```

## Visualización

```bash
visualization/matplot/installMatplot.sh   # crea visualization/matplot/.env con las dependencias
make data_visualizer                      # dibuja las partículas; al hacer click en una se marcan sus vecinos
make testmns_visualizer
make timegraph_visualizer
make timegraph2_visualizer
```

`visualizer.py` acepta `--static-file-path`, `--dynamic-file-path`, `--output-file-path` y un id de partícula para
resaltar. `visualization/matplot/dataExamples` tiene archivos de ejemplo.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `src/main/java` | CIM, generador de partículas, parser de archivos y programas de medición |
| `visualization/matplot` | Visualizador y gráficos en matplotlib |
| `visualization/ovito` | Pruebas con OVITO (no se usan en los resultados) |
| `visualization/backup` | Prototipo de visualizador en Electron (no se usa) |

## Licencia

[MIT](LICENSE)
