## TG4 ‐ Modelos de Interação com Aplicação de Padrões GRASP

### Diagrama de Sequência de Projeto: UC03 — Criação de Ordem de Serviço

#### Participantes (Lifelines):

| Objeto | Tipo de Classe | Padrão GRASP Primário |
| :--- | :--- | :--- |
| **UI: Tela OS** | Interface (Camada Apresentação) | (Nenhum) |
| **OSController** | Controlador (Camada Apresentação) | **Controlador** |
| **OSService** | Serviço de Aplicação (Camada Aplicação) | **Indireção, Coesão Alta** |
| **OrdemDeServico** | Entidade de Domínio (Camada Domínio) | **Especialista na Informação** |
| **OrdemRepositorio** | Repositório (Camada Infraestrutura) | **Coesão Alta** (Persistência) |

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/db30cd4b-5a01-4c30-9ee2-cb50bb5a533c" />

#### Fluxo do Evento `criarOS(dados)` (Métodos de Projeto):

O fluxo ilustra a delegação de responsabilidades do Controller para o Service, que coordena a criação do objeto de Domínio e a persistência:

1.  **`UI: Tela OS`** envia o evento `criarOS(dados)` para o **`OSController`**.
2.  **`OSController`** delega a execução da lógica de negócio chamando `criarNova(dados)` no **`OSService`**.
3.  **`OSService`** executa as validações de negócio (ex: busca Veículo e Cliente válidos).
4.  **`OSService`** invoca o construtor `new OrdemDeServico(dados)` para criar a instância. (**Criador**)
5.  **`OSService`** chama `salvar(ordem)` no **`OrdemRepositorio`**.
6.  **`OrdemRepositorio`** persiste o novo objeto no banco de dados.

### 3. Aplicação dos Padrões GRASP (Justificativas Corrigidas)

| Padrão GRASP | Aplicação no Diagrama de Projeto | Motivo / Benefício |
| :--- | :--- | :--- |
| **Controlador** | O objeto **`OSController`** recebe o evento do sistema (`criarOS`) e o delega imediatamente ao **`OSService`**. | Separa a interface (UI) da lógica de negócio (Camada de Serviço), garantindo **Baixo Acoplamento** da UI. |
| **Especialista na Informação** | A entidade **`OrdemDeServico`** armazena seus dados e possui métodos para operações internas (ex: `calcularTotal()`). O **`OSService`** é o especialista na *coordenação* das Regras de Negócio complexas. | Atribui a responsabilidade à classe que possui a informação ou que orquestra a lógica, promovendo **Coesão Alta**. |
| **Criador** | O **`OSService`** (que possui as referências e coordena o fluxo de criação) é o responsável por instanciar a nova **`OrdemDeServico`**. | Mantém a lógica de criação de objetos em um ponto focal da Camada de Aplicação, simplificando a responsabilidade. |
| **Coesão Alta** | O **`OrdemRepositorio`** tem responsabilidade máxima de apenas persistência. O **`OSService`** foca em um conjunto limitado de Regras de Negócio (relacionadas à OS). | Garante que cada módulo/classe tenha um único propósito, melhorando a compreensão e a facilidade de testes unitários. |
| **Acoplamento Baixo** | O Controller não conhece detalhes de persistência, dependendo apenas do Service. A dependência entre componentes é minimizada. | Reduz as dependências rígidas, tornando o sistema mais flexível e fácil de manter ao longo do tempo. |