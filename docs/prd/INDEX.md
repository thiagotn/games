# PRDs — games.thiagotn.com

Um PRD por jogo ou mudança de infraestrutura, em `docs/prd/NNN-nome.md`.

A numeração começa em 053 porque estes documentos nasceram no monorepo do rachao.app
(`thiagotn/football-manager`), onde o app morava na pasta `games/` e os testes E2E em
`football-e2e/tests/`. Os textos preservam os caminhos da época: leia `games/…` como a raiz
deste repositório, `football-e2e/tests/…` como `e2e/tests/…` e `games.yml` como
`.github/workflows/ci.yml`.

**Próximo número disponível: 061.**

| # | PRD | Status | Notas |
|---|-----|--------|-------|
| 053 | [jogo-enche-ai.md](053-jogo-enche-ai.md) | ✅ | Puzzle de ordenar sabores com tema de lanchonete; app de jogos (SvelteKit + adapter-static + SW nativo, manifesto por jogo). No ar em `games.thiagotn.com` desde 2026-11-03 |
| 054 | [migracao-paciencia-tetris-games.md](054-migracao-paciencia-tetris-games.md) | ✅ | Paciência e Tetris 3D saem do rachao.app para o app de jogos, com re-skin neutro, three.js como dependência ESM e redirects 301 nas rotas antigas. No ar desde 2026-11-03 |
| 055 | [jogo-cobrinha.md](055-jogo-cobrinha.md) | ✅ | Cobrinha clássica em grade na "lagoa de hexágonos", com desafio diário, visuais desbloqueáveis por pontuação acumulada e canvas 2D sem dependência nova. No ar desde 2026-11-03 |
| 056 | [jogo-sudoku.md](056-jogo-sudoku.md) | ✅ | Sudoku em papel de jornal: quatro dificuldades classificadas pela técnica que exigem, tabuleiro do dia que endurece na semana, lápis, dica explicada e visuais por partidas concluídas. No ar desde 2026-11-04 |
| 057 | [jogo-comilao.md](057-jogo-comilao.md) | ✅ | Comilão, o clássico do labirinto em neon synthwave: labirinto próprio 19 × 21 aprovado por teste, quatro fantasmas com personalidades distintas, susto com combo, desafio do dia e visuais por pontuação. No ar desde 2026-11-10 |
| 058 | [jogo-be-a-ba.md](058-jogo-be-a-ba.md) | 🚧 | Bê-á-Bá: jogo para crianças em alfabetização — imagem + montar/digitar a palavra (inclui palavras da família com foto) e desafios de números (contar, comparar, somar, subtrair…), com álbum de figurinhas como prêmio. Fase 1 implementada em `/be-a-ba/` + modo Pequenos (3–4 anos) + trilha Inglês (introdução de ouvido); fases 2 e 3 propostas |
| 059 | [jogo-quebra-cuca.md](059-jogo-quebra-cuca.md) | ✅ | Quebra-Cuca: quebra-cabeça infantil de arrastar e soltar (dinossauros, heróis, fazenda, circo), 4 a 12 peças com encaixes de verdade, em `/quebra-cuca/` |
| 060 | [jogo-astronave.md](060-jogo-astronave.md) | ✅ | Astronave: jogo de nave em canvas 2D — desviar de meteoros e de tiros inimigos e atirar de volta, em ondas; controle só por toque (arena na tela toda) ou com botões, desafio do dia e naves por pontuação. No ar desde 2026-11-27 |
