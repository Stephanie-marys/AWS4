# 🚀 Tarefas Automatizadas com AWS Lambda e Amazon S3

## 📄 Descrição

Este projeto demonstra como automatizar tarefas usando **AWS Lambda** em conjunto com **Amazon S3**. A Lambda Function é acionada automaticamente por eventos no S3 (como upload de arquivos), permitindo processar dados, gerar logs, notificar usuários, entre outras ações.

## 🎯 Objetivo

- Automatizar processos baseados em eventos do S3.
- Reduzir intervenção manual em operações repetitivas.
- Criar fluxos escaláveis e serverless para processamento de dados.

## 🛠️ Como funciona

1. **Evento no S3**: Quando um arquivo é enviado (upload) para um bucket S3 configurado, isso dispara um evento.
2. **Execução da Lambda**: O evento invoca a função Lambda configurada para processar o arquivo, validar dados, transformar ou armazenar informações.
3. **Resultado**: A Lambda pode salvar resultados em outro bucket, enviar notificações, atualizar bancos de dados, etc.

## ⚙️ Passos para implementar

### Passo 1: Criar o Bucket S3

- Crie um bucket no S3 que será usado para armazenar os arquivos que acionam a Lambda.

### Passo 2: Criar a Função Lambda

- Crie uma função Lambda com a linguagem de sua preferência (ex: Python, Node.js).
- Adicione permissões para acessar o bucket S3.
- Implemente a lógica de processamento desejada no código da função.

### Passo 3: Configurar o Trigger (Evento)

- Configure o bucket S3 para disparar a função Lambda ao receber novos objetos (upload).

### Passo 4: Testar o fluxo

- Faça upload de um arquivo no bucket.
- Verifique os logs da Lambda e os resultados da execução.

## 📂 Estrutura do projeto

```plaintext
/
├── lambda_function.py       # Código da função Lambda (exemplo em Python)
├── template.yaml            # Template CloudFormation para deploy da infra (opcional)
└── README.md                # Documentação do projeto
