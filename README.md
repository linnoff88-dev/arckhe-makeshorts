ï»¿# ê°Å¸Å½Â¬ MakeShorts ê¢â¬â FêÂ¡brica de Shorts com IA

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![MakeShorts](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

Do **tema** ao **short publicado** dentro do Claude Code: roteiro em 3 atos, voz ou avatar, b-roll real,
ediêÂ§êÂ£o vertical 1080x1920, portêÂ£o de qualidade automêÂ¡tico, legenda com hashtags e agendamento nas redes,
e ainda o funil "comente PALAVRA" ê¢â â DM. Roda na mêÂ¡quina com GPU (tudo local) ou numa **VPS sêÂ³ com APIs**.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

---

## SumêÂ¡rio
1. [O que êÂ©](#o-que-êÂ©)
2. [Como funciona](#como-funciona)
3. [Estrutura do repositêÂ³rio](#estrutura-do-repositêÂ³rio)
4. [InstalaêÂ§êÂ£o](#instalaêÂ§êÂ£o)
5. [ConfiguraêÂ§êÂ£o (backends)](#configuraêÂ§êÂ£o-backends)
6. [Uso ê¢â¬â os 5 modos](#uso--os-5-modos)
7. [A fêÂ³rmula do roteiro](#a-fêÂ³rmula-do-roteiro)
8. [EspecificaêÂ§êÂ£o visual](#especificaêÂ§êÂ£o-visual)
9. [PortêÂ£o de QA](#portêÂ£o-de-qa)
10. [PublicaêÂ§êÂ£o e funil de DM](#publicaêÂ§êÂ£o-e-funil-de-dm)
11. [Rodar numa VPS com APIs (sem voz local)](#rodar-numa-vps-com-apis-sem-voz-local)
12. [Scripts ê¢â¬â referêÂªncia](#scripts--referêÂªncia)
13. [SoluêÂ§êÂ£o de problemas](#soluêÂ§êÂ£o-de-problemas)

---

## O que êÂ©

MakeShorts êÂ© uma **skill do Claude Code** (`/makeshorts`) com scripts de apoio que transforma um tema,
um link ou um clipe gravado em short pronto para Reels, TikTok, YouTube Shorts e Kwai.

- **Orquestra, nêÂ£o reinventa.** Usa as peêÂ§as que jêÂ¡ existem: HyperFrames para editar, ARCKHÉvox para voz e
  transcriêÂ§êÂ£o local, HeyGen para avatar, Metricool para agendar.
- **FêÂ³rmula fixa, tema variêÂ¡vel.** Todo short segue gancho ê¢â â gancho secundêÂ¡rio ê¢â â entrega em 3 passos ê¢â â CTA.
- **Qualidade medida.** Nada sai sem passar pelo `qa_short.py` (duraêÂ§êÂ£o, formato, loudness, gancho visual,
  hashtags, CTA).
- **Backends trocêÂ¡veis.** Voz, transcriêÂ§êÂ£o e imagem mudam por uma linha no `.env` ê¢â¬â local ou API.

## Como funciona

```
tema / link / clipe
   ê¢ââ
   ê¢âÅê¢ââ¬ 1. ROTEIRO ........ 3 versêÂµes, ~75 palavras, fatos sêÂ³ de fonte oficial
   ê¢âÅê¢ââ¬ 2. VOZ / ROSTO .... gravaêÂ§êÂ£o humana êÂ· voz (ARCKHÉvox | edge | openai | elevenlabs) êÂ· avatar HeyGen
   ê¢âÅê¢ââ¬ 3. B-ROLL ......... site e GitHub rolando, demos oficiais (imagem gerada sêÂ³ se faltar)
   ê¢âÅê¢ââ¬ 4. EDIêâ¡êÆO ......... 1080x1920, visual em cima / rosto embaixo, legenda palavra a palavra, SFX
   ê¢âÅê¢ââ¬ 5. QA ............. qa_short.py ê¢â¬â reprova e volta se falhar
   ê¢âÅê¢ââ¬ 6. PUBLICAR ....... legenda + ê¢â°Â¤5 hashtags + rêÂ³tulo de IA ê¢â â Metricool (com sua confirmaêÂ§êÂ£o)
   ê¢ââê¢ââ¬ 7. FUNIL .......... "Comenta IA" ê¢â â DM automêÂ¡tica com o link
```

Skills que o makeshorts chama por nome (instaladas no ambiente ARCKHÉ):

| Etapa | Skill / ferramenta |
|---|---|
| Refinar roteiro no tom ARCKHÉ | `roteirista-ARCKHÉ` |
| Avatar | `avatar-heygen-nei` ê¢â â `heygen-cli` |
| Captura de site/GitHub | `agent-browser`, `website-intelligence` |
| EdiêÂ§êÂ£o de fala 16:9 ê¢â â reel empilhado | `reel-edita-ARCKHÉ` |
| EdiêÂ§êÂ£o de clipe vertical cru | `reel-edita-linnoff88-dev` |
| ComposiêÂ§êÂ£o livre | `hyperframes` + `general-video` |
| Legendas palavra a palavra | `embedded-captions` |
| Agendamento | Metricool MCP |

Fora do ambiente ARCKHÉ, o Claude Code segue os mesmos passos usando HyperFrames e ffmpeg direto.

## Estrutura do repositêÂ³rio

```
arckhe-makeshorts/
ê¢âÅê¢ââ¬ê¢ââ¬ .claude/skills/arckhe-makeshorts/        ê¢â Â a skill
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ SKILL.md                      orquestrador (modos, pipeline, regras)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ references/
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ roteiro.md                fêÂ³rmula 3 atos + bancos de gancho
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ spec-visual.md            checklist de ediêÂ§êÂ£o
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ publicar.md               legenda, hashtags, Metricool
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ funil-dm.md               "comente PALAVRA" ê¢â â DM (ManyChat)
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ scripts/                      qa_short.py (vêÂ­deo), qa_roteiro.py, qa_lote.py, legendas_palavras.py
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ instalar.sh                   liga a skill + cria .env + checa dependêÂªncias
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ voz.py                        narraêÂ§êÂ£o (backend em MS_VOZ)
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ transcreve.py                 transcriêÂ§êÂ£o com tempo por palavra (MS_TRANSCRICAO)
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ _config.py                    leitura do .env
ê¢âÅê¢ââ¬ê¢ââ¬ config/makeshorts.env.example     todos os backends e chaves, comentados
ê¢âÅê¢ââ¬ê¢ââ¬ prompts/README.md                 prompts prontos para usar sem a skill
ê¢âÅê¢ââ¬ê¢ââ¬ docs/vps.md                       instalaêÂ§êÂ£o e config numa VPS
ê¢âÅê¢ââ¬ê¢ââ¬ guia/                             landing + guia (PT, en/, es/)
ê¢ââê¢ââ¬ê¢ââ¬ capa/capa.png                     capa do catêÂ¡logo
```

## InstalaêÂ§êÂ£o

PrêÂ©-requisitos: **Claude Code** (assinatura), `ffmpeg`, `python3`, `node`/`npx`.

```bash
git clone https://github.com/linnoff88-dev/makeshorts.git
cd makeshorts
bash scripts/instalar.sh --check   # sêÂ³ confere dependêÂªncias
bash scripts/instalar.sh           # liga ~/.claude/skills/makeshorts e cria .env
npx hyperframes skills update general-video   # motor de ediêÂ§êÂ£o
```

O `instalar.sh` cria um **symlink** ê¢â¬â editar a skill no repo jêÂ¡ vale no Claude Code.
Para usar sêÂ³ neste projeto, sem instalar globalmente, basta abrir o Claude Code dentro da pasta
(a skill estêÂ¡ em `.claude/skills/`).

## ConfiguraêÂ§êÂ£o (backends)

Tudo em **um arquivo**: `.env` na raiz do repo (ou `~/.config/arckhe-makeshorts/.env`). Modelo comentado em
`config/makeshorts.env.example`. Ordem de leitura: variêÂ¡veis exportadas ê¢â â `.env` do repo ê¢â â
`~/.config/arckhe-makeshorts/.env` ê¢â â defaults.

| VariêÂ¡vel | Valores | PadrêÂ£o |
|---|---|---|
| `MS_VOZ` | `ARCKHÉvox` êÂ· `edge` êÂ· `openai` êÂ· `elevenlabs` | `ARCKHÉvox` |
| `MS_TRANSCRICAO` | `ARCKHÉvox` êÂ· `groq` êÂ· `openai` | `ARCKHÉvox` |
| `MS_IMAGEM` | `flux-local` êÂ· `nenhuma` | `flux-local` |
| `MS_AVATAR` | `heygen` êÂ· `nenhum` | `nenhum` |
| `MS_PUBLICAR` | `metricool` êÂ· `manual` | `metricool` |
| `MS_SAIDA` | pasta de saêÂ­da | `~/projetos/output/makeshorts` |
| `ARCKHÉVOX_REF` | .wav de referêÂªncia da voz clonada local | `nei.wav` (voz do Nei) |
| `EDGE_VOZ` | voz Edge (`pt-BR-AntonioNeural`, `pt-BR-FranciscaNeural`ê¢â¬Â¦) | Antonio |
| `OPENAI_TTS_MODELO` / `OPENAI_TTS_VOZ` | modelo e voz OpenAI | `gpt-4o-mini-tts` / `onyx` |
| `ELEVENLABS_VOICE_ID` / `ELEVENLABS_MODELO` | sua voz clonada | ê¢â¬â / `eleven_multilingual_v2` |
| `GROQ_WHISPER_MODELO` / `OPENAI_WHISPER_MODELO` | modelo Whisper | `whisper-large-v3-turbo` / `whisper-1` |
| `OPENAI_API_KEY`, `ELEVENLABS_API_KEY`, `GROQ_API_KEY`, `HEYGEN_API_KEY` | chaves | vazias |

O `.env` estêÂ¡ no `.gitignore`. **Chave nunca vai para o git.**

## Uso ê¢â¬â os 5 modos

No Claude Code, chame `/makeshorts` ou fale naturalmente:

| Modo | Exemplo de pedido | Resultado |
|---|---|---|
| **1 êÂ· Roteiro** | "makeshorts: 3 roteiros sobre o Claude Code no celular" | 3 versêÂµes + têÂ­tulos + recomendaêÂ§êÂ£o |
| **2 êÂ· Humano** | "edita o short `~/Downloads/clip.mp4`" | short editado + legenda + QA |
| **3 êÂ· IA** | "faz um short sobre o site https://ê¢â¬Â¦, sem gravar" | roteiro ê¢â â voz/avatar ê¢â â b-roll ê¢â â ediêÂ§êÂ£o ê¢â â QA |
| **4 êÂ· Publicar** | "publica `final.mp4` no Instagram e TikTok amanhêÂ£ 18h" | QA ê¢â â legenda ê¢â â agendamento (apêÂ³s confirmaêÂ§êÂ£o) |
| **5 êÂ· Lote** | "5 shorts de ferramentas de IA gratuitas da semana, um por dia" | modo 3 em sêÂ©rie, agendados |

Cada short vira uma pasta em `MS_SAIDA/<AAAA-MM-DD>-<slug>/`:
`roteiro.md`, `voz/`, `transcricao/`, `broll/`, `edicao/`, `final.mp4`, `legenda.txt`, `qa.json`.

Sem a skill, use os prompts de [`prompts/README.md`](prompts/README.md).

## A fêÂ³rmula do roteiro

| Ato | Tempo | FunêÂ§êÂ£o |
|---|---|---|
| Gancho | 0ê¢â¬â3 s | parar o dedo ê¢â¬â "VocêÂª ainda faz X na mêÂ£o?" |
| Gancho secundêÂ¡rio | 3ê¢â¬â8 s | curiosidade ê¢â¬â "E nêÂ£o êÂ© o que vocêÂª têÂ¡ pensando." |
| Entrega | 8ê¢â¬â28 s | 3 passos simples, direto ao ponto |
| CTA | 28ê¢â¬â32 s | `Comenta "IA" que eu te mando o link` |

~75 palavras, linguagem simples, uma ideia por short, fatos sêÂ³ de fonte oficial, **3 versêÂµes** para
escolher. Detalhes e bancos de gancho: [`references/roteiro.md`](.claude/skills/arckhe-makeshorts/references/roteiro.md).

## EspecificaêÂ§êÂ£o visual

1080x1920 êÂ· ê¢â°Â¤ 59 s (ideal 25ê¢â¬â45) êÂ· visual desde o frame 0 êÂ· tela dividida (tema em cima, rosto embaixo) êÂ·
legendas de 1ê¢â¬â3 palavras em pêÂ­lula escura com palavra-chave êÂ¢mbar êÂ· punch-in + flash por troca êÂ·
SFX curtos, sem mêÂºsica êÂ· texto fora da borda de baixo e nunca sobre o rosto êÂ· êÂ¡udio em -14 LUFS êÂ·
CTA com o rosto visêÂ­vel. Completo: [`references/spec-visual.md`](.claude/skills/arckhe-makeshorts/references/spec-visual.md).

## PortêÂ£o de QA

```bash
python3 .claude/skills/arckhe-makeshorts/scripts/qa_short.py final.mp4 --caption legenda.txt
```

```
ê¢Åâ¦ duraêÂ§êÂ£o        31.2s
ê¢Åâ¦ formato        1080x1920
ê¢Åâ¦ loudness       -14.1 LUFS
ê¢Åâ¦ gancho visual  sem tela preta no inêÂ­cio
ê¢Åâ¦ hashtags       4: #claudecode #ia #automacao #shorts
ê¢Åâ¦ CTA            pede comentêÂ¡rio com palavra-chave

RESULTADO: APROVADO
```

Exit `0` = aprovado, `1` = reprovado. `--json` para saêÂ­da estruturada. O que o script nêÂ£o vêÂª (texto
sobre rosto, legibilidade) o Claude confere olhando 3 frames.

## PublicaêÂ§êÂ£o e funil de DM

- **Legenda:** têÂ­tulo com benefêÂ­cio + CTA de comentêÂ¡rio. **MêÂ¡ximo 5 hashtags** (o Instagram recusa acima
  disso), especêÂ­ficas e variadas. RêÂ³tulo de IA ligado quando hêÂ¡ avatar ou voz sintêÂ©tica.
- **Agendamento:** Metricool MCP (`getBrandSettings` ê¢â â `getBestTimeToPostByNetwork` ê¢â â
  `createScheduledPostForReview` / `createScheduledPost`). Sempre com sua confirmaêÂ§êÂ£o antes.
  Detalhes: [`references/publicar.md`](.claude/skills/arckhe-makeshorts/references/publicar.md).
- **Funil:** "Comenta IA" ê¢â â resposta pêÂºblica ê¢â â DM com botêÂ£o ê¢â â link. ConfiguraêÂ§êÂ£o no ManyChat passo a
  passo: [`references/funil-dm.md`](.claude/skills/arckhe-makeshorts/references/funil-dm.md).

## Rodar numa VPS com APIs (sem voz local)

Numa VPS nêÂ£o hêÂ¡ GPU nem ARCKHÉvox. **Nada de cêÂ³digo muda ê¢â¬â sêÂ³ o `.env`:**

| Etapa | MêÂ¡quina com GPU | VPS | Onde mudar |
|---|---|---|---|
| Voz | `MS_VOZ=ARCKHÉvox` | `MS_VOZ=edge` (grêÂ¡tis) êÂ· `openai` êÂ· `elevenlabs` | `.env` ê¢â â `MS_VOZ` + chave |
| TranscriêÂ§êÂ£o | `MS_TRANSCRICAO=ARCKHÉvox` | `MS_TRANSCRICAO=groq` êÂ· `openai` | `.env` ê¢â â `MS_TRANSCRICAO` + chave |
| Imagem | `MS_IMAGEM=flux-local` | `MS_IMAGEM=nenhuma` (b-roll real) | `.env` ê¢â â `MS_IMAGEM` |
| Avatar | HeyGen | HeyGen | `MS_AVATAR=heygen` + `HEYGEN_API_KEY` |
| EdiêÂ§êÂ£o / QA | HyperFrames + ffmpeg | igual (CPU) | ê¢â¬â |

`.env` têÂ­pico de VPS:

```bash
MS_VOZ=edge
EDGE_VOZ=pt-BR-AntonioNeural
MS_TRANSCRICAO=groq
GROQ_API_KEY=gsk_...
MS_IMAGEM=nenhuma
MS_SAIDA=~/shorts
```

Com a **sua voz clonada**: `MS_VOZ=elevenlabs`, `ELEVENLABS_API_KEY=...`, `ELEVENLABS_VOICE_ID=...`.

InstalaêÂ§êÂ£o completa no Ubuntu, custos de referêÂªncia e uso com `tmux`: **[`docs/vps.md`](docs/vps.md)**.

## Scripts ê¢â¬â referêÂªncia

| Script | Uso |
|---|---|
| `scripts/instalar.sh [--check]` | checa dependêÂªncias; liga a skill; cria `.env` |
| `scripts/voz.py --texto "ê¢â¬Â¦" \| --arquivo f.txt --out saida.wav [--backend edge]` | narraêÂ§êÂ£o |
| `scripts/transcreve.py --in audio.wav --outdir pasta [--backend groq]` | `transcript.json` + `.txt` |
| `.claude/skills/arckhe-makeshorts/scripts/qa_short.py video.mp4 [--caption f.txt] [--json]` | portêÂ£o de QA |
| `.claude/skills/arckhe-makeshorts/scripts/qa_roteiro.py v*.md [--profile divulgacao] [--keyword x]` | portêÂ£o do roteiro (gancho ê¢â°Â¤ 9 palavras, abertura, palavra-chave, depoimento, frase repetida) |
| `.claude/skills/arckhe-makeshorts/scripts/legendas_palavras.py palavras.json --out f.json [--srt f.srt]` | corrige legenda palavra a palavra (ordem, duraêÂ§êÂ£o ê¢â°Â¤ 0) e gera SRT de 1ê¢â¬â3 palavras |
| `.claude/skills/arckhe-makeshorts/scripts/qa_lote.py v1.mp4 v2.mp4 ê¢â¬Â¦` | lote: avisa capa (quadro 0) repetida |

O formato de saêÂ­da de `voz.py` segue a extensêÂ£o de `--out` (`.wav`, `.mp3`ê¢â¬Â¦).

## SoluêÂ§êÂ£o de problemas

| Sintoma | Causa provêÂ¡vel | CorreêÂ§êÂ£o |
|---|---|---|
| `falta OPENAI_API_KEY no .env` | backend pago escolhido sem chave | preencher a chave ou trocar `MS_VOZ` |
| `instale: pip install edge-tts` | backend `edge` sem o pacote | `pip install --user edge-tts` |
| QA reprova loudness | êÂ¡udio fora de -14 LUFS | `ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:v copy out.mp4` |
| QA reprova gancho visual | tela preta no comeêÂ§o | cortar o inêÂ­cio ou pêÂ´r o b-roll no frame 0 |
| Instagram recusa o post | mais de 5 hashtags | reduzir para 3ê¢â¬â5 |
| `python: command not found` no ARCKHÉvox | sem `python` no PATH | os scripts jêÂ¡ usam `ARCKHÉvox/venv/bin/python` |

---

Projeto aberto e gratuito do **[ARCKHÉ AI](https://ARCKHÉ AI)**.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>