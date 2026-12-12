<div align="center">

<img src="./assets/banner-souzas-dev-linkedin.png" alt="Souzas Dev. Da ideia ao código. Do código à nuvem." width="100%" />

<br />

### Desenvolvedor Júnior · Python · AWS em formação · PowerShell · Linux

**Diagnóstico de Windows e redes · Automação com PowerShell e Bash · AWS em formação**

[Sobre mim](#-sobre-mim) &nbsp;·&nbsp; [Projetos](#-projetos-em-destaque) &nbsp;·&nbsp; [Tecnologias](#-tecnologias-e-ferramentas) &nbsp;·&nbsp; [Minha jornada](#-minha-jornada) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/eduardosouza-dev/)

</div>

---

## 👋 Sobre mim

Sou **José Eduardo de Souza**, Desenvolvedor Júnior no **Grupo Mais Farmácias**, em Campo Grande (MS), onde apoio o desenvolvimento e a manutenção de sistemas internos. Cheguei à TI depois de cerca de 10 anos em farmácia hospitalar, varejo e atendimento. Meu objetivo de longo prazo é atuar como **Cloud Engineer**, com foco em AWS.

Dessa bagagem trago o hábito de seguir procedimentos com precisão, diagnosticar problemas, registrar evidências e documentar soluções, o que aplico no trabalho e nos meus projetos.

**Foco atual:** consolidar fundamentos de desenvolvimento, AWS, Linux e automação, no trabalho e nos projetos pessoais.

Estudo AWS na **Escola da Nuvem** e participo do **Bootcamp AWS – Cibersegurança da DIO**. Desenvolvo meus projetos individualmente sob a marca **Souzas Dev**, com apoio de IA no planejamento, no código e na documentação.

## 🚀 Projetos em destaque

Reúno aqui ferramentas de suporte, laboratórios de infraestrutura e projetos com arquitetura serverless na AWS.

### 🖥️ [Souzas Desk — Diagnóstico de Windows e Rede](https://github.com/Souzas-Dev/souzas-desk)

Ferramenta em PowerShell 5.1 para rotinas de suporte técnico.

- **Diagnóstico:** coleta informações do sistema, interfaces de rede, gateway e DNS e testa a conectividade.
- **Saídas:** relatórios em JSON e auditoria em CSV.
- **Qualidade:** testes com Pester, análise com PSScriptAnalyzer e CI no GitHub Actions.
- **Status:** em desenvolvimento.

**Stack:** Windows · PowerShell 5.1 · Pester · PSScriptAnalyzer · GitHub Actions

📁 [Explorar o repositório](https://github.com/Souzas-Dev/souzas-desk)

### ☁️ [AWS Lab — Laboratórios de Cloud](https://github.com/Souzas-Dev/AWS-Lab)

Prática com serviços AWS, documentação técnica, scripts e evidências de laboratório.

- **EC2:** provisionamento, instâncias Linux, armazenamento EBS, monitoramento e ciclo de vida.
- **VPC + servidor web:** sub-redes, tabelas de rotas, Security Groups, EC2 e Apache.
- **Abordagem:** organização de evidências, noções de segurança, monitoramento e controle de custos.
- **Status:** Lab 01 (EC2) concluído; Lab 02 (VPC + servidor web) com documentação concluída e verificações pendentes registradas.

**Stack:** AWS · Amazon EC2 · VPC · EBS · Amazon Linux · Bash

📁 [Explorar o repositório](https://github.com/Souzas-Dev/AWS-Lab) · [Laboratório EC2](https://github.com/Souzas-Dev/AWS-Lab/tree/main/EC2) · [Laboratório VPC](https://github.com/Souzas-Dev/AWS-Lab/tree/main/VPC)

### 💰 [Souzas Finance Bot — Serverless na AWS](https://github.com/Souzas-Dev/souzas-finance-bot-showcase)

Bot de finanças pessoais no Telegram, em Python, com arquitetura serverless na AWS.

- **Fluxo:** o Telegram entrega a mensagem por webhook a uma função AWS Lambda; os dados ficam no Amazon DynamoDB, isolados por usuário.
- **Segurança:** 4 validações antes de acessar os dados, segredos no SSM Parameter Store e IAM com privilégio mínimo.
- **Operação:** 320 testes automatizados, com 99% de cobertura, na CI do GitHub Actions; alarmes no CloudWatch e deploy com versões imutáveis e rollback.
- **Status:** em desenvolvimento, piloto por convite. O código-fonte fica em repositório privado; a vitrine pública mostra a arquitetura e as decisões de segurança.

**Stack:** Python · AWS Lambda · DynamoDB · IAM · SSM Parameter Store · CloudWatch · GitHub Actions

📁 [Ver a vitrine técnica](https://github.com/Souzas-Dev/souzas-finance-bot-showcase)

### 🐧 [Ubuntu Workstation Setup — Linux & Automação](https://github.com/Souzas-Dev/ubuntu-workstation-setup)

Projeto de estudo para automatizar a preparação de um ambiente Ubuntu com ferramentas úteis para desenvolvimento e suporte.

- **Bash:** atualização de pacotes, verificações do sistema e instalação de utilitários.
- **Segurança e qualidade:** modo de simulação (`--dry-run`), registros de execução, tratamento básico de erros e testes Bash e da interface executados na CI do GitHub Actions.
- **Python:** protótipo experimental de interface com PySide6 (Qt).
- **Status:** em pausa. Versão `v1.2.0` documentada; testes de integração em Ubuntu e validação da interface ficaram como pontos de evolução.

**Stack:** Linux · Ubuntu · Bash · Git · Python · PySide6 · GitHub Actions

📁 [Explorar o repositório](https://github.com/Souzas-Dev/ubuntu-workstation-setup) · [Código do script](https://github.com/Souzas-Dev/ubuntu-workstation-setup/blob/main/scripts/setup-ubuntu.sh)

---

## 🛠️ Tecnologias e ferramentas

| Experiência prática documentada | Tecnologias e temas |
| :--- | :--- |
| ☁️ **Cloud** | AWS, EC2, VPC, EBS, Security Groups, User Data, CloudWatch, Lambda, DynamoDB, IAM e SSM Parameter Store |
| 🪟 **Windows & suporte** | Windows, PowerShell 5.1, diagnóstico de rede, Pester e PSScriptAnalyzer |
| 🐧 **Linux & automação** | Ubuntu, Amazon Linux, Bash, APT, scripts, logs e troubleshooting |
| 🐍 **Programação** | Python (bot serverless e protótipo de interface com PySide6) |
| 🌿 **Versionamento** | Git, GitHub, branches, Pull Requests, GitHub Actions (CI) e documentação Markdown |
| ✅ **Boas práticas** | Simulação de comandos, testes Bash, documentação e registro de limitações |

**Em estudo e aprofundamento:** lógica de programação, HTML, CSS, JavaScript, desenvolvimento web, APIs, redes, segurança e fundamentos de engenharia de software.

**Outras tecnologias com as quais já tive contato:** TypeScript, React, Next.js, Node.js, SQL, PostgreSQL, Prisma, Supabase, Vercel, GitHub Pages e ferramentas de testes. O nível de experiência varia conforme a tecnologia e nem todas têm demonstrações públicas neste perfil.

## 🧭 Minha jornada

<table>
  <tr>
    <th align="center">BUILD</th>
    <th align="center">LEARN</th>
    <th align="center">EVOLVE</th>
  </tr>
  <tr>
    <td>Construir laboratórios, scripts e projetos pessoais.</td>
    <td>Compreender fundamentos, testar hipóteses e documentar erros e soluções.</td>
    <td>Revisar projetos, melhorar práticas e ampliar minha experiência em Cloud &amp; Dev.</td>
  </tr>
</table>

**Agora:** fortalecer fundamentos de infraestrutura, Linux, AWS, programação e automação, aplicando o que estudo em projetos reproduzíveis.

## 📚 Como uso este GitHub

- **Estudo** os conceitos antes de aplicar.
- **Pratico** em laboratórios e projetos de escopo controlado.
- **Documento** decisões, comandos, resultados, dificuldades e limitações.
- **Evoluo** os projetos de forma incremental, buscando entender o que cada alteração faz.

Se você chegou até aqui, fique à vontade para explorar meus repositórios e acompanhar minha evolução.

---

<div align="center">

**Souzas Dev | Build • Learn • Evolve**

[Ver repositórios](https://github.com/Souzas-Dev?tab=repositories)

</div>
