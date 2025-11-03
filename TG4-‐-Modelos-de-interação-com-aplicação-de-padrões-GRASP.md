##Diagrama de sequência: UC03 — “Criação de Ordem de Serviço”

<img width="832" height="914" alt="image" src="https://github.com/user-attachments/assets/1ba3000c-6342-4916-b38f-320e1921d02a" />
<img width="1378" height="644" alt="image" src="https://github.com/user-attachments/assets/6d33e6fa-9f35-4a10-8f71-db8e6f7c213f" />
<img width="850" height="474" alt="image" src="https://github.com/user-attachments/assets/46aa8c12-2441-44dc-822f-c8db791903bd" />

### Participantes (lifelines):
- Ator: Cliente ou Atendente (dependendo do fluxo)
- Sistema UI (Interface do sistema)
- Controlador OSController
- Entidade OrdemDeServico
- Serviço de Negócio OSService
- Repositório OrdemRepositorio
- Entidade Veículo
- Entidade Cliente

### Fluxo resumido das mensagens:
1. Atendente entra no sistema e seleciona “Criar Ordem de Serviço”.
2. UI faz <code inline="">mostrarFormularioOS()</code> para Atendente.
3. Atendente preenche dados (cliente, veículo, serviços, peças) → UI envia <code inline="">criarOrdem(dadosOS)</code> para OSController.
4. OSController chama <code inline="">validarDados(dadosOS)</code> em OSService.
5. OSService verifica se cliente e veículo existem: chama <code inline="">buscarVeiculo(idVeículo)</code> no Repositório Veículo ou VeículoService.
6. Se OK, OSService chama <code inline="">novoOrdem = OrdemDeServico(dadosOS)</code> — criação da entidade.
7. OSController chama <code inline="">salvar(novoOrdem)</code> no OrdemRepositorio.
8. Repositório persiste a ordem (banco) e retorna <code inline="">ordemSalva</code>.
9. OSController retorna <code inline="">sucesso</code> à UI.
10. UI exibe confirmação ao Atendente.

**Nota:** Podem existir fluxos alternativos — ex: cliente não cadastrado, veículo inválido, etc. Esses trechos podem ser modelados com fragmentos **alt**

## Aplicação dos padrões GRASP e justificativas
|Padrão GRASP | Aplicação no diagrama | Motivo / Benefício
|-- | -- | --
|Expert (Especialista) | A entidade OrdemDeServico é responsável por armazenar seus dados (cliente, veículo, lista de serviços/peças) e operações associadas (ex: calcular total). | Garante que quem “sabe” dos dados execute as operações; favorece coesão.|
Controller | O objeto OSController atua como intermediário entre UI e o serviço de negócio (OSService). | Separa interface de negócio, facilita manutenção e testes.|
|Low Coupling (Baixo acoplamento) | OSController chama OSService e Repositório, mas cada componente conhece poucos detalhes dos outros. | Facilita mudanças e extensão futura, reduz dependências rígidas.|
|High Cohesion (Alta coesão) | OSService gerencia regras de negócio da ordem; OrdemRepositorio cuida apenas da persistência. | Cada classe/ou módulo foca em uma responsabilidade clara, o que melhora compreensão e manutenção.|
|Indirection (Indireção) | A camada de serviço (OSService) intermedeia entre controller e repositório/entidades. | Abstrai lógica de negócio, permite modificar persistência ou regras sem impactar a UI.|
|Polymorphism (Polimorfismo) | Possível extensão: serviços ou peças podem ter tipos variados (ex: “Serviço padrão”, “Serviço especializado”). A entidade OrdemDeServico pode trabalhar com interface comum. | Facilita extensão futura e evita condicionais extensas.|
