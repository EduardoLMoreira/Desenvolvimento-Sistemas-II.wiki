### 1. Objetivo
Elaborar a visão de alto nível da arquitetura lógica do SCMV, utilizando o **Diagrama de Componentes (UML)**. Este diagrama representa a modularização do sistema e as dependências entre os principais blocos de código (componentes) para garantir **coesão** e **baixo acoplamento**.

### 2. Componentes e Responsabilidades (Visão Lógica)

O SCMV adota uma arquitetura em camadas, distribuindo a responsabilidade do sistema em módulos coesos e desacoplados, alinhados aos princípios GRASP.

| Componente | Responsabilidade Principal |
| :--- | :--- |
| **UI_Web** | **Apresentação e Interação** com o Usuário (Renderização das Telas, Captura de Eventos). |
| **Componente_API** | **Ponto de Entrada e Coordenação**. Receber requisições HTTP e rotear os eventos do sistema (Controladores GRASP). |
| **Componente_Servicos** | **Lógica de Negócio Central**. Implementação das Regras de Negócio (RNs) e orquestração do fluxo principal (Indireção GRASP). |
| **Componente_Estoque** | **Gerenciamento de Estoque**. Controla Peças, Movimentação (entrada/saída) e Alertas de estoque mínimo (UC14). |
| **Componente_Pagamentos** | **Subsistema de Integração**. Faturamento, conciliação e interfaceamento com provedores de pagamento externos (Meios de Pagamento). |
| **Componente_Infraestrutura** | **Persistência de Dados**. Contém os Repositórios (DAL) e as configurações de banco de dados, logging e segurança de baixo nível. |

### 3. Diagrama de Componentes SCMV

<img width="672" height="448" alt="image" src="https://github.com/user-attachments/assets/d2016738-3855-457c-be41-9f9a852de147" />


### 4. Justificativa das Dependências

As conexões entre os componentes seguem o princípio de **Acoplamento Baixo** (GRASP) e **Inversão de Dependência** (SOLID), visando a manutenibilidade e a escalabilidade (RNF).

| Dependência | Motivo e Justificativa |
| :--- | :--- |
| `UI_Web` → `Componente_API` | **Separação de Preocupações & Acoplamento Baixo**: A UI é uma aplicação cliente que **apenas consome serviços**. Ela não tem conhecimento sobre a lógica de negócio interna, garantindo que a arquitetura possa mudar sem que a interface seja afetada. |
| `Componente_API` → `Componente_Servicos` | **Controlador & Indireção (GRASP)**: O Controller (no API) **delega** a execução da lógica complexa para o Componente de Serviços. Isso mantém o Controlador simples, focado apenas em traduzir requisições HTTP em chamadas de serviço, e garante que o Serviço possa ser **reutilizado** por outros clientes (ex: um futuro app mobile). |
| `Componente_Servicos` → `Componente_Infraestrutura` | **Abstração da Persistência & Coesão Alta**: O Serviço precisa manipular o estado dos objetos de Domínio, utilizando as interfaces de Repositório (na Infraestrutura). **O Serviço não se preocupa com o como** os dados são salvos (SQL, NoSQL, etc.), apenas com o quê é salvo. |
| `Componente_Servicos` → `Componente_Estoque` | **Separação de Interesses**: O Estoque é um **Módulo de Domínio** separado. O Serviço o utiliza para manter sua **Coesão Alta**, pois não precisa implementar a lógica complexa de inventário (movimentação, alertas) – ele apenas **solicita** essa funcionalidade. |
| `Componente_Servicos` → `Componente_Pagamentos` | **Princípio da Responsabilidade Única (SRP - SOLID)**: O Pagamento é um **subsistema externo**. O Serviço usa este componente como um adaptador para isolar o núcleo da aplicação de quaisquer **mudanças em APIs de pagamento** (RNF de Interoperabilidade). |