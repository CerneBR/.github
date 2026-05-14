# Guia de Contribuição — Organização CerneBR

Bem-vindo(a). A **CerneBR** mantém uma infraestrutura corporativa de consumo de dados públicos brasileiros, e este guia descreve **as regras de engenharia, qualidade e governança** aplicáveis a **qualquer repositório** sob a organização.

Cada repositório pode publicar um `CONTRIBUTING.md` próprio com instruções específicas de build e teste — neste caso, o documento local **complementa** este guia organizacional, sem revogá-lo. Em caso de divergência, prevalece o guia mais restritivo.

> **TL;DR.** Abra uma Issue antes de codar mudanças não triviais. Siga Conventional Commits. Testes verdes são obrigatórios. Pull Requests sem descrição, sem testes ou sem ligação clara entre problema e solução são recusados no review.

---

## Sumário

1. [Código de Conduta](#código-de-conduta)
2. [Antes de contribuir](#antes-de-contribuir)
3. [Ambiente de desenvolvimento](#ambiente-de-desenvolvimento)
4. [Padrões de qualidade](#padrões-de-qualidade)
5. [Padrão de commits](#padrão-de-commits)
6. [Processo de Pull Request](#processo-de-pull-request)
7. [Critérios de aceitação](#critérios-de-aceitação)
8. [Licenciamento e Certificate of Origin (DCO)](#licenciamento-e-certificate-of-origin-dco)

---

## Código de Conduta

A participação em qualquer espaço da CerneBR (Issues, Pull Requests, Discussions, e-mails, eventos) está sujeita ao nosso **[Código de Conduta](./CODE_OF_CONDUCT.md)**, baseado no Contributor Covenant 2.1. Violações podem ser reportadas em `conduta@cernebr.dev.br`.

---

## Antes de contribuir

1. **Pesquise Issues existentes** — sua dúvida, bug ou ideia pode já estar em andamento.
2. **Para mudanças não triviais**, abra uma Issue de proposta **antes** de implementar. Discutir abordagem economiza retrabalho.
3. **Vulnerabilidades de segurança** seguem fluxo privado descrito em [`SECURITY.md`](./SECURITY.md) — **nunca** as exponha em Issue pública.

---

## Ambiente de desenvolvimento

Cada repositório documenta seus pré-requisitos exatos no `README.md` e/ou `CONTRIBUTING.md` local. Como referência rápida:

### Backend — [`gateway-nacional`](https://github.com/CerneBR/gateway-nacional)

| Ferramenta | Versão mínima |
|---|---|
| JDK | 25 (Virtual Threads obrigatórios) |
| Maven | Use sempre o wrapper `./mvnw` |
| Docker / Docker Compose | 24+ |
| Redis | 7+ (cache + rate limiter) |

```bash
# Subir infra local
docker compose up -d redis

# Rodar aplicação
./mvnw spring-boot:run

# Executar suíte completa antes do PR
./mvnw clean verify
```

### Frontend — [`gateway-nacional-web`](https://github.com/CerneBR/gateway-nacional-web)

| Ferramenta | Versão mínima |
|---|---|
| Node.js | 18+ (recomendado: LTS atual) |
| Gerenciador | npm, pnpm ou yarn |

```bash
npm install
npm run dev        # http://localhost:3000
npm run lint
npm run typecheck
npm run test       # Vitest
npx playwright test  # E2E
```

---

## Padrões de qualidade

### Arquitetura

- **Package by Feature** (backend): cada domínio (`cep`, `cnpj`, `fipe`, `saude`, etc.) é autocontido. Nada vaza para fora do pacote raiz.
- **Anti-Corruption Layer obrigatório**: o schema do upstream **nunca** cruza o limite do client. Use Records internos com `@JsonIgnoreProperties(ignoreUnknown = true)` e método `toXResponse()` de conversão.
- **Tratamento de exceção semântico**: falhas externas convertem para `ResourceUnavailableException(providerName, motivo)`. Nenhum stacktrace vaza para o cliente.
- **Métricas obrigatórias** em cada provider novo: `gateway.provider.requests` (counter) e `gateway.provider.latency` (timer) com tags `domain`, `provider`, `outcome`.
- **Configuração externalizada** via `application.yml` com defaults seguros de produção e namespace `gateway.<dominio>.<provider>.<propriedade>`.

### Testes

- **Pull Requests sem suíte verde não serão analisados.**
- Backend: integração via **Testcontainers** (Redis real) + **WireMock** (upstreams simulados em porta dinâmica). Mocks superficiais são recusados.
- Frontend: unitários em **Vitest**, E2E e regressão visual em **Playwright**.
- Cada novo módulo/provider deve incluir, no mínimo:
  - Teste de caminho feliz.
  - Teste de fallback em cascata (primário falha → secundário responde).
- Use o padrão **Given / When / Then** com blocos explicitamente delimitados.

### Estilo e formatação

- **Backend**: padrão de código do projeto, Lombok permitido apenas via annotation processor; sem reformatação massiva em PRs funcionais.
- **Frontend**: `npm run format` (Prettier) + `npm run lint` (ESLint) + `npm run typecheck` (tsc). Hooks de pré-commit (`Husky` + `lint-staged`) executam automaticamente.

### Documentação

Toda mudança que altere comportamento público, contrato de API, variável de ambiente ou fluxo de operação **deve** atualizar:

1. O `README.md` do repositório afetado.
2. O portal de documentação ([`gateway-nacional-web`](https://github.com/CerneBR/gateway-nacional-web)) quando aplicável.
3. O Swagger/OpenAPI gerado (backend) — verifique no `/swagger-ui.html` que os exemplos refletem o novo contrato.

---

## Padrão de commits

Adotamos **[Conventional Commits 1.0](https://www.conventionalcommits.org/pt-br/v1.0.0/)** sem exceções.

```
<tipo>(<escopo opcional>): <descrição imperativa em minúsculas>

<corpo opcional explicando o porquê>

<rodapé opcional para breaking changes ou referências a issues>
```

| Tipo | Uso |
|---|---|
| `feat` | Nova funcionalidade visível ou nova capacidade arquitetural. |
| `fix` | Correção de bug. |
| `refactor` | Mudança estrutural sem alteração de comportamento observável. |
| `docs` | Documentação (README, CONTRIBUTING, Javadoc, comentários). |
| `test` | Adição ou correção de testes. |
| `chore` | Manutenção de build, dependências, CI. |
| `perf` | Otimização de performance comprovada por medição. |
| `ci` | Mudanças em workflows e pipelines. |
| `build` | Mudanças no sistema de build. |

**Breaking changes** devem ser sinalizadas com `!` após o escopo e descritas no rodapé `BREAKING CHANGE:`.

Mensagens vagas (`update`, `fix bug`, `wip`) **são recusadas no review**.

---

## Processo de Pull Request

1. **Fork** o repositório para sua conta.
2. **Crie uma branch semântica**:

   ```bash
   git checkout -b feat/cep-suporte-municipios-paraense
   git checkout -b fix/fipe-scraper-timeout
   git checkout -b refactor/extrair-acl-base
   ```

3. **Implemente** seguindo os padrões acima. Inclua testes.
4. **Execute a suíte completa** localmente:
   - Backend: `./mvnw clean verify`
   - Frontend: `npm run lint && npm run typecheck && npm run test`
5. **Faça commits atômicos.** Prefira vários commits pequenos a um único commit gigante.
6. **Abra o Pull Request** preenchendo o template completo:
   - Problema (com link para a Issue).
   - Solução escolhida e por quê.
   - Plano de teste.
   - Impacto em métricas, contratos públicos ou breaking changes.
7. **Responda ao review** com pushes adicionais à mesma branch. **Não force-push após o início do review** — isso reescreve histórico e dificulta o acompanhamento. O mantenedor fará o squash final no merge.

### Tamanho ideal de PR

- Mantenha cada PR focado em **uma única mudança coerente**.
- PRs com mais de ~500 linhas alteradas (excluindo arquivos gerados) tendem a ter review degradado — quebre em partes menores.
- Refatoração massiva e mudança funcional **não devem coexistir** no mesmo PR.

---

## Critérios de aceitação

Um Pull Request será mesclado quando:

- ✅ Todos os checks de CI estiverem verdes.
- ✅ Ao menos **1 mantenedor** aprovou o review.
- ✅ Os pontos arquiteturais deste documento foram cumpridos.
- ✅ A descrição do PR está completa e a ligação entre problema e solução é clara.
- ✅ Documentação relevante foi atualizada.
- ✅ Sem conflitos com `main`.

**Pull Requests parados sem resposta a comentários por mais de 30 dias** serão fechados — sem prejuízo de reabertura quando o autor retomar.

---

## Licenciamento e Certificate of Origin (DCO)

Ao abrir um Pull Request, você declara que:

1. A contribuição é de sua autoria ou você tem autorização legal para enviá-la.
2. A contribuição é licenciada sob a **[Licença Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)**, idêntica à dos repositórios da CerneBR.
3. Você concorda com o **[Developer Certificate of Origin (DCO) 1.1](https://developercertificate.org/)**.

Não exigimos atualmente CLA formal; o DCO via assinatura de commit (`git commit -s`) é suficiente. Mantenedores podem solicitar assinatura explícita em PRs que toquem áreas sensíveis.

---

Obrigado por dedicar seu tempo a elevar a qualidade da infraestrutura de dados públicos brasileiros. Cada contribuição cuidadosa torna o ecossistema CerneBR mais previsível para toda a comunidade.
