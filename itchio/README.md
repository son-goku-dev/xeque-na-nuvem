# Material de itch.io — Gambito de Bolso / Pocket Gambit

Material de página gerado a partir do gameplay real (sem mockup),
para a futura página do jogo no itch.io. Nada aqui entra no build:
`itchio/*` e `tools/*` estão no `exclude_filter` dos presets de
export (Web e Android) em `export_presets.cfg`.

## Conteúdo

### `prompts-arte.md`
Prompts prontos para colar em outra IA de imagem (prompt em inglês,
explicação em português), com bíblia visual do jogo (paleta hex,
elenco, o que evitar):

1. Capa principal — gerar 1260x1000, exportar **630x500**
2. Banner da página — gerar 1920x800, exportar **960x400**
3. Arte de fundo/hero — **1920x1080**, sem texto, centro livre
4. Ícone/avatar — **1024x1024**, sem texto
5. Key art vertical (pôster/social/press) — **1080x1350**
6. Cena da Loja da Nuvem — **1600x1200**
7. Folha de ícones dos truques — **1600x1067**, sem texto nos cards

### `screenshots/` — 6 PNGs, 720x1280 cada
Capturadas do jogo rodando (Xvfb + Godot), pelo caminho real de
entrada; cenários montados no mesmo padrão dos modos
`--screenshot-*` já existentes no jogo:

- `01-menu.png` — menu com a prateleira de peças
- `02-inicio-rodada-1.png` — rodada 1, cavalo selecionado
- `03-meio-partida-captura.png` — rodada 4: captura dupla do
  Cavalo Trovão + banner de movimento extra da Fúria, no meio da
  animação
- `04-loja-truques.png` — Loja da Nuvem (truque, reserva e casa
  especial)
- `05-chefe-rei-tempestade.png` — rodada 5, chefe com escudo
- `06-fim-da-run.png` — painel de fim de run com novo recorde

### `video/`
- `gameplay.mp4` — **25,2 s, 720x1280, 30 fps, ~1,9 MB**, com o
  áudio do jogo. Piloto automático jogando de verdade: menu →
  rodada 1 vencida → loja (compra Fúria) → rodada 2 → loja
  (Peão Rebelde) → rodada 3 com movimento extra, escudo e promoção.
- `gameplay.gif` — mesma cena, **360x640, 12 fps, ~1,9 MB**, para
  embutir na descrição da página.

## Como regenerar

```bash
tools/itchio_capture.sh
```

Roda `tools/itchio_capture.gd` (ferramenta fora do build; modos
`--itchio-shots`, `--itchio-video` e `--itchio-sim` para testar o
piloto em várias seeds) e converte o filme do Godot
(`--write-movie`) para MP4/GIF com ffmpeg.

Verificação feita na geração deste material: export Web refeito com
a mesma lista de 60 arquivos e o mesmo tamanho de `.pck` de antes
(274.492 bytes), sem nenhum arquivo de `itchio/` ou `tools/` dentro;
o hash do `.pck` muda entre conversões de cena por causa dos
`node_ids` gerados na conversão, não por conteúdo do jogo.
`--auto-test` do jogo segue passando. Gameplay e balanceamento não
foram tocados.

Observação conhecida: no cabeçalho da partida, o rótulo
"Vez do inimigo" sobrepõe o fim do texto "Você N · Inimigos N ·
Truques N" (visível em alguns frames do vídeo). É bug de UI
pré-existente, fora do escopo deste material; vale corrigir antes
de publicar.

**Ainda falta:** conta no itch.io, localização EN do jogo (screenshots e vídeo estão em PT, como o jogo hoje) e o zip padrão do build web para upload.
