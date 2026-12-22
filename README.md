# AuditorQuest — dados de editais

Este repositório guarda apenas os **dados de editais** do aplicativo AuditorQuest
(estudos para Auditor-Fiscal da Receita Federal e Auditor Fiscal da SEFAZ-SP):
matérias, assuntos do conteúdo programático, questões e informações dos editais.

## Arquivos

- `editais.json` — dados completos que o app baixa e aplica.
- `manifest.json` — ponteiro de versão no formato
  `{"versaoDados": N, "urlDados": "https://.../editais.json", "sha256": "<hex>"}`.
  Ao abrir, o app lê o manifest; se `versaoDados` for maior que a instalada,
  baixa o `editais.json`, confere o SHA-256 e aplica sem apagar o progresso.

## Como atualizar (novo edital)

1. Gere o novo `editais.json` com `versaoDados` incrementada.
2. Substitua `editais.json` neste repositório.
3. Atualize `manifest.json` com a nova `versaoDados` e o novo `sha256`
   (`sha256sum editais.json`).
4. Faça commit e push na branch `main`. Os apps atualizam ao abrir.
