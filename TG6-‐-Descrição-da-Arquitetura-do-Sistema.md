### 1. Arquitetura Adotada: Arquitetura em Camadas

O SCMV adota o padrão de **Arquitetura em Camadas (Layered Architecture)**, o qual organiza o sistema em módulos horizontais. O fluxo de controle é unidirecional (de cima para baixo), o que favorece a **Coesão Alta** e o **Baixo Acoplamento** (GRASP).

O foco desta arquitetura é o **isolamento do Domínio**, que não deve ter dependência de infraestrutura ou interface (Princípio da Inversão de Dependência - SOLID).

### 2. Descrição dos Pacotes (Camadas Lógicas)

O sistema é dividido em 4 pacotes (ou *namespaces*) principais:

| Pacote | Nome (Exemplo) | Conteúdo e Responsabilidade |
| :--- | :--- | :--- |
| **1. Apresentação** | `br.com.scmv.ui` | Interfaces de usuário, view models e **Controladores** de API (REST/Web) para receber requisições. |
| **2. Aplicação** | `br.com.scmv.servicos` | **Serviços de Aplicação** (`OSService`, `ClienteService`). Orquestra os casos de uso, valida o fluxo de trabalho e gerencia transações. |
| **3. Domínio** | `br.com.scmv.dominio` | **Modelo de Domínio** (Entidades, Value Objects). Contém regras de negócio intrínsecas e define as **Interfaces de Repositório**. |
| **4. Infraestrutura** | `br.com.scmv.infra` | **Implementação de detalhes técnicos**: Implementação dos Repositórios (Drivers DB), Integração com APIs externas (Pagamento), Logging. |

### 3. Diagrama de Pacotes (UML)

O diagrama abaixo ilustra a relação hierárquica e as dependências entre os pacotes do SCMV.

<img width="690" height="414" alt="image" src="https://github.com/user-attachments/assets/291e5f71-8d0f-45f8-8026-72db83ff4a82" />

### 4. Regra de Dependência

A arquitetura segue o **Princípio de Dependência Estável (SDP)** e a **Inversão de Dependência (DIP)** (parte do SOLID), garantindo que o núcleo do sistema (Domínio) seja o mais estável e isolado.

| Dependência | Motivo e Justificativa (Foco em Acoplamento) | 
| --- | --- |
| **Apresentação → Aplicação** | **Fluxo de Controle e Coesão Alta**: A `UI` não contém lógica de negócio; apenas chama o `Service` para executar os casos de uso. | 
| **Aplicação → Domínio** | **Especialista na Informação**: A camada de Aplicação manipula as Entidades do Domínio (`OrdemDeServico`) para aplicar regras de negócio. O Domínio define o que é o sistema. | 
| **Aplicação → Infraestrutura (Via Domínio)** | **Inversão de Dependência (DIP)**: A **Aplicação** depende da **Interface de Repositório** (`IOrdemRepositorio`), que está no **Domínio**. Isso evita que o Serviço dependa da implementação real do banco de dados (que está na `Infraestrutura`). | 
| **Infraestrutura → Domínio** | **Isolamento de Tecnologia**: A **Infraestrutura** é a única camada que possui dependência da tecnologia de persistência, mas ela **implementa** as interfaces definidas no **Domínio**. Isso garante que o Domínio não seja acoplado a nenhum detalhe externo. | 

**Isolamento do Domínio**: O pacote **Domínio** é o núcleo e **não possui setas de saída**, garantindo que ele não seja acoplado a nenhuma tecnologia específica (UI, Banco de Dados, etc.), sendo o módulo mais coeso e estável do sistema.