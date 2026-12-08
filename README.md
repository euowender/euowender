<p align="center">
  <img src="https://euowender.github.io/euowender/assets/banner-perfil.png" alt="Wender Rocha de Oliveira — Analista de Tecnologia, Desenvolvimento de Software e Inteligência Artificial Aplicada" width="100%">
</p>

<p align="center">
  <a href="mailto:euwenderoliveira@gmail.com"><img src="https://img.shields.io/badge/e--mail-euwenderoliveira%40gmail.com-0e9f6e?style=flat-square&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://github.com/euowender"><img src="https://img.shields.io/badge/GitHub-euowender-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/São_Paulo-Brasil-2563eb?style=flat-square" alt="São Paulo, Brasil">
</p>

---

## Sobre

Analista de Tecnologia com experiência prática em infraestrutura (estações Windows, redes, Active Directory, documentação técnica e implantações) e atuação crescente em desenvolvimento de software. Construo sistemas web completos — banco de dados, API, interface, testes automatizados e deploy — com atenção a código limpo, segurança e documentação.

Atualmente desenvolvo o **CobrançaZen**, SaaS de cobrança de mensalidades em validação técnica, e projetos de **inteligência artificial aplicada**, incluindo um assistente com RAG (retrieval-augmented generation) que responde a perguntas sobre documentos com citações das fontes. Sou estudante na Universidade São Judas.

**Objetivo atual:** oportunidade de estágio em inteligência artificial aplicada (automação inteligente, assistentes e produtos com modelos de linguagem), unindo a base de infraestrutura à construção de software.

---

## Áreas de atuação

| Área | Experiência |
| --- | --- |
| **Infraestrutura e suporte** | Estações Windows, redes, Active Directory, implantações e documentação técnica |
| **Automação** | PowerShell e scripts para padronização de processos e redução de trabalho manual |
| **Desenvolvimento full-stack** | APIs REST, SaaS multi-tenant, ERPs e sistemas em tempo real |
| **Inteligência artificial aplicada** | Assistentes com RAG, automação de fluxos e integração com APIs de modelos de linguagem |
| **Qualidade e entrega** | Testes automatizados, integração contínua, Docker e deploy em nuvem |

---

## Projeto em destaque

### CobrançaZen — cobrança de mensalidades sem constrangimento

SaaS para negócios com cobrança recorrente (academias, escolas, clínicas, salões e coworkings). O sistema automatiza o ciclo de cobrança: lembretes pela API oficial do WhatsApp, geração de Pix e links de pagamento via Asaas na conta do próprio negócio e baixa automática por webhook, sem conferência manual de comprovantes.

- Régua de lembretes D-3, no vencimento, D+3 e D+7, com remoção automática de quem já pagou
- Pix, boleto e cartão via Asaas, com o valor recebido diretamente na conta do negócio
- Painel com vencimentos, cobranças atrasadas e valor recuperado
- Segurança em camadas: row-level security, criptografia de credenciais e rate limiting

**Stack:** Next.js 15 · TypeScript · Supabase (PostgreSQL, Auth e RLS) · Asaas · WhatsApp Cloud API · Vercel

**Status:** publicado e em validação técnica (pagamentos e régua de mensagens em testes sandbox), preparado para os primeiros pilotos

**Acesso:** [aplicação no ar](https://recebeai-eight.vercel.app)

---

## Projetos selecionados

| Projeto | Descrição | Stack | Testes |
| --- | --- | --- | --- |
| [pipeline-dados](https://github.com/euowender/pipeline-dados) | Pipeline de dados (ETL): coleta de CSV/JSON, regras de qualidade com quarentena, modelo dimensional idempotente, indicadores conferidos e dashboard. | Python, SQLite, JavaScript | 114 |
| [empresa360](https://github.com/euowender/empresa360) | ERP full-stack para pequenas empresas: estoque com custo médio ponderado, pedidos com máquina de estados, compras, financeiro com fluxo de caixa e relatórios. CI validado contra PostgreSQL real. [Site no ar](https://empresa360-omega.vercel.app) | Java 21, Spring Boot, PostgreSQL, React | 391 |
| [assistente-ia](https://github.com/euowender/assistente-ia) | Assistente de IA com RAG sobre documentos: chunking por seção, busca TF-IDF local, respostas com citações e score de confiança, API HTTP, interface web e avaliação de qualidade (14/14 fontes corretas em 1º lugar na base de exemplo). | Python, RAG, TF-IDF | 85 |
| [chat-tempo-real](https://github.com/euowender/chat-tempo-real) | Chat em tempo real com salas públicas e privadas, presença online, reações e recibos de leitura. Teste de carga com 30 clientes simultâneos: 100% de entrega, p95 de 21 ms. | Node.js, TypeScript, WebSocket | 102 |
| [ordem-servico-api](https://github.com/euowender/ordem-servico-api) | API de ordens de serviço para assistência técnica: autenticação JWT com papéis, máquina de estados, orçamento com baixa de estoque, SLA por prioridade e relatórios. | Java 21, Spring Boot | 114 |
| [confirma-antes](https://github.com/euowender/confirma-antes) | Proteção contra golpes bancários para idosos e famílias: verificador de links e mensagens, pausa de segurança antes do Pix, confirmação familiar com auditoria e treino antigolpe. | Next.js, TypeScript | 80 |
| [agenda-pro](https://github.com/euowender/agenda-pro) | SaaS de agendamento multi-tenant com RBAC, detecção de conflitos de horário e fila de notificações com retry. | Next.js, TypeScript | 75 |
| [api-tarefas](https://github.com/euowender/api-tarefas) | API REST de tarefas com autenticação Bearer, validação estrita, paginação, filtros e ordenação. | Node.js, Fastify, TypeScript | 32 |
| [inventario-ti](https://github.com/euowender/inventario-ti) | CLI de inventário de TI para Linux, macOS e Windows, com relatórios em JSON e CSV. | Python | 44 |
| [painel-react](https://github.com/euowender/painel-react) | Painel de consulta de projetos de TI com busca, filtros, ordenação e acessibilidade. | React, Vite, TypeScript | 25 |

---

## Competências técnicas

**Linguagens**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)

**Front-end**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Back-end e dados**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Qualidade, entrega e integrações**
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![WhatsApp API](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Asaas](https://img.shields.io/badge/Asaas_Pix-003087?style=flat-square)

---

## Indicadores

<p align="center">
  <img src="https://euowender.github.io/euowender/assets/indicadores.png" alt="11 projetos públicos, 1.062 testes automatizados, CI verde em todos os projetos, 1 produto em validação" width="100%">
</p>

Todos os projetos públicos possuem testes automatizados e integração contínua verde no GitHub Actions.

---

## Contato

- **E-mail:** [euwenderoliveira@gmail.com](mailto:euwenderoliveira@gmail.com)
- **GitHub:** [github.com/euowender](https://github.com/euowender)
- **Produto:** [CobrançaZen](https://recebeai-eight.vercel.app)

Aberto a oportunidades de estágio em inteligência artificial aplicada e a colaborações em projetos web e SaaS.
