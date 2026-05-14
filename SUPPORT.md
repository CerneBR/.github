# Suporte — Como obter ajuda no ecossistema CerneBR

Este guia direciona você ao canal certo de acordo com a natureza da sua dúvida ou solicitação. Antes de abrir uma Issue, **verifique se o canal abaixo já não resolve o seu caso** — isso reduz ruído nos repositórios e acelera o atendimento de todos.

---

## Onde buscar ajuda

| Sua necessidade | Canal recomendado |
|---|---|
| 📖 Aprender o que o Gateway Nacional faz e como integrá-lo | **Portal oficial:** <https://cernebr.dev.br> |
| 🧪 Ver exemplos de payload e testar rotas | **Playground interativo:** <https://cernebr.dev.br/playground> |
| 📚 Especificação completa de endpoints | **Swagger UI da sua instância:** `http://<host>:8080/swagger-ui.html` |
| 💬 Discutir arquitetura, propor RFC, tirar dúvida técnica aberta | **[GitHub Discussions](https://github.com/CerneBR/gateway-nacional/discussions)** |
| 🐛 Reportar um bug reproduzível | **Issue de Bug** no repositório afetado (use o template) |
| ✨ Pedir uma nova funcionalidade | **Issue de Feature Request** no repositório afetado (use o template) |
| 🔒 Reportar uma vulnerabilidade de segurança | **[SECURITY.md](./SECURITY.md)** — **nunca** abra Issue pública |
| 🏢 Suporte corporativo, SLA, deploy assistido, integração customizada | `contato@cernebr.dev.br` |
| ⚖️ Questões de licenciamento, compliance e LGPD | `juridico@cernebr.dev.br` |
| 🤝 Código de Conduta / moderação da comunidade | `conduta@cernebr.dev.br` |

---

## Antes de abrir uma Issue

1. **Pesquise Issues existentes** (incluindo as fechadas) — a chance de alguém já ter relatado o mesmo problema é alta.
2. **Reproduza com a versão mais recente** da release estável. Bugs em versões antigas só são tratados após confirmação de que ainda ocorrem no `main`.
3. **Reduza o caso ao mínimo**. Um reproducer minimalista (Docker compose ou snippet) acelera o diagnóstico em ordens de grandeza.
4. **Reúna evidências**: logs (com `traceId`), métricas, configuração relevante, versão exata, sistema operacional, JDK / Node.js.

Os formulários de Issue (`bug_report.yml`, `feature_request.yml`) guiam você exatamente para essas informações.

---

## Tempo de resposta da comunidade

- A CerneBR é mantida por engenheiros que respondem em **horário comercial brasileiro (UTC-3)**, em dias úteis.
- **Issues e Discussions** não têm SLA — são atendidas conforme prioridade técnica e disponibilidade dos mantenedores. PRs com testes verdes são priorizados.
- **Vulnerabilidades de segurança** têm SLA específico documentado em [`SECURITY.md`](./SECURITY.md).
- **Suporte corporativo** com SLA contratual é discutido por `contato@cernebr.dev.br`.

---

## Boas práticas ao pedir ajuda

- **Seja específico.** "Não funciona" é difícil de ajudar; "ao consultar `/cep/01310100`, recebo HTTP 503 com `traceId=xyz` no log" é acionável.
- **Compartilhe contexto, não dados sensíveis.** Mascare CNPJs, CEPs ou outros dados que possam identificar terceiros.
- **Aguarde antes de "bumpar".** Comentários do tipo "any update?" frequentes empurram a Issue para baixo no triage. Se for urgente, considere abrir um PR com a correção proposta.

---

## Patrocínio e parcerias

Se sua organização depende do Gateway Nacional em produção e gostaria de patrocinar o desenvolvimento, priorizar features ou estabelecer parceria de suporte estendido, entre em contato em `contato@cernebr.dev.br`.

---

Obrigado por usar o ecossistema CerneBR. Cada relato bem feito ajuda a tornar a infraestrutura de dados públicos brasileiros mais confiável para toda a comunidade.
