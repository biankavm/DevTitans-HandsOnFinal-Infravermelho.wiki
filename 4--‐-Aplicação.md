# Funcionamento

O aplicativo vai funcionar com base em 3 telas principais:
1. Tela Inicial;
2. Lista dos Comandos Salvos;
3. Crie o seu Controle.

## Sobre a Tela Inicial:
Esta tela tem um design clean e funcional. Apresenta uma barra superior com o nome do app e um menu que direciona para mais informacoes sobre o app.

No corpo da tela são apresentados dois botões que direcionam o usuário para as demais telas.

Abaixo desses botões vem uma lista de acesso rápido para os controles já criados e salvos pelo usuário.


## Sobre a Tela da Lista de Comandos Salvos:
Esta tela segue o mesmo estilo de design da tela anterior.

No seu corpo está uma lista dos comandos já previamente salvos pelo usuário, e na lateral de cada comando um botão para adicionar o comando a um controle já salvo pelo usuário.

Na parte inferior da tela tem um botão de adicionar/salvar mais um comando, que vai ser responsável por receber o sinal que o Receptor do IR capturar e salvar na lista. Ao apertar o botão, são exibidas as mensagens "Configurar comando" onde o usuário deve dar um nome para o comando e, depois disso, "Esperando comando...". Assim, o app aguarda a resposta do IR físico com o último comando recebido pelo receptor. Quando o comando é reconhecido, o aplicativo mostra a mensagem "Comando configurado" e o novo comando é adicionado a lista.

E tbm um botão de remover algum dos comandos já listados.


## Sobre a Tela de Crie o seu Controle:
Esta tela segue o mesmo estilo de design da tela anterior.

Esta tela é responsável pela parte de criar um novo controle, selecionando quais dos comandos salvos serão adicionados neste controle.


# Estrutura da Aplicação no Android Studio (passível de mudança)

├── 📂 ui (Interface do Usuário - Jetpack Compose)

│ ├── 📂 screens (Telas do aplicativo)

│ │ ├── HomeScreen.kt (Tela inicial) 

│ │ ├── CreateControlScreen.kt (Criar novo controle)

│ │ ├── SavedCommandsScreen.kt (Lista de comandos salvos) 

│ │ ├── ControlDetailScreen.kt (Detalhes de um controle específico)

│ │ ├── SideMenu.kt (Menu lateral de navegação) 

│ ├── 📂 theme (Configuração de cores e estilos)

├── 📂 navigation (Gerenciamento de navegação entre telas)

│ ├── NavGraph.kt (Define as rotas e telas do app) 

├── 📂 data (Camada de dados: Banco de dados e Repositórios)

│ ├── 📂 database (Banco de dados Room - Persistência de dados)

│ │ ├── AppDatabase.kt (Instância do banco de dados Room)

│ │ ├── Command.kt (Entidade que representa um comando IR)

│ │ ├── Control.kt (Entidade que representa um controle personalizado)

│ │ ├── CommandDao.kt (DAO para gerenciar comandos no banco)

│ │ ├── ControlDao.kt (DAO para gerenciar controles no banco)

│ ├── 📂 repository (Gerencia a comunicação entre UI e Banco de Dados)

│ │ ├── CommandRepository.kt (Lida com as operações dos comandos IR)

│ │ ├── ControlRepository.kt (Lida com as operações dos controles)

├── MainActivity.kt (Atividade principal do aplicativo - Ponto de entrada)


# Atividades

## 4.1 Descobrir como funciona a HAL do IR
### (22/01/25)
Pesquisas feitas e alinhamento com o time de driver e HAL, que estão customizando a ConsumerIR para as necessidades do nosso projeto.


## 4.2 Definicão das Telas do App

### (23/01/25)
Definicao já concluída e descrita acima.
### (30/01/25)
Modelo das telas idealizado por Ágata e Maria Fernanda:

<img src="https://github.com/biankavm/DevTitans-HandsOnFinal-Infravermelho/blob/main/Imagens/Imagens%20Projeto/Telas_canvas.jpeg" alt="Crie seu Controle" width="1000">


## 4.3 Primeira versão das Telas e do App
As primeiras telas comecaram a ser feitas por Ágata e Maria Fernanda:

Tela inicial:

<img src="https://github.com/biankavm/DevTitans-HandsOnFinal-Infravermelho/blob/main/Imagens/Imagens%20Projeto/Aplicacao_controlesCriados.png" alt="Crie seu Controle" width="200">

Crie seu Controle:

<img src="https://github.com/biankavm/DevTitans-HandsOnFinal-Infravermelho/blob/main/Imagens/Imagens%20Projeto/Aplicacao_telaInicial.png" alt="Crie seu Controle" width="200">

Lista de comandos salvos:

<img src="https://github.com/biankavm/DevTitans-HandsOnFinal-Infravermelho/blob/main/Imagens/Imagens%20Projeto/Aplicacao_teste1.png" alt="Crie seu Controle" width="200">


## 4.4 Banco de Dados
Ágata já comecou a desenvolver o bando de dados do app.
O banco vai salvar os comandos salvos pelo usuário e vai ser acessado quando o usuário quiser selecionar os comandos e criar o seu controle personalizado.

## 4.5 Integracao com CostumerIrManager personalizado

## 4.5 Aperfeicoamento do App e design bonito e amigável
