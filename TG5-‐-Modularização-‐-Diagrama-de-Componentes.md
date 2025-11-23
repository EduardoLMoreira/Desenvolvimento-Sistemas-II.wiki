## TG5 ‐ Modularização - Diagrama de Componentes

### 1. Objetivo
Elaborar a visão de alto nível da arquitetura lógica do SCMV, utilizando o **Diagrama de Componentes (UML)**. Este diagrama representa a modularização do sistema e as dependências entre os principais blocos de código (componentes).

### 2. Componentes e Responsabilidades (Visão Lógica)

O SCMV adota uma arquitetura em camadas, distribuindo a responsabilidade do sistema em módulos coesos e desacoplados, alinhados aos princípios GRASP.

| Componente | Responsabilidade Principal |
| :--- | :--- |
| **UI_Web** | Apresentação e Interação com o Usuário (Telas, Prototipação TG2). |
| **Componente_API** | Receber requisições externas e coordenar o fluxo de eventos (Controladores GRASP). |
| **Componente_Servicos** | Camada de Negócio. Implementação das Regras de Negócio (RNs) e orquestração da lógica. |
| **Componente_Estoque** | Gerenciamento de Peças, alertas de estoque mínimo, e registro de movimentação (UC14). |
| **Componente_Pagamentos** | Faturamento, conciliação e integração com provedores de pagamento externos. |
| **Componente_Infraestrutura** | Persistência de Dados (Repositórios), Configuração e Logging. |

### 3. Diagrama de Componentes SCMV

<img width="666" height="1000" alt="image" src="https://github.com/user-attachments/assets/f8143668-c1e4-4d10-8d25-537c7551584e" />


### 4. Justificativa das Dependências

As conexões entre os componentes seguem o princípio de **Acoplamento Baixo** (GRASP) e **Inversão de Dependência** (SOLID), visando a manutenibilidade e a escalabilidade (RNF).

| Dependência | Motivo e Justificativa |
| :--- | :--- |
| `UI_Web` → `Componente_API` | **Separação de Preocupações:** A UI apenas solicita serviços, garantindo que a lógica de negócio esteja encapsulada no `Componente_API`. |
| `Componente_API` → `Componente_Servicos` | **Controlador/Indireção:** O API Controller delega a execução das regras de negócio (RNs) para o `Componente_Servicos`, mantendo o Controlador focado apenas na coordenação da requisição. |
| `Componente_Servicos` → `Componente_Infraestrutura` | **Persistência:** O Serviço necessita dos Repositórios (Infraestrutura) para manipular o estado dos objetos de domínio. |
| `Componente_Servicos` → `Componente_Estoque` | **Regra de Negócio (RN04):** O Serviço precisa consultar e solicitar peças ao Estoque antes de autorizar a execução de uma OS. |
| `Componente_Servicos` → `Componente_Pagamentos` | **Interoperabilidade (RNF):** O Serviço utiliza a interface do `Componente_Pagamentos` para processar transações financeiras e isolar a integração com APIs externas. |