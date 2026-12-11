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

 A disponibilidade do nível gratuito do Gemini depende da conta e também do modelo. Na conta institucional não funcionou, e na pessoal, com o modelo Flash-Lite que o próprio Google recomendou, funcionou.
 Por isso o fluxo precisa ser independente do provedor: trocar o modelo foi só mudar o sub-nó.
 Modelo utilizado `Gemini 3.5 Flash Lite`.

 O roteamento lê a urgência por busca de texto na resposta da IA, o que é frágil. Uma resposta como "baixa, mas importante" poderia ser classificada errado.
 O próximo passo é parsear o JSON para um campo urgencia de verdade, o que também alimenta o ramo de erro do C6.
 Hoje a lista Dúvida ainda não é usada, e só existem duas rotas (Urgente e Normal).