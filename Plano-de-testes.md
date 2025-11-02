# Plano e Estratégia de Testes Adaptada

## 1. Épico e Estimativa Geral de Esforço em Testes
| Épico| Esforço |
|:---|:---|
|API de Artigos QA |24hrs|
## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|:---|:---|:---|
| US 001 | Login de usuário | 5hrs |
| US 002 | Registro (Criação) de Artigo| 6hrs |
| US 003 | Remoção de Artigo (Regras de Permissão)| 2hr |
| US 004 | Busca e Listagem de Artigos| 4hr |
| US 005 | Registro de Novo Usuário (Normal e Admin)| 6hrs |
| US 006 | Detalhe de Artigo por ID | 1hr |

## 3. Condições de Teste e Camadas
### Checklists de Teste - US 001 (Login de Usuário)
| ID | Usuario | Senha | Perfil | Resultado esperado | Status | Token |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Válido | Válida | Admin | Login bem-sucedido | 200 | Gerado |
| 2 | Válido | Válida | Normal | Login bem-sucedido | 200 | Gerado |
| 3 | Válido | Vazia | Admin | Credenciais inválidas | 401 | Não gerado |
| 4 | Válido | Vazia | Normal | Credenciais inválidas | 401 | Não gerado |
| 5 | Vazio | Válida | Admin | Credenciais inválidas | 401 | Não gerado |
| 6 | Vazio | Válida | Normal | Credenciais inválidas | 401 | Não gerado |


### Checklists de Teste - US 002 Registro (Criação) de Artigo
| ID | Token | Titulo | Descrição | Resultado esperado | Status |
|:---|:---|:---|:---|:---|:---|
| 1 | Inserido | Preenchido | Preenchido | Artigo criado | 201 |
| 2 | Inserido | Preenchido | Vazio | Título e conteúdo são obrigatórios | 400 |
| 3 | Inserido | Vazio | Preenchido | Título e conteúdo são obrigatórios | 400 |
| 4 | Inserido | Vazio | Vazio | Título e conteúdo são obrigatórios | 400 |
| 5 | Inválido | Preenchido | Preenchido | Token Inválido | 403 |
| 6 | Inválido | Preenchido | Vazio | Token Inválido | 403 |

### Checklists de Teste - US 003 Remoção de Artigo (Regras de Permissão)
| C ID | Token | Perfil | Contexto | Artigo | Resultado esperado | Status |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Válido | Admin | Próprio usuário | Existente | Artigo removido | 204 |
| 2 | Válido | Admin | Próprio usuário | Inexistente | Artigo não encontrado | 404 |
| 3 | Válido | Admin | Usuário diferente | Existente | Artigo removido | 204 |
| 4 | Válido | Normal | Próprio usuário | Existente | Sem permissão para remover este artigo ou token inválido | 403 |
| 5 | Inválido | Admin | Próprio usuário | Existente | Sem permissão para remover este artigo ou token inválido | 403 |
| 6 | Vazio | Admin | Próprio usuário | Existente | Token não fornecido | 401 |

### Checklists de Teste - US 004.1 Busca de artigos por Texto
| ID | Token | Campo de texto | Resultado esperado | Status |
|:---|:---|:---|:---|:---|
| 1 | Válido | Artigo existente | Artigos encontrados | 200 |
| 2 | Válido | Artigo inexistente | Artigos não encontrados | 400 |
| 3 | Inválido | Artigo existente | Token inválido | 403 |
| 4 | Inválido | Artigo inexistente | Token inválido | 403 |
| 5 | Vazio | Artigo existente | Token não fornecido | 401 |
| 6 | Vazio | Artigo inexistente | Token não fornecido | 401 |


### Checklists de Teste - US 004.2 Listagem de artigos
| ID | Token | Tela inicial | Resultado esperado | Status |
|:---|:---|:---|:---|:---|
| 1 | Válido | Existem artigos cadastrados | Lista de artigos | 200 |
| 2 | Válido | Nenhum artigo cadastrado | Lista vazia | 200 |
| 3 | Inválido | Existem artigos cadastrados | Token inválido | 403 |
| 4 | Inválido | Nenhum artigo cadastrado | Token inválido | 403 |
| 5 | Vazio | Existem artigos cadastrados | Token não fornecido | 401 |
| 6 | Vazio | Nenhum artigo cadastrado | Token não fornecido | 401 |

### Checklists de Teste - US 005 Registro de Novo Usuário (Normal e Admin)
| ID | Usuario | Senha | Tipo | Resultado esperado | Status |
|:---|:---|:---|:---|:---|:---|
| 1 | Válido | Válida | Admin | Usuario criado | 200 |
| 2 | Válido | Válida | Normal | Usuario criado | 200 |
| 3 | Válido | Vazia | Admin | Usuario não cadastrado | 400 |
| 4 | Válido | Inválida | Admin | Usuario não cadastrado | 400 |
| 5 | Vazio | Válida | Admin | Usuario não cadastrado | 400 |
| 6 | Já cadastrado | Válida | Admin | Usuario já cadastrado | 400 |

### Checklists de Teste - U5 006 Detalhe de Artigo por ID 
| ID | Token | Artigo | Resultado esperado | Status |
|:---|:---|:---|:---|:---|
| 1 | Válido | Cadastrado | Artigo encontrado | 201 |
| 2 | Válido | Não cadastrado | Artigo não encontrado | 404 |
| 3 | Inválido | Cadastrado | Token Inválido | 403 |
| 4 | Inválido | Não cadastrado | Token Inválido | 403 |
| 5 | Vazio | Cadastrado | Token Vazio | 401 |
| 6 | Vazio | Não cadastrado | Token Vazio | 401 |

## 4. Missões de Teste Exploratório
* **Missão 1:** Validação dos verbos presentes na API (POST, GET E DELETE)
* **Missão 2:** Validação da autorização do Token e suas variações nos endpoints

## 5. Testes Não Funcionais

| Tipo | Teste | Resultado Esperado |
|:---|:---|:---|
| Performance | Simular 100 usuários acessando `Post /users/login` (Logar no sistema) ao mesmo tempo. | O tempo de resposta médio da API deve ficar abaixo de 1s. |
| Performance | Aumentar a carga de `POST /users/register` (Adicionar usuário) até 50 req/segundo. | O sistema deve se manter estável, sem retornar erros, e o tempo de resposta não deve ser abaixo de 2s. |
| Performance | Realizar variações de picos de usuario `POST /articles` (Adicionar usuário) até 30 req/segundo nos primeiros 10s, 50 req/segundo nos ultimos 20s. | O sistema deve se manter estável, sem retornar erros, e o tempo de resposta não deve ser abaixo de 2s. |

## 6. Automação de Testes
Testes "caminho feliz" que devem ser automatizados para garantir a regressão a cada novo deploy.

| ID | Condição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 001.1 | Realizar login com sucesso | Receber Status 200 OK e token é gerado| API |
| 002.1 | Cadastrar artigo com sucesso | Receber Status 200 OK e um array com 1 objeto | API |
| 003.1 | Remover um artigo do sistema com sucesso| Receber Status 204 No Content (Item removido) | API |
| 004.1 | Pesquisar artigo existente por nome| Receber Status 204 No Content (Carrinho limpo) | API |
| 005.1 | Registrar novo usuário com sucesso| Receber Status 200(Usuário cadastrado) | API |

## 7. Mapeamento dos Dados de Teste
Definir aqui.

| Dado | Tipo | Responsável | Status |
|:---|:---|:---|:---|
| pedro.oliverio | Usuário de teste admin | QA (Setup) | Pronto |
| pedro.mendes | Usuário de teste normal | QA (Setup) | Pronto |

## 8. Defeitos Conhecidos
Definir aqui.

| ID | Defeito | Camada |
|:---|:---|:---|
| | | |