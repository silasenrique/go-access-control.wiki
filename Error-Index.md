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

## Houve uma tentativa de reutilizar um dado único
**Detalhe:** O código informado já foi utilizado anteriormente<br>
**Explicação:** O atributo `code` é um atributo único dentro da aplicação utilizado para encontrar uma entidade. Esse atributo é considerado como um indentificador único dentro do sistema.<br>
**Como resolver:** 
 - Recomendamos que seja realizado uma analise no método utilizado para realizar a chamado do endpoint, pode ser que houve a tentativa de realizar uma atualização, mas por falta de atenção foi colocado o método POST no lugar do método PUT.
 - Se o registro existente com esse `code` não estiver correto, você pode realizar a atualização do mesmo para fazer uma regularização dos dados.
 - Cadastre esse recurso com um `code` diferente.

## Houve uma tentativa de reutilizar um dado único
**Detalhe:** Estrutura com dados inválidos<br>
**Explicação:** A entidade que está sendo cadastrada não possui todos os dados corretos<br>
**Como resolver:** Analisar os modelos de criação da entidade em questão e comparar se as regras especificadas lá estão corretamente aplicadas no modelo que está tentando ser cadastrado.
