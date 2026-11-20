# ðŸŽ¬ MakeShorts â€” FÃ¡brica de Shorts com IA

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![MakeShorts](guia/assets/banner.jpg)](https://inematds.github.io/makeshorts/guia/)

Do **tema** ao **short publicado** dentro do Claude Code: roteiro em 3 atos, voz ou avatar, b-roll real,
ediÃ§Ã£o vertical 1080x1920, portÃ£o de qualidade automÃ¡tico, legenda com hashtags e agendamento nas redes,
e ainda o funil "comente PALAVRA" â†’ DM. Roda na mÃ¡quina com GPU (tudo local) ou numa **VPS sÃ³ com APIs**.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/makeshorts/guia/**

---

## SumÃ¡rio
1. [O que Ã©](#o-que-Ã©)
2. [Como funciona](#como-funciona)
3. [Estrutura do repositÃ³rio](#estrutura-do-repositÃ³rio)
4. [InstalaÃ§Ã£o](#instalaÃ§Ã£o)
5. [ConfiguraÃ§Ã£o (backends)](#configuraÃ§Ã£o-backends)
6. [Uso â€” os 5 modos](#uso--os-5-modos)
7. [A fÃ³rmula do roteiro](#a-fÃ³rmula-do-roteiro)
8. [EspecificaÃ§Ã£o visual](#especificaÃ§Ã£o-visual)
9. [PortÃ£o de QA](#portÃ£o-de-qa)
10. [PublicaÃ§Ã£o e funil de DM](#publicaÃ§Ã£o-e-funil-de-dm)
11. [Rodar numa VPS com APIs (sem voz local)](#rodar-numa-vps-com-apis-sem-voz-local)
12. [Scripts â€” referÃªncia](#scripts--referÃªncia)
13. [SoluÃ§Ã£o de problemas](#soluÃ§Ã£o-de-problemas)

---

## O que Ã©

MakeShorts Ã© uma **skill do Claude Code** (`/makeshorts`) com scripts de apoio que transforma um tema,
um link ou um clipe gravado em short pronto para Reels, TikTok, YouTube Shorts e Kwai.

- **Orquestra, nÃ£o reinventa.** Usa as peÃ§as que jÃ¡ existem: HyperFrames para editar, inemavox para voz e
  transcriÃ§Ã£o local, HeyGen para avatar, Metricool para agendar.
- **FÃ³rmula fixa, tema variÃ¡vel.** Todo short segue gancho â†’ gancho secundÃ¡rio â†’ entrega em 3 passos â†’ CTA.
- **Qualidade medida.** Nada sai sem passar pelo `qa_short.py` (duraÃ§Ã£o, formato, loudness, gancho visual,
  hashtags, CTA).
- **Backends trocÃ¡veis.** Voz, transcriÃ§Ã£o e imagem mudam por uma linha no `.env` â€” local ou API.

## Como funciona

```
tema / link / clipe
   â”‚
   â”œâ”€ 1. ROTEIRO ........ 3 versÃµes, ~75 palavras, fatos sÃ³ de fonte oficial
   â”œâ”€ 2. VOZ / ROSTO .... gravaÃ§Ã£o humana Â· voz (inemavox | edge | openai | elevenlabs) Â· avatar HeyGen
   â”œâ”€ 3. B-ROLL ......... site e GitHub rolando, demos oficiais (imagem gerada sÃ³ se faltar)
   â”œâ”€ 4. EDIÃ‡ÃƒO ......... 1080x1920, visual em cima / rosto embaixo, legenda palavra a palavra, SFX
   â”œâ”€ 5. QA ............. qa_short.py â€” reprova e volta se falhar
   â”œâ”€ 6. PUBLICAR ....... legenda + â‰¤5 hashtags + rÃ³tulo de IA â†’ Metricool (com sua confirmaÃ§Ã£o)
   â””â”€ 7. FUNIL .......... "Comenta IA" â†’ DM automÃ¡tica com o link
```

Skills que o makeshorts chama por nome (instaladas no ambiente INEMA):

| Etapa | Skill / ferramenta |
|---|---|
| Refinar roteiro no tom INEMA | `roteirista-inema` |
| Avatar | `avatar-heygen-nei` â†’ `heygen-cli` |
| Captura de site/GitHub | `agent-browser`, `website-intelligence` |
| EdiÃ§Ã£o de fala 16:9 â†’ reel empilhado | `reel-edita-inema` |
| EdiÃ§Ã£o de clipe vertical cru | `reel-edita-inematds` |
| ComposiÃ§Ã£o livre | `hyperframes` + `general-video` |
| Legendas palavra a palavra | `embedded-captions` |
| Agendamento | Metricool MCP |

Fora do ambiente INEMA, o Claude Code segue os mesmos passos usando HyperFrames e ffmpeg direto.

## Estrutura do repositÃ³rio

```
makeshorts/
â”œâ”€â”€ .claude/skills/makeshorts/        â† a skill
â”‚   â”œâ”€â”€ SKILL.md                      orquestrador (modos, pipeline, regras)
â”‚   â”œâ”€â”€ references/
â”‚   â”‚   â”œâ”€â”€ roteiro.md                fÃ³rmula 3 atos + bancos de gancho
â”‚   â”‚   â”œâ”€â”€ spec-visual.md            checklist de ediÃ§Ã£o
â”‚   â”‚   â”œâ”€â”€ publicar.md               legenda, hashtags, Metricool
â”‚   â”‚   â””â”€â”€ funil-dm.md               "comente PALAVRA" â†’ DM (ManyChat)
â”‚   â””â”€â”€ scripts/                      qa_short.py (vÃ­deo), qa_roteiro.py, qa_lote.py, legendas_palavras.py
â”œâ”€â”€ scripts/
â”‚   â”œâ”€â”€ instalar.sh                   liga a skill + cria .env + checa dependÃªncias
â”‚   â”œâ”€â”€ voz.py                        narraÃ§Ã£o (backend em MS_VOZ)
â”‚   â”œâ”€â”€ transcreve.py                 transcriÃ§Ã£o com tempo por palavra (MS_TRANSCRICAO)
â”‚   â””â”€â”€ _config.py                    leitura do .env
â”œâ”€â”€ config/makeshorts.env.example     todos os backends e chaves, comentados
â”œâ”€â”€ prompts/README.md                 prompts prontos para usar sem a skill
â”œâ”€â”€ docs/vps.md                       instalaÃ§Ã£o e config numa VPS
â”œâ”€â”€ guia/                             landing + guia (PT, en/, es/)
â””â”€â”€ capa/capa.png                     capa do catÃ¡logo
```

## InstalaÃ§Ã£o

PrÃ©-requisitos: **Claude Code** (assinatura), `ffmpeg`, `python3`, `node`/`npx`.

```bash
git clone https://github.com/inematds/makeshorts.git
cd makeshorts
bash scripts/instalar.sh --check   # sÃ³ confere dependÃªncias
bash scripts/instalar.sh           # liga ~/.claude/skills/makeshorts e cria .env
npx hyperframes skills update general-video   # motor de ediÃ§Ã£o
```

O `instalar.sh` cria um **symlink** â€” editar a skill no repo jÃ¡ vale no Claude Code.
Para usar sÃ³ neste projeto, sem instalar globalmente, basta abrir o Claude Code dentro da pasta
(a skill estÃ¡ em `.claude/skills/`).

## ConfiguraÃ§Ã£o (backends)

Tudo em **um arquivo**: `.env` na raiz do repo (ou `~/.config/makeshorts/.env`). Modelo comentado em
`config/makeshorts.env.example`. Ordem de leitura: variÃ¡veis exportadas â†’ `.env` do repo â†’
`~/.config/makeshorts/.env` â†’ defaults.

| VariÃ¡vel | Valores | PadrÃ£o |
|---|---|---|
| `MS_VOZ` | `inemavox` Â· `edge` Â· `openai` Â· `elevenlabs` | `inemavox` |
| `MS_TRANSCRICAO` | `inemavox` Â· `groq` Â· `openai` | `inemavox` |
| `MS_IMAGEM` | `flux-local` Â· `nenhuma` | `flux-local` |
| `MS_AVATAR` | `heygen` Â· `nenhum` | `nenhum` |
| `MS_PUBLICAR` | `metricool` Â· `manual` | `metricool` |
| `MS_SAIDA` | pasta de saÃ­da | `~/projetos/output/makeshorts` |
| `INEMAVOX_REF` | .wav de referÃªncia da voz clonada local | `nei.wav` (voz do Nei) |
| `EDGE_VOZ` | voz Edge (`pt-BR-AntonioNeural`, `pt-BR-FranciscaNeural`â€¦) | Antonio |
| `OPENAI_TTS_MODELO` / `OPENAI_TTS_VOZ` | modelo e voz OpenAI | `gpt-4o-mini-tts` / `onyx` |
| `ELEVENLABS_VOICE_ID` / `ELEVENLABS_MODELO` | sua voz clonada | â€” / `eleven_multilingual_v2` |
| `GROQ_WHISPER_MODELO` / `OPENAI_WHISPER_MODELO` | modelo Whisper | `whisper-large-v3-turbo` / `whisper-1` |
| `OPENAI_API_KEY`, `ELEVENLABS_API_KEY`, `GROQ_API_KEY`, `HEYGEN_API_KEY` | chaves | vazias |

O `.env` estÃ¡ no `.gitignore`. **Chave nunca vai para o git.**

## Uso â€” os 5 modos

No Claude Code, chame `/makeshorts` ou fale naturalmente:

| Modo | Exemplo de pedido | Resultado |
|---|---|---|
| **1 Â· Roteiro** | "makeshorts: 3 roteiros sobre o Claude Code no celular" | 3 versÃµes + tÃ­tulos + recomendaÃ§Ã£o |
| **2 Â· Humano** | "edita o short `~/Downloads/clip.mp4`" | short editado + legenda + QA |
| **3 Â· IA** | "faz um short sobre o site https://â€¦, sem gravar" | roteiro â†’ voz/avatar â†’ b-roll â†’ ediÃ§Ã£o â†’ QA |
| **4 Â· Publicar** | "publica `final.mp4` no Instagram e TikTok amanhÃ£ 18h" | QA â†’ legenda â†’ agendamento (apÃ³s confirmaÃ§Ã£o) |
| **5 Â· Lote** | "5 shorts de ferramentas de IA gratuitas da semana, um por dia" | modo 3 em sÃ©rie, agendados |

Cada short vira uma pasta em `MS_SAIDA/<AAAA-MM-DD>-<slug>/`:
`roteiro.md`, `voz/`, `transcricao/`, `broll/`, `edicao/`, `final.mp4`, `legenda.txt`, `qa.json`.

Sem a skill, use os prompts de [`prompts/README.md`](prompts/README.md).

## A fÃ³rmula do roteiro

| Ato | Tempo | FunÃ§Ã£o |
|---|---|---|
| Gancho | 0â€“3 s | parar o dedo â€” "VocÃª ainda faz X na mÃ£o?" |
| Gancho secundÃ¡rio | 3â€“8 s | curiosidade â€” "E nÃ£o Ã© o que vocÃª tÃ¡ pensando." |
| Entrega | 8â€“28 s | 3 passos simples, direto ao ponto |
| CTA | 28â€“32 s | `Comenta "IA" que eu te mando o link` |

~75 palavras, linguagem simples, uma ideia por short, fatos sÃ³ de fonte oficial, **3 versÃµes** para
escolher. Detalhes e bancos de gancho: [`references/roteiro.md`](.claude/skills/makeshorts/references/roteiro.md).

## EspecificaÃ§Ã£o visual

1080x1920 Â· â‰¤ 59 s (ideal 25â€“45) Â· visual desde o frame 0 Â· tela dividida (tema em cima, rosto embaixo) Â·
legendas de 1â€“3 palavras em pÃ­lula escura com palavra-chave Ã¢mbar Â· punch-in + flash por troca Â·
SFX curtos, sem mÃºsica Â· texto fora da borda de baixo e nunca sobre o rosto Â· Ã¡udio em -14 LUFS Â·
CTA com o rosto visÃ­vel. Completo: [`references/spec-visual.md`](.claude/skills/makeshorts/references/spec-visual.md).

## PortÃ£o de QA

```bash
python3 .claude/skills/makeshorts/scripts/qa_short.py final.mp4 --caption legenda.txt
```

```
âœ… duraÃ§Ã£o        31.2s
âœ… formato        1080x1920
âœ… loudness       -14.1 LUFS
âœ… gancho visual  sem tela preta no inÃ­cio
âœ… hashtags       4: #claudecode #ia #automacao #shorts
âœ… CTA            pede comentÃ¡rio com palavra-chave

RESULTADO: APROVADO
```

Exit `0` = aprovado, `1` = reprovado. `--json` para saÃ­da estruturada. O que o script nÃ£o vÃª (texto
sobre rosto, legibilidade) o Claude confere olhando 3 frames.

## PublicaÃ§Ã£o e funil de DM

- **Legenda:** tÃ­tulo com benefÃ­cio + CTA de comentÃ¡rio. **MÃ¡ximo 5 hashtags** (o Instagram recusa acima
  disso), especÃ­ficas e variadas. RÃ³tulo de IA ligado quando hÃ¡ avatar ou voz sintÃ©tica.
- **Agendamento:** Metricool MCP (`getBrandSettings` â†’ `getBestTimeToPostByNetwork` â†’
  `createScheduledPostForReview` / `createScheduledPost`). Sempre com sua confirmaÃ§Ã£o antes.
  Detalhes: [`references/publicar.md`](.claude/skills/makeshorts/references/publicar.md).
- **Funil:** "Comenta IA" â†’ resposta pÃºblica â†’ DM com botÃ£o â†’ link. ConfiguraÃ§Ã£o no ManyChat passo a
  passo: [`references/funil-dm.md`](.claude/skills/makeshorts/references/funil-dm.md).

## Rodar numa VPS com APIs (sem voz local)

Numa VPS nÃ£o hÃ¡ GPU nem inemavox. **Nada de cÃ³digo muda â€” sÃ³ o `.env`:**

| Etapa | MÃ¡quina com GPU | VPS | Onde mudar |
|---|---|---|---|
| Voz | `MS_VOZ=inemavox` | `MS_VOZ=edge` (grÃ¡tis) Â· `openai` Â· `elevenlabs` | `.env` â†’ `MS_VOZ` + chave |
| TranscriÃ§Ã£o | `MS_TRANSCRICAO=inemavox` | `MS_TRANSCRICAO=groq` Â· `openai` | `.env` â†’ `MS_TRANSCRICAO` + chave |
| Imagem | `MS_IMAGEM=flux-local` | `MS_IMAGEM=nenhuma` (b-roll real) | `.env` â†’ `MS_IMAGEM` |
| Avatar | HeyGen | HeyGen | `MS_AVATAR=heygen` + `HEYGEN_API_KEY` |
| EdiÃ§Ã£o / QA | HyperFrames + ffmpeg | igual (CPU) | â€” |

`.env` tÃ­pico de VPS:

```bash
MS_VOZ=edge
EDGE_VOZ=pt-BR-AntonioNeural
MS_TRANSCRICAO=groq
GROQ_API_KEY=gsk_...
MS_IMAGEM=nenhuma
MS_SAIDA=~/shorts
```

Com a **sua voz clonada**: `MS_VOZ=elevenlabs`, `ELEVENLABS_API_KEY=...`, `ELEVENLABS_VOICE_ID=...`.

InstalaÃ§Ã£o completa no Ubuntu, custos de referÃªncia e uso com `tmux`: **[`docs/vps.md`](docs/vps.md)**.

## Scripts â€” referÃªncia

| Script | Uso |
|---|---|
| `scripts/instalar.sh [--check]` | checa dependÃªncias; liga a skill; cria `.env` |
| `scripts/voz.py --texto "â€¦" \| --arquivo f.txt --out saida.wav [--backend edge]` | narraÃ§Ã£o |
| `scripts/transcreve.py --in audio.wav --outdir pasta [--backend groq]` | `transcript.json` + `.txt` |
| `.claude/skills/makeshorts/scripts/qa_short.py video.mp4 [--caption f.txt] [--json]` | portÃ£o de QA |
| `.claude/skills/makeshorts/scripts/qa_roteiro.py v*.md [--profile divulgacao] [--keyword x]` | portÃ£o do roteiro (gancho â‰¤ 9 palavras, abertura, palavra-chave, depoimento, frase repetida) |
| `.claude/skills/makeshorts/scripts/legendas_palavras.py palavras.json --out f.json [--srt f.srt]` | corrige legenda palavra a palavra (ordem, duraÃ§Ã£o â‰¤ 0) e gera SRT de 1â€“3 palavras |
| `.claude/skills/makeshorts/scripts/qa_lote.py v1.mp4 v2.mp4 â€¦` | lote: avisa capa (quadro 0) repetida |

O formato de saÃ­da de `voz.py` segue a extensÃ£o de `--out` (`.wav`, `.mp3`â€¦).

## SoluÃ§Ã£o de problemas

| Sintoma | Causa provÃ¡vel | CorreÃ§Ã£o |
|---|---|---|
| `falta OPENAI_API_KEY no .env` | backend pago escolhido sem chave | preencher a chave ou trocar `MS_VOZ` |
| `instale: pip install edge-tts` | backend `edge` sem o pacote | `pip install --user edge-tts` |
| QA reprova loudness | Ã¡udio fora de -14 LUFS | `ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:v copy out.mp4` |
| QA reprova gancho visual | tela preta no comeÃ§o | cortar o inÃ­cio ou pÃ´r o b-roll no frame 0 |
| Instagram recusa o post | mais de 5 hashtags | reduzir para 3â€“5 |
| `python: command not found` no inemavox | sem `python` no PATH | os scripts jÃ¡ usam `inemavox/venv/bin/python` |

---

Projeto aberto e gratuito do **[INEMA.CLUB](https://inema.club)**.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>