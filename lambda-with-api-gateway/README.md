# Lambda Java com API Gateway no LocalStack

Montei este lab para testar dois caminhos de execução da mesma função Java. Primeiro, a invocação direta pela AWS CLI. Depois, o fluxo HTTP com uma API do API Gateway provisionada via Terraform. Os dois guias usam o [LocalStack](https://localstack.cloud/) como ambiente de laboratório.

## Como executar

| Caminho | O que você vai fazer |
| --- | --- |
| [AWS CLI](Running_With_LocalStack_Manual.md) | Compile o JAR, registre a função e valide a invocação direta da Lambda. |
| [Terraform](Running_With_LocalStack_Terraform.md) | Provisione os recursos descritos em [terraform_stack](terraform_stack/) e teste a rota HTTP. |

Após o deploy via Terraform, execute a partir desta pasta para usar o endereço gerado no seu ambiente:

```sh
API_URL="$(terraform -chdir=terraform_stack output -raw base_url_localstack)"
curl -fsS "$API_URL"
```

Uma chamada bem-sucedida retorna um JSON com a mensagem `hello world` e o campo `location`. A função consulta um serviço externo para preencher esse campo, então o ambiente que executa a Lambda precisa ter saída para a internet.

## Arquivos do lab

- [HelloWorldFunction](HelloWorldFunction/) contém a função Java e seus testes.
- [events](events/) contém um evento de exemplo.
- [terraform_stack](terraform_stack/) contém os arquivos Terraform da stack.

## Topologia

![Topologia do laboratório com Lambda e API Gateway](diagram-basic-cases-lambda.png)
