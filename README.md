# Desafio Prático – Testes de Performance com JMeter

Projeto de teste de performance da [API de Pets](https://github.com/tiagotaq/api-de-pets) usada na disciplina  do PGTS. 

## Estrutura do Test Plan
- **User Defined Variables**: protocolo, host, porta, usuário e senha
- **TG - Modelo Fechado** (Thread Group): 10 usuários fixos, ramp-up 10s, duração 60s
- **TG - Modelo Aberto** (Open Model Thread Group): taxa de chegada
  `1/s → 3/s (10s) → 3/s (40s) → 0/s (10s)`
- Fluxo em ambos: `POST /login` (extrai token via JSON Extractor) → `POST /pets` → `GET /pets`
- Response Assertions validando os status codes (200 / 201 / 200)

## Pré-requisitos
1. API de Pets rodando em `http://localhost:3000`
2. Usuário registrado via `POST /register` (Swagger em `/api-docs`):
   `{"username": "teste", "password": "123"}`
   > A API armazena dados em memória: ao reiniciá-la, registre o usuário novamente.

## Execução (modo CLI)
```bash
jmeter -n -t pets-performance.jmx -l resultados/resultado.jtl -e -o resultados/relatorio-html
```