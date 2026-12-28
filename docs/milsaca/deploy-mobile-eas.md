# Deploy do Milsaca Mobile via EAS Build

> Guia operacional pra distribuir o app Milsaca (Expo SDK 54) via
> EAS Build pro TestFlight (iOS) e Play Console Internal (Android).
>
> **Pré-requisitos**: assets binários em `apps/mobile/assets/` (vide
> `BRIEF.md` lá) + contas dos passos abaixo.

## 1. Contas necessárias

Use contas Expo, Apple Developer e Google Play Console autorizadas conforme a plataforma de distribuição. Consulte as condições comerciais oficiais dos serviços antes de contratar. Pré-visualizações e builds de teste devem usar canais autorizados.

## 2. Setup inicial (uma única vez)

### 2.1 Login no EAS CLI

```bash
cd apps/mobile
npx eas-cli login
```

### 2.2 Inicializar projeto

```bash
cd apps/mobile
npx eas-cli init
```

O EAS configura o identificador do projeto. Use o projeto autorizado e não publique identificadores de contas privadas nem credenciais.

### 2.3 Configurar credenciais Apple (somente iOS)

```bash
cd apps/mobile
npx eas-cli credentials
# Escolha: iOS → All builds → Set up build credentials
# EAS gerencia certificado, provisioning profile e push key automaticamente
```

### 2.4 Configurar credenciais Android (somente Android)

EAS gera keystore automaticamente no primeiro build. Para Play Console,
após o primeiro build de produção, exporte o `service-account.json`
do Google Cloud e configure em `eas.json` → `submit.production.android.serviceAccountKeyPath`.

## 3. Builds

### 3.1 Build preview (interno, sem store)

```bash
pnpm --filter @milsaca/mobile build:preview
# ou só Android:
pnpm --filter @milsaca/mobile build:preview:android
```

EAS faz build na nuvem (~10-20min). No fim, mostra **link de download**
do `.apk` (Android) ou `.ipa` (iOS — requer device registrado em Apple
Developer).

Distribua prévias apenas a destinatários autorizados.

### 3.2 Build produção (pra stores)

```bash
pnpm --filter @milsaca/mobile build:production
```

Auto-incrementa `versionCode` / `buildNumber`. Gera `.aab` (Android App
Bundle) e `.ipa`. Aguarde build verde.

### 3.3 Submeter

```bash
# Android (Play Console internal track)
pnpm --filter @milsaca/mobile submit:android

# iOS (TestFlight)
pnpm --filter @milsaca/mobile submit:ios
```

Primeiro submit precisa criar listing manualmente na console (nome,
descrição, screenshots, política de privacidade). Após isso, submits
seguintes vão diretos pra mesma listagem.

## 4. Atualizações OTA (futuro)

EAS Update permite hotfix em JS sem novo build. Configurar:

```bash
cd apps/mobile
npx eas-cli update:configure
```

Confira a configuração efetiva do seu projeto antes de usar atualizações OTA.

## 5. Checklist pré-build

- [ ] Assets em `apps/mobile/assets/` (`icon.png`, `adaptive-icon.png`, `splash.png`, `favicon.png`)
- [ ] `app.json` aponta pros 4 assets corretamente (já configurado)
- [ ] `extra.eas.projectId` preenchido (via `eas init`)
- [ ] `version` no `app.json` está correto
- [ ] `.env.local` mobile tem `EXPO_PUBLIC_SUPABASE_URL` e `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` do ambiente de build autorizado
- [ ] `pnpm -F @milsaca/mobile lint` passa
- [ ] `pnpm -F @milsaca/mobile type-check` passa
- [ ] `pnpm -F @milsaca/mobile dev` abre no Expo Go sem erro

## 6. Variáveis de ambiente em produção

Diferente da Vercel, **as envs do mobile entram no bundle**. Configure:

### Opção A — Build secrets via EAS

```bash
eas secret:create --scope project --name EXPO_PUBLIC_SUPABASE_URL --value "https://<projeto-de-teste>.supabase.co"
eas secret:create --scope project --name EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY --value "sb_publishable_..."
```

### Opção B — `.env.production` no projeto mobile

Não recomendado pra produção (lê do disco no momento do build), mas
serve pra dev.

> **Nunca** colocar `SUPABASE_SECRET_KEY` no mobile. Mobile só usa
> chave publishable.

## 7. Deep links

`scheme: milsaca` já configurado. URL `milsaca://entrar` abre o app
direto na tela de login (quando instalado). Pra Supabase mandar reset
de senha pelo mobile:

1. Supabase Dashboard → Auth → URL Configuration → Redirect URLs
2. Adicionar `milsaca://redefinir-senha`
3. Valide o tratamento de deep links e autenticação no ambiente de teste antes da distribuição.

## 8. Troubleshooting

| Sintoma | Causa | Fix |
|---|---|---|
| `Project ID is required` | Faltou `eas init` | Rodar `eas init` em `apps/mobile/` |
| Build falha "Asset not found" | Falta arquivo em `apps/mobile/assets/` | Vide `BRIEF.md` |
| Build iOS falha credentials | Apple Developer não pago ou device não registrado | `eas credentials` interativo |
| App abre branco | Bundle JS quebrou — sem auth | Verificar EXPO_PUBLIC_* via `eas secret:list` |
| `--frozen-lockfile` falha no build remoto | EAS roda na raiz do monorepo automaticamente | Confirmar `eas.json` sem hacks de path |

## 9. Distribuição e operação

Confirme permissões, assinatura dos builds, privacidade e compatibilidade com o responsável pela publicação. Roadmap interno, dados das contas de distribuição, credenciais e configuração específica de lojas não fazem parte deste guia público.
