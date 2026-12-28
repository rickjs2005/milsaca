# Deploy contínuo (CD) — Milsaca

O repositório contém workflows de qualidade e entrega, além da possibilidade de integração Git com plataformas de hospedagem. Confira os arquivos em [workflows](../../.github/workflows/) e as configurações do seu próprio projeto antes de qualquer alteração.

## Configuração segura

- Use ambientes de desenvolvimento, preview e produção separados, com credenciais específicas de cada ambiente.
- Configure tokens pelo gerenciador de secrets da plataforma, apenas com as permissões necessárias. Nunca adicione valores reais a exemplos ou logs.
- Preserve a verificação dos testes e a aprovação do responsável antes de uma entrega em ambiente real.
- Confira [deploy web](deploy-vercel.md) e [deploy mobile](deploy-mobile-eas.md) para opções de build.

## Migrations

Não aplique alterações remotas de banco de forma automática apenas com base neste documento. Revise e valide as migrations em ambiente descartável, confira o histórico aplicado e coordene a entrega com o responsável pelo ambiente. Consulte a [convenção](convencao-migrations.md).

## Pós-deploy

Verifique o build, o estado de saúde da aplicação e fluxos principais usando contas de teste autorizadas. Detalhes de infraestrutura ativa, histórico de recuperação, configuração de secrets, comandos administrativos e runbooks de produção devem permanecer em documentação privada.
