## Não foi possível recuperar um recurso
**Detalhe:** Houve um erro interno e não foi possível recuperar um recurso<br>
**Explicação:** Houve a tentativa de consultar um recurso no banco de dados, porém um erro desconhecido foi retornado.<br>
**Como resolver:** Será necessário criar uma issue para o time técnico realizar uma análise. No momento da criação da issue, recomendamos explicar detalhadamente o que foi realizado e enviar o conteúdo enviado na requisição, para facilitar o entendimento para os técnicos.<br>
<details>
  <summary>Modelo para a criação da issue</summary>
  
  **Endpoint:** http://localhost:9959/company/create<br>
  **Conteúdo enviado:**
  ```json
  {
    "code": "dallqlw",
    "name": "Cruzeiro do Sul",
    "siteUrl": "https://www.youtube.com/live/MspA7YUeDnw?si=MGdYvLr08vpXk8PS"
  }
  ```
  **Erro retornado:**
  ```js
  HTTP/1.1 400 Bad Request
  Content-Type: application/problem+json
  Date: Tue, 19 Mar 2024 22:44:43 GMT
  Content-Length: 197
  Connection: close

  {
    "type": "business",
    "title": "Houve uma tentativa de reutilizar um dado único",
    "detail": "O código informado já foi utilizado anteriormente",
    "instance": "https://github.com/silasenrique/api-heper"
  }
  ```
</details>

## Não foi possível cadastrar um recurso
**Detalhe:** Houve um erro interno e não foi possível cadastrar um recurso<br>
**Explicação:** Houve a tentativa de cadastrar um recurso no banco de dados, porém um erro desconhecido foi retornado.<br>
**Como resolver:** Será necessário criar uma issue para o time técnico realizar uma análise. No momento da criação da issue, recomendamos explicar detalhadamente o que foi realizado e enviar o conteúdo enviado na requisição, para facilitar o entendimento para os técnicos.<br>
<details>
  <summary>Modelo para a criação da issue</summary>
  
  **Endpoint:** http://localhost:9959/company/create<br>
  **Conteúdo enviado:**
  ```json
  {
    "code": "dallqlw",
    "name": "Cruzeiro do Sul",
    "siteUrl": "https://www.youtube.com/live/MspA7YUeDnw?si=MGdYvLr08vpXk8PS"
  }
  ```
  **Erro retornado:**
  ```js
  HTTP/1.1 400 Bad Request
  Content-Type: application/problem+json
  Date: Tue, 19 Mar 2024 22:44:43 GMT
  Content-Length: 197
  Connection: close

  {
    "type": "business",
    "title": "Houve uma tentativa de reutilizar um dado único",
    "detail": "O código informado já foi utilizado anteriormente",
    "instance": "https://github.com/silasenrique/api-heper"
  }
  ```
</details>