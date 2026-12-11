# Backlog

Sistema automatizado: triagem de chamados com n8n, IA e Trello.
Cada item é marcado aqui quando termina. Um PR por marco; os commits citam o item (ex.: `C1: n8n no Docker com volume`).

## Marco C: triagem automática de chamados

- [x] **C1** Repositório e n8n rodando no Docker com volume persistente
- [x] **C2** Quadro no Trello (`Triagem manual`, `Urgente`, `Normal`, `Dúvida`) e credenciais da API
- [x] **C3** Webhook no n8n que recebe o chamado e cria cartão no Trello
- [ ] **C4** Classificação do chamado com LLM (categoria, urgência e resumo) obs:classificação com Gemini + roteamento por urgência (IF) funcionando; falta parsear/validar o JSON e testar 5 chamados
- [ ] **C5** Rota de aprovação humana para chamados urgentes
- [ ] **C6** Ramo de erro e rota de falha segura para `Triagem manual`
- [ ] **C7** Documentação no README, guia de uso e exportação dos workflows (sem credenciais)
