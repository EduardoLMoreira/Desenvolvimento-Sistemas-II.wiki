## TG6 ‐ Descrição da Arquitetura do Sistema

### 1. Arquitetura Adotada: Arquitetura em Camadas

O SCMV adota o padrão de **Arquitetura em Camadas (Layered Architecture)**, o qual organiza o sistema em módulos horizontais, onde as dependências fluem de forma unidirecional, geralmente de cima para baixo.

Este modelo favorece a **Coesão Alta** (cada camada tem um foco único) e o **Baixo Acoplamento** (mudanças na Infraestrutura, por exemplo, não afetam o Domínio), conforme os princípios GRASP.

### 2. Descrição dos Pacotes (Camadas Lógicas)

O sistema é dividido em 4 pacotes (ou *namespaces*) principais:

| Pacote | Nome (Exemplo) | Conteúdo e Responsabilidade |
| :--- | :--- | :--- |
| **1. Apresentação** | `br.com.scmv.ui` | Interfaces de usuário, view models, e **Controladores** de API (REST/Web) para receber as requisições (ex: `OSController`). |
| **2. Aplicação** | `br.com.scmv.aplicacao` | **Serviços de Aplicação** (ex: `OSService`, `ClienteService`). Orquestra os casos de uso, valida o fluxo de trabalho e gerencia transações. |
| **3. Domínio** | `br.com.scmv.dominio` | **Modelo de Domínio** completo (Entidades, Value Objects e Agregados - TG2). Contém as regras de negócio intrínsecas ao modelo (Especialista da Informação GRASP). |
| **4. Infraestrutura** | `br.com.scmv.infra` | Implementação de detalhes técnicos: Repositórios, Drivers de Banco de Dados, Integração com sistemas externos (Pagamento, Notificação). |

### 3. Diagrama de Pacotes (UML)

O diagrama abaixo ilustra a relação hierárquica e as dependências entre os pacotes do SCMV.

<img width="520" height="810" alt="image" src="https://github.com/user-attachments/assets/0366471f-deef-4bd0-9bdb-1df05b3f4194" />

### 4. Regra de Dependência

A regra fundamental desta arquitetura é: **Um pacote só pode depender de pacotes que estão na mesma camada ou em camadas hierarquicamente inferiores.**

* **Fluxo de Controle:** Inicia na Camada de Apresentação e passa para a Aplicação.
* **Acesso a Dados:** A Aplicação delega à Infraestrutura (usando interfaces definidas no Domínio, para manter a Arquitetura Limpa).
* **Isolamento do Domínio:** O pacote **Domínio** não possui setas de saída (dependências), garantindo que ele não seja acoplado a nenhuma tecnologia específica (UI, Banco de Dados, etc.).