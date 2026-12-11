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

 ## Testes de Validação e Roteamento

Foram realizados 5 testes via Postman utilizando a Production URL do n8n para validar a classificação do Gemini, o tratamento em JavaScript e o roteamento para as listas do Trello.

| # | Entrada (Assunto / Mensagem) | Esperado | Obtido | Status |
| --- | --- | --- | --- | --- |
| 1 | Assunto: `PDV parado`Mensagem: `"Sistema fora do ar, ninguém consegue vender"` | Lista: `Urgente` | Lista `Urgente` | OK |
| 2 | Assunto: `Alteração de dados` Mensagem: `"Como altero meu e-mail de cadastro?"` | Lista `Normal` | Lista `Normal` | OK |
| 3 | Assunto: `Problema no acesso ao painel administrativo` Mensagem: `""` *(vazia)* | Não quebrar o fluxo | Fluxo não quebrou; foi para `Urgente` pelo contexto do assunto | OK |
| 4 | Assunto: `Recorrência de situação` Mensagem: `"Aquilo de ontem não está funcionando de novo"` | Classificar sem erro (urgência `Baixa` ou `Média`) | Classificou sem erro, mas atribuiu urgência `Alta` e enviou para `Urgente` | Parcial: não quebrou, mas a urgência divergiu do esperado |
| 5 | Assunto: `Cobrança e pagamento` Mensagem: `"Preciso da segunda via do boleto até sexta"` | Lista `Normal`, categoria `Financeiro` | Lista `Normal`, categoria `Financeiro` | OK |

### Observações
 - Campo vazio (Teste 3): O fluxo tratou a mensagem vazia sem erros e utilizou o título do assunto para definir a prioridade, talvez o certo fosse ir para revisão manual.
 - Chamado ambíguo (Teste 4): Mesmo removendo a palavra "instabilidade" do assunto, o modelo interpretou "não está funcionando de novo" como falha crítica por precaução, enviando o cartão para `Urgente`.
