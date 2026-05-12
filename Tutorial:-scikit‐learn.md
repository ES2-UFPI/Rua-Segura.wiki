# Scikit-learn

O Scikit-learn é uma biblioteca de código aberto para a linguagem Python, especializada em algoritmos de Machine Learning. No projeto Rua Segura, ele atua como um componente capaz de analisar padrões históricos de criminalidade para prever a probabilidade de risco em uma determinada localização e horário.

## 1. Preparação do Ambiente de Trabalho

Para garantir que o seu ambiente de inteligência artificial seja isolado e não cause conflitos com outras ferramentas do seu computador, utilizaremos um ambiente virtual (venv). Também certifique-se de ter o Python 3.8 ou superior instalado. Você pode verificar no terminal com: 

```
python --version.
```

### Criação e ativação do ambiente virtual

Navegue até a pasta do seu projeto de backend e execute para criar o ambiente:

```
python -m venv venv_ia
```

Já para ativar o ambiente: 

Windows: `.\venv_ia\Scripts\activate`

Linux/Mac: `source venv_ia/bin/activate`

Você notará o prefixo (venv_ia) no terminal, indicando que o ambiente está ativo.

### Instalação das Bibliotecas Necessárias

Com o ambiente ativo, instale os pacotes fundamentais:

```
pip install scikit-learn pandas joblib
```

Sendo que cada pacote possui sua função: 

- Pandas: Para manipulação dos dados de ocorrências.

- Scikit-learn: Para criação e treinamento do modelo.

- Joblib: Para salvar e carregar o modelo treinado.

## 2. Exemplos

### Exemplo Básico: O Padrão "Fit & Predict"
Ainda não decidimos qual vai ser o algoritmo utilizado, pois preferimos deixar para testar qual seria o melhor durante a fase de desenvolvimeto. Tendo isso em vista, esse exemplo demonstra o fluxo básico de treinamento, podendo ser substituído por qualquer modelo pelo qual decidirmos.

O Scikit-learn padroniza o treinamento de qualquer modelo. Não importa o algoritmo escolhido, o fluxo será sempre: carregar dados, instanciar o classificador, treinar com .fit() e prever com .predict(). Utilizaremos KNN como exemplo:

```
import pandas as pd
from sklearn.neighbors import KNeighborsClassifier

#Preparação dos dados históricos
X = [[-5.08, -42.80, 22], [-5.04, -42.78, 10]] # [Lat, Lng, Hora]
y = [1, 0] # [Risco Alto, Risco Baixo]

#Instalação do Algoritmo 
modelo = KNeighborsClassifier() 

# Treinamento Universal
modelo.fit(X, y)

print("Algoritmo treinado e pronto para testes!")
````

### Exemplo de Persistência

O processo de salvar e carregar é idêntico para qualquer modelo do Scikit-learn. No caso, basta utilizar a biblioteca jobLib para lidar com essa questão, sendo joblib.dump() responsável por salvar o modelo e joblib.load() para carregar o modelo salvo anteriormente.

```
import joblib

joblib.dump(modelo, 'melhor_modelo_ruasegura.pkl')

modelo_servidor = joblib.load('melhor_modelo_ruasegura.pkl')
````

### Exemplo de Comunicação com Servidor
O aplicativo mobile enviará as coordenadas atuais do usuário via requisição HTTP. O servidor processará esses dados usando o modelo carregado e devolverá uma resposta JSON.

````
from fastapi import FastAPI
import joblib

app = FastAPI()

@app.get("/api/v1/analisar-risco")
async def analisar(lat: float, lng: float, hora: int):
    # Carregamos o modelo atual
    clf = joblib.load('melhor_modelo_ruasegura.pkl')
    
    # Realizamos a predição baseada nos dados do celular
    resultado = clf.predict([[lat, lng, hora]])
    
    return {
        "risco_detectado": bool(resultado[0]),
        "mensagem": "Área com padrão de risco alto" if resultado[0] else "Área segura"
    }
````

### Tecnologia Específica: Pré-processamento Universal (StandardScaler)

Como latitudes e horas estão em escalas diferentes, usamos o StandardScaler para normalizar os dados de modo que todos tenham média 0 e desvio padrão 1.

Fórmula da Padronização: 
$$z = \frac{x - \mu}{\sigma}$$

````
from sklearn.preprocessing import StandardScaler

# Crie um escalonador para 'equilibrar' os dados antes de entregar à IA
scaler = StandardScaler()
X_treino_equilibrado = scaler.fit_transform(X)

# O modelo treinará com dados mais 'justos' entre si
modelo.fit(X_treino_equilibrado, y)
````

O 'scaler' também deve ser salvo com joblib para tratar os dados do aplicativo.

## 3. Referência
- [Documentação oficial scikit-learn](https://scikit-learn.org/0.21/documentation.html)