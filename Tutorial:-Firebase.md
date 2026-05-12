# Firebase
## 1. Preparação do Ambiente de Trabalho
Primeiramente, é preciso acessar e configurar o Firebase. Como ele é um serviço em nuvem, isso significa criar o seu espaço nos servidores do Google e ativar as ferramentas que você vai precisar, só então você irá conectar esse ambiente ao seu aplicativo e ao seu servidor.
### Configurando o Ambiente Cloud do Firebase
A princípio, acesse o [Console do Firebase](https://console.firebase.google.com/) com a sua conta Google e clique em "Adicionar projeto".

<img width="1803" height="500" alt="Captura de tela 2026-05-11 173613" src="https://github.com/user-attachments/assets/65daef89-d63c-4bb5-9cc5-f7d220c43e40" />

Em seguida, nomeie o projeto como  "rua-segura-dev". Tenha em mente que nesse tutorial usaremos exemplos inseridos dentro do contexto funcional do nosso projeto.

Quando a plataforma perguntar sobre o Google Analytics, deixe desativado por enquanto. Isso simplifica a interface e foca apenas no que você precisará para o desenvolvimento inicial.

Para ativar o módulo Authentication: com o painel do projeto aberto, vá para o menu lateral, clique em Segurança > Authentication, depois em "Vamos começar" e ative a opção "E-mail/senha", pois é a forma de login que utilizaremos no aplicativo. Por fim, salve as alterações.

Por outro lado, o módulo Cloud Messaging já vem ativo por padrão quando você registra os aplicativos, mas é bom dar uma olhada na aba DevOps e engajamento > Messaging no menu para se familiarizar.

### Integração com o Aplicativo (React Native)

Para realizar essa integração, é preciso registrar o app no firebase. Para tal, na página inicial do seu projeto, clique em "Adicionar App", no ícone do Android (depois  repita todo o processo que virá a seguir para iOS) e insira o nome do pacote do aplicativo, nesse caso: com.ruasegura.app.

<img width="1880" height="500" alt="Captura de tela 2026-05-11 191330" src="https://github.com/user-attachments/assets/28ceec13-cf1e-4c68-a9d5-7e82c99fb213" />

Em seguida, o Firebase gerará um arquivo chamado google-services.json (para Android) ou GoogleService-Info.plist (para iOS).

Baixe esse arquivo e coloque-o dentro da pasta nativa correspondente no seu projeto React Native (android/app/ ou no Xcode), pois esse é o arquivo que diz ao aplicativo para qual nuvem enviar os dados.

<img width="1875" height="500" alt="Captura de tela 2026-05-11 191522" src="https://github.com/user-attachments/assets/5832175f-6045-4724-a1a9-c5c8a2849d22" />

Próximo passo é preparar o Gradle para reconhecer os serviços do Google. Esse processo exige a edição de dois arquivos chamados build.gradle, que possuem funções distintas e ficam em locais diferentes do projeto.

O primeiro arquivo localiza-se na raiz da pasta android e atua no nível geral do projeto. Nele, você deve acessar o bloco de dependências de construção e adicionar a referência ao plugin do Google Services. No arquivo build.gradle, adicione dentro de buildscript > dependencies:

```
plugins {
// ...

// Add the dependency for the Google services Gradle plugin
id("com.google.gms.google-services") version "4.4.4" apply false

}
```

O segundo arquivo encontra-se dentro da pasta android/app e gerencia as configurações específicas do seu aplicativo. Neste documento, é necessário declarar a aplicação do plugin do Google Services para ativá-lo de fato. Além disso, você deve adicionar à seção de dependências a importação do BoM (Bill of Materials) do Firebase. O BoM é uma ferramenta que garante que todas as versões das bibliotecas sejam compatíveis entre si.

No final do arquivo, adicione:

```
plugins {
  id("com.android.application")

  // Add the Google services Gradle plugin
  id("com.google.gms.google-services")

  ...
  }
```

No bloco dependencies, adicione:

```
dependencies {
  // Import the Firebase BoM
  implementation(platform("com.google.firebase:firebase-bom:34.13.0"))
```

Para concluir a integração, basta salvar os dois documentos editados e executar a construção do projeto novamente pelo terminal. O Gradle fará a leitura das novas instruções e realizará a sincronização automática de todas as dependências.

Por fim, abra o terminal, navegue até a pasta do React Native e execute o comando abaixo para instalar as ferramentas que conversarão com o Firebase:

```
npm install @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/messaging
```

### Integração com o Servidor (FastAPI)

Será utilizado o Admin SDK para dar privilégios totais ao nosso servidor.

Volte ao Console do Firebase, clique em "Configurações" no canto superior esquerdo e vá em "Contas de serviço". Então aperte no botão azul "Gerar nova chave privada" e o navegador fará o download de um arquivo JSON.

<img width="1197" height="600" alt="Captura de tela 2026-05-11 195019" src="https://github.com/user-attachments/assets/75ec9591-c4b5-4d7f-8ac6-0e7c70bfc6ea" />

Salve o arquivo JSON na raiz do seu projeto FastAPI.

⚠️ Nunca suba esse arquivo para o GitHub! Adicione o nome dele imediatamente ao seu arquivo .gitignore.

Por fim, instalaremos o SDK dentro de um ambiente virtual Python isolado. Para tal, abra o terminal e navegue até a pasta do seu servidor FastAPI.

Caso ainda não tenha criado o ambiente virtual para o projeto, execute o comando:

```
python -m venv venv
```

Agora, ative-o para que as instalações ocorram dentro dele. Execute o comando correspondente ao seu sistema operacional:

No Windows:
```
.\venv\Scripts\activate
```

No Mac/Linux: 
```
source venv/bin/activate
```

Você saberá que deu certo se aparecer a marcação (venv) no início da linha do seu terminal. Com o ambiente ativado, instale o SDK oficial do Firebase para servidores:

```
pip install firebase-admin
```
## 2. Exemplos
### Cadastro de Usuário (Authentication)
O principal papel do Firebase Authentication no nosso projeto é servir como um local extremamente seguro para guardar as credenciais dos usuários. Em vez de assumirmos o risco de armazenar senhas diretamente no nosso banco de dados, nós delegamos essa responsabilidade para a infraestrutura do Google.

Na prática, quando o usuário preenche o e-mail e a senha no aplicativo React Native e clica em "Cadastrar", o nosso código não envia a senha para a nossa API FastAPI. Em vez disso, o aplicativo se comunica diretamente com os servidores do Firebase. O Firebase criptografa e guarda a senha, e nos devolve um comprovante de operação realizada com sucesso: um Identificador Único chamado UID (User ID).

Exemplo no Front-end:

``` 
import auth from '@react-native-firebase/auth';

async function cadastrarUsuario(email, senha) {
  try {
    // O aplicativo fala diretamente com o Google para criar a conta
    const credencial = await auth().createUserWithEmailAndPassword(email, senha);
    
    // O Firebase confirma a criação e nos entrega o UID exclusivo deste usuário
    console.log('Conta criada com segurança no Firebase!');
    console.log('O ID único gerado foi:', credencial.user.uid);
    
    // Retornamos o UID para que o próximo passo (salvar no nosso banco) aconteça
    return credencial.user.uid;
    
  } catch (error) {
    // O Firebase já possui validações automáticas embutidas
    if (error.code === 'auth/email-already-in-use') {
      console.log('Este e-mail já está cadastrado em outra conta.');
    }
    console.error('Erro ao cadastrar:', error.code);
  }
}
```

### Registro do Token de Notificação

Para que o sistema Rua Segura consiga enviar um alerta de perigo diretamente para a tela do celular do usuário, o nosso servidor FastAPI precisa saber o "endereço de entrega" exato daquele aparelho, e no ambiente de notificações push, esse endereço é chamado de FCM Token (Firebase Cloud Messaging Token).

O fluxo de comunicação com o servidor funciona da seguinte forma:

- 1 -  O aplicativo (Front-end) "pergunta" ao Firebase qual é o FCM Token daquele celular físico.

- 2 - O Firebase gera e devolve essa chave longa, a qual é uma string de texto.

- 3 - O Firebase sabe a chave, mas a nossa IA não sabe, por isso, o aplicativo deve pegar esse token e fazer uma requisição HTTP via fetch para a nossa API principal, vinculando o celular ao perfil do usuário no nosso banco de dados PostgreSQL.

Exemplo no Front-end:

```
import messaging from '@react-native-firebase/messaging';

async function enviarTokenParaServidor(usuarioId) {
  // 1. Solicita ao Firebase a "placa de identificação" (Token) deste aparelho
  const fcmToken = await messaging().getToken();
  
  // 2. Prepara os dados: quem é o usuário e qual é o celular que ele está usando agora
  const payload = {
    uid_do_usuario: usuarioId,
    token_dispositivo: fcmToken
  };

  // 3. Comunica-se com o nosso Back-end central enviando o JSON
  await fetch('https://sua-api-ruasegura.com/usuarios/atualizar-token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });
  
  console.log('Servidor Rua Segura atualizado! Agora a API sabe para onde enviar os alertas.');
}
```

### Disparo de Alerta de Risco (FCM)
Para nosso sistema agir de forma ativa, alertando o usuário sobre ameaças calculadas pela nossa IA de predição, utilizamos o Firebase Admin SDK na nossa Camada de Aplicação (FastAPI).

O que de fato acontece no servidor:
imagine que a nossa Inteligência Artificial detectou um risco alto de assalto no bairro Ininga. O servidor FastAPI consulta no PostgreSQL quais usuários estão navegando pelo mapa daquela região e recupera os FCM Tokens desses celulares (que salvamos no passo anterior).

Com os tokens em mãos, o nosso servidor aciona o Admin SDK do Firebase e diz: "Google, faça o favor de acordar estes celulares específicos e exiba esta mensagem na tela de bloqueio deles". O Firebase cuida de toda a complexidade de rede para entregar o banner de forma imediata.

Exemplo no Back-end:

```
import firebase_admin
from firebase_admin import messaging

def disparar_alerta_preventivo(token_do_usuario, tipo_ocorrencia, rua_em_perigo):
    """
    Função chamada pela Camada de Lógica quando a IA detecta um perigo iminente.
    """
    
    # 1. Montamos a estrutura visual da notificação que aparecerá no celular
    mensagem = messaging.Message(
        notification=messaging.Notification(
            title="⚠️ Rua Segura: Alerta de Área de Risco",
            body=f"Cuidado! Padrão de {tipo_ocorrencia} detectado nas proximidades da {rua_em_perigo}.",
        ),
        # 2. Informamos o destinatário exato usando o token
        token=token_do_usuario, 
    )

    try:
        # 3. Disparamos a ordem pela internet. 
        # O Servidor FastAPI manda a mensagem pro Firebase, e o Firebase manda pro celular.
        response = messaging.send(mensagem)
        print("Sucesso! Notificação entregue ao dispositivo:", response)
        
    except Exception as e:
        print("Falha ao entregar notificação. O celular pode estar sem internet:", e)
```

## 3. Referências
- [Documentação Oficial Firebase](https://firebase.google.com/docs?hl=pt-br)