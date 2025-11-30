## Modelo de Domínio:

<img width="1020" height="191" alt="image" src="https://github.com/user-attachments/assets/106edb6d-0751-4101-979c-be3cf3e3b4c8" />

## Prototipação:
### Tela Login
| Elemento Principal | Funcionalidade | Prototipo |
|---|---|---|
| **Campos de Credenciais** | Usuário (ou E-mail/Login) e Senha. Elementos para a autenticação do usuário. ||
| **Botão "Entrar"** | Aciona o processo de autenticação (RNF de Segurança) e, se bem-sucedido, direciona para a Tela Inicial. |<img width="310" height="360" alt="image" src="https://github.com/user-attachments/assets/08bd4878-6f6c-41bf-bac6-43325784e415" />|
| **Botão "Esqueci minha senha"** | Permite ao usuário recuperar acesso, geralmente via e-mail (função de suporte à segurança). ||

### Tela Inicial
| Elemento Principal | Funcionalidade | Prototipo |
|---|---|---|
| **Menu de Navegação** | Acesso rápido a módulos principais: Ordem de Serviço, Clientes, Pagamentos, Relatórios e Cadastro (Geral). ||
| **Cards de Indicadores** | Exibição de KPIs (Key Performance Indicators), como: Total de OS em Aberto, Faturamento do Mês, Próximos Agendamentos. Atende à necessidade de visibilidade gerencial (TG1). |<img width="310" height="360" alt="image" src="https://github.com/user-attachments/assets/979ca213-3b62-46f0-96d1-c950d377f9b9" />|
| **Notificações/Alertas** | Exibição de alertas de Estoque Mínimo (UC14) ou de OS com SLA (Prazo) de Entrega expirando. ||

### Tela de Clientes
| Elemento Principal | Funcionalidade | Prototipo |
|---|---|---|
| **Campo de Busca** | Permite a pesquisa rápida por Nome, CPF/CNPJ ou Placa do Veículo. Atende ao requisito de Busca Rápida (Desempenho). ||
| **Tabela de Clientes** | Lista os clientes com informações resumidas. Ao clicar, direciona para a visualização/edição detalhada do cliente. |<img width="310" height="360" alt="image" src="https://github.com/user-attachments/assets/68acacbd-fe06-4ffd-90af-459914e9d275" />|
| **Acesso ao Histórico** | Link ou botão para visualizar o Histórico de Veículo/Cliente (UC13) e todas as OSs relacionadas. ||

### Tela de Ordem de Serviço
| Elemento Principal | Funcionalidade | Prototipo |
|---|---|---|
| **Detalhes da OS e Status** | Exibe o ID e o Status (Em Andamento, Aguardando Peças, etc.). O Mecânico/Atendente utiliza este campo para Atualizar Status (UC08). ||
| **Itens de Serviço/Peças** | Tabela que detalha as Linhas de Item da OS. Permite ao Mecânico registrar os serviços executados (UC06). |<img width="310" height="360" alt="image" src="https://github.com/user-attachments/assets/14a34e9b-415c-48d0-ac35-1725e86cb34e" />|
| **Aprovação Digital** | Indica se o Orçamento (UC04) foi Aprovado pelo Cliente antes da emissão da OS (UC05). ||

### Tela de Pagamento
| Elemento Principal | Funcionalidade | Prototipo |
|---|---|---|
| **Resumo da Fatura** | Exibe o valor total da OS Finalizada (incluindo peças, serviços e impostos), pronto para o faturamento. ||
| **Seleção do Meio de Pagamento** | Permite registrar o tipo de recebimento (Cartão, Pix, Dinheiro, etc.). Aciona a Integração com Meios de Pagamento (RNF de Interoperabilidade). |<img width="310" height="360" alt="image" src="https://github.com/user-attachments/assets/b723f21b-0e95-4aeb-a01f-39fa2ce452ae" />|
| **Geração de Nota Fiscal** | Link para a emissão da NFe (Requisito Fiscal). ||
