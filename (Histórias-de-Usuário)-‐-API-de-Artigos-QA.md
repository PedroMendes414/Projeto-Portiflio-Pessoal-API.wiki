# User Stories (Histórias de Usuário) - API de Artigos QA

## US 001: Autenticação de Usuário (Login)

**Título:** Login de Usuário para Obtenção de Token

**Como um:** Usuário registrado (seja "normal" ou "admin")
**Eu quero:** Fazer login na API fornecendo minhas credenciais (usuario e senha)
**Para que:** Eu possa receber um token JWT (JSON Web Token) e acessar as funcionalidades protegidas da API.

**Endpoint Relacionado:** `POST /users/login`

**Regras de Negócio (RN):**
* **RN 01:** O sistema deve validar as credenciais (email e senha) e em caso de sucesso na autenticação, um token JWT deve ser gerado e retornado ao usuário.
* **RN 02:** O token JWT é obrigatório para acessar os demais endpoints (exceto `/register`,`/login` e /articles).

**Requisitos Funcionais (RF):**
* **RF 01:** A API deve expor o endpoint `POST /users/login`.
* **RF 02:** O endpoint deve aceitar um *body* com `usuario` e `password`.
* **RF 03:** Deve retornar o token JWT no *body* da resposta em caso de sucesso.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A resposta da autenticação deve ocorrer em menos de 1 segundo.

**Critérios de Aceite (AC):**
* **AC 1:** Dado que forneço credenciais válidas (email e senha corretos), devo receber um `Status 201 OK` e um token JWT válido na resposta.
* **AC 2:** Dado que forneço uma senha incorreta, devo receber um `Status 401 Unauthorized` e uma mensagem de erro apropriada.
* **AC 3:** Dado que forneço um email não cadastrado, devo receber um `Status 404 Not Found` (ou 401) e uma mensagem de erro apropriada.
* **AC 4:** Dado que tento fazer login sem enviar o campo `email` ou `password`, devo receber um `Status 400 Bad Request`.

---

## US 002: Registro (Criação) de Artigo

**Título:** Cadastro de Novo Artigo

**Como um:** Usuário autenticado
**Eu quero:** Registrar (cadastrar) um novo artigo (com título, descrição, etc.)
**Para que:** O conteúdo fique disponível para consulta por outros usuários na plataforma.

**Endpoint Relacionado:** `POST /articles`

**Regras de Negócio (RN):**
* **RN 01:** Apenas usuários autenticados (com token JWT válido) podem registrar artigos e o artigo criado deve ser automaticamente associado ao ID do usuário que o registrou (dono do artigo).
* **RN 02:** Campos como "título" e "descrição" são obrigatórios.

**Requisitos Funcionais (RF):**
* **RF 01:** A API deve expor o endpoint `POST /articles`.
* **RF 02:** O endpoint deve esperar um *Header* de Autorização com o token JWT (Bearer Token).
* **RF 03:** O endpoint deve aceitar um *body* com os dados do artigo (ex: `title`, `content`).

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A API deve validar a autenticidade e validade (expiração) do token JWT.

**Critérios de Aceite (AC):**
* **AC 1:** Dado que estou autenticado (JWT válido) e envio os dados obrigatórios do artigo, devo receber um `Status 201 Created` e os dados do artigo criado.
* **AC 2:** Dado que tento registrar um artigo sem enviar o token JWT no *Header*, devo receber um `Status 401`.
* **AC 3:** Dado que tento registrar um artigo com um token JWT inválido ou expirado, devo receber um `Status 401`.
* **AC 4:** Dado que tento registrar um artigo sem um campo obrigatório (ex: `title`), devo receber um `Status 400 Bad Request` e uma mensagem de validação.

---

## US 003: Remoção de Artigo (Regras de Permissão)

**Título:** Remoção de Artigo por Dono ou Admin

**Como um:** Usuário autenticado
**Eu quero:** Remover (deletar) um artigo específico
**Para que:** Eu possa excluir conteúdos que criei ou (se for admin) gerenciar todo o conteúdo da plataforma.

**Endpoint Relacionado:** `DELETE /articles/{id}`

**Regras de Negócio (RN):**
* **RN 01:** Apenas usuários autenticados (com token JWT válido) podem tentar remover artigos.
* **RN 02:** Usuários do tipo "normal" SÓ podem remover artigos que eles mesmos criaram (o `userId` do token deve ser o mesmo `userId` associado ao artigo).
* **RN 03:** Usuários do tipo "admin" podem remover QUALQUER artigo, independente de quem o criou.

**Requisitos Funcionais (RF):**
* **RF 01:** A API deve expor o endpoint `DELETE /articles/{id}`.
* **RF 02:** O endpoint deve esperar um *Header* de Autorização com o token JWT.
* **RF 03:** O sistema deve verificar o tipo de usuário (normal/admin) e a propriedade do artigo (se for usuário normal) antes de executar a remoção.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** A operação de verificação de permissão e deleção deve ser atômica.

**Critérios de Aceite (AC):**
* **AC 1 (Sucesso - Normal):** Dado que sou um usuário "normal" autenticado e tento remover um artigo (`{id}`) que *eu criei*, devo receber um `Status 200 OK` (ou `204 No Content`) e o artigo deve ser removido.
* **AC 2 (Sucesso - Admin):** Dado que sou um usuário "admin" autenticado e tento remover um artigo (`{id}`) que *eu NÃO criei*, devo receber um `Status 200 OK` e o artigo deve ser removido.
* **AC 3 (Falha - Permissão):** Dado que sou um usuário "normal" autenticado e tento remover um artigo (`{id}`) que *foi criado por outro usuário*, devo receber um `Status 403 Forbidden` e uma mensagem de erro.
* **AC 4 (Falha - Auth):** Dado que tento remover um artigo sem enviar o token JWT, devo receber um `Status 401 Unauthorized`.
* **AC 5 (Falha - Não Encontrado):** Dado que tento remover um artigo com um `{id}` que não existe, devo receber um `Status 404 Not Found`.

---

## US 004: Busca e Listagem de Artigos

**Título:** Consulta de Artigos (Listagem e Busca)

**Como um:** Usuário autenticado
**Eu quero:** Listar todos os artigos ou buscar artigos por texto
**Para que:** Eu possa consumir o conteúdo disponível na plataforma.

**Endpoints Relacionados:** `GET /articles` e `GET /articles/search`

**Regras de Negócio (RN):**
* **RN 01:** Apenas usuários autenticados (com token JWT válido) podem listar ou buscar artigos.
* **RN 02:** A listagem (`/articles`) deve retornar todos os artigos.
* **RN 03:** A busca (`/articles/search`) deve filtrar artigos com base em um parâmetro de texto (ex: `?q=termo`).

**Requisitos Funcionais (RF):**
* **RF 01:** A API deve expor o endpoint `GET /articles` para listagem total.
* **RF 02:** A API deve expor o endpoint `GET /articles/search` para busca com texto.
* **RF 03:** Ambos os endpoints devem esperar um *Header* de Autorização com o token JWT.
* **RF 04:** Devem retornar um *array* (lista) de objetos do tipo artigo.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** O tempo de resposta para listagem e busca deve ser otimizado.

**Critérios de Aceite (AC):**
* **AC 1 (Listar Sucesso):** Dado que estou autenticado (JWT válido), ao chamar `GET /articles`, devo receber `Status 200 OK` e um *array* de artigos.
* **AC 2 (Listar Vazio):** Se não houver artigos, `GET /articles` deve retornar `Status 200 OK` e um *array* vazio.
* **AC 3 (Buscar Sucesso):** Dado que estou autenticado (JWT válido), ao chamar `GET /articles/search?q=meu-termo`, devo receber `Status 200 OK` e um *array* de artigos que contenham "meu-termo" no título ou descrição.
* **AC 4 (Buscar Vazio):** Se a busca não encontrar resultados, `GET /articles/search` deve retornar `Status 200 OK` e um *array* vazio.
* **AC 5 (Falha - Auth):** Dado que tento listar ou buscar sem enviar o token JWT, devo receber um `Status 401 Unauthorized`.

---

## US 005: Registro de Novo Usuário (Normal e Admin)

**Título:** Cadastro de Novo Usuário na Plataforma

**Como um:** Novo visitante (ou administrador do sistema)
**Eu quero:** Registrar um novo usuário fornecendo usuario, senha e tipo (normal ou admin)
**Para que:** Eu (ou o novo usuário) possa obter credenciais para acessar a API e suas funcionalidades.

**Endpoint Relacionado:** `POST /users/register`

**Regras de Negócio (RN):**
* **RN 01:** O usuario fornecido para o cadastro deve ser único na plataforma (não pode haver dois usuários com o mesmo nome).
* **RN 02:** O sistema deve permitir o registro de dois tipos (perfis) de usuário: "normal" e "admin".

**Requisitos Funcionais (RF):**
* **RF 01:** A API deve expor o endpoint `POST /users/register`.
* **RF 02:** O endpoint deve aceitar um *body* com `username`, `password` e `role` (tipo/perfil).
* **RF 03:** O sistema deve validar se o `usuario` já existe na api.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** O endpoint de registro deve ser realizado em menos de 1 segundo.

**Critérios de Aceite (AC):**
* **AC 1 (Sucesso - Normal):** Dado que envio dados válidos (nome, email não existente, senha) e o `role` "normal", devo receber um `Status 201 Created` e os dados do usuário criado (sem a senha).
* **AC 2 (Sucesso - Admin):** Dado que envio dados válidos (nome, email não existente, senha) e o `role` "admin", devo receber um `Status 201 Created` e os dados do usuário criado (sem a senha).
* **AC 3 (Falha - Email Duplicado):** Dado que tento registrar um usuário com um `email` que já existe no banco de dados, devo receber um `Status 400 Bad Request` (ou 409 Conflict) e uma mensagem de erro indicando que o email já está em uso.
* **AC 4 (Falha - Dados Faltando):** Dado que tento registrar um usuário sem enviar um campo obrigatório (ex: `email` ou `password`), devo receber um `Status 400 Bad Request` e uma mensagem de validação.


---

## US 006: Detalhamento de Artigo por ID

**Título:** Busca de Artigo Específico por ID

**Como um:** Usuário autenticado
**Eu quero:** Buscar os detalhes de um único artigo fornecendo o seu ID
**Para que:** Eu possa visualizar o conteúdo completo e específico desse artigo.

**Endpoint Relacionado:** `GET /articles/{id}`

**Regras de Negócio (RN):**
* **RN 01:** Apenas usuários autenticados (com token JWT válido) podem visualizar os detalhes de um artigo.
* **RN 02:** O sistema deve retornar o artigo completo correspondente ao ID fornecido, se ele existir.
* **RN 03:** O sistema deve retornar um erro se o artigo com o ID especificado não for encontrado.

**Requisitos Funcionais (RF):**
* **RF 01:** A API deve expor o endpoint `GET /articles/{id}`.
* **RF 02:** O endpoint deve esperar um *Header* de Autorização com o token JWT (Bearer Token).
* **RF 03:** O `{id}` do artigo deve ser passado como um parâmetro na rota (path parameter).
* **RF 04:** Em caso de sucesso, deve retornar o objeto JSON completo do artigo.

**Requisitos Não Funcionais (RNF):**
* **RNF 01:** O tempo de resposta para a busca por ID deve ser otimizado (inferior a 1 segundo).

**Critérios de Aceite (AC):**
* **AC 1 (Sucesso):** Dado que estou autenticado (JWT válido) e forneço um `{id}` de artigo que *existe*, devo receber um `Status 200 OK` e os dados completos do artigo no *body* da resposta.
* **AC 2 (Falha - Não Encontrado):** Dado que estou autenticado (JWT válido) e forneço um `{id}` de artigo que *não existe*, devo receber um `Status 404 Not Found` e uma mensagem de erro apropriada.
* **AC 3 (Falha - Auth):** Dado que tento buscar os detalhes de um artigo por `{id}` sem enviar o token JWT, devo receber um `Status 401 Unauthorized`.