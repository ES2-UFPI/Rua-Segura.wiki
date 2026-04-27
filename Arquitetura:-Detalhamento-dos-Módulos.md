# Detalhamento dos Módulos

## Camada de Apresentação
A Camada de Apresentação corresponde ao aplicativo mobile desenvolvido em React Native  e é subdividida em quatro módulos: Autenticação, Mapa e Risco, Estabelecimentos e Perfil e Alertas.
* O módulo de Autenticação concentra as telas de cadastro e login, além da tela de cadastro de contatos de emergência, que são salvos uma única vez e recuperados automaticamente em situações críticas.
* O módulo de Mapa e Risco é o núcleo visual do aplicativo, exibindo a localização atual do usuário, o nível de risco da região, rotas seguras e o mapa de calor por horário.
* O módulo de Estabelecimentos agrupa as telas de busca de locais seguros próximos, visualização de detalhes e formulário de cadastro de um novo estabelecimento, além do painel do dono com comentários e avaliações recebidas.
* O módulo de Perfil e Alertas reúne a tela de perfil do usuário com sua nota de credibilidade, as configurações de permissão de localização e as telas relacionadas ao monitoramento de deslocamento e compartilhamento de trajeto.Essa camada não deve conter regras de negócio. Seu papel é exclusivamente coletar dados do usuário, enviar requisições ao backend e apresentar os resultados recebidos. A comunicação entre módulos distintos, como o envio da localização capturada no módulo de Mapa para o disparo de uma notificação no módulo de Alertas, é gerenciada pelo estado global da aplicação.

## Camada de Aplicação

## Camada de Lógica

## Camada de Persistência

## Camada de Infraestrutura

## Padrões de Projeto

