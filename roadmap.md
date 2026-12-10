# Roadmap

- [x] Dashboard: remover selo "últimos 30 dias" do card Cancelados (manter só o total)
- [x] Revisar módulo de Agenda (conferir se está tudo funcional)
- [x] Auditar e corrigir Relatórios Avançados, relatório semanal e análise de IA por tipo financeiro
- [ ] Limpar logs técnicos com mais de 90 dias — bloqueado: consultas ao Lovable Cloud excedem o tempo limite; nenhuma exclusão executada nesta tentativa.
- [x] Verificar limite de 1.000 números na Consulta de Números — consulta compartilhada sem paginação, sujeita ao limite padrão da API.
- [x] Aplicar paginação exaustiva à consulta compartilhada e testar 1.001 registros, múltiplos exatos e falha em lote posterior.
- [x] Exportar histórico comercial por ficha e produto, preservando IDs e separando valores cadastrados, cobrados e pagos.
- [x] Gerar eventos de cobranças e pagamentos sem duplicar o mesmo evento.
- [x] Gerar revisão de ambiguidades, órfãos e possíveis duplicidades, com totais por categoria.
- [x] Validar os três CSVs em UTF-8 e conferir totais sem alterar o banco.
