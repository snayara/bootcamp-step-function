# AWS Step Functions

## 📌 O que é
O **AWS Step Functions** é um serviço **serverless de orquestração de workflows**.  
Ele permite coordenar serviços da AWS e APIs externas em **fluxos de trabalho definidos por estado** usando o **Amazon States Language (ASL)**.

---

## 🚀 Principais Características
- **Orquestração visual**: desenhe e monitore fluxos em um console gráfico.
- **Amazon States Language (ASL)**: descrição de workflows em JSON ou YAML.
- **Integração nativa**: conecta-se com serviços como Lambda, Glue, DynamoDB, S3, ECS, SageMaker, SQS, entre outros.
- **Confiabilidade**: possui controle de erros, retries, timeout e rollback automático.
- **Baixo código**: você foca na lógica do fluxo em vez de escrever infraestrutura complexa.

---

## 🔧 Conceitos-Chave
- **State Machine**: o workflow completo.
- **State**: cada etapa (Task, Choice, Map, Wait, Parallel, etc.).
- **Execution**: uma instância em execução da máquina de estados.
- **Input/Output Processing**: manipulação de dados entre etapas.

---

## 🧩 Linguagens de Transformação de Dados
### JSONPath
- Usado para **navegar** em documentos JSON.
- Sintaxe simples para selecionar valores.
- Exemplo: `$.cliente.nome`

### JSONata
- Linguagem mais poderosa para **transformar** JSON.
- Suporta expressões, cálculos, condições e mapeamentos.
- Exemplo: `Order.Product.(Price * Quantity)`

---

---

## 📂 Exemplo de Workflow (ASL - JSON)
```json
{
  "Comment": "Exemplo simples de pipeline de dados",
  "StartAt": "ValidarArquivo",
  "States": {
    "ValidarArquivo": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:ValidaArquivo",
      "Next": "TransformarDados"
    },
    "TransformarDados": {
      "Type": "Task",
      "Resource": "arn:aws:glue:us-east-1:123456789012:job/Transformacao",
      "Next": "SalvarNoDataLake"
    },
    "SalvarNoDataLake": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:SalvarNoS3",
      "End": true
    }
  }
}
