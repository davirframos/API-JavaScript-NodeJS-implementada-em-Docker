# 📰 Projeto: Sistema de Feed RSS BBC News

## 📌 Descrição do Projeto

O Sistema de Feed RSS BBC News é uma aplicação web desenvolvida para coletar, armazenar e exibir notícias da BBC através do feed RSS.

- 🚀 Backend em Node.js realiza a extração das notícias
- ☁️ Integração com AWS S3 para armazenar os dados em JSON
- 🌐 Frontend simples exibe as notícias de forma acessível

🎯 Objetivo: Fornecer acesso a notícias atualizadas da BBC, com armazenamento seguro na nuvem e visualização via interface web.

## 🛠️ Ferramentas Utilizadas

* ⚙ **Node.js/Express** 
* ☁️ **AWS S3 - Armazenamento em nuvem**
* 🐳 **Docker** 
* 💻 **HTML/CSS/JavaScript** 
* 🗃️ **Git** 
* 🧠 **Visual Studio Code** 

## 🚀 Como Utilizar o Sistema

#### ✅ Pré-requisitos

- ##### Ter instalado:

* Node.js(v18 ou superior)

* OU Docker

#### 📥 1. Clonar o repositório

```
git clone <url-do-repositório>

cd <nome-do-projeto>
```

#### 📦 2. Executar com Node.js

- npm install
- node indexraiz.js

#### 🐳 3. Executar com docker

- docker-compose up --build

##### 📌 Isso irá:
 
 - Construir a imagem Docker
 - Instalar as dependências
 - Iniciar o servidor na porta 3000

#### 🌐 4. - Acessar a aplicação no navegador local

- Interface Web: http://localhost:3000

#### ❌ 5. Parar a aplicação

- Se estiver usando Node.js: Pressione CTRL + C no terminal
- Se estiver usando Docker: Pressione CTRL + C e execute docker-compose down

## 🔎 Funcionalidades Principais

1. 🔍 **Busca de Notícias**: Extrai dados atualizados do feed RSS da BBC News
2. ☁ **Armazenamento em Nuvem**: Salva os dados obtidos no Amazon S3
3. 👁 **Visualização de Notícias**: Apresenta as notícias em uma interface web simples
4. ♻ **Atualização**: Atualiza a página automaticamente a cada 30 segundos

## 🗂 Estrutura do Projeto

```
sprints-2-3-pb-aws-marco/
├── api/
│   ├── rss/
│   │   ├── fetchRss.js
│   │   └── index.js
│   ├── s3/
│   │   ├── configS3.js
│   │   ├── downloadJson.js
│   │   └── uploadJson.js
│   ├── utils/
│   │   ├── autoUpdate.js
│   │   └── verificationLog.js
│   └── index.js
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── logs.js
│   │   └── script.js
│   └── index.html
├── .env
├── .gitignore
├── bbc-rss-key.pem
├── docker-compose.yml
├── Dockerfile
├── indexraiz.js
├── notepad.md
├── package-lock.json
├── package.json
└── README.md
```

## 🌍 URL de Acesso

🔗 http://44.196.30.136:3000/

## 👥 Integrantes (Grupo 3)

- 👨💻 Alexander Andrade
- 👨💻 Davi Ramos
- 👨💻 Gabriel Xavier
- 👩💻 Victoria Mayara