# Padrão de Engenharia — Vanguard Tech
> **Arquitetura & Governança criada por:** Benilson Salvador (Vanguard Tech) | **Repo de Skills:** `SalvadorBenilson/vanguard-tech-skills`

Este repositório segue a arquitetura de referência da **Vanguard Tech** (Backend, Web React/Next.js e Mobile Flutter), adaptada à realidade tecnológica e operacional do **mercado angolano**.
Todo código desenvolvido por colaboradores internos, consultores externos ou assistentes de IA deve respeitar estas diretrizes antes de qualquer Pull Request ou homologação.

## Regras Inegociáveis

1. **Arquitetura & Resiliência (Realidade Angola):**
   - Execute `/vanguard-arch` (geral/backend), `/vanguard-fe-arch` (React/Next.js) ou `/vanguard-mobile` (Flutter) antes de criar novos módulos ou abrir Pull Requests.
   - Todas as chamadas externas devem ter `timeout` explícito, `retry` seguro e tolerância a conectividade móvel intermitente.
   - Valores monetários (AOA/USD) devem usar tipos decimais exatos e datas/logs devem respeitar `Africa/Luanda` (UTC+1).
2. **Idempotência & Rastreabilidade:**
   - Endpoints mutáveis críticos (`POST`, `PUT`, `PATCH` e webhooks) e ações financeiras no Front-End/Mobile exigem `Idempotency-Key` e bloqueio contra duplo envio.
   - Toda requisição deve propagar `X-Correlation-ID` em logs estruturados sem expor dados sensíveis (BI, NIF, IBAN, telefone).
3. **Segurança (OWASP Top 10, Client & Mobile):**
   - Execute `/vanguard-sec` (backend/infra) e `/vanguard-fe-audit` (React/Next.js) antes de qualquer release ou homologação.
   - Nenhum segredo hardcoded; no mobile Flutter usar `flutter_secure_storage`; no Next.js nunca expor segredos em `NEXT_PUBLIC_*`.
4. **UX & Desacoplamento de Integrações Locais:**
   - Execute `/vanguard-fe-ux` para validar responsividade *mobile-first*, formatação **AOA** e leveza para dados móveis.
   - Integrações com trilhos locais (**EMIS/Multicaixa, KWiK, BAI, BFA**, agregadores de **SMS/WhatsApp/USSD**) devem ficar isoladas atrás de interfaces (*Ports & Adapters*).
5. **Decisões Arquiteturais (ADR) & Prontidão:**
   - Mudanças estruturais exigem registro via `/vanguard-adr` em `docs/adr/`.
   - Todo serviço Docker deve rodar com usuário *non-root*, expor `/health` com `HEALTHCHECK` ativo e passar pelo gate `/vanguard-handoff`.

## Comandos Disponíveis no Claude Code
- `/vanguard-arch` — Auditoria contra os 5 pilares arquiteturais da Vanguard Tech.
- `/vanguard-sec` — Auditoria DevSecOps, OWASP Top 10 e proteção de dados locais.
- `/vanguard-fe-arch` — Arquitetura Front-End React & Next.js.
- `/vanguard-fe-ux` — Auditoria de UX, Design System, Acessibilidade e contexto Angola.
- `/vanguard-fe-audit` — Auditoria de Performance e Segurança Web (React/Next.js).
- `/vanguard-mobile` — Arquitetura, Offline-First e Segurança Mobile (Flutter).
- `/vanguard-adr` — Cria o próximo Architecture Decision Record em `docs/adr/`.
- `/vanguard-handoff` — Checklist final de Go-Live e entrega técnica.
- `/grill-with-docs` — Validação rigorosa de requisitos antes de codificar (se instalado globalmente).
