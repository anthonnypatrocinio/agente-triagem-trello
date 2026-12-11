# Triagem Automática de Chamados

Fluxo de automação no n8n com IA para classificar chamados recebidos via webhook e criar cartões organizados no Trello.

## Como rodar:
1. Copie o arquivo de exemplo e preencha suas variáveis de ambiente:
   ```bash
   cp .env.example .env
   ```
2. Suba o container em segundo plano:
   ```bash
   docker compose up -d
   ```
3. Acesse o editor do n8n no navegador:
   `http://localhost:5678`

## O que aprendi:
 - O volume do n8n no `docker-compose.yml` funciona tal qual o volume de um banco de dados, ao executar `docker compose down -v` todo workflow e informação armazenada no volume n8n_data é deletada junto ao container.