# Detalhamento dos Módulos

## Camada de Apresentação
A Camada de Apresentação corresponde ao aplicativo mobile desenvolvido em React Native  e é subdividida em quatro módulos: Autenticação, Mapa e Risco, Estabelecimentos e Perfil e Alertas.

O módulo de Autenticação concentra as telas de cadastro e login, além da tela de cadastro de contatos de emergência, que são salvos uma única vez e recuperados automaticamente em situações críticas.

O módulo de Mapa e Risco é o núcleo visual do aplicativo. Além de exibir a localização em tempo real, rotas seguras e o mapa de calor, este módulo contém a Interface de Cadastro de Avaliação de Localização. Por meio dela, o usuário reporta riscos da região (criminalidade ou infraestrutura) e anexa fotos, alimentando diretamente a base de dados colaborativa do mapa.

O módulo de Estabelecimentos agrupa as funcionalidades voltadas a locais seguros. Inclui a busca por estabelecimentos próximos, o formulário de cadastro para novos parceiros e a Interface de Avaliação de Experiência, onde clientes atribuem notas e comentários. Este módulo também provê o Painel do Dono, permitindo que proprietários visualizem os comentários e avaliações recebidas do local.

O módulo de Perfil e Alertas reúne a tela de perfil do usuário com sua nota de credibilidade, as configurações de permissão de localização e as telas relacionadas ao monitoramento de deslocamento e compartilhamento de trajeto.

Essa camada não deve conter regras de negócio. Seu papel é exclusivamente coletar dados do usuário, enviar requisições ao backend e apresentar os resultados recebidos. A comunicação entre módulos distintos, como o envio da localização capturada no módulo de Mapa para o disparo de uma notificação no módulo de Alertas, é gerenciada pelo estado global da aplicação.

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

> Essa camada não deve conter lógica complexa, cálculos ou decisões de negócio, pois essas responsabilidades pertencem à Camada de Lógica.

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

## Camada de Lógica

A Camada de Lógica concentra todas as regras de negócio e é subdividida em cinco módulos: Autenticação e Usuário, Risco e Rotas, Avaliações, Estabelecimentos Seguros e Alertas e Notificações. Cada um deles é responsável pela lógica relacionada às principais classes de dados do sistema.

Autenticação e Usuário gerencia o ciclo de vida do usuário, incluindo cadastro, perfil e contatos de emergência. É responsável pelo cálculo da Nota de Credibilidade com base na veracidade dos reportes anteriores, garantindo a confiabilidade da base colaborativa.

Risco e Rotas é responsável pelo cálculo do nível de perigo de uma região e pela geração de rotas seguras. Este módulo utiliza o padrão Strategy para alternar entre uma estratégia baseada no histórico estatístico de ocorrências e outra que prioriza eventos recentes ou previsão por horário.

Avaliações gerencia o registro de ocorrências, a validação de dados e o sistema de verificação coletiva, onde outros usuários podem confirmar ou contestar a veracidade de um reporte feito por terceiros.

Estabelecimentos Seguros cuida do processo de cadastro e concessão do Selo de Local Seguro, além da busca por raio geográfico para clientes e entregadores. Gerencia também a lógica de interação entre clientes e donos de estabelecimentos.

Alertas e Notificações monitora o deslocamento do usuário em tempo real e gerencia o timer de segurança. Este módulo aciona alertas preventivos por meio da NotificationFacade, que isola o domínio dos detalhes técnicos do Firebase Cloud Messaging, aplicando o padrão Facade.

Os módulos não se comunicam entre si diretamente. Quando uma interação entre módulos é necessária, como o envio de uma localização para o cálculo de risco, ela se dá pelo intermédio da Camada de Aplicação/API, que coordena as chamadas entre os serviços envolvidos para garantir que as regras de negócio sejam aplicadas corretamente.

## Camada de Persistência

## Camada de Infraestrutura

A Camada de Infraestrutura representa os recursos técnicos e serviços externos utilizados pelo sistema para executar funcionalidades específicas. Ela concentra dependências que não pertencem diretamente às regras de negócio, mas que são indispensáveis para o funcionamento da aplicação. Esta camada é segmentada nos seguintes componentes:

PostgreSQL com extensão PostGIS: Responsável pelo armazenamento de todas as entidades relacionais e dados geográficos do sistema, permitindo consultas espaciais e cálculos de distância.

Firebase: Provê infraestrutura para a autenticação segura (Firebase Auth) e para o envio de notificações push em tempo real (Firebase Cloud Messaging).

API de Mapas: Utilizada para a renderização visual do mapa e para o processamento de rotas seguras no aplicativo.

Serviços Nativos do Dispositivo: Gerencia o acesso ao GPS para captura da localização em tempo real e o controle de permissões de privacidade.

## Padrões de Projeto

