# Cadastro de Usuário

| ID   | Requisito | Descrição                             | Entrada                          | Resultado Esperado             | Tipo       |
|:----:|:---------:|:-------------------------------------:|:--------------------------------:|:------------------------------:|:----------:|           
| CT01 | RF01      | Cadastrar usuário com dados válidos   | Nome, email válido, senha válida | Usuário cadastrado com sucesso | Positivo   |  
| CT02 | RF01      | Cadastrar usuário com email duplicado | Email já existente               | Sistema deve impedir cadastro  | Negativo   |  
| CT03 | RF01      | Cadastro com senha inválida           | Senha sem número ou maiúscula    | Sistema deve rejeitar senha    | Negativo   |   
| CT04 | RF01      | Cadastro com campos vazios            | Nome ou email em branco          | Sistema deve exibir erro       | Negativo   |


# Login de Usuário

| ID   | Requisito | Descrição                             | Entrada                          | Resultado Esperado             | Tipo       |
|:----:|:---------:|:-------------------------------------:|:--------------------------------:|:------------------------------:|:----------:|           
| CT05 | RF02      | Login com dados válidos               | Email e senha corretos           | Login realizado com sucesso    | Positivo   |  
| CT06 | RF02      | Senha incorreta                       | Email válido + senha errada      | Acesso negado                  | Negativo   |  
| CT07 | RF02      | Email não cadastrado                  | Email inexistente                | Acesso negado                  | Negativo   |   
| CT08 | RF02      | Campos vazios                         | Email ou senha em branco         | Sistema deve exibir erro       | Negativo   |


# Cadastro de Evento

| ID   | Requisito | Descrição                             | Entrada                          | Resultado Esperado             | Tipo       |
|:----:|:---------:|:-------------------------------------:|:--------------------------------:|:------------------------------:|:----------:|           
| CT09 | RF03      | Cadastro de evento válido             | Nome, descrição, DT futura, vagas| Evento cadastrado com sucesso  | Positivo   |  
| CT10 | RF03      | Data do evento no passado             | Data menor que atual             | Deve rejeitar cadastro         | Negativo   |  
| CT11 | RF03      | Número de vagas inválido              | N participantes = 0 ou negativos | Sistema deve exibir erro       | Negativo   |   
| CT12 | RF03      | Campos vazios                         | Nome ou data em branco           | Sistema deve impedir cadastro  | Negativo   |
