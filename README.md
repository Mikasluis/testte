# Crédito na conta
O projeto MSV-Crédito-da-Conta foi desenvolvido como uma aplicação sem servidor. Utilizei o conceito de microsserviços e o Designer Driver Event neste projeto:

* Base de código: Java 8, SpringBoot (ProxyHandler) para Serverless
* Autorizador: AWS Cognito
* ApiGateway: AWS ApiGateway
* OPS: CloudFormation, Maven
* MongoDB: Atlas Cloud

# Implante o aplicativo na nuvem da AWS

Se você deseja publicar na nuvem da AWS, siga estes passos:

Verifique se você está no caminho do projeto msv-account-credit/AccountFunction

* bash CloudFormation - isso cria toda a infraestrutura, incluindo ApiGateway, Lambda, Cognito, Roles e outros recursos
* bash MakeFile - This will build project and publish Lambda in cloud.

##Se você não tiver tempo para implantar

Em seguida, acesse este URL:

Web para token [ http://account-credit.s3-website-sa-east-1.amazonaws.com/]( http://account-credit.s3-website-sa-east-1.amazonaws.com/) Você precisará criar uma conta e
Número de telefone correto para receber autenticação multifator (MFA) com validação de código. Como faço isso rapidamente? Preste atenção ao inserir o número de telefone.

APIGateway:[https://2ws69md7c3.execute-api.us-east-1.amazonaws.com/latest](https://2ws69md7c3.execute-api.us-east-1.amazonaws.com/latest)


