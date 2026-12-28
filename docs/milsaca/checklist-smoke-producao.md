# Checklist de validação pós-deploy — Milsaca

Checklist genérico para os mantenedores. Execute operações de teste com contas autorizadas e preferencialmente em ambiente isolado. Não use dados de clientes nem credenciais reais em exemplos públicos.

- [ ] Build concluído e verificações automatizadas aprovadas.
- [ ] Página inicial, navegação, páginas públicas e acessibilidade verificadas.
- [ ] Fluxos de cadastro, autenticação, logout e recuperação testados com contas de teste.
- [ ] Funcionalidades principais validadas para os papéis previstos no produto.
- [ ] Isolamento de dados e permissões verificados em ambiente de teste.
- [ ] Formulários validam entradas e apresentam mensagens acessíveis.
- [ ] Integrações e notificações verificadas com destinatários de teste, sem enviar a clientes.
- [ ] Monitoramento e indicadores técnicos revistos sem expor dados privados.
- [ ] Plano de rollback e recuperação revisado com os responsáveis.

Detalhes de contas, controles internos específicos, consultas de diagnóstico, resultados não públicos e procedimentos de produção não fazem parte deste guia. Veja [CONTRIBUTING](../../CONTRIBUTING.md).
