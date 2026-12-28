# Milsaca — Validação de alterações em staging

Guia público de boas práticas; não substitui os procedimentos operacionais do responsável pelo ambiente.

## Antes de aplicar

1. Use um projeto isolado autorizado, sem dados pessoais ou comerciais reais.
2. Revise as migrations, as dependências entre elas, o histórico do ambiente e o impacto nas versões dos clientes.
3. Faça backup e prepare um plano de restauração antes de qualquer operação com impacto em dados.
4. Execute lint, type-check, testes locais e valide as alterações com o mantenedor.

## Validação

- Teste fluxos relevantes com fixtures ou registros fictícios.
- Verifique isolamento de organizações e papéis, integridade dos estados e compatibilidade das APIs.
- Regenere tipos após alterações de schema, quando aplicável, e rode os testes novamente.
- Registre resultados e encaminhe falhas ou achados sensíveis por canal autorizado.

A ordem exata de execução, estado das migrations aplicadas, consultas de diagnóstico com dados reais, procedimentos de rollback e credenciais de ambientes reais devem ser tratados em runbooks privados e aprovados. Veja [convenção de migrations](convencao-migrations.md) e [guia de contribuição](../../CONTRIBUTING.md). Não execute alterações em produção usando este guia genérico.
