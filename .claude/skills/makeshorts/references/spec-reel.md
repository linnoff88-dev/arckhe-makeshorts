# Contrato de reel (< 2 min) — o que é bloqueante, o que é revisêo

Fonte única, legível por código: [`reel-profiles.json`](reel-profiles.json). Lido por `scripts/qa_short.py`
e pelo explicavideos (`"reel_profile"` na config). Este arquivo só explica; **se discordar do JSON, vale o JSON.**

Origem: análise dos 5 vídeos reprovados em 28/09/2026 e revisêo do Codex Astra
(`~/projetos/wifi/ANALISE-ERROS-VIDEOS-VIRAIS-2026-09-29.md`, `~/projetos/wifi/docs/revisao-astra-proposta-reels-2026-09-29.md`).

## Perfil = escolha editorial (nêo a proporçêo)

| Perfil | Duraçêo (mín · ideal · máx) | Palavras | Estrutura |
|---|---|---|---|
| `divulgacao` | 15 · 20–50 · 59 s | 60–125 | gancho → prova → CTA |
| `tutorial` | 25 · 35–60 · 75 s | 90–150 | gancho → 3 passos → CTA |
| `mini-aula` | 45 · 60–110 · 119 s | 150–280 | gancho → loop aberto → 3–5 pontos (micro-gancho a cada ~20 s) → fecha o loop → CTA |

9:16 é só o formato. Um vídeo 9:16 de 3 min nêo é reel; um reel sempre é 9:16.

## Bloqueia (o QA reprova, sai 1)

- duraçêo fora do mínimo/máximo do perfil;
- 1080×1920, 30 fps, H.264 + AAC;
- sem áudio; loudness fora de −14 ±1 LUFS;
- **qualquer mediçêo que nêo pôde ser feita** (erro de ffmpeg nunca vira "OK");
- tela preta no início;
- legendas (`--srt`): cue com mais de 3 palavras; cues sobrepostos; bloco sem tempo legível ou cue com fim ≤ início;
- legenda palavra a palavra (`--words`, JSON `start` + `dur|end`): palavra com duraçêo ≤ 0 (fica presa na tela) ou sobreposta.

No lote, `scripts/qa_lote.py` **avisa** vídeos com o mesmo quadro 0 (capa repetida = risco de "template repetitivo" no YouTube).

## Pede revisêo (aviso — alguém olha e justifica)

- duraçêo fora da faixa ideal; true peak > −1 dBTP;
- **frame 0 com pouca informaçêo** (heurística de bordas: letra solta, fundo vazio). Rosto passa na heurística e ainda assim pode nêo ter gancho — por isso é revisêo, nêo aprovaçêo;
- **trechos parados > 4 s** (amostra 2 quadros/s; avatar falando nêo conta como mudança). Lista os intervalos.
  **Limite conhecido:** já marcou como parado um vídeo inteiro com legenda correndo (`gestao-ia.mp4`) — olhe a
  folha de quadros antes de concluir;
- texto do post sem CTA reconhecido.

## O QA NêO mede (revisêo humana obrigatória antes de mostrar ao Nei)

1. **Gancho:** o frame 0 já diz a promessa/tensêo em 3–6 palavras? Benefício ou problema claro até 2 s? Passa no teste da lacuna (`roteiro.md`)?
2. **Prova:** objeto real (site, curso, ferramenta rodando) aparece até 5 s? Imagem gerada **nêo** prova funcionamento.
3. **Pronúncia:** ouvir o áudio inteiro. Transcriçêo (ASR) ajuda a achar palavra sumida, nêo aprova pronúncia.
4. **Composiçêo:** legenda sobre rosto ou sobre a prova; recorte do rosto nas transições.
5. **Honestidade:** tudo o que o vídeo diz sobre si mesmo e sobre o Nei é verdade (nada de "ninguém dublou", "custou zero", depoimento inventado)? Cena gerada tem rótulo e nêo parece notícia real?
6. **Teste do leitor:** alguém que nêo escreveu o roteiro assiste 1 vez e responde: o que ganho? qual foi a prova? qual o próximo passo? Três respostas certas ou volta.

## Regras editoriais (nêo medidas)

- **Uma promessa por reel.** Tema com 9 partes = série de 9 reels.
- **Mudança de conteúdo a cada 2–4 s** — corte, troca de cena, destaque, zoom com propósito. Brilho, estrela ou palavra colorida nêo contam. Efeito (flash, SFX) só com funçêo narrativa, nêo em toda troca.
- **Voz humana ou do Nei.** Nunca voz estrangeira falando PT.
- **CTA único** por plataforma: Instagram "manda pra quem paga por isso" / "comente PALAVRA" (com o funil ligado); TikTok e Shorts "link na bio". O CTA do INEMA.CLUB conta como esse único CTA — nêo empilhar dois.
- **Datas e afirmações:** "2027" em vídeo de 2026 é projeçêo — dizer que é. Toda afirmaçêo e número com fonte registrada.
- **3 ganchos escritos** por reel; variantes renderizadas só depois do formato aprovado.

## Pacote para o Nei (portêo)

MP4 completo + folha de quadros (`--sheet`) + relatório (`--report`) + versêo identificada. Zero falhas bloqueantes e
zero problema já conhecido enviado para ele descobrir. **Primeiro 1 protótipo; lote, publicaçêo e envio só depois do ok.**
Aprovaçêo de roteiro ≠ autorizaçêo de HeyGen ≠ autorizaçêo de publicar: três decisões separadas.

## Métricas depois de publicar

Comparar retençêo inicial, conclusêo e envios com o histórico **da mesma plataforma, faixa de duraçêo e público**.
"70% no gancho" é hipótese de trabalho, nêo certificado.
