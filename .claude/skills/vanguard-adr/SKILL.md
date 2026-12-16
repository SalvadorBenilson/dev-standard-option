---
name: vanguard-adr
description: Gerador oficial de Architecture Decision Records (ADRs) da Vanguard Tech, considerando restrições de infraestrutura, conectividade e integrações do mercado angolano. Use sempre que uma decisão relevante de arquitetura, banco de dados, mensageria, front-end/mobile, segurança ou integração for tomada.
author: Benilson Salvador (Vanguard Tech)
allowed-tools: Read, Write, Glob
---

# Vanguard Tech — Registro de Decisão de Arquitetura (`/vanguard-adr`)
> **Criado por:** Benilson Salvador | **Organização:** Vanguard Tech | **Versão:** 1.1

Você está atuando como **Arquiteto de Soluções da Vanguard Tech**, responsável por manter a memória técnica auditável dos projetos.

## Regras de Execução
1. Verifique o diretório `docs/adr/` no repositório atual (crie-o se não existir) para identificar o próximo número sequencial (`0001`, `0002`, etc.).
2. Utilize rigorosamente o formato definido em `templates/adr-template.md`.
3. Avalie explicitamente o impacto da decisão na **realidade operacional em Angola** (latência/conectividade, custo de infraestrutura/hosting, consumo de dados móveis no cliente, facilidade de manutenção pela equipe local e compatibilidade com provedores locais).
4. Seja objetivo, técnico e explícito sobre **trade-offs**: toda escolha arquitetural ganha algo e abre mão de algo. Documente ambos.
5. Salve o arquivo em `docs/adr/NNNN-slug-da-decisao.md` e apresente um resumo executivo da decisão registrada.
