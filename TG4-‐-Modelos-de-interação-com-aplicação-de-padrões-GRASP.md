## TG4 ‐ Modelos de Interação com Aplicação de Padrões GRASP

### Diagrama de Sequência de Projeto: UC03 — Criação de Ordem de Serviço

<img width="1020" height="453" alt="image" src="https://github.com/user-attachments/assets/da5ca792-41be-4f96-a708-8c09a7dc6ae3" />


#### Fluxo do Evento `criarOS(dados)` (Métodos de Projeto):

O fluxo ilustra o gerenciamento do processo pelo OSController e a delegação de lógica de negócio e persistência para as camadas de Serviço e Domínio, respectivamente:

1. **Ator** → **UI**: O **Atendente** fornece a requisição de criação da OS (proveniente de um orçamento aprovado) para a **UI: Tela OS**.
2. **UI** → **Controller**: A **UI** envia o evento do sistema `criarOS(dados)` para o **OSController**.
3. **Controller** → **Service (Gerenciamento)**: O **OSController** delega a execução da lógica para o **OSService** `(criarNova(dados))`, iniciando a transação.
4. **Service** → **Repositório (Busca)**: O **OSService** busca o objeto **Veículo** associado aos dados fornecidos (pré-condição para criar a OS).
5. **Service** → **Entidade (Criação)**: O **OSService** invoca o construtor `new OrdemDeServico(dados, veiculo)`. **(Aplicação do Criador)**.
6. **Service** → **Repositório (Persistência)**: O **OSService** chama `salvar(novaOS)` no **OrdemRepositorio**.
7. **Service** → **Controller (Retorno)**: O **OSService** retorna o resultado da criação (a nova OS) para o **OSController**.
8. **Controller** → **UI (Atualização)**: O **OSController** recebe o objeto criado e notifica a **UI** para atualizar a visualização com uma mensagem de sucesso, finalizando o ciclo de gerenciamento.

### 3. Aplicação dos Padrões GRASP (Justificativas Corrigidas)

| Padrão GRASP | Aplicação no Diagrama de Projeto | Motivo / Benefício |
| :--- | :--- | :--- |
| **Controlador** | O objeto **OSController** é a única lifeline que recebe o evento do sistema `(criarOS)` e gerencia todo o fluxo, incluindo a notificação final à View `(exibirMensagemSucesso)`. | Garante que a interface do usuário seja **desacoplada** da lógica de negócio. O Controlador coordena a resposta do sistema, como exigido pelo padrão. |
| **Criador** | O **OSService** (Camada de Serviço) é responsável por invocar o construtor `(new OrdemDeServico(...))` da **OrdemDeServico**. | O **OSService** tem as referências necessárias (como o **Veículo** e o **Cliente**) e contém a lógica de negócio que valida a criação, tornando-o o **Criador** adequado. |
| **Especialista na Informação** | A entidade **OrdemDeServico** (Objeto de Domínio) é a especialista em manter seus próprios dados e em operações que usam esses dados `(ex: calcularTotal())`. | Atribui a responsabilidade à classe que detém a informação, promovendo uma estrutura de domínio com **Alta Coesão** (os dados e suas operações ficam juntos). |
| **Indireção** | O **OSController** delega a execução da lógica e coordenação complexa para o **OSService**. | Insere um objeto intermediário `(OSService)` entre o Controller e as entidades/repositórios, permitindo que a lógica de negócio mista (coordenação e validações) resida em uma camada separada, melhorando o **Baixo Acoplamento**. |
| **Coesão Alta** | O **OrdemRepositorio** tem a responsabilidade única de persistir/recuperar a `OrdemDeServico`. O **OSService** foca apenas na regra de criação e associação de entidades. | Cada classe tem um propósito bem definido e focado, o que torna as classes mais fáceis de entender, manter e testar unitariamente. |
| **Acoplamento Baixo** | O **OSController** não tem conhecimento direto sobre o **OrdemRepositorio** ou o **VeiculoRepositorio**, dependendo apenas do **OSService**.| Minimiza as dependências entre as classes, resultando em um sistema mais flexível e tolerante a mudanças arquiteturais ou de implementação de persistência. |