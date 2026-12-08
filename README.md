<p align="center">
  <img src="assets/banner.svg" alt="Wender Rocha — construo software que resolve problema de verdade" width="100%">
</p>

<p align="center">
  <a href="mailto:euwenderoliveira@gmail.com"><img src="https://img.shields.io/badge/e--mail-euwenderoliveira%40gmail.com-0e9f6e?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://github.com/euowender"><img src="https://img.shields.io/badge/GitHub-euowender-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/São_Paulo-Brasil-2563eb?style=for-the-badge&logo=googlemaps&logoColor=white" alt="São Paulo, Brasil">
</p>

---

## 👋 Quem sou eu

Sou o **Wender** — comecei na infraestrutura (estações Windows, redes, Active Directory), aprendi a automatizar o trabalho repetitivo com scripts e, de tanto querer resolver o problema inteiro, virei construtor de software.

Hoje eu projeto e entrego **sistemas completos**: banco de dados, API, interface, testes e deploy. Meu produto em validação é o **CobrançaZen**, um SaaS que automatiza a cobrança de mensalidades no WhatsApp. E meu foco atual é **IA aplicada**: uso inteligência artificial como ferramenta de construção todos os dias — e estou construindo projetos de IA de verdade, como um assistente com RAG que responde citando as fontes.

> Minha regra de trabalho: nada é "pronto" sem evidência — teste rodando, build passando e a página conferida no ar.

- 🎓 Estudante na **Universidade São Judas** (Fundamentos de Inteligência Artificial no caminho)
- 🛠️ Base forte em **infraestrutura e automação** (PowerShell, redes, AD, documentação técnica)
- 🚀 Construo em **TypeScript, Java, Python e React** — full-stack, do banco à interface
- 🤖 Foco em **IA aplicada a produtos reais**: automação, assistentes e fluxos inteligentes
- 🎯 **Buscando estágio em IA** — quero aprender com quem já está construindo o futuro

---

## 🧭 Minha trajetória

| Etapa | O que aprendi na prática |
| --- | --- |
| 🖥️ **Infraestrutura** | Estações Windows, redes, Active Directory, implantações e documentação técnica na Wtime |
| ⚙️ **Automação** | PowerShell e scripts para eliminar trabalho manual e padronizar processos |
| 💻 **Desenvolvimento** | APIs, SaaS multi-tenant, ERPs e sistemas em tempo real — sempre com testes e CI |
| 🤖 **IA aplicada** | Assistentes com RAG, automação inteligente e IA como copiloto de construção |

---

## 🌟 Projeto em destaque

### 💚 CobrançaZen — cobrança de mensalidades sem constrangimento

SaaS para negócios com mensalidade (academias, escolas, clínicas, salões, coworkings): ele lembra o cliente de pagar pelo **WhatsApp oficial da Meta**, gera o **Pix via Asaas** na conta do próprio negócio e dá **baixa automática** quando o pagamento cai — sem conferência manual de comprovante e sem o constrangimento de cobrar na mão.

- 📲 Régua de lembretes D-3 → vencimento → D+3 → D+7, e quem pagou sai da régua
- 💸 Pix, boleto e cartão pelo Asaas, com o dinheiro caindo direto na conta do negócio
- 📊 Painel com vencimentos, atrasados e valor recuperado
- 🛡️ WhatsApp oficial (sem risco de banimento de número) e segurança em camadas (RLS, criptografia, rate limit)

**Stack:** Next.js 15 · TypeScript · Supabase (PostgreSQL + Auth + RLS) · Asaas · WhatsApp Cloud API · Vercel

**Status:** publicado e em validação técnica (pagamentos e régua em testes sandbox), preparado para os primeiros pilotos

**👉 [Ver a aplicação no ar](https://recebeai-eight.vercel.app)**

---

## 🧩 Projetos que contam minha história

<table>
<tr>
<td width="50%" valign="top">

### 🏢 [Empresa360](https://github.com/euowender/empresa360)
**ERP full-stack para pequenas empresas** — o maior projeto da vitrine.

Backend Java 21 + Spring Boot, PostgreSQL com Flyway e frontend React em JavaScript puro. Estoque com custo médio ponderado, pedidos com máquina de estados, compras, financeiro com fluxo de caixa e relatórios.

`Java` `Spring Boot` `PostgreSQL` `React` · **361 testes** · [site no ar](https://empresa360-omega.vercel.app)

</td>
<td width="50%" valign="top">

### 🤖 [Assistente IA](https://github.com/euowender/assistente-ia)
**IA com RAG sobre documentos** — pergunta, ele responde citando a fonte.

Chunking por seção, busca TF-IDF + cosseno 100% local, respostas com citações e score de confiança (se não encontra, admite — não inventa). Avaliação de qualidade: **14/14 fontes corretas em 1º lugar**.

`Python` `RAG` `TF-IDF` · **85 testes**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💬 [Chat em Tempo Real](https://github.com/euowender/chat-tempo-real)
**Mensageria WebSocket completa**: salas públicas e privadas, presença online, reações e recibos de leitura ("visto").

Teste de carga com 30 clientes simultâneos: **100% das mensagens entregues**, p95 de 21 ms.

`Node` `TypeScript` `WebSocket` · **102 testes**

</td>
<td width="50%" valign="top">

### 🛡️ [ConfirmaAntes](https://github.com/euowender/confirma-antes)
**Proteção contra golpes bancários** para idosos e famílias.

Verificador de links e mensagens suspeitas, pausa de segurança antes do Pix, confirmação familiar com auditoria, botão de pânico e treino antigolpe. Tecnologia a serviço de quem mais precisa.

`Next.js` `TypeScript` · **80 testes**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔧 [Ordem de Serviço API](https://github.com/euowender/ordem-servico-api)
**API de assistência técnica** em Java 21 + Spring Boot: JWT com papéis, máquina de estados da ordem, orçamento com baixa de estoque, SLA por prioridade e relatórios.

`Java 21` `Spring Boot` `JWT` · **114 testes**

</td>
<td width="50%" valign="top">

### 📅 [AgendaPro](https://github.com/euowender/agenda-pro)
**SaaS de agendamento multi-tenant**: cada negócio com seus dados isolados, RBAC, detecção de conflitos de horário e fila de notificações com retry.

`Next.js` `TypeScript` · **75 testes**

</td>
</tr>
</table>

**Também na vitrine:**
[api-tarefas](https://github.com/euowender/api-tarefas) — API REST com Fastify, validação estrita e paginação (32 testes) ·
[inventario-ti](https://github.com/euowender/inventario-ti) — CLI de inventário em Python para Linux, macOS e Windows (44 testes) ·
[painel-react](https://github.com/euowender/painel-react) — painel React acessível com busca e filtros (25 testes)

---

## 🛠️ Minhas ferramentas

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

**Qualidade e entrega**
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**IA e automação**
![RAG](https://img.shields.io/badge/RAG-7c3aed?style=flat-square)
![LLMs](https://img.shields.io/badge/LLMs-0ea5e9?style=flat-square)
![WhatsApp API](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Asaas](https://img.shields.io/badge/Asaas_Pix-003087?style=flat-square)

---

## 📈 Em números

<p align="center">
  <img src="assets/numeros.svg" alt="10 projetos públicos, 918 testes automatizados, CI verde em todos, 1 produto em validação" width="100%">
</p>

Cada projeto da vitrine tem testes automatizados e CI verde no GitHub Actions — o que está escrito aqui é o que o código entrega.

---

## 💬 Vamos conversar?

Estou em busca de um **estágio em IA** (IA aplicada, automação inteligente, produtos com LLM) e também aberto a colaborações em projetos web e SaaS.

- 📧 **E-mail:** [euwenderoliveira@gmail.com](mailto:euwenderoliveira@gmail.com)
- 🐙 **GitHub:** [github.com/euowender](https://github.com/euowender)
- 💚 **Produto:** [CobrançaZen no ar](https://recebeai-eight.vercel.app)

<p align="center"><i>Construindo, testando e colocando no ar — um projeto de cada vez. 🚀</i></p>
