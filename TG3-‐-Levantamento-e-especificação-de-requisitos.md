## 1) Levantamento de requisitos
### 1.1 Contexto
O levantamento de requisitos foi desenvolvido com base nos artefatos das etapas anteriores **TG1** e **TG2**.
Cada funcionalidade e restrição foi identificada a partir do cenário de negócio e consolidada neste documento.

**Fontes utilizadas:**
- Modelo de Domínio (TG2)
- Prototipação de Telas (TG2)
- Casos de Uso e Atores (TG1)
- Feedback docente

### 1.2 Objetivo
Formalizar os **requisitos funcionais**, **não funcionais** e **regras de negócio** do Sistema de Controle de Manutenção de Veículos (SCMV), que servirá de base para as etapas de implementação e testes.
---
## 2) Especificação de requisitos

### 2.1 Histórico de revisões
Versão | Data | Descrição | Autor
-- | -- | -- | --
1.0 | 02/11/2025 | Primeira versão da especificação de requisitos | Grupo Desenvolvimento de Sistemas II
1.1 | — | Ajustes após revisão docente | —

### 2.2 Introdução
O sistema SCMV (Sistema de Controle de Manutenção de Veículos) tem como objetivo gerenciar o fluxo completo de manutenção em uma oficina mecânica — do agendamento ao faturamento.
Este documento apresenta os requisitos levantados, organizados em três grupos:

- **Requisitos Funcionais (RF):** descrevem o que o sistema deve fazer;
- **Requisitos Não Funcionais (RNF):** especificam como o sistema deve se comportar;
- **Regras de Negócio (RN):** definem políticas e restrições operacionais.
---
## 3) Requisitos funcionais
|ID | Requisito Funcional | Descrição|
|-- | -- | --|
|RF01 | Cadastro de Cliente | O sistema deve permitir cadastrar, editar e excluir clientes.|
|RF02 | Cadastro de Veículo | O sistema deve permitir o cadastro de veículos vinculados a clientes.|
|RF03 | Criação de Ordem de Serviço | O sistema deve permitir registrar uma nova OS, vinculando cliente, veículo, serviços e peças.|
|RF04 | Consulta de OS | O sistema deve listar e permitir filtrar ordens de serviço por status e cliente.|
|RF05 | Atualização de Status | O sistema deve permitir que o funcionário atualize o status da OS (em andamento, concluída, aguardando pagamento).|
|RF06 | Controle de Pagamento | O sistema deve registrar pagamentos e gerar comprovantes.|
|RF07 | Cadastro de Funcionários | O sistema deve permitir o gerenciamento de funcionários.|
|RF08 | Login e Controle de Acesso | O sistema deve permitir autenticação de usuários e controle por perfil.|
|RF09 | Emissão de Relatórios | O sistema deve gerar relatórios de produtividade, faturamento e estoque.|
|RF10 | Notificação de Cliente | O sistema deve notificar o cliente sobre o status da OS e a conclusão do serviço.|
---
## 4) Requisitos não funcionais
### 4.1 Segurança
- O sistema deve exigir autenticação de usuário (login/senha).
- As senhas devem ser criptografadas.
- Perfis de acesso devem ser diferenciados (administrador, funcionário, cliente).

### 4.2 Usabilidade
- Interface intuitiva e responsiva (desktop e mobile).
- O fluxo de emissão de OS deve ocorrer em até 5 cliques.
- Mensagens de erro e confirmação devem ser claras e objetivas.

### 4.3 Desempenho
- Tempo de resposta inferior a 3 segundos por operação comum.
- O sistema deve suportar até 50 usuários simultâneos sem degradação perceptível.

### 4.4 Confiabilidade
- O sistema deve possuir mecanismo de backup automático diário.
- Em caso de falha, deve restaurar os dados da última execução com sucesso.

### 4.5 Portabilidade
- Compatível com navegadores modernos (Chrome, Edge, Firefox).
- Estrutura desenvolvida em arquitetura web responsiva.
---
## 5) Regras de negócio
|ID | Regra de Negócio | Descrição|
|-- | -- | --|
|RN01 | Associação Cliente–Veículo | Cada cliente deve ter ao menos um veículo cadastrado para abrir uma OS.|
|RN02 | Emissão de OS | Uma OS só pode ser emitida após a aprovação do orçamento.|
|RN03 | Pagamento condicionado | O pagamento só pode ser registrado se a OS estiver “Concluída”.|
|RN04 | Controle de Peças | Peças utilizadas devem estar vinculadas a um fornecedor cadastrado.|
|RN05 | Permissões | Somente o administrador pode excluir registros do sistema.|
|RN06 | Execução de Serviços | Cada serviço é executado por apenas um funcionário por vez.|
---
## 6) Critérios de qualidade (requisitos não funcionais)
- **Disponibilidade:** ≥ 99,5% no horário comercial.
- **Desempenho:** resposta ≤ 3s em 95% das requisições.
- **Segurança:** autenticação por senha e perfis por papel.
- **Privacidade:** conformidade com a **LGPD**
- **Usabilidade:** navegação simples e responsiva.
- **Escalabilidade:** permitir expansão modular e crescimento linear de dados.
- **Manutenibilidade:** código documentado, versionado e testado.