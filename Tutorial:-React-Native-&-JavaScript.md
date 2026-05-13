# React Native + JavaScript
Este tutorial mostrará o passo a passo de instalação, configuração e primeiros comandos para usar o React Native no Linux Ubuntu 24.04.4 LTS.

---
## 1. Preparação do ambiente

### Pré-requisitos

Primeiramente, use os seguintes comandos no terminal para conferir se as ferramentas estão instaladas no computador:

```bash
git --version       # Git
javac -version      # OpenJDK
make --version      # Build Essential
curl --version      # Curl
```
Caso alguma ferramenta não esteja instalada, siga as instruções abaixo:

<details>
<summary><strong>🔧 Git — não instalado?</strong></summary>

```bash
sudo apt update
sudo apt install git -y

# Verifique a instalação:
git --version
```

Após instalar, configure seu nome e e-mail:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

</details>

<details>
<summary><strong>🔧 OpenJDK — não instalado?</strong></summary>

O React Native requer o Java Development Kit (JDK). Instale a versão 17 (LTS recomendada):

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y

# Verifique a instalação:
javac -version   # Deve exibir "javac 17.x.x"
java -version
```

Configure a variável de ambiente `JAVA_HOME`. Adicione ao final do `~/.bashrc` ou `~/.zshrc`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

Recarregue o terminal:

```bash
source ~/.bashrc
```

</details>

<details>
<summary><strong>🔧 Build Essential — não instalado?</strong></summary>

O pacote `build-essential` inclui o `make` e outras ferramentas de compilação necessárias:

```bash
sudo apt update
sudo apt install build-essential -y

# Verifique a instalação:
make --version
```

</details>

<details>
<summary><strong>🔧 Curl — não instalado?</strong></summary>

```bash
sudo apt update
sudo apt install curl -y

# Verifique a instalação:
curl --version
```

</details>

### Instalação do Node.js

Link para download do instalador:
**https://nodejs.org/pt-br/download**

```bash
# Baixar e instalar o nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# Carregar o nvm sem precisar reiniciar o shell
\. "$HOME/.nvm/nvm.sh"

# Baixar e instalar o Node.js:
nvm install 24

# Verifique a versão do Node.js:
node -v # Deve exibir "v24.15.0".

# Verificar a versão do npm:
npm -v # Deve imprimir "11.12.1".
```

#### Instalação do Expo CLI

É possível baixar o Expo CLI globalmente:

```bash
npm install -g expo-cli
```

> A instalação global não é necessária. Um projeto pode ser criado localmente como será descrito a seguir.

### Instalação do Android Studio

**https://developer.android.com/studio?hl=pt-br**

Após instalar o Android Studio, configure as variáveis de ambiente. Adicione ao final do arquivo `~/.bashrc` ou `~/.zshrc`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Recarregue o terminal:

```bash
source ~/.bashrc
```

Dentro do Android Studio, acesse o **SDK Manager** e instale:

- Android SDK Platform 35
- Android SDK Build-Tools
- Android Emulator

Crie também um dispositivo virtual (AVD) pelo **AVD Manager** para rodar o emulador.

---

## 2. Como utilizar o React Native + JavaScript

Nesse tutorial, usaremos exemplos inseridos dentro do contexto funcional do nosso projeto **"Rua Segura"**. O objetivo é simular a funcionalidade de **"registro de ocorrência"**, em que o usuário registra uma ocorrência informando o tipo, a descrição, a latitude, a longitude e o período do dia.

### Criando o Projeto

No terminal, execute o comando abaixo para criar o projeto com o template padrão do Expo:

```bash
npx create-expo-app rua-segura --template blank
```

Acesse a pasta do projeto:

```bash
cd rua-segura
```

Inicie o servidor de desenvolvimento:

```bash
npx expo start
```

Será exibido um QR Code no terminal. Você pode:

- Escanear com o app **Expo Go** (disponível no Android/iOS) para rodar no dispositivo físico;
- Pressionar `a` para abrir no emulador Android;
- Pressionar `i` para abrir no simulador iOS (apenas macOS).

### Estrutura básica do Projeto

Após a criação, a estrutura de pastas será semelhante a:

```
rua-segura/
├── assets/          # Imagens, ícones e fontes
├── node_modules/    # Dependências instaladas
├── App.js           # Ponto de entrada da aplicação
├── app.json         # Configurações do app (nome, ícone, splash)
├── package.json     # Dependências e scripts do projeto
└── .gitignore
```

O arquivo principal é o `App.js`. Toda a interface começa a partir dele.


---

## 3. Comandos úteis

| Comando | Descrição |
|---|---|
| `npx expo start` | Inicia o servidor de desenvolvimento |
| `npx expo start --clear` | Inicia limpando o cache |
| `npx expo start --android` | Abre direto no emulador Android |
| `npx expo build:android` | Gera APK para distribuição (requer conta Expo) |
| `npm install <pacote>` | Instala uma dependência no projeto |
| `npx expo install <pacote>` | Instala dependências compatíveis com a versão do Expo |

### Instalar dependências comuns para o projeto

```bash
# Navegação entre telas
npx expo install @react-navigation/native
npx expo install react-native-screens react-native-safe-area-context

# Acesso à localização do dispositivo (GPS)
npx expo install expo-location

# Requisições HTTP para a API
npm install axios
```
---

## 4. Exemplos

### Enviando a Ocorrência para a API (Back-end)

Seguindo o mesmo fluxo demonstrado no tutorial de PostgreSQL — **Cliente → API / Back-end → PostgreSQL** —, veja como fazer a requisição HTTP a partir do app:

```javascript
import axios from 'axios';

const enviarParaAPI = async (ocorrencia) => {
  try {
    const resposta = await axios.post('http://192.168.1.100:3000/ocorrencias', {
      tipo: ocorrencia.tipo,
      descricao: ocorrencia.descricao,
      bairro: ocorrencia.bairro,
      latitude: ocorrencia.latitude,
      longitude: ocorrencia.longitude,
    });

    Alert.alert('Sucesso', 'Ocorrência enviada ao servidor!');
    console.log('Resposta da API:', resposta.data);
  } catch (erro) {
    Alert.alert('Erro', 'Não foi possível enviar a ocorrência.');
    console.error(erro);
  }
};
```

O JSON enviado ao servidor segue o mesmo formato descrito no tutorial de PostgreSQL:

```json
{
  "tipo": "furto",
  "descricao": "Furto de celular relatado em via pública.",
  "bairro": "Ininga",
  "latitude": -5.0910,
  "longitude": -42.8030
}
```

### Listando Ocorrências Recebidas da API

Para buscar e exibir ocorrências salvas no banco de dados:

```javascript
import { useEffect } from 'react';
import axios from 'axios';

useEffect(() => {
  const buscarOcorrencias = async () => {
    try {
      const resposta = await axios.get('http://192.168.1.100:3000/ocorrencias');
      setOcorrencias(resposta.data);
    } catch (erro) {
      console.error('Erro ao buscar ocorrências:', erro);
    }
  };

  buscarOcorrencias();
}, []);
```

> O `useEffect` com array de dependências vazio (`[]`) faz com que a busca ocorra automaticamente quando a tela é carregada.

### Persistência Local com AsyncStorage

Além da persistência no servidor utilizando PostgreSQL, também é possível armazenar dados localmente no dispositivo do usuário. Isso é útil para:

- salvar informações temporariamente;
- manter dados disponíveis mesmo sem internet;
- armazenar preferências do usuário;
- implementar cache de informações.

```text
📱 Aplicativo React Native
│
│ AsyncStorage.setItem()
▼
💾 Armazenamento Local do Dispositivo
```

> Diferente do PostgreSQL, os dados armazenados com `AsyncStorage` ficam salvos apenas no dispositivo do usuário.

#### Instalando o AsyncStorage

```bash
npx expo install @react-native-async-storage/async-storage
```

#### Salvando dados localmente

O exemplo abaixo salva a última ocorrência registrada no armazenamento interno do dispositivo:

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

const salvarOcorrenciaLocalmente = async (ocorrencia) => {
try {
await AsyncStorage.setItem(
'ultima_ocorrencia',
JSON.stringify(ocorrencia)
);

console.log('Ocorrência salva localmente!');
} catch (erro) {
console.error('Erro ao salvar ocorrência localmente:', erro);
}
};
```

Exemplo de objeto salvo:

```json
{
"tipo": "furto",
"descricao": "Furto de bicicleta em via pública.",
"bairro": "Centro",
"latitude": -5.0910,
"longitude": -42.8030
}
```

#### Recuperando dados salvos localmente

```javascript
import AsyncStorage from '@react-native-async-storage/async-storage';

const carregarOcorrenciaLocal = async () => {
try {
const dados = await AsyncStorage.getItem('ultima_ocorrencia');

if (dados !== null) {
const ocorrencia = JSON.parse(dados);

console.log('Ocorrência recuperada:', ocorrencia);
}
} catch (erro) {
console.error('Erro ao carregar ocorrência:', erro);
}
};
```

### Exemplo de Uso do GPS com expo-location

O React Native com Expo permite acessar a localização do dispositivo utilizando a biblioteca `expo-location`.

Essa funcionalidade pode ser usada para:

- capturar latitude e longitude;
- exibir a localização atual do usuário;
- registrar ocorrências automaticamente com coordenadas;
- integrar mapas e rotas.

#### Instalando a biblioteca

```bash
npx expo install expo-location
```

#### Obtendo a localização atual do dispositivo

```javascript
import * as Location from 'expo-location';

const obterLocalizacaoAtual = async () => {
// Solicita permissão de acesso à localização
const { status } = await Location.requestForegroundPermissionsAsync();

if (status !== 'granted') {
console.log('Permissão de localização negada.');
return;
}

// Obtém a localização atual
const localizacao = await Location.getCurrentPositionAsync({});

console.log('Latitude:', localizacao.coords.latitude);
console.log('Longitude:', localizacao.coords.longitude);
};
```

#### Exemplo de saída

```text
Latitude: -5.0910
Longitude: -42.8030
```

#### Fluxo de funcionamento

```text
📱 Aplicativo React Native
│
│ Solicita permissão de GPS
▼
📍 API expo-location
│
│ Retorna coordenadas do dispositivo
▼
🌎 Latitude e Longitude
```

> Em dispositivos físicos, o usuário deverá conceder permissão de acesso à localização para que a funcionalidade funcione corretamente.

#### Utilização no Projeto Rua Segura

No contexto do projeto **Rua Segura**, a localização pode ser utilizada para:

- registrar automaticamente o local da ocorrência;
- exibir ocorrências próximas ao usuário;
- alimentar mapas de áreas de risco;
- facilitar o monitoramento urbano em tempo real.

---

## 5. Referências

- [Documentação oficial do React Native](https://reactnative.dev/docs/getting-started)
- [Documentação oficial do Expo](https://docs.expo.dev/)
- [React Navigation — Navegação entre telas](https://reactnavigation.org/docs/getting-started)
- [expo-location — Acesso ao GPS](https://docs.expo.dev/versions/latest/sdk/location/)
- [Axios — Requisições HTTP](https://axios-http.com/ptbr/docs/intro)
- [Android Studio — Configuração do Emulador](https://developer.android.com/studio?hl=pt-br)
- [Node.js — Download](https://nodejs.org/pt-br/download)
- [Docker — Get Started](https://docker.com/get-started/)

