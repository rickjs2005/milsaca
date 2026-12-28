# Deploy do Milsaca na Vercel

> Guia operacional pra importar o monorepo do MilSaca como projeto Vercel
> e colocar a versão web no ar. Mobile (Expo) é tratado separadamente
> via EAS (não coberto aqui).

## 1. Projeto correto pra importar

- **Repositório:** `github.com/rickjs2005/milsaca`
- **Branch de produção:** escolha a branch aprovada pelo mantenedor.
- **Framework Preset:** Next.js
- **Tipo:** Monorepo (Turborepo + pnpm)

## 2. Configuração na Vercel

Em **Project Settings → General**, configure:

| Campo | Valor |
|---|---|
| **Root Directory** | `apps/web` |
| **Framework Preset** | Next.js |
| **Build Command** | `cd ../.. && pnpm install --frozen-lockfile && pnpm --filter @milsaca/web build` |
| **Output Directory** | `.next` (default do Next; deixa em branco) |
| **Install Command** | `cd ../.. && pnpm install --frozen-lockfile` |
| **Development Command** | (vazio) |
| **Node.js Version** | 22.x |

> **Por que `cd ../..` no install/build:** o `pnpm-workspace.yaml` está
> na raiz do monorepo; sem o cd o pnpm não acha os packages internos
> (`@milsaca/db`, `@milsaca/types`, `@milsaca/ui`, `@milsaca/cob`).
>
> Alternativa mais robusta: criar `vercel.json` na raiz declarando
> isso explicitamente (deixei pra depois pra não fixar opinião
> prematuramente).

## 3. Variáveis de ambiente obrigatórias

Configure em **Project Settings → Environment Variables**. Use credenciais independentes por ambiente (Production, Preview e Development), sem compartilhar segredos de produção com previews.

| Variável | Tipo | Valor |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Plain | `https://<projeto-de-teste>.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Plain | `sb_publishable_...` (dashboard Supabase → Settings → API) |
| `SUPABASE_SECRET_KEY` | **Sensitive** | `sb_secret_...` (mesma seção do dashboard) |
| `NEXT_PUBLIC_SITE_URL` | Plain | `https://<seu-dominio>` (ou URL do deploy preview pra ambientes de preview) |

### Opcionais

| Variável | Função |
|---|---|
| `LEAD_IP_SALT` | Hash IP em `/api/leads/whatsapp` (LGPD). Gere com `openssl rand -hex 32`. Sensitive. |
| `NEXT_PUBLIC_WHATSAPP_CONTATO` | Número do suporte mostrado na home pública |

## 4. Configurar Supabase pra produção

Estes passos são **no dashboard do Supabase**, não na Vercel:

1. **Authentication → URL Configuration**
   - Site URL: `https://<seu-dominio>`
   - Redirect URLs: adicionar
     - `https://<seu-dominio>/auth/callback`
     - `https://<seu-dominio>/redefinir-senha`
     - `https://<preview-autorizado>.example.invalid` (exemplo, configure a URL exata do seu ambiente)

2. **Authentication → Email Templates**
   - "Confirm signup" — texto pt-BR
   - "Reset password" — texto pt-BR (já existente)
   - Templates antigos de Magic link podem ficar como estão (descontinuamos OTP)

3. **Authentication → Providers → Email**
   - "Confirm email" — decidir se exige (recomendado: sim em prod)
   - "Secure email change" — sim
   - "Mailer OTP length" — 6 (legado; não afeta senha)

4. **SMTP custom (recomendado pra produção)**
   - Em **Settings → Auth → SMTP**, configurar Resend, SendGrid ou similar
   - Sem SMTP custom, Supabase usa servidor próprio com baixo deliverability

5. **Edge function `sync-cotacoes`**
   - Confirmar a versão da edge function no ambiente autorizado, seguindo os controles de autenticação do projeto.
   - Confirmar cron agendado no ambiente autorizado.
   - Configurar secrets no gerenciador do ambiente, nunca no código.

## 5. Domínio personalizado

Em **Project Settings → Domains**:

1. Adicionar o domínio autorizado para o ambiente.
2. Configurar DNS conforme as instruções oficiais da plataforma de hospedagem.
3. Aguardar emissão do certificado (segundos a minutos)
4. **Atualizar `NEXT_PUBLIC_SITE_URL`** pra novo domínio
5. **Atualizar redirect URLs no Supabase** (passo 4.1)

## 6. Primeiro deploy

1. Importar repo na Vercel: `https://vercel.com/new`
2. Selecionar a branch aprovada pelo mantenedor
3. Aplicar todas as configs acima
4. Clicar Deploy
5. Aguardar build (~3 min na primeira vez por causa de install limpo)

## 7. Checklist pós-deploy

Após o build verde, rodar smoke manual no domínio (vide
`checklist-smoke-producao.md`).

## 8. Validação e diagnóstico

Consulte o [checklist pós-deploy](checklist-smoke-producao.md) em um ambiente autorizado. Em caso de falhas no build, confira o workspace pnpm, variáveis de ambiente e configuração Next.js. Dados de contas, configurações efetivas de produção e diagnósticos internos devem ser tratados em documentação restrita.
