# Detalhamento dos Módulos
## Diagrama de Classes

<img width="1601" height="1531" alt="rua_segura_diagrama_classes drawio" src="https://github.com/user-attachments/assets/eb6e8341-efc1-4e5a-8015-5fc72d1fc1bd" />
<img width="1601" height="1531" alt="rua_segura_diagrama_classes drawio" src="https://github.com/user-attachments/assets/eb6e8341-efc1-4e5a-8015-5fc72d1fc1bd" />
![Uploading rua_segura_diagrama_classes.drawio.png…]()
# Detalhamento dos Módulos

A arquitetura do Rua Segura foi reorganizada em três camadas principais: Camada de Interface, Camada Lógica e Camada de Infraestrutura. Essa divisão permite representar melhor o funcionamento real do sistema, evitando a ideia de que toda funcionalidade precisa atravessar rigidamente várias camadas sequenciais. Cada camada agrupa módulos com responsabilidades semelhantes e se comunica com as demais conforme a necessidade de cada funcionalidade.

---

## 1. Camada de Interface

A Camada de Interface corresponde ao aplicativo mobile desenvolvido em React Native. Ela é responsável pela interação direta com o usuário, apresentando as informações do sistema, coletando dados por meio de formulários, exibindo mapas, rotas, alertas e permitindo o gerenciamento das permissões do dispositivo.

Essa camada não deve conter regras complexas de negócio. Seu papel principal é apresentar dados ao usuário, capturar entradas e enviar requisições para a Camada Lógica por meio de HTTPS/JSON. Também pode acessar recursos nativos do dispositivo, como GPS, permissões de localização e notificações locais.

### 1.1 Acesso e Cadastro

Esse módulo concentra o fluxo inicial de entrada do usuário no sistema, incluindo cadastro de conta, login, recuperação de senha e configuração inicial de dados essenciais, como contatos de emergência. Seu objetivo é permitir que o usuário acesse o sistema de forma segura e tenha informações básicas cadastradas para uso em situações críticas.

**Funcionalidades relacionadas:**

- cadastro de usuário;
- login;
- recuperação de senha;
- cadastro inicial de contatos de emergência.

**Componentes previstos:**

- `LoginScreen`
- `RegisterScreen`
- `ForgotPasswordScreen`
- `EmergencyContactSetupScreen`

---

### 1.2 Mapa e Risco

Esse módulo representa o núcleo visual do aplicativo. Ele exibe a localização do usuário, o mapa de calor das áreas de risco, as rotas seguras e as informações de risco associadas à região consultada. Também permite iniciar o fluxo de avaliação de segurança local.

O mapa será exibido por meio da biblioteca `react-native-maps`, que possibilita representar marcadores, rotas, zonas e mapas de calor. Entretanto, o cálculo do risco não será realizado pela interface; a Camada de Interface apenas renderiza os dados retornados pela Camada Lógica.

**Funcionalidades relacionadas:**

- visualização do mapa;
- visualização de mapa de calor;
- verificação de localização atual e risco;
- visualização de rotas seguras;
- cadastro de avaliação de segurança local.

**Componentes previstos:**

- `MapScreen`
- `RiskMapView`
- `HeatmapLayer`
- `RouteMapView`
- `UserLocationMarker`
- `LocationReviewButton`

---

### 1.3 Estabelecimentos

Esse módulo agrupa as funcionalidades relacionadas aos locais considerados seguros. Ele permite que usuários busquem estabelecimentos seguros próximos, visualizem detalhes desses locais e cadastrem novos estabelecimentos. Também poderá incluir avaliações de experiência feitas pelos usuários sobre a segurança e o atendimento nesses locais.

**Funcionalidades relacionadas:**

- busca por locais seguros próximos;
- cadastro de estabelecimento seguro;
- visualização de detalhes do estabelecimento;
- avaliação de experiência em local seguro.

**Componentes previstos:**

- `NearbySafePlacesScreen`
- `SafePlaceDetailsScreen`
- `SafePlaceFormScreen`
- `SafePlaceReviewScreen`

---

### 1.4 Perfil e Configurações

Esse módulo reúne informações pessoais do usuário, preferências de uso, configurações de privacidade, permissões de localização, notificações e gerenciamento dos contatos de emergência. Ele permite que o usuário atualize informações importantes sem interferir no fluxo principal de autenticação.

**Funcionalidades relacionadas:**

- consulta e edição de perfil;
- gerenciamento de contatos de emergência;
- configuração de permissões de localização;
- configuração de notificações;
- gerenciamento de privacidade.

**Componentes previstos:**

- `ProfileScreen`
- `SettingsScreen`
- `EmergencyContactScreen`
- `PrivacySettingsScreen`
- `NotificationSettingsScreen`

---

### 1.5 Segurança e Alertas

Esse módulo é responsável pela exibição de alertas preventivos e funcionalidades de proteção ativa durante o uso do aplicativo. Ele apresenta notificações sobre aproximação de áreas inseguras, alertas de emergência e possíveis avisos relacionados ao deslocamento do usuário.

**Funcionalidades relacionadas:**

- notificação de aproximação de área insegura;
- exibição de alertas preventivos;
- compartilhamento de trajeto seguro, em evolução futura;
- alerta para contato de emergência, em evolução futura.

**Componentes previstos:**

- `AlertScreen`
- `AlertCard`
- `NotificationHandler`
- `EmergencyAlertButton`

---

## 2. Camada Lógica / Módulos da Aplicação

A Camada Lógica concentra as funcionalidades centrais do sistema. Ela representa o backend da aplicação, desenvolvido com FastAPI, e agrupa os módulos responsáveis por processar requisições, validar dados, aplicar regras de negócio, acessar repositórios e coordenar o uso dos serviços de infraestrutura.

No novo modelo arquitetural, controllers, services e repositories podem ser entendidos como partes internas dos módulos da aplicação. Ou seja, a Camada Lógica não é apenas “regra de negócio pura”, mas o conjunto dos módulos funcionais que recebem uma solicitação, processam suas regras, consultam dados e retornam uma resposta à interface.

Cada módulo pode ser organizado internamente da seguinte forma:

Controller
Service
Repository
Model / Schema


### 2.1 Autenticação e Usuários

Esse módulo gerencia o ciclo de vida do usuário no sistema, incluindo cadastro, login, autenticação, perfil e contatos de emergência. Ele valida credenciais, controla sessões e garante que funcionalidades protegidas sejam acessadas apenas por usuários autenticados.

Funcionalidades relacionadas:

- cadastro e login;
- gerenciamento de perfil;
- cadastro e atualização de contatos de emergência.

Componentes previstos:
- `AuthController`
- `UserController`
- `EmergencyContactController`
- `AuthService`
- `UserService`
- `UserRepository`
- `EmergencyContactRepository`
- `User`
- `EmergencyContact`

Padrão aplicado:

O padrão Repository será utilizado para isolar o acesso aos dados de usuários e contatos de emergência.

### 2.2 Avaliações de Segurança

Esse módulo é responsável por processar avaliações de segurança feitas pelos usuários sobre determinadas localizações. Ele valida as informações enviadas, registra os dados no banco e disponibiliza essas avaliações para uso posterior no cálculo de risco urbano.

Funcionalidades relacionadas:

- cadastro de avaliação sobre a segurança de uma localização;
- registro de tipo de risco;
- armazenamento de descrição, horário e coordenadas;
- alimentação do cálculo de risco urbano.

Componentes previstos:

- `ReviewController`
- `ReviewService`
- `ReviewRepository`
- `LocationReview`
- `ReviewSchema`

Padrão aplicado:

O padrão Repository será aplicado no ReviewRepository, separando a lógica de processamento da avaliação dos detalhes de persistência no banco de dados.

### 2.3 Risco Urbano

Esse módulo é um dos principais do sistema. Ele calcula o nível de risco de uma região com base em dados como localização, horário, avaliações cadastradas, zonas de risco e histórico de registros. Também será responsável por apoiar a previsão de risco por horário e alimentar o mapa de calor exibido na interface.

Funcionalidades relacionadas:

- verificação de localização atual e risco;
- previsão de risco por horário;
- geração de dados para mapa de calor;
- apoio ao módulo de rotas seguras;
- apoio ao módulo de alertas.

Componentes previstos:

- `RiskController`
- `RiskService`
- `RiskRepository`
- `RiskZone`
- `RiskScore`
- `RiskCalculationStrategy`
- `HeuristicRiskStrategy`
- `TimeBasedRiskStrategy`


Padrões aplicados:

O padrão Strategy será utilizado para permitir diferentes formas de cálculo de risco. Inicialmente, o sistema poderá utilizar uma estratégia heurística baseada em regras, considerando localização, horário e avaliações próximas. Futuramente, poderá ser adicionada uma estratégia preditiva sem modificar os demais módulos.

O padrão Repository também será utilizado para isolar o acesso aos dados de risco armazenados no banco geográfico.

### 2.4 Rotas Seguras

Esse módulo é responsável por gerar ou avaliar rotas considerando não apenas distância e tempo, mas também a exposição do usuário a regiões de maior risco. Ele pode consultar um serviço de mapas para obter rotas possíveis e utilizar o módulo de risco urbano para avaliar qual trajeto apresenta menor risco.

Funcionalidades relacionadas:

- visualização de rotas seguras;
- avaliação de risco de trajetos;
- consulta a serviços de mapas;
- retorno de rota recomendada para o usuário.

Componentes previstos:
- `RouteController`
- `RouteService`
- `RouteRiskEvaluator`
- `SafeRoute`
- `MapProviderFacade`


Padrão aplicado:

O padrão Facade será utilizado por meio da MapProviderFacade, que encapsula a comunicação com APIs de mapas. Isso evita que o módulo de rotas dependa diretamente de um provedor específico, como Google Maps ou Mapbox.

### 2.5 Estabelecimentos Seguros

Esse módulo gerencia o cadastro, consulta e avaliação de estabelecimentos considerados seguros. Ele permite buscar locais próximos ao usuário por meio de consultas geográficas e pode armazenar informações sobre reputação, categoria e avaliações de experiência.

Funcionalidades relacionadas:

- cadastro de estabelecimento seguro;
- busca por locais seguros próximos;
- avaliação de experiência em estabelecimentos;
- consulta de dados de local seguro.

Componentes previstos:

- `SafePlaceController`
- `PlaceReviewController`
- `SafePlaceService`
- `PlaceReviewService`
- `SafePlaceRepository`
- `PlaceReviewRepository`
- `SafePlace`
- `PlaceReview`

Padrão aplicado:

O padrão Repository será utilizado para acessar os dados de estabelecimentos e avaliações, especialmente em consultas geográficas realizadas com PostGIS.

### 2.6 Alertas e Notificações

Esse módulo gerencia a geração e envio de alertas preventivos aos usuários. Ele pode ser acionado quando o usuário se aproxima de uma área de risco, quando há mudança relevante no nível de perigo de uma região ou quando uma ação de emergência precisa ser realizada.

Funcionalidades relacionadas:

- notificação de aproximação de área insegura;
- geração de alertas preventivos;
- envio de notificações push;
- registro de histórico de alertas.

Componentes previstos:

- `NotificationController`
- `AlertService`
- `NotificationService`
- `AlertRepository`
- `NotificationFacade`
- `Alert`


Padrão aplicado:

O padrão Facade será utilizado por meio da NotificationFacade, que encapsula a comunicação com o Firebase Cloud Messaging. Dessa forma, o módulo de alertas não depende diretamente dos detalhes técnicos do serviço externo de notificações.

## 3. Camada de Infraestrutura e Serviços de Apoio

A Camada de Infraestrutura e Serviços de Apoio representa os recursos técnicos utilizados pelos módulos da aplicação. Ela concentra bancos de dados, serviços externos, APIs, recursos nativos do dispositivo e mecanismos de suporte, como logs e monitoramento.

Essa camada não representa uma sequência obrigatória do fluxo, mas sim um conjunto de recursos acessados pelos módulos da aplicação conforme a necessidade de cada funcionalidade.

### 3.1 Banco de Dados Geográfico

O banco de dados será composto por PostgreSQL com extensão PostGIS. O PostgreSQL será responsável pelo armazenamento dos dados relacionais do sistema, enquanto o PostGIS permitirá armazenar e consultar dados geográficos, como coordenadas, áreas, distâncias, locais seguros e zonas de risco.

Dados armazenados:

usuários;
contatos de emergência;
avaliações de segurança;
estabelecimentos seguros;
avaliações de estabelecimentos;
zonas de risco;
alertas enviados.

Acessado por:

- UserRepository
- ReviewRepository
- SafePlaceRepository
- RiskRepository
- AlertRepository

### 3.2 Serviço de Mapas

O serviço de mapas será utilizado para exibição geográfica, cálculo de rotas e apoio à visualização de zonas de risco. Na interface mobile, a biblioteca react-native-maps será utilizada para renderizar mapas, marcadores, rotas e mapas de calor. Para cálculo de rotas ou dados externos de mapa, poderá ser usada uma API de mapas, como Google Maps ou Mapbox.

Recursos fornecidos:

- mapa base;
- marcadores;
- rotas;
- mapas de calor;
- suporte à visualização de áreas de risco;
- apoio ao cálculo de trajetos.

Acessado por:

Camada de Interface, para renderização visual;

MapProviderFacade, para comunicação com APIs de mapas.

### 3.3 Serviço de Notificações

O Firebase Cloud Messaging será utilizado para o envio de notificações push aos usuários. Esse serviço permitirá que o sistema envie alertas preventivos quando o usuário estiver próximo de uma área insegura ou quando houver necessidade de comunicação imediata.

Recursos fornecidos:

- envio de notificações push;
- alertas preventivos;
- comunicação em tempo quase real com o usuário.

Acessado por:

- NotificationFacade
- AlertService
- NotificationService

### 3.4 Serviços Nativos do Dispositivo

Os serviços nativos do dispositivo serão utilizados para obter localização, controlar permissões e possibilitar recursos específicos do sistema operacional mobile. Esses recursos são fundamentais para funcionalidades como verificação de risco atual, busca por locais seguros próximos e alertas de aproximação.

Recursos fornecidos:

- GPS;
- permissão de localização;
- notificações locais;
- localização em tempo real.

Acessado por:

Camada de Interface;

módulos de mapa, risco e alertas.

### 3.5 Logs e Monitoramento

Os mecanismos de logs e monitoramento serão utilizados para registrar eventos importantes, falhas, erros de requisição e comportamento geral do sistema. Esses recursos auxiliam na manutenção, depuração e evolução da aplicação.

Recursos fornecidos:

- registro de erros;
- acompanhamento de falhas;
- monitoramento de requisições;
- suporte à manutenção.

## 4. Padrões de Projeto Utilizados

O Rua Segura utilizará padrões de projeto para reduzir acoplamento, organizar responsabilidades e facilitar a evolução da aplicação.

- Strategy

O padrão Strategy será aplicado no módulo de Risco Urbano. Ele permitirá alternar entre diferentes algoritmos de cálculo de risco, como cálculo baseado em regras, cálculo por horário e futura abordagem preditiva.

- Repository

O padrão Repository será aplicado nos módulos que acessam dados persistentes, como usuários, avaliações, estabelecimentos seguros, zonas de risco e alertas. Ele separa a lógica da aplicação dos detalhes técnicos de acesso ao banco de dados.

- Facade

O padrão Facade será aplicado nas integrações com serviços externos, como Firebase Cloud Messaging e APIs de mapas. Ele simplifica a comunicação com essas ferramentas e reduz o acoplamento entre os módulos internos e os provedores externos.