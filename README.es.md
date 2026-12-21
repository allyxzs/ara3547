# Fotografía de paisaje · Estimador de almacenamiento · ARA 3547

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima tarjetas y copias para fotogramas de paisaje: gigabytes, carga por tarjeta y total del archivo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Estima tarjetas y copias para fotogramas de paisaje: gigabytes, carga por tarjeta y total del archivo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El tamaño en GB es fotogramas por MB: sin misterio, solo multiplicación.
- Dos tarjetas y dos copias son un mínimo, no un lujo, para fotogramas irremplazables.
- Formatea las tarjetas en la cámara que las usará, tras verificar la copia.
- Tus fotos se quedan en tu máquina aquí: nada se sube, nunca.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:35470> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Fotogramas / fotos** = `70.0`
- **MB por fotograma** = `50.0`
- **Tarjetas** = `2.0`
- **Copias de seguridad** = `2.0`

Salidas:

- **Tamaño total (GB)**: `3.5`
- **GB por tarjeta**: `1.75`
- **Fotogramas por tarjeta de 64 GB**: `1280.0`
- **Total del archivo con copias (GB)**: `10.5`

```console
$ ./bin/ara3547 demo
Landscape Photography Storage Estimator
{"agent": "ara3547", "name": "Landscape Photography Storage Estimator", "inputs": [70.0, 50.0, 2.0, 2.0], "result": [3.5, 1.75, 1280.0, 10.5]}
$ ./bin/ara3547 calculate 70.0 50.0 2.0 2.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3547","port":35470}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no fotómetro: la matemática de exposición es exacta para el modelo (EV, pasos, pares equivalentes), pero la escena real, la medición y el gusto deciden el fotograma. Almacenamiento e impresión son estimaciones: verifica copias e impresiones de prueba. Tus fotos nunca salen de esta máquina.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
