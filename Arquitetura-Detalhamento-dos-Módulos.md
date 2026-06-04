# Detalhamento dos Módulos
## Diagrama de Classes

<img alt="Diagrama de Classe" src="https://github.com/user-attachments/assets/e5bdf820-584a-4ebe-ab5c-530c0c2cce6e" />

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

```text
Controller
Service
Repository
Model / Schema