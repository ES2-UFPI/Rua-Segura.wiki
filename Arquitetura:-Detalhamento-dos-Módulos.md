# Detalhamento dos Módulos

## Camada de Apresentação
A Camada de Apresentação corresponde ao aplicativo mobile desenvolvido em React Native  e é subdividida em quatro módulos: Autenticação, Mapa e Risco, Estabelecimentos e Perfil e Alertas.

O módulo de Autenticação concentra as telas de cadastro e login, além da tela de cadastro de contatos de emergência, que são salvos uma única vez e recuperados automaticamente em situações críticas.

O módulo de Mapa e Risco é o núcleo visual do aplicativo. Além de exibir a localização em tempo real, rotas seguras e o mapa de calor, este módulo contém a Interface de Cadastro de Avaliação de Localização. Por meio dela, o usuário reporta riscos da região (criminalidade ou infraestrutura) e anexa fotos, alimentando diretamente a base de dados colaborativa do mapa.

O módulo de Estabelecimentos agrupa as funcionalidades voltadas a locais seguros. Inclui a busca por estabelecimentos próximos, o formulário de cadastro para novos parceiros e a Interface de Avaliação de Experiência, onde clientes atribuem notas e comentários. Este módulo também provê o Painel do Dono, permitindo que proprietários visualizem os comentários e avaliações recebidas do local.

O módulo de Perfil e Alertas reúne a tela de perfil do usuário com sua nota de credibilidade, as configurações de permissão de localização e as telas relacionadas ao monitoramento de deslocamento e compartilhamento de trajeto.

Essa camada não deve conter regras de negócio. Seu papel é exclusivamente coletar dados do usuário, enviar requisições ao backend e apresentar os resultados recebidos. A comunicação entre módulos distintos, como o envio da localização capturada no módulo de Mapa para o disparo de uma notificação no módulo de Alertas, é gerenciada pelo estado global da aplicação.

## Camada de Aplicação


## Camada de Lógica

A Camada de Lógica concentra todas as regras de negócio e é subdividida em cinco módulos: Autenticação e Usuário, Risco e Rotas, Avaliações, Estabelecimentos Seguros e Alertas e Notificações. Cada um deles é responsável pela lógica relacionada às principais classes de dados do sistema.

Módulo de Autenticação e Usuário: Gerencia o ciclo de vida do usuário, incluindo cadastro, perfil e contatos de emergência. É responsável pelo cálculo da Nota de Credibilidade com base na veracidade dos reportes anteriores, garantindo a confiabilidade da base colaborativa.

Módulo de Risco e Rotas: Responsável pelo cálculo do nível de perigo de uma região e pela geração de rotas seguras. Este módulo utiliza o padrão Strategy para alternar entre uma estratégia baseada no histórico estatístico de ocorrências e outra que prioriza eventos recentes ou previsão por horário.

Módulo de Avaliações: Gerencia o registro de ocorrências, a validação de dados e o sistema de verificação coletiva, onde outros usuários podem confirmar ou contestar a veracidade de um reporte feito por terceiros.

Módulo de Estabelecimentos Seguros: Cuida do processo de cadastro e concessão do Selo de Local Seguro, além da busca por raio geográfico para clientes e entregadores. Gerencia também a lógica de interação entre clientes e donos de estabelecimentos.

Módulo de Alertas e Notificações: Monitora o deslocamento do usuário em tempo real e gerencia o timer de segurança. Este módulo aciona alertas preventivos por meio da NotificationFacade, que isola o domínio dos detalhes técnicos do Firebase Cloud Messaging, aplicando o padrão Facade.

Os módulos não se comunicam entre si diretamente. Quando uma interação entre módulos é necessária, como o envio de uma localização para o cálculo de risco, ela se dá pelo intermédio da Camada de Aplicação/API, que coordena as chamadas entre os serviços envolvidos para garantir que as regras de negócio sejam aplicadas corretamente.

## Camada de Persistência

## Camada de Infraestrutura

## Padrões de Projeto

