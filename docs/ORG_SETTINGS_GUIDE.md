# Guia Operacional — Settings da Organização CerneBR

> Este documento descreve **as configurações que precisam ser aplicadas manualmente** no painel administrativo da organização **CerneBR** e em cada repositório, complementando os arquivos de governança versionados neste repositório `.github`.
>
> Público alvo: **Owners** e **Admins** da organização.

---

## Sumário

1. [Personalização visual da organização](#1-personalização-visual-da-organização)
2. [Branch Protection Rules — `main`](#2-branch-protection-rules--main)
3. [GitHub Discussions](#3-github-discussions)
4. [Dependabot — Alerts e Security Updates](#4-dependabot--alerts-e-security-updates)
5. [Code scanning e Secret scanning](#5-code-scanning-e-secret-scanning)
6. [Configurações gerais de segurança da org](#6-configurações-gerais-de-segurança-da-org)
7. [Equipes recomendadas (Teams)](#7-equipes-recomendadas-teams)

---

## 1. Personalização visual da organização

Acesse: **`https://github.com/organizations/CerneBR/settings/profile`**

### 1.1 Bio sugerida (máx. 160 caracteres)

Opção principal (138 caracteres):

```
Infraestrutura self-hosted e enterprise-ready para o consumo de dados públicos brasileiros — CEP, CNPJ, FIPE, IBGE, DATASUS e mais.
```

Opções alternativas:

```
Gateway nacional self-hosted para dados públicos brasileiros. Java 25 + Spring Boot 4. Resiliência industrial, latência sub-ms.
```

```
API Gateway nacional, self-hosted e resiliente: CEP, CNPJ, FIPE, Bancos, IBGE, DATASUS, Placas e Calendário Oficial — sem rate limit alheio.
```

### 1.2 URL do site

```
https://cernebr.dev.br
```

### 1.3 E-mail de contato público

```
contato@cernebr.dev.br
```

### 1.4 Localização

```
Brasil
```

### 1.5 Foto / Avatar

- Recomenda-se PNG quadrado, mínimo 500×500 px.
- Paleta corporativa: fundo **Obsidian `#050505`** + destaque **Neon Green `#39FF14`**.
- Logotipo deve ser legível em 32×32 px (ícone do GitHub renderiza pequeno em listas).

### 1.6 Repositórios fixados (Pinned)

Acesse: **`https://github.com/CerneBR`** → botão **"Customize your pins"**.

Selecione os 2 repositórios principais, **nesta ordem**:

1. `gateway-nacional` — backend Java/Spring (motor do gateway).
2. `gateway-nacional-web` — portal Next.js (documentação e DX).

> ℹ️ Conforme o ecossistema crescer (ex.: SDKs oficiais, CLI, exemplos de integração), reavalie os 6 slots disponíveis. Mantenha sempre os 2 repositórios fundamentais nas duas primeiras posições.

### 1.7 README da organização

O arquivo `profile/README.md` deste repositório é renderizado automaticamente como capa da página da org. **Não duplique conteúdo** em outros lugares — atualize aqui e o GitHub propaga.

---

## 2. Branch Protection Rules — `main`

Aplicar **em cada repositório** (`gateway-nacional`, `gateway-nacional-web`, `.github`).

Caminho: **`Settings → Branches → Add branch protection rule`**.

### Pattern

```
main
```

### Regras obrigatórias

| Regra | Valor | Justificativa |
|---|---|---|
| **Require a pull request before merging** | ✅ Ativado | `main` é sagrada — nenhum commit direto. |
| **Required approvals** | **1** (mínimo) — eleve para 2 quando houver ≥ 3 mantenedores ativos. | Garante revisão por par. |
| **Dismiss stale pull request approvals when new commits are pushed** | ✅ Ativado | Aprovação refere-se a um diff específico, não ao autor. |
| **Require review from Code Owners** | ✅ Ativado (após criar `CODEOWNERS`) | Áreas sensíveis exigem revisão do dono. |
| **Require status checks to pass before merging** | ✅ Ativado | Sem CI verde, sem merge. |
| **Require branches to be up to date before merging** | ✅ Ativado | Garante que o merge é testado contra a `main` atual. |
| **Required status checks** | `build` / `test` / `lint` / `typecheck` (nomes conforme os workflows do repo) | Adicionar conforme jobs reais aparecerem no Actions. |
| **Require conversation resolution before merging** | ✅ Ativado | Reviewer não fica com pendência ignorada. |
| **Require signed commits** | ✅ Ativado (recomendado) | Autenticidade de autoria. |
| **Require linear history** | ✅ Ativado | Histórico legível, facilita `git bisect`. |
| **Require deployments to succeed before merging** | ⚪ Opcional | Ative quando houver staging automatizado. |
| **Lock branch** | ❌ Desligado | `main` não pode ser locked, apenas protegida. |
| **Do not allow bypassing the above settings** | ✅ Ativado | Inclui admins — sem exceções. |
| **Restrict who can push to matching branches** | ✅ Ativado → **`CerneBR/mantenedores`** apenas | Camada extra de defesa. |
| **Allow force pushes** | ❌ **DESLIGADO** | Force-push em `main` reescreve história — proibido. |
| **Allow deletions** | ❌ **DESLIGADO** | Deleção acidental da branch principal é catastrófica. |

### Tags

Adicionar regra adicional para tags de release:

- Pattern: `v*.*.*`
- **Restrict who can create matching tags** → apenas mantenedores.

### Script equivalente via `gh` CLI

Para automatizar a configuração (requer `gh` autenticado como admin da org):

```bash
# Aplique a cada repositório
for REPO in gateway-nacional gateway-nacional-web .github; do
  gh api \
    --method PUT \
    "/repos/CerneBR/${REPO}/branches/main/protection" \
    --input - <<'JSON'
{
  "required_status_checks": {
    "strict": true,
    "contexts": []
  },
  "enforce_admins": true,
  "required_pull_request_reviews": {
    "dismiss_stale_reviews": true,
    "require_code_owner_reviews": true,
    "required_approving_review_count": 1,
    "require_last_push_approval": true
  },
  "restrictions": null,
  "required_linear_history": true,
  "allow_force_pushes": false,
  "allow_deletions": false,
  "block_creations": false,
  "required_conversation_resolution": true,
  "lock_branch": false,
  "allow_fork_syncing": true,
  "required_signatures": true
}
JSON
done
```

> ⚠️ Após aplicar, **valide** abrindo um PR de teste — se o merge button ficar bloqueado por motivo inesperado, ajuste as regras antes de fechar todos os mantenedores fora.

---

## 3. GitHub Discussions

Caminho por repositório: **`Settings → General → Features → Discussions`** → ✅ Enable.

Recomenda-se ativar Discussions em:

- ✅ `gateway-nacional` — debates de arquitetura, novos providers, RFCs, dúvidas técnicas abertas.
- ✅ `gateway-nacional-web` — propostas de UX/UI, conteúdo da documentação.
- ❌ `.github` — não ativar; este repo é apenas governança.

### Categorias sugeridas (cada uma com ícone próprio)

| Categoria | Formato | Propósito |
|---|---|---|
| 📣 **Announcements** | Apenas mantenedores postam | Releases, deprecation notices, eventos. |
| 🗳️ **RFCs / Propostas Arquiteturais** | Discussion | Discussão estruturada antes de virar Issue. |
| 🙋 **Perguntas e Suporte** | Q&A | Dúvidas de uso. Marcar resposta aceita. |
| 💡 **Ideias** | Discussion | Brainstorming antes de virar feature request. |
| 📚 **Compartilhamento** | Discussion | Casos de uso, integrações, posts da comunidade. |
| 🤝 **Boas-vindas / Comunidade** | Discussion | Apresentações, off-topic moderado. |

### Política

- Issues continuam sendo para **bugs e features acionáveis**.
- Dúvidas e propostas em fase inicial devem ir para Discussions — direcione automaticamente via `ISSUE_TEMPLATE/config.yml` (já configurado neste repo).
- Mantenedores devem responder à categoria **Q&A** com periodicidade ao menos semanal.

---

## 4. Dependabot — Alerts e Security Updates

Aplicar **em todos os repositórios**.

### 4.1 Habilitar alerts (org-wide)

Caminho: **`https://github.com/organizations/CerneBR/settings/security_analysis`**

Ative globalmente, com **opção de aplicar a repositórios futuros**:

- ✅ **Dependabot alerts**
- ✅ **Dependabot security updates** (cria PRs automáticos com correções)
- ✅ **Dependabot version updates** (lido do `dependabot.yml` em cada repo)
- ✅ **Grouped security updates**

### 4.2 Arquivo `dependabot.yml`

O template canônico está em [`/.github/dependabot.yml`](../.github/dependabot.yml) **deste** repositório `.github`.

> ⚠️ **Importante.** O Dependabot lê o arquivo **do repositório alvo**, não da org `.github`. Portanto, **copie** o arquivo (ajustado por stack) para `.github/dependabot.yml` dentro de cada repositório:
>
> - `CerneBR/gateway-nacional` → manter blocos `maven`, `github-actions`, `docker`.
> - `CerneBR/gateway-nacional-web` → manter blocos `npm`, `github-actions`.

### 4.3 Política de mesclagem

- PRs do Dependabot seguem o **mesmo fluxo de review** dos demais (branch protection se aplica).
- Patches de **security updates** são prioridade — meta de **24 horas** para review.
- Atualizações **major** são deliberadamente ignoradas pelo template e devem ser feitas manualmente, em PRs dedicados, após avaliação de breaking changes.

---

## 5. Code scanning e Secret scanning

Caminho org-wide: **`Settings → Code security and analysis`**.

### 5.1 Secret scanning

- ✅ **Secret scanning** — detecta tokens vazados em commits/PRs.
- ✅ **Push protection** — bloqueia commits que contenham segredos antes de chegar ao GitHub.
- ✅ **Validity checks** — confirma se tokens detectados ainda estão ativos.

### 5.2 Code scanning (CodeQL)

Ative o **default setup** do CodeQL em ambos os repositórios principais:

- `gateway-nacional` → linguagem **Java**.
- `gateway-nacional-web` → linguagem **JavaScript / TypeScript**.

Recomenda-se rodar em `push` para `main` e em todo `pull_request`.

### 5.3 Private Vulnerability Reporting

Ative em **todos** os repositórios públicos. Permite que pesquisadores externos reportem vulnerabilidades de forma privada via aba **Security → Report a vulnerability**, alinhado ao [`SECURITY.md`](../SECURITY.md).

---

## 6. Configurações gerais de segurança da org

Caminho: **`https://github.com/organizations/CerneBR/settings/security`**

| Configuração | Valor recomendado |
|---|---|
| **Two-factor authentication required** | ✅ **Obrigatório para todos os membros.** Sem 2FA, sem acesso. |
| **SSO / SAML** (planos Enterprise) | Ativar quando aplicável, integrando com IdP corporativo. |
| **IP allow list** | Avaliar para reduzir superfície administrativa. |
| **OAuth app access** | Restringir a lista de apps OAuth permitidos. |
| **Verified domains** | Verificar `cernebr.dev.br` para reforçar identidade pública. |
| **Member privileges → Base permissions** | **Read** apenas. Permissões maiores via Teams. |
| **Repository creation** | Restringir a Owners/Admins. |
| **Repository deletion / transfer** | Restringir a Owners. |
| **Default branch name** | `main` (já é o padrão). |

---

## 7. Equipes recomendadas (Teams)

Criar em **`Settings → Teams`**:

| Team | Permissão padrão | Membros |
|---|---|---|
| `@CerneBR/owners` | Admin (implícito) | Founders / Owners da organização. |
| `@CerneBR/mantenedores` | Write em todos os repos | Mantenedores principais com poder de merge. |
| `@CerneBR/mantenedores-backend` | Write em `gateway-nacional` | Especialistas Java/Spring. |
| `@CerneBR/mantenedores-frontend` | Write em `gateway-nacional-web` | Especialistas Next.js/React. |
| `@CerneBR/security` | Triage em todos os repos | Recebe alertas e PRs do Dependabot, triagem de Security Advisories. |
| `@CerneBR/community` | Triage em todos os repos | Modera Discussions, faz triagem inicial de Issues. |

### CODEOWNERS

Em cada repositório, adicionar `.github/CODEOWNERS` com mapeamento mínimo:

```text
# gateway-nacional
*                                          @CerneBR/mantenedores-backend
/src/main/java/br/com/cernebr/**/saude/    @CerneBR/mantenedores-backend @CerneBR/security
/src/main/java/br/com/cernebr/**/placa/    @CerneBR/mantenedores-backend @CerneBR/security
/.github/                                  @CerneBR/owners

# gateway-nacional-web
*                                          @CerneBR/mantenedores-frontend
/.github/                                  @CerneBR/owners
```

---

## Checklist final — Aplique nesta ordem

- [ ] 1. Subir o repositório `.github` com todos os arquivos versionados (este repo).
- [ ] 2. Configurar perfil da org (bio, URL, avatar, e-mail).
- [ ] 3. Fixar `gateway-nacional` e `gateway-nacional-web` na overview.
- [ ] 4. Criar Teams e atribuir membros.
- [ ] 5. Forçar 2FA na org.
- [ ] 6. Ativar Dependabot (alerts + security updates + version updates).
- [ ] 7. Ativar Secret Scanning + Push Protection.
- [ ] 8. Ativar CodeQL nos dois repos principais.
- [ ] 9. Ativar Private Vulnerability Reporting em todos os repos.
- [ ] 10. Aplicar Branch Protection na `main` de cada repo.
- [ ] 11. Ativar Discussions em `gateway-nacional` (e `gateway-nacional-web` se desejado).
- [ ] 12. Adicionar `CODEOWNERS` em cada repo.
- [ ] 13. Copiar `dependabot.yml` para cada repo afetado.
- [ ] 14. Validar com um PR de teste que o pipeline está funcionando ponta-a-ponta.

---

> 📌 **Versionamento deste guia.** Este documento vive sob `docs/ORG_SETTINGS_GUIDE.md` no repo `.github` da CerneBR. Toda mudança em política ou processo deve ser feita via PR — inclusive este guia. A mensagem de commit deve seguir o padrão Conventional Commits, escopo `docs(governance)`.
