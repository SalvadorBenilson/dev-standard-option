# Checklist Rápido de Conformidade — Vanguard Tech
> **Criado por:** Benilson Salvador | **Vanguard Tech**

Antes de abrir um Pull Request ou submeter entrega para revisão executiva, valide:

- [ ] **Resiliência (Rede Angola):** Chamadas HTTP/externas possuem `timeout` configurado, estratégia de `retry` seguro e tolerância a oscilações de rede móvel?
- [ ] **Idempotência:** Endpoints críticos (`POST`/`PUT`/`PATCH` e webhooks) rejeitam ou deduplicam requisições repetidas com mesma `Idempotency-Key`?
- [ ] **Rastreabilidade:** Logs estão em formato estruturado (JSON) contendo `X-Correlation-ID` sem vazar dados sensíveis (PII, BI, NIF, tokens, senhas)?
- [ ] **Validação & Moeda:** Todos os inputs externos passam por validação estrita e valores monetários (AOA/USD) usam tipos decimais exatos?
- [ ] **Desacoplamento Local:** Gateways (EMIS/Multicaixa, KWiK, BAI) e provedores de mensageria (WhatsApp/SMS/USSD) estão isolados via interfaces/adaptadores?
- [ ] **Docker & Env:** `Dockerfile` roda sem privilégios de `root`, possui `HEALTHCHECK` e todas as novas variáveis estão no `.env.example`?
- [ ] **Documentação:** Decisões arquiteturais relevantes foram registradas em `docs/adr/`?
