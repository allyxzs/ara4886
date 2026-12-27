# Organizador de Moda Inclusiva · ARA 4886

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4886/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4886/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Moda Inclusiva logo">

**Organizador de moda inclusiva com fichas, coleções, registros e divisão de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de moda inclusiva com fichas, coleções, registros e divisão de responsabilidades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo no seu gancho: etiquete tecidos, moldes e aviamentos uma vez e a preparação para de comer a primeira meia hora na máquina.
- Desenhe com quem veste, não para um corpo imaginado: caimento sentado, fechos fáceis e costuras amigáveis ao tato são recursos, e medidas corporais ficam só neste aparelho.
- Progresso é informação, não pressão: uma semana de costura mais lenta é dado para o plano, e o descanso de mãos e olhos vem antes da pressa para a prova.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu guarda-roupa, suas medidas corporais ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:48860> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (projetos de moda inclusiva)** = `30.0`
- **Já organizados** = `7.5`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `8.0`

Saídas:

- **Falta organizar**: `22.5`
- **Necessário por semana**: `2.81`
- **Projeção de organizados**: `23.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4886 demo
Inclusive Fashion Organizer
{"agent": "ara4886", "name": "Inclusive Fashion Organizer", "inputs": [30.0, 7.5, 2.0, 8.0], "result": [22.5, 2.81, 23.5, 25.0]}
$ ./bin/ara4886 calculate 30.0 7.5 2.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4886","port":48860}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu guarda-roupa e suas medidas corporais nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e medidas corporais ficam só neste aparelho. Respeite direitos autorais de moldes e desenhos; use moldes comerciais sob a licença deles. Desenhe com quem veste, não para um corpo imaginado: caimento sentado, fechos fáceis e costuras amigáveis ao tato são recursos, e medidas corporais ficam só neste aparelho.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (48xx · Moda, Têxtil & Vestuário).
