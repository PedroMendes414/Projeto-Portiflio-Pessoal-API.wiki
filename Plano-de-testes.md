# Plano e Estratégia de Testes Adaptada

## 1. Épico e Estimativa Geral de Esforço em Testes

| Épico | Esforço |
|:---|:---|
| API de Artigos QA | 24hrs |

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|:---|:---|:---|
| US 001 | Login de usuário | 5hrs |
| US 002 | Registro (Criação) de Artigo | 6hrs |
| US 003 | Remoção de Artigo (Regras de Permissão) | 2hr |
| US 004 | Busca e Listagem de Artigos | 4hr |
| US 005 | Registro de Novo Usuário (Normal e Admin) | 6hrs |
| US 006 | Detalhe de Artigo por ID | 1hr |

## 3. Condições de Teste e Camadas

### Checklist de Teste - US 001 (Login de Usuário)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 001.1 | Login com sucesso (Admin) | Login com sucesso | API |
| 001.2 | Login com sucesso (Normal) | Login com sucesso | API |
| 001.3 | Login com senha não inserida (Admin) | Login sem sucesso (Senha obrigatória) | API |
| 001.4 | Login com senha não inserida (Normal) | Login sem sucesso (Senha obrigatória) | API |
| 001.5 | Login com senha vazia (Admin) | Login sem sucesso (Senha obrigatória) | API |
| 001.6 | Login com senha vazia (Normal) | Login sem sucesso (Senha obrigatória) | API |

***

### Checklist de Teste - US 002 (Registro de Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 002.1 | Criar artigo com título e descrição preenchidos | Artigo salvo (Sucesso) | API |
| 002.2 | Criar artigo com descrição vazia | Artigo salvo (Erro- A descrição é obrigatória) | API |
| 002.3 | Criar artigo com título vazio | Artigo não salvo (Erro - Título é obrigatório) | API |
| 002.4 | Criar artigo com título e descrição vazios | Artigo não salvo (Erro - Título é obrigatório) | API |

***

### Checklist de Teste - US 003 (Remoção de Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 003.1 | Usuário Admin remove o próprio artigo | Artigo removido com sucesso | API |
| 003.2 | Usuário Admin remove artigo de outro usuário | Artigo removido com sucesso | API |
| 003.3 | Usuário Normal remove o próprio artigo | Artigo removido com sucesso | API |
| 003.4 | Usuário Normal tenta remover artigo de outro usuário | Permissão não concedida (Erro) | API |

***

### Checklist de Teste - US 004.1 (Busca de artigos por Texto)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 004.1 | Buscar por um termo de artigo existente | Artigo encontrado com sucesso | API |
| 004.2 | Buscar por um termo de artigo inexistente | Nenhum resultado encontrado | API |

### Checklist de Teste - US 004.2 (Listagem de artigos)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 004.3 | Listar artigos (quando existem artigos cadastrados) | Retorna os artigos cadastrados | API |
| 004.4 | Listar artigos (quando não existem artigos cadastrados) | Nenhum resultado encontrado (Lista vazia) | API |

***

### Checklist de Teste - US 005 (Registro de Novo Usuário)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 005.1 | Registrar usuário Admin (dados válidos) | Usuário cadastrado com sucesso | API |
| 005.2 | Registrar usuário Normal (dados válidos) | Usuário cadastrado com sucesso | API |
| 005.3 | Registrar usuário Admin (senha vazia) | Usuario não cadastrado (Senha obrigatória) | API |
| 005.4 | Registrar usuário Normal (senha vazia) | Usuario não cadastrado (Senha obrigatória) | API |
| 005.5 | Registrar usuário Admin (senha inválida) | Usuario não cadastrado (Senha não cumpre requisitos) | API |
| 005.6 | Registrar usuário Normal (senha inválida) | Usuario não cadastrado (Senha não cumpre requisitos) | API |
| 005.7 | Registrar usuário Admin (usuário vazio) | Usuario não cadastrado (Email obrigatório) | API |
| 005.8 | Registrar usuário Admin (usuário e senha vazios) | Usuario não cadastrado (Campos obrigatórios) | API |
| 005.9 | Registrar usuário Normal (usuário e senha vazios) | Usuario não cadastrado (Campos obrigatórios) | API |
| 005.10 | Registrar usuário Admin (usuário vazio, senha inválida) | Usuario não cadastrado (Email obrigatório) | API |
| 005.11 | Registrar usuário Normal (usuário vazio, senha inválida) | Usuario não cadastrado (Email obrigatório) | API |
| 005.12 | Registrar usuário Admin (usuário já existente) | Usuario não cadastrado (Usuario já em uso) | API |

***

### Checklist de Teste - US 006 (Visualizar Detalhes do Artigo por ID)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 006.1 | Buscar artigo por ID (ID existente e token válido) | Retorna Status 200 OK e os dados do artigo | API |
| 006.2 | Buscar artigo por ID (ID inexistente) | Retorna Status 404 Not Found | API |
| 006.3 | Buscar artigo por ID (Sem token de autenticação) | Retorna Status 401 Unauthorized | API |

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
| 001.1 | Realizar login com sucesso | Receber Status 200 OK e token é gerado | API |
| 002.1 | Cadastrar artigo com sucesso | Receber Status 200 OK e um array com 1 objeto | API |
| 003.1 | Remover um artigo do sistema com sucesso | Receber Status 204 No Content (Item removido) | API |
| 004.1 | Pesquisar artigo existente por nome | Receber Status 204 No Content (Carrinho limpo) | API |
| 005.1 | Registrar novo usuário com sucesso | Receber Status 200(Usuário cadastrado) | API |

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