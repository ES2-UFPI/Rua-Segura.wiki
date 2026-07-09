## Atalhos

* [Sprint I](https://github.com/ES2-UFPI/Rua-Segura/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint---1a-itera%C3%A7%C3%A3o)
* [Sprint II](https://github.com/ES2-UFPI/Rua-Segura/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint---2a-itera%C3%A7%C3%A3o)

## Histórico de revisões deste documento

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 27/05/2026 | 1.0 | Criação do planejamento da Sprint I | Nicole Ellen / Iara|
| 11/06/2026 | 1.0 | Criação da Sprint Review I | Nicole Ellen |
| 11/06/2026 | 1.0 | Fechamento da Sprint I | Nicole Ellen |
| 24/06/2026 | 1.0 | Criação do planejamento da Sprint II | Camilly Larissa / Nicole Ellen|
| 08/07/2026 | 1.0 | Fechamento da Sprint II | Nicole Ellen|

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

# Sprint - 2a Iteração

## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 25/06/2026 |
| Data de término | 07/07/2026 |
| Duração (prevista) | 14 dias |
| Líder da Sprint | Camilly Larissa |
| Total de pontos planejados | 106 |

## Papéis 
| Papel | Nome |
|---|---|
| Product Owner | Giovanna |
| Scrum Master / Líder da Sprint | Camilly Larissa |
| Desenvolvedor/Revisor | Camilly Larissa |
| Desenvolvedor/Revisor | Iara Vasconcelos |
| Desenvolvedor/Revisor | Nicole Ellen |
| Desenvolvedor | Giovanna |

### Planejamento da Sprint II

| História de Usuário | Atividades planejadas na Sprint | Issue(s) | Pontos | Responsável(is) | Finalizada? |
|---|---|---|---:|---|:---:|
| Visualização de Rotas Seguras [#1](https://github.com/ES2-UFPI/Rua-Segura/issues/1) | Criar tela de busca de rota; criar tela de exibição da rota no mapa; criar endpoint de cálculo de rota segura; integrar backend com serviços de rotas; implementar preenchimento manual de origem e destino; exibir informações básicas da rota; exibir rota no mapa com origem, destino e linha do trajeto; permitir uso da localização atual como origem; consultar ocorrências próximas ao trajeto; calcular risco da rota com base nas ocorrências próximas; retornar rota, distância, duração e risco; integrar frontend com backend no fluxo de rotas. | [#45](https://github.com/ES2-UFPI/Rua-Segura/issues/45), [#46](https://github.com/ES2-UFPI/Rua-Segura/issues/46), [#47](https://github.com/ES2-UFPI/Rua-Segura/issues/47), [#51](https://github.com/ES2-UFPI/Rua-Segura/issues/51), [#52](https://github.com/ES2-UFPI/Rua-Segura/issues/52), [#53](https://github.com/ES2-UFPI/Rua-Segura/issues/53), [#86](https://github.com/ES2-UFPI/Rua-Segura/issues/86), [#87](https://github.com/ES2-UFPI/Rua-Segura/issues/87), [#88](https://github.com/ES2-UFPI/Rua-Segura/issues/88), [#89](https://github.com/ES2-UFPI/Rua-Segura/issues/89), [#90](https://github.com/ES2-UFPI/Rua-Segura/issues/90), [#91](https://github.com/ES2-UFPI/Rua-Segura/issues/91) | 47 | Camilly Larissa, Nicole Ellen, Iara Vasconcelos, Giovanna | ✅ |
| Compartilhamento de Trajeto Seguro [#2](https://github.com/ES2-UFPI/Rua-Segura/issues/2) | Criar compartilhamento temporário em memória; criar endpoints mockados de compartilhamento; criar fluxo de iniciar, copiar e encerrar compartilhamento; criar tela de acompanhamento do trajeto compartilhado; integrar e testar fluxo com dados mockados. | [#92](https://github.com/ES2-UFPI/Rua-Segura/issues/92), [#93](https://github.com/ES2-UFPI/Rua-Segura/issues/93), [#94](https://github.com/ES2-UFPI/Rua-Segura/issues/94), [#95](https://github.com/ES2-UFPI/Rua-Segura/issues/95), [#96](https://github.com/ES2-UFPI/Rua-Segura/issues/96) | 25 | Camilly Larissa, Iara Vasconcelos, Giovanna | ✅ |
| Interação em Ocorrências de Terceiros [#11](https://github.com/ES2-UFPI/Rua-Segura/issues/11) | Criar estrutura mockada de interações em ocorrências; criar endpoints mockados para comentários e validações; implementar ações de comentar, confirmar e contestar ocorrência; integrar e testar interação em ocorrências com dados mockados. | [#97](https://github.com/ES2-UFPI/Rua-Segura/issues/97), [#98](https://github.com/ES2-UFPI/Rua-Segura/issues/98), [#99](https://github.com/ES2-UFPI/Rua-Segura/issues/99), [#100](https://github.com/ES2-UFPI/Rua-Segura/issues/100) | 16 | Nicole Ellen, Giovanna | ✅ |
| Visualizar Nível de Risco por Indicação Visual no Mapa [#85](https://github.com/ES2-UFPI/Rua-Segura/issues/85) | Criar legenda de risco; alterar a cor do marcador de localização conforme o nível de risco da região. | [#39](https://github.com/ES2-UFPI/Rua-Segura/issues/39), [#38](https://github.com/ES2-UFPI/Rua-Segura/issues/38) | 5 | Giovanna, Camilly Larissa | ✅ |
| Acionar Contato de Emergência com Confirmação [#84](https://github.com/ES2-UFPI/Rua-Segura/issues/84) | Implementar acionamento de contato; criar confirmação antes do acionamento para evitar disparos acidentais. | [#49](https://github.com/ES2-UFPI/Rua-Segura/issues/49), [#50](https://github.com/ES2-UFPI/Rua-Segura/issues/50) | 5 | Iara Vasconcelos | ✅ |
| Receber Alerta de Risco com o Aplicativo em Segundo Plano [#83](https://github.com/ES2-UFPI/Rua-Segura/issues/83) | Criar notificação via Firebase para alertar o usuário sobre risco mesmo quando o aplicativo estiver em segundo plano. | [#43](https://github.com/ES2-UFPI/Rua-Segura/issues/43) | 8 | Camilly Larissa | ✅ |


## Sprint Review 

<img width="748" height="465" alt="image" src="https://github.com/user-attachments/assets/bd3be87e-1985-492d-8a31-f8e08cfb2047" />

### Planejado
- Implementação da visualização de rotas seguras para usuários registrados;

- Criação do fluxo de busca de rota;

- Exibição da rota no mapa, contendo origem, destino e linha do trajeto;

- Integração do backend com serviços de rotas para cálculo de rota segura;

- Consulta de ocorrências próximas ao trajeto do usuário;

- Cálculo do risco da rota com base nas ocorrências próximas;

- Criação da tela de navegação ativa da rota;

- Implementação do compartilhamento de trajeto seguro;

- Implementação de interações em ocorrências de terceiros;

- Criação de ações para comentar, confirmar e contestar ocorrências;

- Acionamento de contato de emergência cadastrado pelo usuário;

- Funcionamento do incremento em dispositivos móveis.

### Implementado
- Todas as funcionalidades planejadas conseguiram ser desenvolvidas.

## Retrospectiva da Sprint
### Problemas
- Tivemos problemas de saúde com alguns integrantes, o que desbalanceou a carga de trabalho;
- Algumas branchs foram criadas de modo errôneo, logo tivemos que fazer ajustes;

### Ações de Melhoria
- Melhorar a gestão das issues de acordo com a disponibilidade de tempo;
- Melhorar o domínio técnico da equipe.

## Testes e IC

O fluxo de desenvolvimento do **Rua Segura** adota testes automatizados e Integração Contínua (CI) para reduzir regressões e validar todas as mudanças antes da entrega. Utilizamos a CI como uma etapa de verificação contínua e obrigatória para manter a estabilidade do sistema.

Nossa pipeline está configurada em `.github/workflows/ci.yml` e é disparada automaticamente em todo *Pull Request* direcionado à branch `dev`, executando as seguintes validações:

#### Backend
* **Testes e Configuração:** O ambiente de testes está organizado no diretório `tests/` e utiliza o framework **pytest**, com parâmetros definidos no arquivo `pytest.ini`.
* **Validação na CI:** A pipeline realiza inicialmente uma checagem de sintaxe do código Python e, em seguida, executa toda a suíte de testes para garantir que nenhuma regra de negócio foi quebrada.

#### Frontend
* **Checagem de Tipagem:** A pipeline garante a segurança estática do código validando a tipagem do TypeScript através do comando `tsc --noEmit`.
* **Qualidade de Código:** O *lint* é rodado automaticamente para verificar inconsistências e manter o padrão visual e arquitetural adotado pela equipe.

### Responsáveis e Pull Requests

| Responsável | Pull Request |
|-------------|--------------|
| Camilly Larissa Costa Silva | [Complementa compartilhamento temporário em memória com TDD](https://github.com/ES2-UFPI/Rua-Segura/pull/119) 
| Giovanna Maria Rodrigues Moita | [Integra e testa interação em ocorrências com dados mockados](https://github.com/ES2-UFPI/Rua-Segura/pull/120) 
| Nicole Ellen Magalhães Silvestre | [Criação de endpoint de rota segura](https://github.com/ES2-UFPI/Rua-Segura/pull/104) 
| Iara Vasconcelos Barbosa | [feat: Permitir uso da localização atual como origem](https://github.com/ES2-UFPI/Rua-Segura/pull/131) 


## Padrões de Projeto Utilizados

## Padrões de Projeto Utilizados

A aplicação **Rua Segura** adota alguns padrões de projeto para organizar melhor as responsabilidades do sistema, reduzir o acoplamento entre os módulos e facilitar futuras manutenções. Nesta versão, os principais padrões identificados são: **Strategy**, **Repository** e **Facade**.

---

## Strategy

O padrão **Strategy** é utilizado principalmente no módulo de **Risco Urbano**. Ele permite separar a regra de cálculo de risco em uma estrutura própria, possibilitando que diferentes algoritmos sejam utilizados sem alterar o serviço principal da aplicação.

No backend, a interface `RiskCalculationStrategy` define o contrato que toda estratégia de cálculo de risco deve seguir:

```python
class RiskCalculationStrategy(ABC):
    """Interface base para as estratégias de cálculo de risco"""

    @abstractmethod
    def calculate(self, data: List[LocationReview]) -> Tuple[str, int]:
        pass
```

A implementação concreta `HeuristicRiskStrategy` aplica uma regra heurística baseada em pesos, distância e tempo para calcular o nível de risco de uma região:

```python
class HeuristicRiskStrategy(RiskCalculationStrategy):
    """Implementação da estratégia heurística baseada em pesos estáticos com decaimento espacial/temporal"""

    def calculate(self, data: List[LocationReview]) -> Tuple[str, int]:
        score = 0.0
        radius_meters = 100.0

        for review in data:
            weight = 1

            for cat_enum, w in SEVERITY_WEIGHTS.items():
                if cat_enum.value == review.category:
                    weight = w
                    break

            distance = getattr(review, "distance_from_route", 0.0)
            distance_decay = 1.0 - (distance / radius_meters)
            distance_decay = max(0.0, min(1.0, distance_decay))
```

O serviço de risco recebe a estratégia por parâmetro, sem depender diretamente de uma implementação específica:

```python
class RiskService:
    def __init__(self, review_repository: ReviewRepository, strategy: RiskCalculationStrategy):
        self.review_repository = review_repository
        self.strategy = strategy
```

Durante o cálculo, o serviço apenas delega a responsabilidade para a estratégia configurada:

```python
level, score = self.strategy.calculate(nearby_reviews)
```

Dessa forma, caso a equipe queira substituir o algoritmo heurístico por outro no futuro, como uma estratégia baseada em horário ou aprendizado de máquina, não será necessário alterar a estrutura principal do `RiskService`.

Também existe uma aplicação semelhante no frontend, com a estratégia visual de risco. O arquivo `RiskVisualStrategy.ts` centraliza as configurações visuais de cada nível de risco, como cor, ícone, texto do banner e descrição:

```typescript
export const RiskVisualStrategy: Record<RiskLevel, RiskVisualConfig> = {
  AZUL: {
    color: '#2B7A9B',
    icon: 'shield-checkmark-outline',
    bannerText: 'Zona de Baixo Risco',
    description: 'Nenhuma ocorrência reportada próxima. Transite com atenção habitual.',
    textColor: '#ffffff',
  },
};
```

No componente `RiskIndicator.tsx`, essa estratégia é usada para selecionar automaticamente a aparência correta conforme o nível de risco recebido:

```typescript
const safeLevel = (
  level in RiskVisualStrategy ? level : 'AZUL'
) as RiskLevel;

const config = RiskVisualStrategy[safeLevel];
```

Assim, o padrão Strategy ajuda a separar comportamentos variáveis, tanto no cálculo do risco quanto na apresentação visual dos níveis de segurança.

---

## Repository

O padrão **Repository** é utilizado para isolar o acesso aos dados da regra de negócio. Com isso, os serviços da aplicação não precisam saber se os dados estão armazenados em memória, em banco de dados ou em uma API externa.

No módulo de avaliações de segurança, a interface `ReviewRepository` define os métodos necessários para persistir e consultar ocorrências:

```python
class ReviewRepository(ABC):
    """
    Interface abstrata para persistência de avaliações de segurança (LocationReview).
    Aplica o padrão Repository para isolar o acesso a dados.
    """

    @abstractmethod
    def save(self, review: LocationReview) -> LocationReview:
        pass

    @abstractmethod
    def find_all(self) -> List[LocationReview]:
        pass

    @abstractmethod
    def find_by_id(self, id: str) -> Optional[LocationReview]:
        pass
```

A implementação `InMemoryReviewRepository` armazena os dados temporariamente em memória, sendo útil para testes, demonstrações e desenvolvimento inicial do sistema:

```python
class InMemoryReviewRepository(ReviewRepository):
    """
    Implementação em memória do repositório de avaliações.
    Útil para testes e demonstrações rápidas sem persistência física em banco de dados.
    """

    def __init__(self):
        self._reviews: List[LocationReview] = [
            # dados mockados
        ]

    def save(self, review: LocationReview) -> LocationReview:
        ...
```

O serviço de avaliações utiliza o repositório sem conhecer os detalhes de persistência:

```python
class ReviewService:
    def __init__(self, repository: ReviewRepository):
        self.repository = repository
```

```python
return self.repository.save(review)
```

O mesmo padrão também aparece no módulo de compartilhamento de trajeto. A interface `SharingRepository` define as operações necessárias para salvar e consultar sessões de compartilhamento:

```python
class SharingRepository(ABC):
    @abstractmethod
    def save(self, session: SharingSession) -> SharingSession:
        pass

    @abstractmethod
    def find_by_token(self, token: str) -> Optional[SharingSession]:
        pass
```

A implementação em memória armazena as sessões usando o token como chave:

```python
class InMemorySharingRepository(SharingRepository):
    def __init__(self):
        self._sessions: Dict[str, SharingSession] = {}

    def save(self, session: SharingSession) -> SharingSession:
        self._sessions[session.token] = session
        return session
```

O serviço de compartilhamento também depende apenas da interface do repositório:

```python
class SharingService:
    def __init__(self, repository: SharingRepository):
        self.repository = repository
```

```python
return self.repository.save(session)
```

Com isso, a aplicação fica preparada para trocar o armazenamento em memória por um banco de dados futuramente, sem necessidade de reescrever a lógica principal dos serviços.

---

## Facade

O padrão **Facade** é utilizado no frontend para simplificar o acesso a funcionalidades mais complexas, principalmente na integração com notificações, Firebase, permissões e vibração.

A `NotificationFacade` centraliza essas responsabilidades e expõe métodos simples para as telas utilizarem:

```typescript
export const NotificationFacade = {
  solicitarPermissao: async (): Promise<boolean> => {
    ...
  },

  registrarTokenNoBackend: async (): Promise<void> => {
    ...
  },

  configurarListenersFirebase: (
    onAlertReceived: (alerta: AlertPayload) => void
  ): (() => void) => {
    ...
  },

  processarAlertaDeRisco: async (
    novoAlerta: AlertPayload,
    setAlertsState: React.Dispatch<React.SetStateAction<AlertPayload[]>>
  ) => {
    ...
  },
};
```

Internamente, a Facade lida com detalhes técnicos como comunicação com o Firebase, obtenção do token do dispositivo e envio desse token para o backend:

```typescript
const messaging = require('@react-native-firebase/messaging').default;

const token = await messaging().getToken();

const response = await fetch(`${API_URL}/api/notifications/register`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Accept: 'application/json',
  },
  body: JSON.stringify({ token }),
});
```

Nas telas, o uso fica muito mais simples. Por exemplo, na tela inicial, basta chamar os métodos da Facade:

```typescript
void NotificationFacade.registrarTokenNoBackend();

const unsubscribe = NotificationFacade.configurarListenersFirebase((alerta) => {
  console.log('[HomeScreen] Alerta push recebido:', alerta);
  void NotificationFacade.processarAlertaDeRisco(alerta, setAlerts);
});
```

Dessa forma, a tela não precisa conhecer os detalhes de Firebase, permissões, vibração ou comunicação com o backend. Ela apenas chama métodos de alto nível oferecidos pela `NotificationFacade`.

Esse padrão reduz o acoplamento, melhora a legibilidade do código e facilita futuras alterações na integração com serviços externos.

---

## Resumo

O uso dos padrões **Strategy**, **Repository** e **Facade** contribui para deixar o projeto mais modular, flexível e fácil de manter.

O **Strategy** permite trocar algoritmos de cálculo ou configurações visuais sem alterar os serviços principais. O **Repository** separa a regra de negócio dos detalhes de armazenamento, facilitando uma futura migração para banco de dados. Já o **Facade** simplifica o uso de integrações externas, escondendo detalhes técnicos e oferecendo uma interface mais limpa para as telas do frontend.

Com essa organização, o Rua Segura consegue evoluir de forma mais segura, mantendo responsabilidades bem separadas entre backend, frontend, regras de negócio, persistência e integrações externas.


Já o padrão Facade aparece nas integrações com serviços externos, como Firebase, centralizando essas chamadas em serviços que simplificam o uso e escondem a complexidade das APIs externas. Essa combinação torna o sistema mais modular, flexível e fácil de manter.

[route_service.py](vscode-file://vscode-app/c:/Users/camil/AppData/Local/Programs/Microsoft%20VS%20Code/4fe60c8b1c/resources/app/out/vs/code/electron-browser/workbench/workbench.html)

## Incremento do Produto

Ao final das duas primeiras sprints, o produto passou a contar com:

- **Cadastro de ocorrências** com categorias, validação de dados e integração inicial com API;
- **Mapa principal** exibindo pontos inseguros, centralização na localização atual e cálculo de risco dinâmico;
- **Botão de emergência** para acionamento rápido de contato;
- **Notificação local** de aproximação de áreas inseguras;
- **Visualização de rotas seguras** com origem/destino, cálculo de risco e integração com backend;
- **Compartilhamento temporário de trajeto seguro** com fluxo de iniciar, acompanhar e encerrar;
- **Interações em ocorrências de terceiros** (comentar, confirmar, contestar);
- **Indicação visual do nível de risco no mapa**;
- **Acionamento de contato de emergência com confirmação**;
- **Alertas de risco mesmo em segundo plano** via Firebase.

Essas entregas representam um incremento funcional que já permite ao usuário **registrar ocorrências, visualizar riscos e rotas seguras, compartilhar trajetos e receber alertas de segurança**, consolidando a base do aplicativo Rua Segura.

## Avaliação de Desempenho
| Membro | Desempenho | Avaliação |
|---|---|---:|
| Camilly Larissa Costa Silva | Realizou todas as atividades com êxito  | 1.0 |
| Giovanna Maria Rodrigues Moita | Realizou todas as atividades, mesmo diante de problemas de saúde | 1.0 |
| Iara Vasconcelos Barbosa  | Realizou todas as atividades com êxito |  1.0  |
| Nicole Ellen Magalhães Silvestre | Realizou todas as atividades com êxito | 1.0  |

# Retrospectiva Geral
## Prós e Contras do Processo Adotado

### Prós
- Uso de testes automatizados e CI, garantindo maior qualidade e menos regressões;
- Organização do fluxo de trabalho com branches e pull requests;
- Boa colaboração entre os membros da equipe, com divisão clara de responsabilidades.

### Contras
- Dificuldade inicial em manter boas práticas de commits e mensagens padronizadas;
- Alguns atrasos no planejamento das entregas;
- Necessidade de maior atenção ao referenciamento e documentação.

## Aprendizagem
- Aprendemos a dominar melhor o uso de ferramentas de versionamento de código;
- Aprendemos a gerenciar melhor projetos, principalmente no planejamento;
- Aumentamos a bagagem de conhecimento técnico durante a solução de issues;

## Melhorias para disciplina
- Focar mais nos ensinamentos de **referenciamento** e documentação clara;
- Reforçar boas práticas de **commits e organização de branches**;
