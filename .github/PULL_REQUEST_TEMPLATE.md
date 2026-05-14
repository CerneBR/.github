<!--
   ⚠️ Pull Requests sem este template preenchido NÃO serão analisados.
   O esforço de descrever bem a mudança poupa horas de review e evita ciclos de ida-e-volta.

   Antes de prosseguir, confirme que sua mudança:
   - segue o CONTRIBUTING.md (https://github.com/CerneBR/.github/blob/main/CONTRIBUTING.md);
   - tem commits no padrão Conventional Commits;
   - inclui testes para o comportamento alterado/novo;
   - mantém ou eleva a barra de qualidade do projeto.
-->

## 🎯 Problema

<!-- Descreva o problema sendo resolvido. Linke a Issue correspondente: "Closes #123" / "Refs #456".
     Se não houver Issue, explique aqui POR QUE esta mudança precisa existir. -->

Closes #

## 🛠️ Solução

<!-- O QUE foi feito e POR QUE foi feito desta forma. Cite alternativas consideradas e descartadas.
     Para mudanças de arquitetura, considere incluir um diagrama (ASCII ou Mermaid). -->

## 📐 Decisões técnicas relevantes

<!-- Pontos arquiteturais que o revisor precisa saber para avaliar o PR:
     - Novo provider externo? Como ele se encaixa na cascata?
     - Mudança em contrato público? Como mantemos compatibilidade?
     - Nova dependência? Por que é necessária?
     - Performance crítica? Inclua medições antes/depois. -->

## 🔄 Tipo de mudança

<!-- Marque com [x] o que se aplica. -->

- [ ] 🐛 `fix` — correção de bug (não-quebrante)
- [ ] ✨ `feat` — nova funcionalidade (não-quebrante)
- [ ] 💥 `feat!` / `fix!` — **breaking change** (descreva o impacto e o caminho de migração abaixo)
- [ ] 🧹 `refactor` — mudança estrutural sem alteração de comportamento observável
- [ ] 📝 `docs` — somente documentação
- [ ] 🧪 `test` — somente testes
- [ ] ⚙️ `chore` / `ci` / `build` — manutenção, CI, build
- [ ] ⚡ `perf` — otimização de performance comprovada por medição

### Se houver breaking change

<!-- Descreva exatamente:
     - O que quebra para consumidores existentes.
     - Como migrar.
     - Versão alvo desta release (major bump?). -->

## ✅ Checklist obrigatório

### Qualidade

- [ ] Meu código segue os **padrões do CONTRIBUTING.md** (Package by Feature, Anti-Corruption Layer, exceções semânticas, métricas obrigatórias quando aplicável).
- [ ] Realizei **auto-review** do diff antes de marcar o PR como pronto.
- [ ] Removi código morto, prints de debug e comentários temporários.

### Testes

- [ ] **Adicionei testes** para todo comportamento novo ou alterado.
- [ ] Backend: incluí ao menos teste de **caminho feliz** + **fallback em cascata** quando aplicável.
- [ ] A suíte completa passa localmente:
  - Backend: `./mvnw clean verify`
  - Frontend: `npm run lint && npm run typecheck && npm run test` (+ Playwright quando UI muda)
- [ ] Os testes **falham** sem a minha mudança (validei manualmente que estão de fato cobrindo o cenário).

### Documentação

- [ ] Atualizei o `README.md` do repositório quando o comportamento público mudou.
- [ ] Atualizei o **portal web** (`gateway-nacional-web`) quando aplicável, ou abri Issue cruzada.
- [ ] Atualizei o **OpenAPI / Swagger** com exemplos quando a API pública mudou.
- [ ] Atualizei variáveis de ambiente documentadas (`application.yml`, `.env.example`, README).

### Segurança e operação

- [ ] Não introduzi **dados sensíveis** (credenciais, tokens, PII) no código, testes ou snapshots.
- [ ] Mantive o padrão de **mascaramento de PII** (CPF, CNPJ, chassi, placa) em logs e respostas de erro.
- [ ] Não bypassei **rate limiting**, **circuit breaker**, **cache** ou **observabilidade** sem justificativa explícita.
- [ ] Verifiquei se a mudança requer **migração de dados** (SQLite SIGTAP, Redis schema) e documentei se sim.

### Compatibilidade

- [ ] A mudança é **retrocompatível** com a release estável anterior — ou está corretamente marcada como breaking change acima.
- [ ] Verifiquei que **não há regressão** nos provedores fora do meu escopo direto.

## 🧪 Plano de teste manual

<!-- Como o revisor pode validar manualmente, além da suíte automatizada?
     Comandos `curl`, passos no portal, configurações específicas, etc.
     Quanto mais reproduzível, mais rápido o merge. -->

```bash
# Exemplo:
docker compose up -d --build
curl -i http://localhost:8080/cep/01310100
# Esperado: HTTP 200 com payload unificado contendo logradouro="Avenida Paulista".
```

## 📸 Capturas / evidências (opcional)

<!-- Para mudanças visíveis no portal web, anexe screenshots/GIFs (antes vs depois).
     Para mudanças de performance, cole os números (latência p50/p95, throughput, memória). -->

## 📝 Notas adicionais ao revisor

<!-- Qualquer contexto que ajude o review: ordem sugerida de leitura dos arquivos, decisões intencionalmente deixadas para PR futuro, dúvidas em aberto, etc. -->
