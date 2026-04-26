# Definição Tecnológica
Visto que o projeto trata-se de uma aplicação mobile, o stack tecnológico foi selecionado de acordo com o conhecimento prévio da equipe e com a adequação das tecnologias às demandas, assegurando que o Rua Segura possua uma arquitetura moderna e escalável.

## Front-end: React Native e Typescript
Considerando que o sistema deve ser acessível a uma ampla base de usuários, optou-se pelo framework React Native para o desenvolvimento mobile. Esta escolha permite a criação de uma aplicação multiplataforma (Android e iOS) com desempenho próximo ao nativo, utilizando um único código-base. Ademais, utiliza-se o TypeScript, uma extensão do JavaScript que adiciona tipagem estática ao projeto, fundamental para garantir a manutenibilidade do código e reduzir erros em tempo de execução, especialmente em uma aplicação que lida com diversos tipos de dados sensíveis e integrações de API.

## Back-end: FastAPI (Python)
O framework FastAPI, baseado em Python, foi selecionado para o desenvolvimento do back-end. A escolha justifica-se pelo seu alto desempenho — comparável ao Node.js e Go — graças ao suporte nativo a programação assíncrona. Além da velocidade, o FastAPI provê a geração automática de documentação (Swagger/OpenAPI), o que facilita a integração com o desenvolvimento do front-end. A linguagem Python também foi priorizada devido à sua vasta gama de bibliotecas voltadas para a análise de dados, o que favorece futuras implementações de inteligência e processamento estatístico das ocorrências de segurança.

## Banco de Dados: PostgreSQL
Como o projeto demanda a persistência de dados estruturados e relações complexas entre usuários e ocorrências, utiliza-se o PostgreSQL como sistema de gerenciamento de banco de dados relacional. O PostgreSQL destaca-se pela sua conformidade ACID e pelo suporte à extensão PostGIS. Esta extensão é importante para o projeto, pois permite o armazenamento e a consulta eficiente de objetos geográficos e cálculos de distância, permitindo que o sistema mapeie os riscos em regiões urbanas de forma precisa.

## Conexão Externa e Serviços Cloud: Firebase
o Firebase é integrado ao projeto em frentes complementares à infraestrutura principal, sendo responsável pelo gerenciamento seguro de acesso dos usuários via autenticação, pelo envio de push notifications em tempo real sobre áreas de risco e pelo armazenamento de mídias externas anexadas às ocorrências colaborativas.

## Inteligência de Dados e Modelagem Preditiva: Pandas e Scikit-learn
Para viabilizar a previsão de riscos em horários futuros com base no histórico de dados coletados, o projeto utiliza bibliotecas especializadas do ecossistema Python, como Pandas e Scikit-learn. Essas ferramentas são aplicadas no processamento estatístico e na implementação de modelos de aprendizado de máquina, permitindo a identificação de padrões temporais e geográficos de criminalidade.