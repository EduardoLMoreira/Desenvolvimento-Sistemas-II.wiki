# TG1 - Cenário de negócio, concepção e modelo de caso de uso (Oficina Mecânica)

> Projeto: **Sistema de Controle de Manutenção de Veículos (SCMV)** — Oficina Mecânica

---

## 1) Cenário de negócio / Concepção

### 1.1 Problema / Oportunidade
- **Baixa rastreabilidade** das ordens de serviço (OS), peças utilizadas e horas trabalhadas.
- **Atrasos** por falta de peças e comunicação ineficiente com clientes e fornecedores.
- **Dificuldade de precificação** e **erros de orçamento** por falta de histórico confiável.
- **Falta de visibilidade gerencial** (indicadores de produtividade, margem por serviço, SLA de entrega).
- Oportunidade: **digitalizar o fluxo ponta a ponta** (agendamento → diagnóstico → orçamento → execução → faturamento → entrega), reduzindo custos, prazos e retrabalho.

### 1.2 Justificativa
- Aumento de **eficiência operacional** e **lucratividade** com controle de OS e estoque.
- **Melhora da experiência do cliente** com status em tempo real e aprovação digital do orçamento.
- **Dados confiáveis** para decisões (compras, promoções, contratação).
- **Conformidade** com LGPD (tratamento de dados pessoais) e requisitos fiscais.

### 1.3 Descrição sucinta do produto (SCMV)
- Aplicação web (e opcionalmente mobile) para **gestão de oficina mecânica**:
  - Agendamento, check-in e diagnóstico do veículo.
  - Geração e **aprovação digital de orçamento** (cliente).
  - Emissão e acompanhamento de **OS**, registro de serviços e peças.
  - **Controle de estoque**, requisições e integração com fornecedores.
  - **Faturamento e recebimento** (integração com meios de pagamento).
  - **Notificações** e **status** para o cliente (e-mail/SMS/WhatsApp*).
  - Relatórios gerenciais e histórico por cliente/veículo.
  - *Obs.: Canais dependem de integrações selecionadas.

### 1.4 Clientes, usuários e envolvidos
- **Cliente (Pessoa Física / Frotista)**: solicita, aprova orçamento, acompanha status e paga.
- **Atendente/Recepção**: agenda, realiza check-in, abre OS, comunica o cliente.
- **Mecânico**: registra diagnóstico, serviços executados e horas.
- **Chefe de Oficina**: prioriza filas, aprova OS, monitora SLA.
- **Almoxarifado**: controla estoque, atende requisições, recebe compras.
- **Financeiro/ Caixa**: emite fatura, registra recebimento, concilia.
- **Fornecedor**: fornece peças sob demanda e integra cotações/entregas.
- **Gerente/Proprietário**: acompanha indicadores e define preços/pacotes.
- **TI/Admin**: parametriza sistema, perfis de acesso e integrações.

### 1.5 Critérios de qualidade (requisitos não funcionais)
- **Disponibilidade**: ≥ 99,5% em horário comercial.
- **Desempenho**: páginas principais ≤ 2s em 95% das requisições; busca OS ≤ 3s.
- **Segurança/Privacidade**: autenticação com MFA opcional, perfis por papel, **LGPD** (consentimento, finalidade, retenção).
- **Usabilidade**: fluxo de OS em até 5 cliques; responsivo (desktop/tablet).
- **Auditabilidade**: trilhas de auditoria por OS (quem/ quando/ o quê).
- **Escalabilidade**: suportar crescimento linear de usuários/OS/mês.
- **Interoperabilidade**: APIs REST para pagamentos, notas e fornecedores.
- **Manutenibilidade**: cobertura de testes ≥ 70%; CI/CD; logs estruturados.
---
## 2) Modelo de caso de uso

### 2.1 Casos de uso por ator
| Ator | Casos de Uso |
|---|---|
| **Cliente** | UC01 Agendar serviço; UC04 Aprovar orçamento; UC10 Pagar fatura; UC11 Retirar veículo; UC13 Consultar histórico |
| **Atendente** | UC01 Agendar serviço; UC02 Check-in do veículo; UC03 Gerar orçamento; UC05 Emitir OS; UC08 Atualizar status; UC09 Notificar cliente; UC10 Faturar e receber |
| **Mecânico** | UC06 Registrar serviços realizados; UC07 Solicitar peças/estoque; UC08 Atualizar status |
| **Chefe de Oficina** | UC05 Emitir/autorizar OS; UC12 Gerar relatórios |
| **Almoxarifado** | UC07 Atender requisição de peças; UC14 Manter cadastro/estoque |
| **Financeiro** | UC10 Faturar/receber; UC12 Relatórios financeiros |
| **Fornecedor** | UC15 Atender pedidos de compra (integração) |
| **Admin/TI** | UC16 Gerenciar usuários e perfis; UC17 Parametrizar serviços/tabelas |

### 2.2 Descrição resumida dos casos de uso
| ID  | Nome            | Caso de uso resumido |
|-----|-----------------|----------------------|
| UC01| Agendar serviço | **Cliente** agenda um serviço informando dados do veículo e data; o **Sistema** registra a solicitação. |
| UC02| Check-in veículo| **Atendente** registra a chegada do veículo; o **Sistema** armazena quilometragem e observações. |
| UC03| Gerar orçamento | **Atendente** solicita cálculo do serviço; o **Sistema** gera proposta com serviços, peças e prazo. |
| UC04| Aprovar orçamento| **Cliente** avalia a proposta enviada; o **Sistema** registra aprovação, solicitação de ajuste ou recusa. |
| UC05| Emitir OS       | **Chefe de Oficina** confirma orçamento aprovado; o **Sistema** cria a Ordem de Serviço. |
| UC06| Registrar serviços | **Mecânico** registra serviços e horas executadas; o **Sistema** atualiza a OS. |
| UC07| Solicitar/Atender peças | **Mecânico** solicita peças; o **Sistema** envia requisição ao almoxarife que atende e atualiza estoque. |
| UC08| Atualizar status | **Mecânico/Atendente** atualiza o andamento da OS; o **Sistema** notifica o cliente. |
| UC09| Notificar cliente| **Atendente/Sistema** envia notificações de status; o **Sistema** grava histórico. |
| UC10| Faturar/Receber pagamento | **Atendente/Cliente** realiza pagamento; o **Sistema** registra recebimento e integra com gateway. |
| UC11| Entregar veículo | **Cliente** retira veículo; o **Sistema** encerra e arquiva a OS. |
| UC12| Relatórios      | **Chefe/Financeiro** solicita relatórios; o **Sistema** gera indicadores. |
| UC13| Consultar histórico | **Cliente** consulta histórico do veículo; o **Sistema** apresenta registros. |
| UC14| Manter estoque  | **Almoxarifado** registra entradas/saídas; o **Sistema** mantém níveis e alerta mínimos. |
| UC16| Gerenciar usuários | **Admin/TI** cria e altera perfis; o **Sistema** aplica permissões. |
| UC17| Parametrizar sistema | **Admin/TI** ajusta parâmetros (tempos, preços); o **Sistema** aplica e persiste configurações. |

### 2.3 Especificação detalhada — UC04 (Aprovar orçamento)

**Objetivo:** Registrar oficialmente a aprovação do orçamento pelo cliente e disparar a emissão da OS.
**Atores:** Cliente (primário), Atendente (suporte), Sistema.
**Pré-condição:** Um Orçamento (objeto do Domínio - TG2) deve ter sido gerado (via UC03) e seu status deve ser 'Pendente de Aprovação' no sistema. O Cliente recebeu um link de acesso ou notificação.

| Cliente/Ator | Sistema |
-- | --
| 1. Cliente acessa o orçamento (via link seguro ou área autenticada). | 2. **Sistema** valida o acesso, consulta o **Repositório** (TG6), recupera o objeto **Orçamento** (TG2) e exibe o orçamento detalhado (serviços, peças, valor total e prazo) na **UI** (TG5).|
|3. Cliente revisa itens, preço e prazo. | |
|4. Cliente clica em **Aprovar Orçamento**. | 5. **Sistema** (via **Controller**/TG4) recebe a requisição, e verifica a **validade** do orçamento (RNF).|
| | 6. **Sistema** registra a aprovação no objeto (**Domínio**) e persiste a alteração no **Repositório** (TG6), marcando o orçamento como 'Aprovado'.|
| | 7. **Sistema** envia a confirmação de aprovação por e-mail/SMS ao Cliente.|
| | 8. **Sistema** aciona o fluxo de emissão da OS.|
|Ponto de inclusão: o passo 8 **inclui UC05 – Emitir OS**. (UC04 → UC05 : <<include>>). | |

**Fluxos alternativos**

| ID | Descrição |
-- | --
|**A1. — Cliente solicita ajuste:** | Cliente indica alterações → **Sistema** registra a requisição de ajuste e marca o orçamento como “Em revisão”, notificando o Atendente.|
|**A2. — Orçamento expirado:** | Se validade vencida (Passo 5) → **Sistema** bloqueia a aprovação e notifica o Cliente para entrar em contato com o Atendente para um novo orçamento.|

**Fluxos de exceção**

| ID | Descrição |
-- | --
|**E1. — Falha de Persistência:** | Se o **Sistema** falhar ao salvar a aprovação (Passo 6) → **Sistema** reverte o estado, exibe erro ao Cliente e dispara um alerta de falha no logging (Infraestrutura/TG5).|
|**E2. — Acesso Inválido: **| Se a validação no Passo 2 falhar → **Sistema** informa erro ('Acesso não autorizado') e encerra a interação|

### 2.4 Diagrama de Caso de Uso

<img width="956" height="776" alt="caso-uso" src="https://github.com/user-attachments/assets/e8361de3-5837-4614-95b9-d9ba77274e66" />