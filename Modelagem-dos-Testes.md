# Modelagem dos testes

### Checklists de Teste - US 001 (Login de Usuário)
| ID | Input (Usuário) | Input (Senha) | Input (Perfil) | Resultado Esperado |
|:---|:---|:---|:---|:---|
| 1 | Usuário Válido | Senha Válida | admin | Login com sucesso |
| 2 | Usuário Válido | Senha Válida | normal | Login com sucesso |
| 3 | Usuário Válido | Senha não inserida | admin | Login sem sucesso (Senha obrigatória) |
| 4 | Usuário Válido | Senha não inserida | normal | Login sem sucesso (Senha obrigatória) |
| 5 | Usuário Válido | Senha vazia | admin | Login sem sucesso (Senha obrigatória) |
| 6 | Usuário Válido | Senha vazia | normal | Login sem sucesso (Senha obrigatória) |

### Checklists de Teste - US 001 (Login de Usuário)