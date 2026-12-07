# n8n — Fundamentos e Exemplos Práticos

## Arquitetura do Workflow

Todo fluxo segue três etapas principais:

1. **Trigger:** início do workflow (ex.: Webhook, clique manual).
2. **Nós de execução:** sequência de ações e transformações de dados (ex.: HTTP Request, Aggregate, Merge).
3. **Saída:** resposta ou encerramento da execução (ex.: Respond to Webhook).

> Dica do painel: use **Pin** nos dados de um nó durante os testes para não repetir chamadas externas a cada execução, e **Sticky Notes** (Markdown) para documentar as etapas no canvas.

## Exemplos Práticos

- **Hello World com Webhook:** expõe uma rota `GET` (`/hello`) com **Respond to Webhook** retornando uma resposta fixa (útil para mock rápido de API).
- **BFF de Personagens (Avatar):** recebe requisição via Webhook, consulta uma API externa via **HTTP Request**, filtra/agrupa os campos necessários (ex.: `id` e `name`) com **Aggregate** e devolve o JSON enxuto para a aplicação.

### imagens

![Workflow no n8n](img/workflow_avatar.png)

![Saída do workflow](img/workflow_avatar_saida.png)

## Próximos Estudos (A fazer)

- [ ] Estudar **HTTP Requests** e consumo de **APIs REST** (métodos, autenticação, query/body/headers).
- [ ] Aprofundar o conceito de **BFF (Backend for Frontend)** para adaptar respostas de APIs ao que o front-end precisa.
- [ ] Explorar variáveis de ambiente do n8n (logs, retenção de dados, Redis para filas/jobs).