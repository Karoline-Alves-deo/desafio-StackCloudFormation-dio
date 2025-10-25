#  Primeira Stack com AWS CloudFormation

Este projeto foi desenvolvido como parte do desafio **“Implementando sua Primeira Stack com AWS CloudFormation”**.  
O objetivo é praticar a automação de infraestrutura em nuvem utilizando Infraestrutura como Código (IaC).

---

##  Objetivo
Criar e gerenciar recursos AWS automaticamente por meio de um template YAML, aplicando boas práticas de versionamento e documentação técnica.

---

## Recursos criados
- EC2 Instance (t2.micro) com Amazon Linux 2  
- Security Group com acesso liberado em:
  - Porta 22 (SSH)
  - Porta 80 (HTTP)
- Configuração automática de um servidor Apache Web Server

---

## Estrutura do Template
Arquivo: `template.yaml`
Principais seções:
- Resources → define os recursos a serem criados (EC2 e Security Group)  
- UserData → instala e inicia o Apache automaticamente  
- Outputs → exibe IP e URL pública da instância

---

##  Como executei
1. Acessei o console da AWS  
2. Fui em CloudFormation → Create Stack → Upload Template  
3. Envie o arquivo `template.yaml`  
4. Dei o nome à stack e cliquei em Create Stack  
5. Após `CREATE_COMPLETE`, fui a seção Outputs e acessei o link da página web  

---

## Template CloudFormation (template.yaml)

Abaixo está o modelo funcional da stack que cria uma instância EC2 e um Security Group. 

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "Primeira Stack com AWS CloudFormation - EC2 e Security Group"

Resources:
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: "Permitir acesso SSH e HTTP"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      SecurityGroups:
        - !Ref MySecurityGroup
      KeyName: mykeydio-ssh
      ImageId: ami-0c02fb55956c7d316  # Amazon Linux 2 (região us-east-1)
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash
          yum update -y
          yum install -y httpd
          systemctl enable httpd
          systemctl start httpd
          echo "<h1>Minha Primeira Stack com CloudFormation!</h1>" > /var/www/html/index.html

Outputs:
  InstancePublicIP:
    Description: "Endereço público da instância"
    Value: !GetAtt MyEC2Instance.PublicIp

  WebPageURL:
    Description: "URL do site hospedado"
    Value: !Sub "http://${MyEC2Instance.PublicDnsName}"
```

---

## Conceitos aplicados
- Infraestrutura como Código (IaC)  
- Reutilização e versionamento de templates  
- Automação de provisionamento com CloudFormation  

---

## Autora  

**Karoline Alves**  
Entusiasta em tecnologia, robótica e computação em nuvem.
