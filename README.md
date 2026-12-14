<h1 align="center">Eduardo Souza</h1>

<p align="center">
  <strong>Desenvolvedor Júnior · Python · AWS · PowerShell · Linux</strong><br>
  Rumo a Cloud Engineer (AWS) · Campo Grande, MS
</p>

<p align="center">
  <a href="https://souzasdev.com">souzasdev.com</a> ·
  <a href="https://www.linkedin.com/in/eduardosouza-dev/">LinkedIn</a> ·
  <a href="mailto:eduardosouza@souzasdev.com">eduardosouza@souzasdev.com</a>
</p>

---

## Sobre mim

Sou **José Eduardo de Souza**, Desenvolvedor Júnior no **Grupo Mais Farmácias**, onde apoio o desenvolvimento e a manutenção de sistemas internos.

Cheguei à TI depois de cerca de 10 anos em farmácia hospitalar, varejo e atendimento. Dessa experiência trago método: seguir procedimentos com precisão, diagnosticar problemas, registrar evidências e documentar soluções.

- **Objetivo:** atuar como Cloud Engineer, com foco em AWS.
- **Formação em andamento:** AWS na Escola da Nuvem e Bootcamp AWS – Cibersegurança (DIO).
- **Como trabalho:** projetos individuais sob a assinatura **Souzas Dev**, com IA como apoio no planejamento, no código e na documentação.

---

## Projetos em destaque

| Projeto | O que é | Stack | Status |
|---|---|---|---|
| [**Souzas Finance Bot**](https://github.com/Souzas-Dev/souzas-finance-bot-showcase) | Bot de finanças pessoais no Telegram com arquitetura serverless na AWS | Python · Lambda · DynamoDB · IAM · SSM · CloudWatch | Em desenvolvimento (piloto por convite) |
| [**Souzas Desk**](https://github.com/Souzas-Dev/souzas-desk) | Toolkit de diagnóstico de Windows e rede para suporte técnico | PowerShell 5.1 · Pester · PSScriptAnalyzer | Em desenvolvimento |
| [**AWS Lab**](https://github.com/Souzas-Dev/AWS-Lab) | Laboratórios práticos de AWS com documentação e evidências | EC2 · VPC · EBS · Amazon Linux · Bash | Lab 01 concluído · Lab 02 em verificação |
| [**Ubuntu Workstation Setup**](https://github.com/Souzas-Dev/ubuntu-workstation-setup) | Automação da preparação de estações Ubuntu | Bash · Python · PySide6 | Em pausa (v1.2.0) |

### Souzas Finance Bot — serverless na AWS
- **Arquitetura:** Telegram → webhook → AWS Lambda → Amazon DynamoDB, com dados isolados por usuário.
- **Segurança:** 4 validações antes de acessar dados, segredos no SSM Parameter Store e IAM com privilégio mínimo.
- **Operação:** 320 testes automatizados (99% de cobertura) na CI do GitHub Actions, alarmes no CloudWatch, deploy com versões imutáveis e rollback.
- O código-fonte é privado; a [vitrine técnica](https://github.com/Souzas-Dev/souzas-finance-bot-showcase) documenta arquitetura e decisões de segurança.

### Souzas Desk — diagnóstico de Windows e rede
- Coleta dados do sistema, interfaces, gateway e DNS e testa conectividade.
- Gera relatórios em JSON e auditoria em CSV.
- Qualidade garantida por Pester, PSScriptAnalyzer e CI no GitHub Actions.

### AWS Lab — laboratórios de cloud
- **EC2:** provisionamento, instâncias Linux, EBS, monitoramento e ciclo de vida.
- **VPC + servidor web:** sub-redes, tabelas de rotas, Security Groups e Apache.
- Foco em evidências, segurança básica e controle de custos.

---

## Tecnologias

| Área | Experiência prática documentada |
|---|---|
| **Cloud (AWS)** | EC2, VPC, EBS, Security Groups, User Data, Lambda, DynamoDB, IAM, SSM Parameter Store, CloudWatch |
| **Windows & suporte** | PowerShell 5.1, diagnóstico de rede, Pester, PSScriptAnalyzer |
| **Linux & automação** | Ubuntu, Amazon Linux, Bash, APT, logs e troubleshooting |
| **Programação** | Python |
| **Engenharia** | Git, GitHub Flow (Issues, branches, PRs), Conventional Commits, GitHub Actions, documentação técnica |

**Em aprofundamento:** redes, segurança, APIs e desenvolvimento web (JavaScript/TypeScript, React, Next.js, Node.js, SQL/PostgreSQL).

---

## Como trabalho

1. **Build** — construo laboratórios, scripts e projetos de escopo controlado.
2. **Learn** — estudo os fundamentos, testo hipóteses e documento erros e soluções.
3. **Evolve** — reviso, melhoro práticas e registro limitações com transparência.

Cada projeto informa seu status real (em desenvolvimento, concluído ou em pausa) e o que ainda falta validar.

---

<p align="center"><strong>Souzas Dev</strong> · Build • Learn • Evolve</p>
