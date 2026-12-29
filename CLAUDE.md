# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Leia primeiro o `CONTEXTO.md` e, no `orst-docs`, o `PADROES.md`. Fale com a Bruna em português simples.

- **Um arquivo só:** `planner.html` (HTML e JavaScript puro, sem build). Login, `DB`, janelas, datas e visual vêm do `orst-base.js` e
  `orst-base.css`, que ficam no `orst-hub`. Não copie esses arquivos para cá.
- **Testar no PC:** com as pastas dos repositórios lado a lado, abrir `ABRIR TESTE.bat` do `orst-hub`.
- **Publicar:** push aqui não publica na hora. O workflow "Site unificado ORST" do `orst-hub` busca o ramo `teste` ou `main`.
  O oficial confere de hora em hora; o teste precisa de push no `teste` do Hub ou "Run workflow" nesse ramo.
  `main` só depois do "pode publicar" da Bruna.
- **`DB` não lança erro:** `save` devolve `null`, `update` e `delete` devolvem `false`, `getAll` devolve `[]`. Confira antes de avisar sucesso.
- **Coleção nova:** incluir em `COLS_HUB` no `orst-backup.js` do Hub, senão fica fora do backup. Nunca renomear nem apagar coleção.
- Só Premium e admin entram; os outros vão para a tela de planos do Finanças. O cartão do Planner está escondido no Hub (`card-planner`, `nav-planner`, `mn-planner`).
