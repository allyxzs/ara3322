# Porcentajes · Constructor visual · ARA 3322

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Construye porcentajes visualmente: perímetro, área, copias y diagonal a cualquier escala.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Construye porcentajes visualmente: perímetro, área, copias y diagonal a cualquier escala. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Duplicar el lado cuadruplica el área: escala con respeto.
- El perímetro crece en línea, el área en cuadrado.
- El margen cubre corte, espaciado y un error honesto.
- Dibújalo una vez en papel cuadriculado; el ojo aprende más rápido que la fórmula.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33220> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Lado / radio** = `50.0`
- **Copias a construir** = `4.0`
- **Escala (%)** = `100.0`
- **Margen (%)** = `15.0`

Salidas:

- **Perímetro (uno)**: `200.0`
- **Área (uno)**: `2500.0`
- **Área total con margen**: `11500.0`
- **Diagonal**: `70.71`

```console
$ ./bin/ara3322 demo
Percentages Visual Builder
{"agent": "ara3322", "name": "Percentages Visual Builder", "inputs": [50.0, 4.0, 100.0, 15.0], "result": [200.0, 2500.0, 11500.0, 70.71]}
$ ./bin/ara3322 calculate 50.0 4.0 100.0 15.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3322","port":33220}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
