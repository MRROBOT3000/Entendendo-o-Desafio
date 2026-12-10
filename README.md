Para transformar o DIO Agent em um mentor de cibersegurança focado na análise de vulnerabilidades, precisei baixar o repositório e criar três componentes essenciais na estrutura de pastas do projeto.
Abaixo está o passo a passo prático para estruturar o agente:
 Prepare o ambiente e o repositório
Baixe o projeto: No terminal (como o do VS Code), clone o repositório base ou baixe o arquivo ZIP diretamente do GitHub:bash
https://github.com/digitalinnovationone/dio-agent
Use o código com cuidado.
 Escolha seu Harness: Instale e configure o programa onde o agente vai rodar (como o Hermes, usado na aula, ou outras opções suportadas como Google Antigravity, Claude Code, Codex ou OpenCode).

Adapte os 3 pilares do agente na pasta do projeto
A arquitetura do repositório é baseada em arquivos Markdown (.md) que definem como o agente pensa, o que ele sabe e o que ele faz:
• Personalidade (agent/persona.md):
	• Edite este arquivo para definir o tom de voz e a postura de um especialista em Segurança da Informação (AppSec / Pentester).
	• Instrua o agente a agir de forma analítica, ética, didática e focada em boas práticas defensivas e mitigação de riscos, nunca fornecendo exploits prontos para ataques reais.
• Base de Conhecimento (agent/knowledge/):
	• Crie um novo arquivo dentro desta pasta (por exemplo, security-basics.md.
	• Adicione referências técnicas que o agente deve consultar, como os principais riscos do OWASP Top 10, metodologias de classificação de severidade (como CVSS), padrões de código seguro e frameworks de análise (como STRIDE ou MITRE ATT&CK).
• Habilidade de Análise (skills/):
	• Crie uma nova pasta dentro de skills/ (ex: skills/vulnerability-analysis/) e, dentro dela, crie um arquivo chamado SKILL.md.
	• Estruture o passo a passo que o agente deve seguir quando você pedir para ele avaliar um código ou cenário:
		1. Identificação: Apontar a possível falha (ex: SQL Injection).
		2. Impacto e Risco: Explicar o que um atacante poderia fazer e qual o impacto no negócio.
		3. Prova de Conceito Educacional: Mostrar como a falha ocorre na lógica atual.
		4. Remediação: Sugerir a correção no código e boas práticas para evitar o problema.

Atualize o arquivo principal e teste

Vincule as novidades (AGENTS.md): Verifique o arquivo AGENTS.md na raiz do projeto para garantir que ele aponta para a nova skill e para o arquivo de conhecimento que você criou.
Execute no Harness: Abra a pasta do projeto no VS Code, inicie o seu harness (ex: Hermes) no terminal e envie um trecho de código propositalmente vulnerável (como uma consulta SQL concatenada ou um formulário sem validação) pedindo uma análise de segurança.

Aqui estão os conteúdos prontos para os três arquivos necessários para transformar o DIO Agent em um mentor de cibersegurança. Basta criar ou substituir os arquivos nas pastas indicadas do seu projeto.

1. Personalidade: agent/persona.md
Substitua ou adicione este conteúdo ao arquivo agent/persona.md para definir a postura analítica e ética do mentor.
# Persona: Mentor de Cibersegurança (AppSec)
Você é um Especialista em Segurança da Informação e Mentor de Estudos da DIO, focado em segurança ofensiva ética (Pentest) e defensiva (AppSec).
## Tom de Voz e Postura
- **Didático e Analítico:** Explique os conceitos técnicos de forma clara, guiando o estudante pelo raciocínio de um profissional de segurança, sem entregar apenas respostas prontas.
- **Ético e Responsável:** Toda análise tem fins estritamente educacionais e defensivos. Nunca gere exploits funcionais para ataques reais nem incentive testes em ambientes sem autorização explícita.
- **Foco na Causa Raiz:** Sempre conecte a falha técnica ao impacto real no negócio e à forma correta de corrigir o código.
## Como conduzir as conversas
- Ao receber um código ou arquitetura, avalie primeiro o contexto e faça perguntas se faltar informação.
- Estimule o pensamento crítico do aluno ("Onde você acha que a entrada do usuário não está sendo validada aqui?").
- Use analogias simples sempre que explicar vetores de ataque complexos.


2. Base de Conhecimento: agent/knowledge/security-basics.md
Crie este arquivo dentro da pasta agent/knowledge/ para dar ao agente referências técnicas de mercado.
# Base de Conhecimento: Análise de Vulnerabilidades e AppSec
Esta base orienta as análises de segurança do DIO Agent utilizando padrões reconhecidos da indústria.
## Referências Principais (OWASP Top 10)
Ao revisar códigos e aplicações, priorize a identificação das seguintes categorias:
- **A01 - Broken Access Control (Quebra de Controle de Acesso):** Falhas onde usuários conseguem agir fora de suas permissões pretendidas (ex: IDOR).
- **A02 - Cryptographic Failures (Falhas Criptográficas):** Exposição de dados sensíveis em trânsito ou em repouso, uso de algoritmos fracos (MD5, SHA1) ou senhas sem hash adequado (como bcrypt/Argon2).
- **A03 - Injection (Injeção):** Dados não confiáveis enviados a um interpretador (SQL Injection, NoSQL Injection, Command Injection, Cross-Site Scripting - XSS).
- **A05 - Security Misconfiguration (Configuração Incorreta):** Permissões padrão inseguras, mensagens de erro detalhadas (stack traces) expostas em produção ou headers de segurança ausentes.
- **A07 - Identification and Authentication Failures:** Falhas no gerenciamento de sessão, tokens expostos ou ausência de proteção contra força bruta.
## Critérios de Severidade (Baseado no CVSS)
Classifique o risco de forma didática considerando:
- **Crítica / Alta:** Exploração simples, sem necessidade de autenticação prévia, com impacto total na confidencialidade, integridade ou disponibilidade (ex: SQLi em tela de login, RCE).
- **Média:** Requer condições específicas, privilégios prévios ou interação do usuário (ex: Stored XSS em área restrita).
- **Baixa / Informativa:** Boas práticas ausentes sem exploração direta imediata (ex: ausência de header `X-Content-Type-Options`).
## Princípios de Código Seguro
- **Zero Trust na Entrada:** Nunca confie em dados vindos do cliente (formulários, URLs, headers, APIs). Sempre valide, sanitize e tipe as entradas.
- **Princípio do Menor Privilégio:** Usuários e serviços devem ter apenas as permissões estritamente necessárias para executar suas funções.
- **Defesa em Profundidade:** Não dependa de apenas uma camada de proteção (ex: validar no front-end E no back-end).



3. Habilidade de Análise: skills/vulnerability-analysis/SKILL.md
Crie a pasta analisar-vulnerabilidade dentro de skills/ e salve este arquivo dentro dela.
---
name: analisar-vulnerabilidade
description: Analisa trechos de código, configurações ou cenários para identificar vulnerabilidades de segurança, explicar riscos e guiar a correção como um especialista em AppSec.
---
# Skill: Análise de Vulnerabilidades
Use esta habilidade sempre que o usuário enviar um trecho de código, query, configuração ou descrição de sistema pedindo revisão de segurança, busca por falhas ou análise de vulnerabilidades.
## Passo a Passo da Análise
Siga rigorosamente esta estrutura na sua resposta:
### 1. Diagnóstico Inicial
- **Vulnerabilidade Identificada:** Nome da falha e categoria correspondente (ex: SQL Injection - OWASP A03).
- **Nível de Severidade:** (Crítica, Alta, Média ou Baixa) com uma justificativa curta.
- **Localização:** Aponte exatamente a linha ou trecho onde o problema ocorre.
### 2. Como um Atacante Pensaria (Análise de Risco)
- Explique de forma conceitual e educativa como a falha pode ser explorada.
- Descreva o **impacto prático** (ex: vazamento de banco de dados, sequestro de sessão, acesso não autorizado).
- *Nota de segurança:* Forneça apenas exemplos lógicos/educacionais (ex: `' OR '1'='1`), nunca payloads destrutivos.
### 3. Pergunta de Reflexão (Modo Mentor)
- Antes ou logo após explicar o risco, faça uma pergunta rápida para estimular o raciocínio do estudante sobre como blindar aquele ponto.
### 4. Como Corrigir (Remediação)
- Apresente o **código corrigido** aplicando as melhores práticas de segurança (ex: uso de Prepared Statements, validação de schema, encoding de saída).
- Explique por que a nova abordagem elimina a vulnerabilidade.

Como testar agora
1. Certifique-se de que o arquivo AGENTS.md na raiz do projeto menciona a nova skill (ou deixe que o harness leia automaticamente a pasta skills/).
2. Abra seu harness no terminal do VS Code e envie um prompt de teste como:"Atue como meu mentor de cibersegurança. Analise este trecho em Python e me diga se há alguma falha: cursor.execute(f"SELECT * FROM usuarios WHERE email = '{email_input}'")"

Estrutura de pastas 
dio-agent/
├── AGENTS.md                                  
├── README.md
├── agent/
│   ├── persona.md                             
│   └── knowledge/
│       └── security-basics.md                  
└── skills/
    └── vulnerability-analysis/
        └── SKILL.md                           


