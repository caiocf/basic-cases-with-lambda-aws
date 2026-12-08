# Laboratórios com AWS Lambda

Reuni aqui meus exemplos práticos de AWS Lambda. O primeiro lab mostra como empacotar uma função Java, invocá-la diretamente e testá-la por meio de uma API no LocalStack.

## Lambda com API Gateway

| Guia | O que você vai testar |
| --- | --- |
| [Visão geral do lab](lambda-with-api-gateway/README.md) | Veja a topologia e onde ficam a função, os eventos de exemplo e os arquivos Terraform. |
| [Execução manual com AWS CLI](lambda-with-api-gateway/Running_With_LocalStack_Manual.md) | Compile a função Java, registre-a no LocalStack e faça uma invocação direta. |
| [Execução com Terraform](lambda-with-api-gateway/Running_With_LocalStack_Terraform.md) | Provisione a função e o API Gateway no LocalStack e faça uma chamada HTTP à API. |
