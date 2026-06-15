## Atalhos

* [Sprint I](https://github.com/ES2-UFPI/Rua-Segura/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint---1a-itera%C3%A7%C3%A3o)
* Sprint II

## Histórico de revisões deste documento

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 27/05/2026 | 1.0 | Criação do planejamento da Sprint I | Nicole Ellen / Iara|
| 11/06/2025 | 1.0 | Criação da Sprint Review I | Nicole Ellen |
| 11/06/2025 | 1.0 | Fechamento da Sprint I | Nicole Ellen |

# Sprint - 1a Iteração
## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 28/05/2026 |
| Data de término | 11/06/2026 |
| Duração (prevista) | 14 dias |
| Líder da Sprint | Nicole |
| Total de pontos planejados | 63 |

## Papéis 
| Papel | Nome |
|---|---|
| Product Owner | Giovanna |
| Scrum Master / Líder da Sprint | Nicole |
| Desenvolvedor/Revisor | Iara Vasconcelos |
| Desenvolvedor/Revisor | Camilly |
| Desenvolvedor | Giovanna |

### Planejamento da Sprint I

| História de Usuário | Atividades planejadas na Sprint | Issue(s) | Pontos | Responsável(is) | Finalizada? |
|---|---|---|---:|---|:---:|
| Cadastro de Ocorrência de Localização [#22](https://github.com/ES2-UFPI/Rua-Segura/issues/22) | Definir categorias de ocorrência; validar dados da ocorrência; integrar tela com API; implementar seleção automática da localização; criar tela de cadastro de ocorrência. | [#56](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=194302714&issue=ES2-UFPI%7CRua-Segura%7C56), [#26](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192919081&issue=ES2-UFPI%7CRua-Segura%7C26), [#30](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192919528&issue=ES2-UFPI%7CRua-Segura%7C30), [#28](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192919263&issue=ES2-UFPI%7CRua-Segura%7C28), [#27](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192919126&issue=ES2-UFPI%7CRua-Segura%7C27) | 19 | Nicole Ellen, Giovanna, Camilly Larissa | ✅ |
| Verificação de Localização Atual e Risco [#13](https://github.com/ES2-UFPI/Rua-Segura/issues/13) | Criar regra de cálculo de risco; centralizar mapa na localização atual; exibir pontos inseguros no mapa; criar tela principal com mapa; atualizar risco ao mudar localização. | [#35](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192925248&issue=ES2-UFPI%7CRua-Segura%7C35), [#33](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192923087&issue=ES2-UFPI%7CRua-Segura%7C33), [#37](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192925358&issue=ES2-UFPI%7CRua-Segura%7C37), [#32](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192922455&issue=ES2-UFPI%7CRua-Segura%7C32), [#40](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192925449&issue=ES2-UFPI%7CRua-Segura%7C40) | 40 | Iara Vasconcelos, Giovanna, Nicole Ellen, Camilly Larissa | ✅ |
| Cadastro de contato de emergência [#44](https://github.com/ES2-UFPI/Rua-Segura/issues/44) | Criar o botão de emergência no app. | [#48](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=193170361&issue=ES2-UFPI%7CRua-Segura%7C48) | 1 | Iara Vasconcelos | ✅ |
| Notificação de Aproximação de Área Insegura [#16](https://github.com/ES2-UFPI/Rua-Segura/issues/16) | Emitir notificação local simples ao usuário quando estiver próximo de uma região insegura. | [#42](https://github.com/orgs/ES2-UFPI/projects/108/views/6?pane=issue&itemId=192929205&issue=ES2-UFPI%7CRua-Segura%7C42) | 3 | Camilly Larissa | ✅ |

## Sprint Review 
### Planejado
- Cadastro de ocorrência de localização, com uso de dados mockados e frontend simples;
- Criação de pontos que indicassem ocorrências;
- Exibição de zonas inseguras;
- Cálculo e atualização de risco conforme a localização do usuário;
- Notificação de aproximação de área insegura;
- Botão de emergência no aplicativo;
- Integração da tela de cadastro de ocorrência com a API do backend;
- Funcionamento do incremento em dispositivos móveis.

### Implementado
- Tela de cadastro de ocorrência, com categorias, validação dos dados informados e seleção automática da localização do usuário;

- A tela principal com mapa, incluindo centralização na localização atual do usuário e exibição de pontos inseguros;

- Foi criada uma regra inicial de cálculo de risco, com atualização do nível de risco conforme a mudança de localização do usuário.

- Foi implementada uma notificação local simples para alertar o usuário ao se aproximar de uma região considerada insegura.

- Foi criado o botão de emergência no aplicativo, permitindo acesso rápido a uma ação de apoio em situação de risco.

- A tela de cadastro de ocorrência foi integrada à API do backend, porém ainda foi identificada instabilidade na comunicação em alguns testes realizados em celulares.

## Retrospectiva da Sprint
### Problemas
- Tivemos membros da equipe que estavam lidando com problemas de saúde durante o desenvolvimento, o que retardou o andamento do desenvolvimento;
- Tivemos dificuldade, também, em seccionar o escopo de funcionalidades a serem desenvolvidas na primeira sprint;
- A organização das features também tomou mais tempo que o necessário;
- Pouca padronização dos commits
- Má divisão das branchs para relacionar com as issues;

### Ações de Melhoria
- Adotar o padrão Conventional Commits (ex: feat:, fix:) e tornar obrigatório colocar o número da issue em cada commit para manter o histórico organizado. 
- Realizar um planejamento mais detalhado para focar em histórias de usuários com fluxos menores e bem delimitados, impedindo que as tarefas fiquem grandes ou confusas.

## Avaliação de Desempenho
| Membro | Desempenho | Avaliação |
|---|---|---:|
| Camilly Larissa Costa Silva | Realizou todas as atividades com êxito  | 1.0 |
| Giovanna Maria Rodrigues Moita | Realizou todas as atividades, mesmo diante de problemas de saúde | 1.0 |
| Iara Vasconcelos Barbosa  | Realizou todas as atividades com êxito |  1.0  |
| Nicole Ellen Magalhães Silvestre | Realizou todas as atividades com êxito | 1.0  |
