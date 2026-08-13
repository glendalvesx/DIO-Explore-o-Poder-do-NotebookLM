# ☁️ Guia de Estudos AWS com NotebookLM

Bem-vindo ao repositório do projeto **Guia de Estudos com NotebookLM!** Este projeto foi desenvolvido como parte de um desafio prático da DIO, com o objetivo de demonstrar a aplicação da Inteligência Artificial como uma ferramenta de aprendizagem ativa.

## 🛠️ Ferramenta Utilizadas

- **[NotebookLM](https://notebook.google.com/)**

## 🎯 Contexto e Objetivos

O objetivo deste Caderno Temático no NotebookLM é centralizar e organizar o conhecimento necessário para a preparação rumo à **Certificação AWS Cloud Practitioner**.

### Objetivos Principais:
- **Centralizar a documentação oficial** e materiais de referência sobre arquitetura e serviços em nuvem AWS.
- **Utilizar Inteligência Artificial (NotebookLM)** para sintetizar conceitos complexos de nuvem em resumos e glossários acionáveis.
- **Acelerar a revisão de conteúdos** por meio de engenharia de prompts focada em resolução de cenários e fixação de conceitos chave.

🔗 **Acesse o Caderno Temático no NotebookLM:**  
👉 [Clique aqui para acessar o NotebookLM do Desafio](https://notebook.google.com/notebook/5696aadd-7663-4857-a9e2-a183b8dd30e6)

## 📚 Curadoria de Fontes

Para alimentar a base de conhecimento do NotebookLM, foram selecionadas fontes confiáveis e abertas focadas em ecossistema AWS:

1. https://docs.aws.amazon.com/pt_br/aws-certification/latest/cloud-practitioner-02/clf-02-in-scope-services.html - Resume os principais serviços da AWS cobrados na prova
2. https://aws.amazon.com/pt/premiumsupport/plans/ - Compare os Planos do AWS Support
3. https://docs.aws.amazon.com/pt_br/aws-certification/latest/cloud-practitioner-02/clf-02-in-scope-services.html - Lista serviços que estão dentro do escopo da prova.

## 🧪 Engenharia de Prompts e "Cicatrizes"

Abaixo estão registradas as estratégias de instrução utilizadas para extrair as melhores respostas do NotebookLM durante os estudos:

### 💡 Prompts Testados e Variações

* **Prompt 1 (Resumo Principal):**
  > *"Com base nas fontes, faça um resumo simples dos principais conceitos sobre a AWS que preciso saber para o exame."*
  * **Resultado:** A IA entregou uma visão geral clara e bem dividida em tópicos fundamentais.

* **Prompt 2 (Definição de Termos):**
  > *"Explique de forma simples o que é IAM, VPC e S3 em uma frase para cada."*
  * **Resultado:** Resposta direta e sem enrolação, perfeita para revisão rápida.

### ⚠️ Dificuldade Encontrada ("Cicatriz") e Solução
- **Problema:** Ao perguntar de forma genérica sobre "Boas práticas", a resposta veio longa e confusa.
- **Solução:** Simplifiquei a pergunta: *"Listes 3 regras básicas de segurança na AWS em tópicos curtos."*

## 📘 Miniguia de Estudo

### 📌 Resumos Estruturados do Assunto

#### 1. Pilares AWS Well-Architected Framework
- **Excelência Operacional:** Executar e monitorar sistemas para agregar valor ao negócio.
- **Segurança:** Proteger informações, sistemas e ativos com avaliação e mitigação de riscos.
- **Confiabilidade:** Garantir que o sistema execute a função pretendida da forma esperada.
- **Eficiência de Desempenho:** Usar recursos de TI e computação de forma eficiente.
- **Otimização de Custos:** Evitar gastos desnecessários e otimizar investimentos.
- **Sustentabilidade:** Minimizar os impactos ambientais da execução de cargas de trabalho na nuvem.

#### 2. Principais Serviços por Categoria
- **Computação:** EC2, AWS Lambda, Elastic Beanstalk.
- **Armazenamento:** S3, EBS, EFS, S3 Glacier.
- **Bancos de Dados:** Amazon RDS, DynamoDB, Amazon Aurora.
- **Redes & Segurança:** VPC, IAM, Security Groups, Route 53, CloudFront.

---

### 📖 Glossário de Conceitos Aprendidos

| Termo | Definição |
| :--- | :--- |
| **IAM (Identity and Access Management)** | Serviço para gerenciar acessos e permissões de usuários e recursos AWS com segurança. |
| **VPC (Virtual Private Cloud)** | Redes virtuais isoladas logicamente dentro da nuvem AWS para implantação de recursos. |
| **Auto Scaling** | Capacidade de aumentar ou diminuir automaticamente a quantidade de instâncias conforme a demanda. |
| **S3 (Simple Storage Service)** | Armazenamento de objetos escalável de alta durabilidade e disponibilidade. |

---

### 🔄 Prompts Reutilizáveis para Revisões Futuras

1. **Revisão de Conceito Chave:**
   > *"Resuma em tópicos curtos os pontos vitais que preciso memorizar sobre o serviço [Inserir Nome do Serviço] para a prova de certificação."*
2. **Simulado Rápido:**
   > *"Crie um quiz com 5 perguntas no formato da prova da AWS sobre [Tópico, ex: VPC e Subnets] e forneça o gabarito comentado apenas ao final."*
3. **Estudo de Caso Prático:**
   > *"Dado o cenário onde uma empresa precisa migrar um banco de dados relacional com alta disponibilidade entre regiões, quais serviços AWS apresentados nas fontes devem ser combinados e por quê?"*
---
