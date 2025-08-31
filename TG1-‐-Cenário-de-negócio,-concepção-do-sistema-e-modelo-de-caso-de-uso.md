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
- **Almoxarife**: controla estoque, atende requisições, recebe compras.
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
| **Almoxarife** | UC07 Atender requisição de peças; UC14 Manter cadastro/estoque |
| **Financeiro** | UC10 Faturar/receber; UC12 Relatórios financeiros |
| **Fornecedor** | UC15 Atender pedidos de compra (integração) |
| **Admin/TI** | UC16 Gerenciar usuários e perfis; UC17 Parametrizar serviços/tabelas |

### 2.2 Descrição resumida dos casos de uso
| ID | Nome | Resumo |
|---|---|---|
| UC01 | Agendar serviço | Cliente/Atendente agenda data, serviço desejado e veículo. |
| UC02 | Check-in do veículo | Recepção confirma chegada, coleta quilometragem e queixas. |
| UC03 | Gerar orçamento | Sistema consolida Mão de Obra + Peças + Prazo com base em diagnóstico. |
| UC04 | Aprovar orçamento | Cliente aprova digitalmente; pode pedir ajuste ou recusar. |
| UC05 | Emitir OS | Gera OS a partir do orçamento aprovado e encaminha à execução. |
| UC06 | Registrar serviços | Mecânico registra tarefas, horas e testes realizados. |
| UC07 | Solicitar/atender peças | Mecânico solicita; Almoxarife atende/baixa do estoque. |
| UC08 | Atualizar status | “Em diagnóstico”, “Aguardando peça”, “Em execução”, “Pronto”. |
| UC09 | Notificar cliente | Sistema envia notificações de status e aprovações pendentes. |
| UC10 | Faturar/receber | Emite fatura, registra pagamento (cartão, PIX, etc.). |
| UC11 | Entregar veículo | Checagem final, termo de entrega e encerramento da OS. |
| UC12 | Relatórios | Indicadores operacionais/financeiros e histórico. |
| UC13 | Consultar histórico | Cliente acessa serviços e notas anteriores do veículo. |
| UC14 | Manter estoque | Cadastro, entradas/saídas, inventário e mínimos. |
| UC15 | Pedido ao fornecedor | Integra pedido/entrega/cotação de peças. |
| UC16 | Gerir usuários | Criar/editar perfis, redefinir senhas, permissões. |
| UC17 | Parametrizar | Tabelas de preço, tempos padrão, integrações. |

### 2.3 **Caso de uso crítico (completo): UC04 — Aprovar orçamento**

**Objetivo:** Garantir aprovação formal do cliente antes da execução, assegurando preço, prazo e escopo.

**Atores principais:** Cliente (primário), Atendente (de suporte).  
**Interessados:** Chefe de Oficina, Financeiro, Mecânico.

**Pré-condições:**
- UC03 (Gerar orçamento) concluído e orçamento **em aberto**.
- Cliente autenticado ou link seguro de aprovação.

**Pós-condições (sucesso):**
- Orçamento com status **“Aprovado”** e data/hora/identificação do aprovador.
- UC05 (Emitir OS) habilitado automaticamente.

**Pós-condições (falha/alternativas):**
- Orçamento **“Recusado”** ou **“Ajuste solicitado”** com motivo registrado.

**Gatilho:** Cliente recebe notificação de orçamento disponível.

**Fluxo principal (happy path):**
1. Sistema notifica o Cliente (e-mail/SMS/WhatsApp).
2. Cliente acessa o orçamento (link seguro/autenticação).
3. Sistema exibe itens de serviço, peças, mão de obra, prazos, garantia e valor total.
4. Cliente seleciona **“Aprovar”**.
5. Sistema registra aceite (data/hora, IP/assinatura eletrônica*) e muda status para **Aprovado**.
6. Sistema **dispara UC05 (Emitir OS)**.
7. Sistema envia confirmação ao Cliente e atualiza painel do Atendente/Chefe de Oficina.

\* *Forma de aceite conforme parametrização (checkbox com termo + OTP, assinatura eletrônica, etc.).*

**Fluxos alternativos:**
- **A1 — Ajuste solicitado:** no passo 4, Cliente clica **“Solicitar ajuste”**, informa motivo → orçamento vai para **“Em revisão”** → Atendente notifica Chefe de Oficina → retorna ao passo 3 após UC03 revisado.
- **A2 — Recusa:** Cliente clica **“Recusar”** e informa motivo → status **“Recusado”** → Atendente encerra atendimento (pode registrar follow-up).
- **A3 — Orçamento expirado:** se ultrapassar validade → status **“Expirado”** → Atendente deve gerar novo orçamento (UC03).

**Regras de negócio (exemplos):**
- RN01: Orçamentos possuem **validade** (ex.: 7 dias corridos).
- RN02: Itens de peça devem ter **estoque disponível** ou prazo de compra informado.
- RN03: Mudança de preço após aprovação exige **novo orçamento**.

**Exceções/Erros:**
- E01: Link inválido/expirado → solicitar reenvio.
- E02: Falha de autenticação → aplicar MFA ou recuperação de acesso.
- E03: Integração de notificação indisponível → fila de reenvio e alerta ao Atendente.

**Requisitos não funcionais aplicáveis:**
- Log de auditoria do aceite (LGPD, rastreabilidade).
- Disponibilidade alta durante horário comercial.
- Usabilidade mobile-first para aprovação rápida.

**Critérios de aceitação (BDD/Gherkin, resumo):**
- **Dado** um orçamento válido **Quando** o cliente clica “Aprovar” **Então** o status muda para “Aprovado” e a OS é emitida.
- **Dado** um orçamento válido **Quando** o cliente clica “Solicitar ajuste” **Então** o status muda para “Em revisão” com motivo registrado.
- **Dado** um orçamento expirado **Quando** acessado **Então** o sistema bloqueia a aprovação e orienta a solicitar novo orçamento.

### 2.4 Diagrama de Caso de Uso (UML)

```mermaid
graph LR
  %% atores
  Cliente[Cliente]
  Atendente[Atendente]
  Mecanico[Mecânico]
  Chefe[Chefe de Oficina]
  Almoxarife[Almoxarife]
  Financeiro[Financeiro]
  Fornecedor[Fornecedor]
  AdminTI[Admin/TI]
  SistemaPagamentos[Sistema de Pagamentos]

  subgraph SCMV [SCMV - Oficina Mecânica]
    direction TB
    UC01((Agendar serviço))
    UC02((Check-in do veículo))
    UC03((Gerar orçamento))
    UC04((Aprovar orçamento))
    UC05((Emitir OS))
    UC06((Registrar serviços))
    UC07((Solicitar/Atender peças))
    UC08((Atualizar status))
    UC09((Notificar cliente))
    UC10((Faturar/Receber pagamento))
    UC11((Entregar veículo))
    UC12((Relatórios))
    UC13((Consultar histórico))
    UC14((Manter estoque))
    UC16((Gerenciar usuários))
    UC17((Parametrizar sistema))
  end

  %% ligações ator -> caso de uso
  Cliente --> UC01
  Atendente --> UC01
  Atendente --> UC02
  Atendente --> UC03
  Cliente --> UC04
  UC03 --> UC04
  Chefe --> UC05
  UC04 --> UC05
  Mecanico --> UC06
  Mecanico --> UC08
  Mecanico --> UC07
  Almoxarife --> UC07
  Atendente --> UC08
  Atendente --> UC09
  Cliente --> UC10
  Atendente --> UC10
  SistemaPagamentos --> UC10
  Cliente --> UC11
  Chefe --> UC12
  Financeiro --> UC12
  Cliente --> UC13
  Almoxarife --> UC14
  AdminTI --> UC16
  AdminTI --> UC17