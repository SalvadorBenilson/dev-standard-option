# ADR-0001: Adoção do Padrão Arquitetural e Governança Vanguard Tech

- **Data:** 2026-12-16
- **Status:** Aceito
- **Autor(es):** Benilson Salvador — Vanguard Tech Architecture
- **Contexto / Projeto:** Repositório Modelo de Aplicações (Backend, Web React/Next.js e Mobile Flutter)

## 1. Contexto e Problema
Projetos desenvolvidos pela Vanguard Tech frequentemente envolvem equipes híbridas ou consultores por projeto, abrangendo APIs backend, aplicações Web (React/Next.js) e aplicações Mobile (Flutter), operando em ambientes com conectividade móvel intermitente e integrações críticas com trilhos financeiros e mensageria local em Angola (EMIS/Multicaixa, KWiK, bancos comerciais, WhatsApp/SMS). Sem uma linha de base padronizada, há risco de inconsistência arquitetural, falhas por requisições duplicadas, consumo excessivo de dados móveis e exposição de dados sensíveis.

## 2. Decisão Arquitetural
Todo novo projeto derivado deste repositório modelo nasce pré-configurado com:
1. Contexto raiz (`CLAUDE.md`) e skills executáveis em `.claude/skills/` (`vanguard-arch`, `vanguard-sec`, `vanguard-fe-arch`, `vanguard-fe-ux`, `vanguard-fe-audit`, `vanguard-mobile`, `vanguard-adr`, `vanguard-handoff`), criadas por Benilson Salvador e adaptadas ao mercado angolano.
2. Permissões restritivas em `.claude/settings.json` bloqueando leitura de arquivos `.env`, chaves privadas e keystores mobile por agentes.
3. Proteção via `.github/CODEOWNERS` exigindo revisão da Arquitetura Principal para mudanças em regras de governança e infraestrutura.
4. Obrigatoriedade de `Idempotency-Key`, `X-Correlation-ID`, validação estrita de entrada, padrão *Ports & Adapters* para integrações locais, *offline-first* no mobile, fuso `Africa/Luanda` e `HEALTHCHECK` em containers Docker.

## 3. Alternativas Avaliadas
- **Opção A (Escolhida):** Embutir governança executável full-stack (`.claude/skills/` + `CLAUDE.md` + `CODEOWNERS`) diretamente no template de aplicação. Garante zero fricção no onboarding e auditoria automatizada desde o primeiro commit.
- **Opção B (Descartada):** Documentação estática em wiki externa ou repositórios separados por camada. Dificulta a validação integrada entre contratos de API e clientes Web/Mobile.

## 4. Consequências e Trade-offs
- **Benefícios:** Padronização imediata entre desenvolvedores internos e consultores externos em todas as camadas (API, Web e Mobile); redução de retrabalho em code reviews; rastreabilidade auditável de decisões técnicas adaptadas à realidade de Angola.
- **Riscos e Custos:** Exige disciplina na atualização periódica do template quando novas versões das skills forem publicadas.
- **Mitigação:** Manter sincronização com o repositório público `SalvadorBenilson/vanguard-tech-skills`.
