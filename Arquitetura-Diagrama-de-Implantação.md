# Diagrama de Implantação
Esse é o diagrama de implantação do Rua Segura:

<img width="721" height="311" alt="implant drawio" src="https://github.com/user-attachments/assets/69b3912a-7caa-45e4-877f-6132d622ed2f" />


***

A estrutura é composta por quatro nós principais que dividem as responsabilidades definidas na arquitetura em camadas: o nó Smartphone representa o dispositivo do usuário final, onde reside o artefato desenvolvido em React Native, o qual hospeda a Camada de Apresentação e é responsável pela interface gráfica, renderização de mapas e captura de coordenadas geográficas via hardware de GPS. Já o processamento central ocorre no nó denominado Servidor Cloud, que abriga o backend em FastAPI e o motor de inteligência artificial voltado à predição de riscos urbanos, além de que ele engloba as camadas de Aplicação/API, Domínio e Persistência, centralizando as regras de negócio e a coordenação dos casos de uso, como o cálculo estatístico de ocorrências para previsões futuras. Ademais, o nó Servidor de Banco de Dados hospeda a instância do PostgreSQL com a extensão PostGIS, representando a Camada de Infraestrutura voltada ao armazenamento, sendo que o isolamento deste nó garante que consultas geográficas complexas não interfiram na disponibilidade do servidor de aplicação. Por fim, o nó Firebase integra a Camada de Infraestrutura através de serviços externos, sendo responsável pelo gerenciamento de identidade, armazenamento de mídias e serviço de notificações em tempo real, permitindo alertas eficientes sobre riscos próximos.

As interações entre os nós são estabelecidas através de protocolos de rede seguros, onde a comunicação entre o Smartphone e o Servidor Cloud utiliza HTTPS com tráfego em formato JSON. A integração com o Banco de Dados ocorre via protocolo TCP/IP, enquanto as relações com o Firebase são segmentadas entre HTTPS/TLS para o dispositivo móvel e HTTPS/Admin SDK para o servidor de aplicação.