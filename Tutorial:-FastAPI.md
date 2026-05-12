# FastAPI

## 1. Instalação

Primeiramente, certifique-se de ter o Python 3.10+ instalado. Para verificar:

```bash
python --version
```
e pip (Gerenciador de pacotes)

Crie um ambiente virtual para isolar as dependências do projeto:

```bash
# Criar o ambiente virtual
python -m venv venv

# Ativar — Linux/macOS:
source venv/bin/activate

# Ativar — Windows:
venv\Scripts\activate
```

Com o ambiente ativo, instale o FastAPI e o Uvicorn (servidor que vai rodar a aplicação):

```bash
pip install fastapi uvicorn
```

## 2. Como utilizar o FastAPI

Nesse tutorial, usaremos exemplos inseridos dentro do contexto funcional do projeto "Rua Segura". O objetivo é simular a funcionalidade de **registro de ocorrência**, em que o usuário registra uma ocorrência informando o tipo, a descrição, a latitude 
e a longitude.

### Criando a aplicação

Crie um arquivo `main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Rua Segura API no ar!"}
```
Para rodar o servidor:

```bash
uvicorn main:app --reload
```

Acesse http://localhost:8000 para ver a resposta, e http://localhost:8000/docs para a documentação interativa gerada automaticamente pelo FastAPI.

## 3. Comandos úteis

### Criando um endpoint com parâmetros

```python
@app.get("/ocorrencias/{id}")
def get_ocorrencia(id: int):
    return {"id": id, "mensagem": "Ocorrência encontrada"}
```

### Recebendo dados do cliente (POST)

Para receber dados em JSON, usamos um modelo Pydantic:

```python
from pydantic import BaseModel

class Ocorrencia(BaseModel):
    tipo: str
    descricao: str
    latitude: float
    longitude: float

@app.post("/ocorrencias/")
def criar_ocorrencia(ocorrencia: Ocorrencia):
    return {"mensagem": "Ocorrência registrada", "dados": ocorrencia}
```

O FastAPI valida automaticamente os dados recebidos. Se o cliente mandar um campo errado ou faltando, já retorna um erro 422 sem precisar escrever nenhuma validação manual.

### Retornando erros

```python
from fastapi import HTTPException

@app.get("/ocorrencias/{id}")
def get_ocorrencia(id: int):
    if id <= 0:
        raise HTTPException(status_code=404, detail="Ocorrência não encontrada")
    return {"id": id}
```

## 4. Exemplos

### Exemplo básico

API completa de registro de ocorrência, sem banco de dados, usando uma lista em memória:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List

app = FastAPI(title="Rua Segura API")

class Ocorrencia(BaseModel):
    tipo: str
    descricao: str
    latitude: float
    longitude: float

ocorrencias: List[dict] = []

@app.post("/ocorrencias/", status_code=201)
def criar_ocorrencia(ocorrencia: Ocorrencia):
    nova = {"id": len(ocorrencias) + 1, **ocorrencia.model_dump()}
    ocorrencias.append(nova)
    return nova

@app.get("/ocorrencias/")
def listar_ocorrencias():
    return ocorrencias
```

Testando com curl:

```bash
curl -X POST http://localhost:8000/ocorrencias/ \
  -H "Content-Type: application/json" \
  -d '{"tipo": "furto", "descricao": "Furto de celular na via pública.", "latitude": -5.0910, "longitude": -42.8030}'
```

Ou acesse http://localhost:8000/docs e teste direto pelo navegador.

## 5. Persistência Local (SQLite)
Ideal para testes rápidos sem precisar configurar um servidor de banco de dados externo.


```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

# Para persistência local em arquivo
DATABASE_URL = "sqlite:///./rua_segura_local.db"

engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

class Base(DeclarativeBase):
    pass

```

## 6. Persistência com PostgreSQL

Para conectar ao banco, instale as dependências:

```bash
pip install sqlalchemy psycopg2-binary
```

Configuração da conexão:

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

DATABASE_URL = "postgresql://postgres:senha@localhost:5432/rua_segura"

engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

class Base(DeclarativeBase):
    pass

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Modelo da tabela:

```python
# models.py
from sqlalchemy import Column, Integer, String, Float, DateTime
from sqlalchemy.sql import func
from database import Base

class Ocorrencia(Base):
    __tablename__ = "ocorrencias"

    id          = Column(Integer, primary_key=True, index=True)
    tipo        = Column(String(50), nullable=False)
    descricao   = Column(String, nullable=False)
    latitude    = Column(Float, nullable=False)
    longitude   = Column(Float, nullable=False)
    data_registro = Column(DateTime(timezone=True), server_default=func.now())
```

Endpoint salvando no banco:

```python
# main.py
from fastapi import FastAPI, Depends
from sqlalchemy.orm import Session
from database import get_db, engine
import models, schemas

models.Base.metadata.create_all(bind=engine)

app = FastAPI()

@app.post("/ocorrencias/", status_code=201)
def criar_ocorrencia(ocorrencia: schemas.OcorrenciaCreate, db: Session = Depends(get_db)):
    nova = models.Ocorrencia(**ocorrencia.model_dump())
    db.add(nova)
    db.commit()
    db.refresh(nova)
    return nova

@app.get("/ocorrencias/")
def listar_ocorrencias(db: Session = Depends(get_db)):
    return db.query(models.Ocorrencia).all()
```

Mesmo que a API seja encerrada e executada novamente, os dados permanecem salvos no PostgreSQL.

## 7. Comunicação com o App Mobile

O app React Native envia os dados da ocorrência para a API em formato JSON:

```javascript
// services/api.js — React Native
const BASE_URL = 'http://seu-servidor:8000';

export async function registrarOcorrencia(dados) {
  const response = await fetch(`${BASE_URL}/ocorrencias/`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(dados),
  });
  return response.json();
}
```

A API recebe esses dados e executa o INSERT no banco, seguindo o fluxo:

**App Mobile → API FastAPI → PostgreSQL**

## 8. PostGIS para Consulta Geográfica

Com o PostGIS ativado no banco, podemos buscar ocorrências próximas a uma coordenada. Instale a dependência:

```bash
pip install geoalchemy2
```

Adicionando coluna geográfica ao modelo:

```python
from geoalchemy2 import Geometry

class Ocorrencia(Base):
    __tablename__ = "ocorrencias"
    # ... demais colunas
    localizacao = Column(Geometry("POINT", srid=4326))
```

Inserindo com localização:

```python
from geoalchemy2.shape import from_shape
from shapely.geometry import Point

nova = models.Ocorrencia(
    tipo="furto",
    descricao="Furto de celular na via pública.",
    latitude=-5.0910,
    longitude=-42.8030,
    localizacao=from_shape(Point(-42.8030, -5.0910), srid=4326),
)
```

Buscando ocorrências em até 1 km de uma coordenada de referência (latitude: -5.0900, longitude: -42.8020):

```python
from sqlalchemy import func

@app.get("/ocorrencias/proximas/")
def ocorrencias_proximas(lat: float, lng: float, raio_metros: float = 1000, db: Session = Depends(get_db)):
    ponto_ref = func.ST_SetSRID(func.ST_MakePoint(lng, lat), 4326)
    return (
        db.query(models.Ocorrencia)
        .filter(func.ST_DWithin(
            func.ST_Transform(models.Ocorrencia.localizacao, 3857),
            func.ST_Transform(ponto_ref, 3857),
            raio_metros,
        ))
        .all()
    )
```

## 9. Referências

- **FastAPI — Documentação oficial:** https://fastapi.tiangolo.com
- **SQLAlchemy:** https://docs.sqlalchemy.org/en/20/
- **GeoAlchemy2:** https://geoalchemy-2.readthedocs.io
