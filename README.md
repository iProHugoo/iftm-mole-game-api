# Mole Game API

> Servidor do Mole Game: guarda os jogadores e o ranking.

| | |
|---|---|
| **Origem** | Faculdade (IFTM), disciplina de Projeto Back-End Monolítico com ORM |
| **Situação** | Concluído (2021); fora do ar |
| **Tecnologias** | Java 8 · Spring Boot 2.4 · Spring Data JPA · MySQL · Swagger |
| **Jogo** | [iftm-mole-game](https://github.com/iProHugoo/iftm-mole-game) |

## Sobre o projeto

O [Mole Game](https://github.com/iProHugoo/iftm-mole-game) roda no navegador e precisa de um lugar para guardar quem joga e quanto cada um fez. É o papel desta API: ela recebe os cadastros e as pontuações, salva no MySQL e devolve o ranking de cada nível.

## Funcionalidades

- Cadastrar e listar jogadores.
- Salvar a pontuação de uma partida, com o nível e o jogador.
- Devolver as cinco melhores pontuações de cada nível.
- Não repetir no ranking a mesma pontuação do mesmo jogador no mesmo nível.
- Aceitar pedidos de páginas em outro endereço (CORS), para o jogo poder ficar hospedado à parte.

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| Java 8 | Linguagem do projeto |
| Spring Boot 2.4 | Sobe o servidor e organiza a aplicação |
| Spring Data JPA | Liga as classes às tabelas e faz as consultas |
| MySQL | Banco de dados |
| Swagger (springfox) | Descrição das rotas, em JSON |

## Rotas

| Método e rota | O que faz |
|---|---|
| `GET /usuario` | Lista os jogadores |
| `POST /usuario` | Cadastra um jogador |
| `GET /ranking?nivel=easy` | As cinco melhores pontuações do nível (`easy`, `medium` ou `hard`) |
| `POST /ranking` | Salva uma pontuação |

Exemplo de pontuação enviada pelo jogo:

```json
{
  "pontuacao": 7,
  "nivel": "easy",
  "usuario": { "id": 1 }
}
```

## Como funciona

```mermaid
flowchart LR
    A[Mole Game<br>no navegador] --> B[controller]
    B --> C[service]
    C --> D[repository]
    D --> E[(MySQL)]
```

São duas tabelas: jogadores e pontuações. Um jogador pode ter várias pontuações.

## Como rodar

**Precisa de:** Java 8 e MySQL.

1. Crie o banco: `CREATE DATABASE molegame;`. As tabelas são criadas sozinhas na primeira vez.
2. Informe a senha do usuário `root` do MySQL e ligue o servidor:

   ```bash
   export MYSQL_PASSWORD='sua-senha'
   ./mvnw spring-boot:run
   ```

3. Abra `http://localhost:8080/usuario` para conferir: a resposta começa como uma lista vazia. A descrição de todas as rotas fica em `http://localhost:8080/v2/api-docs`.
4. Para jogar com ela, aponte o [Mole Game](https://github.com/iProHugoo/iftm-mole-game) para `http://localhost:8080`.

## Limitações

Foi um dos meus primeiros projetos de servidor, e estes pontos eu faria diferente hoje:

- A senha do jogador é guardada sem proteção, e tanto a lista de jogadores quanto o ranking a devolvem. O certo é guardar só o hash e conferir no servidor. Não use uma senha de verdade.
- Não há controle de acesso: qualquer um pode enviar uma pontuação.
- A página do Swagger (`/swagger-ui.html`) não abre: a configuração do CORS usa `@EnableWebMvc`, que desliga as páginas prontas do Spring Boot.

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
