## Prioridades:

1. Atividade aluno

2. Validação

3. Cadastro

4. Relatório de Exportação

## Entidades:

1. Atividade >> Jorge Gabriel

2. Validação >> Balthazar

3. Curso >> Julia

4. Oferta >> Luíz Felipi

## Matriz CRUD:

|             -                |  Atividade  |  Curso  |  Validação  |  Oferta  |  Relatório  | Usuário |
| ---------------------------- | ----------- | ------- | ----------- | -------- | ----------- | ------- |
|  Painel de Resumo            |  RUD        |   RUD   |      R      |          |             |  |
|  Tela de Validação           |      R      |     R   |    CRUD     |          |             |  | 
|  Tela de Exportação          |       R     |    R    |       R     |          |      C      |  |
|  Cadastro de Atividades      |       C     |         |             |          |             |  |
|  Cadastro de Curso           |             |    CU   |             |          |             |  |
|  Manutenção de Usuário       |             |         |             |          |             |  CRUD |
|  Tela de Oferta de Atividades |            |         |             |   CRUD   |             |  |

## Matriz Perfil X Funcionalidade

|             -                |  Aluno  |  Professor  |  Prof. Validador  |  Administrador  | 
| ---------------------------- | ------- | ----------- | ----------------- | --------------- |
|  Painel de Resumo sem edição  |  N      |   N      |      S      |     S     |  
|  Painel de Resumo sem edição  |  S      |    N     |    N        |     S     |               
|  Tela de Validação            |   N     |    N     |       S     |     S     |      
|  Cadastro de Atividade        |   S     |     N    |     N        |    S      |              
|  Cadastro de Curso            |  S      |    N     |       N      |    S      |             
|  Manutenção de Usuário        |   N     |    S     |       S      |     S     |             
|  Tela de Oferta de Atividades |   S    |     S     |      S       |   S  |       
|  Tela de Exportação           |   N    |     S     |      S       |   S  |      

