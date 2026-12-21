# Fotografia de paisagem · Estimador de armazenamento · ARA 3547

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima cartões e backups para quadros de paisagem: gigabytes, carga por cartão e total do arquivo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Estima cartões e backups para quadros de paisagem: gigabytes, carga por cartão e total do arquivo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tamanho em GB é quadros vezes MB: sem mistério, só multiplicação.
- Dois cartões e dois backups são piso, não luxo, para quadros insubstituíveis.
- Formate cartões na câmera que vai usá-los, depois de verificar o backup.
- Suas fotos ficam na sua máquina aqui: nada é enviado, nunca.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:35470> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Quadros / fotos** = `70.0`
- **MB por quadro** = `50.0`
- **Cartões** = `2.0`
- **Cópias de backup** = `2.0`

Saídas:

- **Tamanho total (GB)**: `3.5`
- **GB por cartão**: `1.75`
- **Quadros por cartão de 64 GB**: `1280.0`
- **Total do arquivo com backups (GB)**: `10.5`

```console
$ ./bin/ara3547 demo
Landscape Photography Storage Estimator
{"agent": "ara3547", "name": "Landscape Photography Storage Estimator", "inputs": [70.0, 50.0, 2.0, 2.0], "result": [3.5, 1.75, 1280.0, 10.5]}
$ ./bin/ara3547 calculate 70.0 50.0 2.0 2.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3547","port":35470}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não fotômetro: a matemática de exposição é exata para o modelo (EV, stops, pares equivalentes), mas cena real, medição e gosto decidem o quadro. Armazenamento e impressão são estimativas - verifique backups e impressões de teste. Suas fotos nunca saem desta máquina.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
