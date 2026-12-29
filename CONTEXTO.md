# CONTEXTO — ORST Planner e Rotina (`orst-planner`)

> Atualize este arquivo a cada mudança estrutural. Repositório público: nada de dados do trabalho nem segredos.

- **Endereço:** `orst-hub.web.app/planner.html`, publicado pelo `orst-hub`.
- **Dados:** Firestore do projeto `orst-hub`, em `users/{uid}/`: `eventos`, `habitos`, `treinos`, `sono`, `refeicoes`, `metas-vida` e o campo `gmeta` do perfil.
- **Regras do banco:** `firestore.rules` no `orst-hub`.

## Decisões

| Data | Decisão |
|---|---|
| 28/12/2026 | Separado do `index.html` do `orst-hub` (v84). O histórico anterior está lá. Banco, login e dados continuam os mesmos |
| 28/12/2026 | Consertos: trocar a semana, criar/editar/excluir meta de vida e os dados da Missão da semana |
| 29/12/2026 | Conserto: ícones de nível, troféus e prêmios apareciam com letras trocadas |
