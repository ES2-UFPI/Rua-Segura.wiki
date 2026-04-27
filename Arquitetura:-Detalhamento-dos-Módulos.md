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

## Camada de Persistência

## Camada de Infraestrutura

## Padrões de Projeto

