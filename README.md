# Desafio de Performance com JMeter — API de Pets

Este projeto testa a [API de Pets da disciplina](https://github.com/tiagotaq/api-de-pets) com dois modelos de carga no Apache JMeter. O plano está no arquivo [`desafio-performance-pets.jmx`](./desafio-performance-pets.jmx).

## Pré-requisitos

- Apache JMeter 5.6.3 executado com Java 21
- Node.js, npm e Git

## Como executar

1. Em um terminal, clone e inicie a API:

   ```cmd
   git clone https://github.com/tiagotaq/api-de-pets.git
   cd api-de-pets
   npm install
   npm start
   ```

2. Deixe o terminal aberto. A API estará em `http://localhost:3000`.
3. No JMeter, vá em **File → Open** e abra `desafio-performance-pets.jmx`.
4. Clique no botão verde **Start**. Após cerca de 30 segundos, confira os resultados em **View Results Tree**.

## Modelos de carga

| Modelo | Configuração |
| --- | --- |
| Fechado | 3 usuários, ramp-up de 3 segundos e 4 iterações por usuário. |
| Aberto | Em média, 1 nova jornada por segundo durante 15 segundos, com mais 15 segundos para concluir as jornadas em andamento. |

Nos dois modelos, cada jornada realiza `POST /login` e usa o token recebido para executar `POST /pets` e `GET /pets`.

| Requisição | Resultado esperado |
| --- | --- |
| `POST /login` | `200 OK` e token de autenticação |
| `POST /pets` | `201 Created` e ID do pet cadastrado |
| `GET /pets` | `200 OK` e presença do pet recém-cadastrado na lista |
