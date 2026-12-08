<div align="center">

<img src="public/assets/imgs/logomarca_s_fundo_360World.png" alt="360 World" width="220">

# 360 World

**Minha biblioteca pessoal dos jogos que marcaram a geração do Xbox 360**

![HTML5](https://img.shields.io/badge/HTML5-0b0b0b?style=for-the-badge&logo=html5&logoColor=107C10)
![CSS3](https://img.shields.io/badge/CSS3-0b0b0b?style=for-the-badge&logo=css&logoColor=107C10)
![JavaScript](https://img.shields.io/badge/JavaScript-0b0b0b?style=for-the-badge&logo=javascript&logoColor=107C10)
![Node.js](https://img.shields.io/badge/Node.js-0b0b0b?style=for-the-badge&logo=nodedotjs&logoColor=107C10)
![Express](https://img.shields.io/badge/Express-0b0b0b?style=for-the-badge&logo=express&logoColor=107C10)
![MySQL](https://img.shields.io/badge/MySQL-0b0b0b?style=for-the-badge&logo=mysql&logoColor=107C10)
![Chart.js](https://img.shields.io/badge/Chart.js-0b0b0b?style=for-the-badge&logo=chartdotjs&logoColor=107C10)

**[Sobre](#sobre-o-projeto)** · **[Conexão](#minha-conexão-com-o-xbox)** · **[ODS](#objetivos-da-onu)** · **[Telas](#o-site)** · **[Arquitetura](#arquitetura)** · **[Banco](#banco-de-dados)** · **[Como rodar](#como-rodar)**

</div>

---

## Sobre o projeto

O **360 World** reúne os jogos do Xbox 360 que mais me marcaram. Quem cria uma conta pode explorar a biblioteca, comentar os jogos e acompanhar no perfil os próprios números.

É o meu **Projeto Individual** do 1º semestre de Análise e Desenvolvimento de Sistemas na **SPTech**, feito em 2025 sobre o template web-data-viz.

## Minha conexão com o Xbox

Essa história começa por volta de 2014, no meu aniversário de 10 anos, o primeiro em que eu pude escolher o presente. Foi amor à primeira vista.

O Xbox trouxe um novo significado às reuniões de família. Com o Kinect, até quem tinha menos afinidade com tecnologia podia jogar. Para mim, o Xbox 360 é muito mais do que um console: significa família, união e amizade.

## Objetivos da ONU

| ODS | Como se conecta |
|---|---|
| **3 · Saúde e bem-estar** | Jogos de Kinect, como Kinect Sports e Just Dance, incentivam a atividade física. A meta 3.4 trata de saúde mental, e jogar alivia o estresse e fortalece conexões sociais |
| **11 · Cidades e comunidades sustentáveis** | A meta 11.4 trata do patrimônio cultural. Jogos retratam mitologias e ambientes históricos e fazem parte da formação de muita gente. Jogos são cultura |

## O site

| Tela | O que tem |
|---|---|
| **Início** | A história do Xbox 360, a relação do projeto com os ODS e a minha conexão com o console |
| **Cadastro e login** | Criação de conta com nome, gamertag, e-mail e senha. A sessão do usuário fica no `sessionStorage` |
| **Biblioteca** | 18 jogos vindos do banco, com capa, gênero e descrição, ordenados pelos mais comentados, e um gráfico de barras com os jogos mais comentados |
| **Comentários** | Formulário para comentar um jogo e a lista de comentários de todos os usuários |
| **Meu perfil** | Dados da conta, quantidade de comentários, jogo mais comentado e últimos comentários do usuário |

## Arquitetura

```mermaid
flowchart LR
    A["Navegador<br>HTML, CSS e JavaScript"] -->|"fetch"| B["Rota<br>(Express)"]
    B --> C["Controller"]
    C --> D["Model"]
    D -->|"SQL"| E[("MySQL")]
    E -->|"resultado"| D
    C -->|"resposta em JSON"| A
```

### Rotas da API

| Método | Rota | O que faz |
|:-:|---|---|
| POST | `/usuarios/cadastrar` | Cria uma conta |
| POST | `/usuarios/autenticar` | Faz o login |
| GET | `/biblioteca/buscarCards` | Lista os jogos com a quantidade de comentários |
| GET | `/dashboard/buscarDadosGraficoBarra` | Dados do gráfico de jogos mais comentados |
| GET | `/comentarios/buscarComentarios` | Lista os comentários |
| POST | `/comentarios/criarComentarios/:fkUsuario/:fkJogo` | Cria um comentário |
| GET | `/perfil/buscarComentariosUsuario/:fkUsuario` | Últimos comentários do usuário |
| GET | `/perfil/buscarQuantidadeComentarios/:fkUsuario` | Total de comentários do usuário |
| GET | `/perfil/buscarJogoMaisComentado/:fkUsuario` | Jogo que o usuário mais comentou |

### Estrutura de pastas

```
├── app.js              # servidor e registro das rotas
├── public/             # páginas, CSS, JavaScript e imagens
├── src/
│   ├── routes/         # endereços da API
│   ├── controllers/    # validação e resposta
│   ├── models/         # comandos SQL
│   └── database/       # conexão, script e modelagem
└── documentacao/       # documentação do projeto
```

## Banco de dados

Um usuário faz vários comentários, e um jogo recebe comentários de vários usuários.

```mermaid
erDiagram
    Usuario ||--o{ Comentario : escreve
    Jogos ||--o{ Comentario : recebe
    Usuario {
        int idUsuario PK
        varchar nome
        varchar gamertag
        varchar email
        varchar senha
    }
    Jogos {
        int idJogo PK
        varchar nome
        varchar genero
        varchar descricao
        varchar urlImagem
    }
    Comentario {
        int idComentario PK
        varchar descricao
        int fkUsuario FK
        int fkJogo FK
    }
```

## Como rodar

**Você precisa de:** Node.js e MySQL.

1. Clone o repositório e instale as dependências:
   ```bash
   git clone https://github.com/figuegab/projeto-individual-360World.git
   cd projeto-individual-360World
   npm install
   ```
2. Execute o script [`modelagem_logica_360_World.sql`](src/database/modelagem_logica_360_World.sql) no MySQL. Ele cria as tabelas e cadastra os jogos.
3. Preencha o `.env.dev` com os dados do seu banco:
   ```
   AMBIENTE_PROCESSO, DB_HOST, DB_DATABASE, DB_USER, DB_PASSWORD, DB_PORT, APP_PORT, APP_HOST
   ```
   O [`app.js`](app.js) começa em `desenvolvimento`, que lê o `.env.dev`. Para usar o `.env`, troque para `producao` no início do arquivo.
4. Inicie o servidor:
   ```bash
   npm start
   ```
5. Acesse o endereço mostrado no terminal.

---

<div align="center">

**Projeto Individual SPTech** · feito por [figuegab](https://github.com/figuegab)

</div>
