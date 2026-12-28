# Milsaca — Resumo da documentação

A documentação pública reúne arquitetura, instruções de desenvolvimento e convenções de contribuição. Informações operacionais de ambientes reais, registros de sessão e planejamento interno devem ser mantidos em documentação privada com acesso autorizado.

## Mapa

| Documento | Finalidade |
| --- | --- |
| [README](../README.md) | Visão do produto, setup e comandos |
| [CONTRIBUTING](../CONTRIBUTING.md) | Fluxo de contribuição e testes |
| [Arquitetura](ARQUITETURA.md) | Camadas, domínio e modelo de dados |
| [Migrations](milsaca/convencao-migrations.md) | Convenções e compatibilidade |
| [Deploy web](milsaca/deploy-vercel.md) | Configuração genérica da aplicação |
| [Deploy mobile](milsaca/deploy-mobile-eas.md) | Build e distribuição |
| [Segurança e operação](milsaca/backup-retencao.md) | Boas práticas de continuidade |

## Quick start

No PowerShell, execute na raiz do clone:

```powershell
pnpm install
Copy-Item apps/web/.env.example apps/web/.env.local
# Preencha as variáveis com chaves de um ambiente de desenvolvimento autorizado.
pnpm dev:web
```

Veja os pré-requisitos e o restante da configuração no [README](../README.md). Nunca use credenciais compartilhadas de produção como exemplo.
