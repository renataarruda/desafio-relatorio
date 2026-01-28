# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 28/01/2026  
**Empresa:** Abstergo Industries (Rede de Farmácias)  
**Responsável:** Renata Arruda  

---

## Introdução

Este relatório apresenta o processo de análise e seleção de serviços da Amazon Web Services (AWS) para a empresa **Abstergo Industries**, uma rede de farmácias que nunca utilizou computação em nuvem.

O objetivo principal do projeto é **reduzir custos operacionais de forma imediata**, ao mesmo tempo em que se cria uma base tecnológica escalável, segura e de fácil manutenção, permitindo uma futura evolução digital da empresa.

Foram selecionados **três serviços AWS** considerados ideais para uma primeira adoção da nuvem, priorizando simplicidade, baixo custo inicial e ganhos rápidos.

---

## Descrição do Projeto

O projeto de implementação foi dividido em três etapas, cada uma focada em um serviço AWS estratégico para a redução de custos e modernização da infraestrutura.

### Etapa 1: Amazon EC2

- **Foco da ferramenta:** Infraestrutura computacional sob demanda  
- **Caso de uso:**  

O Amazon EC2 foi escolhido para substituir servidores físicos locais utilizados para sistemas internos da rede de farmácias, como controle de estoque, sistemas administrativos e geração de relatórios.

Com o EC2, a empresa passa a pagar apenas pelos recursos utilizados, eliminando custos com aquisição de hardware, manutenção física, energia elétrica e refrigeração. Além disso, a possibilidade de redimensionar instâncias conforme a demanda evita desperdício de recursos e contribui diretamente para a redução de custos.

---

### Etapa 2: Amazon S3

- **Foco da ferramenta:** Armazenamento de objetos com alta durabilidade e baixo custo  
- **Caso de uso:**  

O Amazon S3 será utilizado para armazenar documentos fiscais, notas eletrônicas, relatórios gerenciais, backups de sistemas e arquivos históricos da empresa.

Este serviço foi escolhido por oferecer **alta durabilidade dos dados**, baixo custo de armazenamento e facilidade de integração com outros serviços AWS. A utilização de diferentes classes de armazenamento, como **S3 Standard** e **S3 Glacier**, permite otimizar ainda mais os custos conforme a frequência de acesso aos arquivos diminui.

---

### Etapa 3: Amazon RDS

- **Foco da ferramenta:** Banco de dados relacional gerenciado  
- **Caso de uso:**  

O Amazon RDS foi selecionado para hospedar os bancos de dados utilizados pelos sistemas da rede de farmácias. Ao utilizar um serviço gerenciado, a empresa reduz custos relacionados à administração de banco de dados, como backups manuais, atualizações e manutenção de servidores.

Além da redução de custos operacionais, o RDS oferece alta disponibilidade, segurança e escalabilidade, garantindo a continuidade dos sistemas críticos do negócio sem a necessidade de grandes investimentos iniciais em infraestrutura.

---

## Conclusão

A implementação dos serviços **Amazon EC2, Amazon S3 e Amazon RDS** na empresa *Abstergo Industries* tem como resultado esperado a **redução significativa de custos operacionais**, maior confiabilidade dos sistemas e facilidade de expansão futura.

A adoção da AWS permite que a empresa concentre seus esforços em suas atividades principais, reduzindo a complexidade da gestão de infraestrutura e aumentando a eficiência operacional. Recomenda-se a continuidade do uso da nuvem e a avaliação futura de novos serviços AWS que possam aprimorar ainda mais os processos da rede de farmácias.

---

## Anexos

- **Documentação Introdutória da AWS**  
  https://aws.amazon.com/pt/getting-started/

- **Visão Geral do Amazon EC2**  
  https://docs.aws.amazon.com/pt_br/ec2/index.html

- **Visão Geral do Amazon S3**  
  https://docs.aws.amazon.com/pt_br/s3/index.html

- **Visão Geral do Amazon RDS**  
  https://docs.aws.amazon.com/pt_br/rds/index.html

- **Calculadora de Custos da AWS**  
  https://calculator.aws/

- **Boas Práticas de Segurança na AWS (Well-Architected Framework – Security Pillar)**  
  https://docs.aws.amazon.com/pt_br/wellarchitected/latest/security-pillar/welcome.html

- **Modelo de Responsabilidade Compartilhada da AWS**  
  https://aws.amazon.com/pt/compliance/shared-responsibility-model/


---

**Assinatura do Responsável pelo Projeto:**  
Renata Arruda

