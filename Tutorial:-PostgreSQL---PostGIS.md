# PostgreSQL
link do vídeo tutorial: https://drive.google.com/drive/folders/1kZKQK3tP5EFEqfbtiurju0ssvNmaKnpf?usp=drive_link

## 1. Instalação do PostgreSQL
Primeiramente, acesse a página oficial de download do PostgreSQL e selecione o instalador correspondente ao seu sistema operacional. O PostgreSQL disponibiliza pacotes e instaladores prontos para diferentes plataformas. Para esse tutorial, será mostrado a instalação no Windows 11.

Link para download do instalador:
https://www.enterprisedb.com/downloads/postgres-postgresql-downloads

Durante a instalação, mantenha selecionados estes componentes:

PostgreSQL Server = É o servidor do banco de dados propriamente dito;
pgAdmin 4 = É uma ferramenta gráfica para administrar o PostgreSQL;
Command Line Tools = São ferramentas de linha de comando do PostgreSQL. A principal delas é o psql, que permite acessar e administrar o banco pelo terminal;
StackBuilder = É uma ferramenta auxiliar que permite instalar componentes extras relacionados ao PostgreSQL.

Depois disso, será solicitada uma senha para o **usuário administrador**, normalmente chamado postgres. Guarde essa senha, pois ela será usada para conectar ao banco.

Escolha a porta em que servidor ficará escutando e o **fuso horário** que será utilizando no BD. Recomendo deixar em **DEFAULT**. Após essa etapa, espere a finalização da instalação.

### Instalando o PostGIS
Após finalizar a instalação do PostgreSQL, o instalador pode abrir o **Stack Builder**. Essa ferramenta é usada para instalar componentes adicionais que não vêm obrigatoriamente instalados junto com o PostgreSQL, como extensões, drivers e ferramentas complementares.

Nesta tela, selecione a instalação local do PostgreSQL que foi criada anteriormente.

<img alt="postgresql_stackbuilder2" src="https://github.com/user-attachments/assets/dfbd0eff-8b15-4644-8107-1d64bdf519c8" />


A opção **`<remote server>`** só deve ser usada caso o PostgreSQL esteja instalado em outro servidor. Para este tutorial, como estamos configurando o banco localmente, devemos selecionar a instalação local do PostgreSQL e clicar em **Next**.

Depois disso, o Stack Builder carregará a lista de pacotes disponíveis para essa versão do PostgreSQL. Procure pela categoria de extensões espaciais, geralmente chamada de **Spatial Extensions**, e selecione o **PostGIS** para instalação.

<img width="665" height="465" alt="image" src="https://github.com/user-attachments/assets/a6c88023-c77b-4668-8ce3-f16f1540b166" />

Depois, escolhemos quais componentes do PostGIS Bundle serão instalados. Mantemos selecionados os principais componentes do PostGIS Bundle. A opção `Create spatial database` foi deixada desmarcada porque o banco de dados será criado manualmente no tutorial. 
Após conferir os componentes selecionados, clique em `Next` para continuar a instalação.

Após essa etapa, as instalações estão completas.

## 2. Como utilizar o PostgreSQL
Nesse tutorial, usaremos exemplos inseridos dentro do contexto funcional do nosso projeto "Rua Segura". O objetivo é simular a funcionalidade de "registro de ocorrência", em que o usuário registra uma ocorrência informando o tipo, a descrição, a latitude, a longitude e o período do dia.

### Criando uma Banco de Dados
Abra o pgAdmin 4 e abra o QueryTools do banco `postgres`, que já existe por padrão e funciona como banco administrativo.

No Query Tool do pgAdmin, execute o seguinte comando SQL:

```sql
CREATE DATABASE rua_segura
    WITH
    OWNER = postgres
    ENCODING = 'UTF8'
    CONNECTION LIMIT = -1;
```
A opção  `CONNECTION LIMIT = -1` indica que não há limite específico de conexões definido para esse banco.

### Ativação do PostGIS
Para manipular dados geográficos, é preciso ativar o PostGIS dentro do banco que criamos. Para isso abra o QueryTool do banco criado e execute:

```sql 
CREATE EXTENSION IF NOT EXISTS postgis;
```

Para verificar se a ativação foi feita corretamente:
```sql 
SELECT postgis_full_version();
```

## 3. Comandos úteis

Verificar o banco de atual: `SELECT current_database();`
Alterar o nome do banco de dados: `ALTER DATABASE rua_segura RENAME TO rua_segura_dev;` 

### Criando uma Tabela
Exemplo: Tabela de Ocorrências

No QueryTools do seu banco, execute:

```sql
CREATE TABLE ocorrencias (
    id SERIAL PRIMARY KEY,
    tipo VARCHAR(50) NOT NULL,
    descricao TEXT,
    bairro VARCHAR(100) NOT NULL,
    data_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
### Inserção de Dados
Para adicionar um registro de crime, por exemplo:
```sql 
INSERT INTO ocorrencias (tipo, descricao, bairro)
VALUES
('assalto', 'Relato de assalto próximo a uma parada de ônibus.', 'Centro'),
('furto', 'Furto de celular em via pública.', 'Ininga'),
('golpe', 'Tentativa de golpe abordando pedestres.', 'Dirceu');
```

### Consulta de Dados
Para consultar todos os dados da tabela: `SELECT * FROM ocorrencias;`
Para consultar apenas alguns campos: 
``` sql
SELECT id,
    tipo,
    data_registro,
    bairro
FROM ocorrencias;
```
### Filtragem por Dados
Podemos filtrar uma pesquisa por uma "especificação" que definirmos. Por exemplo, podemos retornar apenas as ocorrências do tipo assalto:
```sql
SELECT *
FROM ocorrencias
WHERE tipo = 'assalto';
```

### Atualização de Dados
Para atualizar um campo de um dado, primeiro selecionamos o que queremos:
```sql
SELECT *
FROM ocorrencias
WHERE id = 1;
```
E depois atualizamos:

```sql
UPDATE ocorrencias
SET descricao = 'Relato de assalto próximo a uma parada de ônibus durante a noite.'
WHERE id = 1;
```

### Remoção de Dados
Para excluir um registro

```sql
DELETE FROM ocorrencias
WHERE id = 3;
```

## 4. Exemplos
### Persistência Local
Com os dados que inserimos anteriormente, mesmo se fecharmos o pgAdmin 4, eles continuam armazenados no PostgreSQL mesmo após o encerramento da ferramenta usada para acessar o banco. Os dados não ficam salvos apenas temporariamente na tela ou na memória da aplicação. Eles são gravados no banco de dados.
### Persistência e Comunicação com Servidor 
Utilizando o exemplo da tabela "ocorrências" criada anteriormente, vamos adicionar dois campos com o comando:
```sql
ALTER TABLE ocorrencias
ADD COLUMN IF NOT EXISTS latitude DOUBLE PRECISION,
ADD COLUMN IF NOT EXISTS longitude DOUBLE PRECISION;
```
Para o exemplo, seguiremos o seguinte fluxo de acesso ao banco de dados: Cliente --> API / Back-end --> PostgreSQL

Para o registro de um crime, o cliente envia os dados para a API em formato JSON:
```JSON
  {"tipo": "furto",
  "descricao": "Furto de celular relatado em via pública.",
  "bairro": "Ininga",
  "latitude": -5.0910,
  "longitude": -42.8030}
```

A API recebe esses dados e executa um comando equivalente a:
```sql
INSERT INTO ocorrencias (
    tipo,
    descricao,
    bairro,
    latitude,
    longitude
)
VALUES (
    'furto',
    'Furto de celular relatado em via pública.',
    'Ininga',
    -5.0910,
    -42.8030
);
```

Mesmo que a API seja encerrada e executada novamente, os dados permanecem salvos no PostgreSQL. Basta encerrar a aplicação e testar fazendo uma consulta sql ao banco.

### PostGIS para Consulta Geográfica
O PostGIS é uma extensão do PostgreSQL que permite trabalhar com dados geográficos. Com ele, é possível armazenar coordenadas, calcular distâncias e buscar registros próximos de uma localização.

Neste exemplo, vamos usar o PostGIS para consultar ocorrências próximas de uma coordenada de referência.

E se quisermos saber "Quais ocorrências estão em até 1 km de uma determinada localização?"

- Primeiro, ative a extensão utilizando o comando demonstrado na seção "Ativando PostGIS";

Vamos adicionar à nossa tabela uma coluna própria para o PostGIS:

```sql
ALTER TABLE ocorrencias
ADD COLUMN IF NOT EXISTS localizacao GEOGRAPHY(POINT, 4326);
```

geography = é um tipo usado para representar coordenada reais da terra;
parâmetro 4326 = é para indicar o sistema de coordenadas usado por GPS, latitude e longitude.

Preenchemos a coluna "localização" dos nossos dados:
```sql
UPDATE ocorrencias
SET localizacao = ST_SetSRID(
    ST_MakePoint(longitude, latitude),
    4326
)::geography
WHERE latitude IS NOT NULL
  AND longitude IS NOT NULL;
```
#### Inserir Ocorrências com Localização
Inserindo 2 novas ocorrências. 

```sql
INSERT INTO ocorrencias (tipo,descricao,bairro,latitude,longitude,localizacao)
VALUES
(
    'assalto',
    'Relato de assalto próximo a uma parada de ônibus.',
    'Centro',
    -5.0892,
    -42.8016,
    ST_SetSRID(ST_MakePoint(-42.8016, -5.0892), 4326)::geography
),

(
    'golpe',
    'Tentativa de golpe relatada por pedestres.',
    'Dirceu',
    -5.1200,
    -42.8500,
    ST_SetSRID(ST_MakePoint(-42.8500, -5.1200), 4326)::geography
);
```
#### Consultar ocorrências próximas
Buscar ocorrências em até 1 km de uma coordenada de referência. Sendo elas latitude: -5.0900 e longitude: -42.8020. Com os dados geográficos cadastrados, usamos a função `ST_DWithin` para buscar ocorrências dentro de um raio determinado, como 1000 metros. Também usamos `ST_Distance` para calcular a distância entre a coordenada de referência e cada ocorrência registrada.



```sql
SELECT
    id,
    tipo,
    descricao,
    bairro,
    latitude,
    longitude,
    data_registro
FROM ocorrencias
WHERE ST_DWithin(
    localizacao,
    ST_SetSRID(ST_MakePoint(-42.8020, -5.0900), 4326)::geography,
    1000
);
```
<img width="1299" height="140" alt="image" src="https://github.com/user-attachments/assets/6f0832d1-9b54-4ba4-990a-c4bfaf2e16ed" />

#### Cálcular a distância das ocorrências
Cálculo da distância entre a coordenada de referência e cada ocorrência.
```sql
SELECT
    id,
    tipo,
    bairro,
    ST_Distance(
        localizacao,
        ST_SetSRID(ST_MakePoint(-42.8020, -5.0900), 4326)::geography
    ) AS distancia_metros
FROM ocorrencias
WHERE localizacao IS NOT NULL
ORDER BY distancia_metros;
```
<img width="572" height="169" alt="image" src="https://github.com/user-attachments/assets/c474cf48-a00f-4f4b-9a67-b2b5cb0dcf8f" />

## 5. Referências
[Como Instalar e configurar o PostgreSQL no Windows e criar seu primeiro BANCO DE DADOS 2025 ](https://www.youtube.com/watch?v=vTfrw10hcrI);