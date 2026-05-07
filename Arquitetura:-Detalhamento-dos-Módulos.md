# Detalhamento dos Módulos
## Diagrama de Classes

<img alt="Diagrama de Classe" src="https://github.com/user-attachments/assets/e5bdf820-584a-4ebe-ab5c-530c0c2cce6e" />

## Camada de Apresentação
A Camada de Apresentação corresponde ao aplicativo mobile desenvolvido em React Native, responsável pela interação direta com o usuário, e é subdividida em cinco módulos: Acesso e Cadastro, Mapa e Risco, Estabelecimentos, Perfil e Configurações e Segurança e Alertas.

### Acesso e Cadastro
Concentra todo o fluxo inicial de entrada do usuário no sistema, incluindo login, cadastro de conta, recuperação de senha e o primeiro registro de informações essenciais como o cadastro de contatos de emergência, que é realizado uma única vez durante a configuração da conta, garantindo que esses dados estejam disponíveis em situações críticas. Seu objetivo é centralizar toda a jornada de autenticação e onboarding do usuário.

### Mapa e Risco 
É o núcleo visual do aplicativo, exibindo a localização em tempo real, rotas seguras e o mapa de calor com base em dados colaborativos e históricos.
Além disso, contém a Interface de Cadastro de Avaliação de Localização, por meio da qual o usuário pode reportar riscos da região, como criminalidade, assédio ou problemas de infraestrutura urbana, podendo também anexar fotos. Essas informações alimentam diretamente a base de dados utilizada pelo sistema de análise de risco.

### Estabelecimentos 
Agrupa as funcionalidades relacionadas aos locais considerados seguros, incluindo a busca por estabelecimentos parceiros próximos, o formulário de cadastro para novos parceiros e a Interface de Avaliação de Experiência.
Nessa interface, os usuários podem atribuir notas e comentários sobre o atendimento e a segurança percebida no local. O módulo também contempla o Painel do Dono, permitindo que proprietários acompanhem avaliações, comentários e a reputação do estabelecimento dentro da plataforma.

### Perfil e Configurações 
Reúne informações pessoais do usuário, sua nota de credibilidade dentro da plataforma e as preferências individuais de uso.
Também contempla as permissões relacionadas à localização, privacidade, notificações e gerenciamento dos contatos de emergência previamente cadastrados, permitindo atualizações futuras sem interferir no fluxo principal de autenticação.

### Segurança e Alertas
Responsável pelas funcionalidades de proteção ativa durante o uso do aplicativo, incluindo o monitoramento de deslocamento em tempo real, o compartilhamento de trajeto com contatos de confiança e o disparo de alertas de emergência.
Ele atua de forma integrada com os dados de localização fornecidos pelo módulo de Mapa e Risco, permitindo ações preventivas e respostas rápidas em situações de risco.

> [!Note]
> Essa camada não deve conter regras de negócio. Seu papel é exclusivamente coletar dados do usuário, enviar requisições ao backend e apresentar os resultados recebidos. A comunicação entre módulos distintos, como o envio da localização capturada no módulo de Mapa para o disparo de uma notificação no módulo de Alertas, é gerenciada pelo estado global da aplicação.

## Camada de Aplicação

A Camada de Aplicação/API corresponde às classes Controller, responsáveis por intermediar a comunicação entre a Camada de Apresentação e a Camada de Lógica. Ela funciona como a porta de entrada do backend, organizando os endpoints da aplicação e garantindo que cada requisição enviada pelo frontend seja encaminhada corretamente para o Service responsável.

Seu papel é:

- Organizar as rotas (endpoints) da API;
- Receber requisições enviadas pelo aplicativo mobile;
- Validar dados de entrada recebidos do frontend;
- Verificar autenticação e permissões de acesso quando necessário;
- Encaminhar a solicitação para o **Service** correspondente;
- Retornar respostas em formato JSON;
- Tratar erros de requisição e respostas inválidas.

As classes Classes Controllers são organizadas de acordo com os domínios funcionais do sistema.

### Autenticação e Usuário

Endpoints relacionados ao cadastro, login, gerenciamento de perfil, nota de credibilidade e contatos de emergência.

- AuthController: recebe as requisições de autenticação, valida credenciais e encaminha para o AuthService. 
- UserController: trata consultas e atualizações de perfil.
- EmergencyContactController: gerencia o cadastro e recuperação dos contatos de emergência.

### Risco e Rotas

Endpoints relacionados à consulta de risco urbano, geração de rotas seguras, mapa de calor e previsão de risco por horário.

- RiskController: recebe latitude, longitude e horário enviados pelo aplicativo, valida essas informações e chama o RiskService. 
- RouteController: trata a solicitação de rotas seguras e encaminha para o RouteService.


### Avaliações

Endpoints relacionados ao cadastro de avaliações de localização e ao sistema de verificação coletiva.

- ReviewController: valida os dados mínimos da ocorrência — como localização, tipo de risco, descrição e horário — e encaminha para o ReviewService, responsável pelo processamento da avaliação e da validação colaborativa.

### Estabelecimentos Seguros

Endpoints relacionados ao cadastro de estabelecimentos, concessão do selo de local seguro, busca por locais próximos e avaliações de experiência.

- SafePlaceController: recebe as solicitações de busca e cadastro.
- PlaceReviewController: trata avaliações feitas por clientes
- OwnerPanelController: organiza as requisições relacionadas ao painel do dono do estabelecimento.

### Alertas e Notificações

Endpoints relacionados ao monitoramento de deslocamento, timer de segurança, compartilhamento de trajeto e disparo de notificações preventivas.

- AlertController: recebe dados de localização em tempo real e encaminha para o AlertService. 
- TrackingController: trata o monitoramento de deslocamento.
- NotificationController: organiza o envio de alertas e notificações.

> [!Note]
> Essa camada não deve conter lógica complexa, cálculos ou decisões de negócio, pois essas responsabilidades pertencem à Camada de Lógica.

## Camada de Lógica

A Camada de Lógica concentra todas as regras de negócio e é subdividida em cinco módulos: Autenticação e Usuário, Risco e Rotas, Avaliações, Estabelecimentos Seguros e Alertas e Notificações. Cada um deles é responsável pela lógica relacionada às principais classes de dados do sistema.

### Autenticação e Usuário 
Gerencia o ciclo de vida do usuário, incluindo cadastro, perfil e contatos de emergência. É responsável pelo cálculo da Nota de Credibilidade com base na veracidade dos reportes anteriores, garantindo a confiabilidade da base colaborativa.

### Risco e Rotas 
É responsável pelo cálculo do nível de perigo de uma região e pela geração de rotas seguras. Este módulo utiliza o padrão Strategy para alternar entre uma estratégia baseada no histórico estatístico de ocorrências e outra que prioriza eventos recentes ou previsão por horário.

### Avaliações 
Gerencia o registro de ocorrências, a validação de dados e o sistema de verificação coletiva, onde outros usuários podem confirmar ou contestar a veracidade de um reporte feito por terceiros.

### Estabelecimentos Seguros 
Trata o processo de cadastro e concessão do Selo de Local Seguro, a busca por raio geográfico para clientes e entregadores. Gerencia, também, a lógica de interação entre clientes e donos de estabelecimentos.

### Alertas e Notificações 
Monitora o deslocamento do usuário em tempo real e gerencia o timer de segurança. Este módulo aciona alertas preventivos por meio da NotificationFacade, que isola o domínio dos detalhes técnicos do Firebase Cloud Messaging, aplicando o padrão Facade.

> [!Note]
> Os módulos não se comunicam entre si diretamente. Quando uma interação entre eles é necessária, como o envio de uma localização para o cálculo de risco, ela se dá por intermédio da Camada de Aplicação/API, que coordena as chamadas entre os serviços envolvidos para garantir que as regras de negócio sejam aplicadas corretamente.

## Camada de Persistência

A Camada de Persistência corresponde às classes Repository, responsáveis por intermediar a comunicação entre a Camada de Lógica (Domínio) e o banco de dados PostgreSQL/PostGIS. Ela funciona como uma camada de abstração que encapsula as operações de consulta, cadastro, atualização e remoção de dados, garantindo que o restante do sistema não precise lidar com detalhes técnicos de SQL ou extensões espaciais.

Seu papel é:

- Organizar o acesso aos dados relacionais e geográficos;
- Isolar a lógica de negócio do acesso direto ao banco de dados;
- Executar consultas espaciais complexas utilizando a extensão PostGIS;
- Converter registros do banco de dados em objetos compreensíveis pela Camada de Lógica;
- Garantir a integridade da persistência de informações críticas, como contatos de emergência e zonas de risco;
- Centralizar a manutenção de tabelas e esquemas de dados.

As classes Repositories são organizadas de acordo com os domínios funcionais e entidades do sistema.

### Autenticação e Usuário

Repositórios relacionados ao armazenamento de perfis, credenciais e dados de socorro.

- UserRepository: gerencia a gravação e leitura de dados cadastrais e o histórico de credibilidade do usuário;
- EmergencyContactRepository: responsável por salvar e recuperar rapidamente os contatos de emergência em situações críticas.

### Risco e Rotas

Repositórios focados em dados georreferenciados para análise de perigo e navegação.

- RiskZoneRepository: consulta as zonas de calor e áreas de risco cadastradas no banco de dados para alimentar o cálculo de risco;
- RouteRepository: armazena o histórico de trajetos e parâmetros de rotas seguras geradas pelo sistema.

### Avaliações

Repositórios que lidam com a persistência de reportes colaborativos da comunidade.

- ReviewRepository: salva os dados das avaliações de localização, incluindo coordenadas geográficas, fotos anexadas e o status de validação coletiva (confirmações ou contestações).

### Estabelecimentos Seguros

Gerenciamento de dados sobre locais parceiros e o **Selo de Local Seguro**.

- SafePlaceRepository: realiza buscas espaciais por raio geográfico para encontrar estabelecimentos seguros e gerencia os dados de cadastro desses locais;
- PlaceReviewRepository: armazena as notas e comentários feitos por clientes sobre as experiências nos estabelecimentos.

### Alertas e Notificações

Persistência de logs de monitoramento e registros de comunicações preventivas.

- AlertRepository: registra o histórico de alertas emitidos e notificações enviadas aos usuários;
- TrackingRepository: responsável por armazenar temporariamente os dados de deslocamento para a função de compartilhamento de trajeto seguro.

## Camada de Infraestrutura

A Camada de Infraestrutura representa os recursos técnicos e serviços externos utilizados pelo sistema para executar funcionalidades específicas. Ela concentra dependências que não pertencem diretamente às regras de negócio, mas que são indispensáveis para o funcionamento da aplicação. Esta camada é segmentada nos seguintes componentes:

- PostgreSQL com extensão PostGIS: Responsável pelo armazenamento de todas as entidades relacionais e dados geográficos do sistema, permitindo consultas espaciais e cálculos de distância.

- Firebase: Provê infraestrutura para a autenticação segura (Firebase Auth) e para o envio de notificações push em tempo real (Firebase Cloud Messaging).

- API de Mapas: Utilizada para a renderização visual do mapa e para o processamento de rotas seguras no aplicativo.

- Serviços Nativos do Dispositivo: Gerencia o acesso ao GPS para captura da localização em tempo real e o controle de permissões de privacidade.

## Padrões de Projeto

O desenvolvimento do RuaSegura utiliza padrões de projeto (Design Patterns) para resolver problemas recorrentes de arquitetura, garantir o baixo acoplamento entre camadas e facilitar a evolução do sistema. Conforme o planejamento do projeto, foram implementados os seguintes padrões obrigatórios:

### Padrão Strategy (Comportamental)
Aplicado no módulo de RiskLogic dentro da Camada de Domínio.

- Definição: Permite definir uma família de algoritmos, encapsulá-los e torná-los intercambiáveis.
- Uso no RuaSegura: O sistema utiliza este padrão para alternar entre diferentes formas de calcular o risco urbano (Heurística, Baseada em Horário ou Machine Learning) sem que a Camada de Aplicação precise conhecer a lógica interna do cálculo.
- Benefício: Permite que o algoritmo de cálculo de risco evolua para modelos preditivos (utilizando Pandas e Scikit-learn) sem a necessidade de alterar a estrutura principal do sistema ou a interface mobile.

###  Padrão Facade (Estrutural)
Aplicado na Camada de Infraestrutura para gerenciar integrações com serviços externos.

- Definição: Provê uma interface unificada e simplificada para um conjunto de interfaces em um subsistema complexo.
- Uso no RuaSegura: As classes NotificationFacade e MapProviderFacade encapsulam as APIs complexas de terceiros, como o Firebase Cloud Messaging para notificações e as APIs de Mapas para renderização de rotas.
- Benefício: Evita que o restante do sistema dependa diretamente de implementações específicas de fornecedores externos. Caso seja necessário trocar o provedor de mapas, a alteração fica restrita à Facade na Camada de Infraestrutura.

### Padrão Repository (Estrutural)
Aplicado na Camada de Persistência para a mediação e acesso aos dados.

- Definição: Separa a lógica que recupera os dados e os mapeia para o modelo de domínio da lógica de negócio que atua sobre esses dados.
- Uso no RuaSegura: Classes como ReviewRepository e SafePlaceRepository isolam o uso de comandos SQL e as funções geográficas da extensão PostGIS.
- Benefício: Garante que os serviços da camada de domínio não precisem conhecer detalhes técnicos de acesso ao banco de dados ou tipos de dados geográficos complexos, facilitando a manutenção e a testabilidade do backend.
