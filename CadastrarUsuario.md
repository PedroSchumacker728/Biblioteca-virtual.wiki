# Especificação de Caso de Uso - UC_Cadastrar - Cadastrar usuário

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_Cadastrar - Cadastrar usuário |
|---|---|
| **Autor** | Pedro Schumacker |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema cadastra um usuário no sistema. |
| **Pré-condições** | O gerente de sistema está autenticado no sistema e possui os dados do usuário a ser cadastrado. |
| **Pós-condições** | O usuário foi cadastrado no sistema e passou a ter acesso aos conteúdos da biblioteca. |

---

## Fluxo Principal

| **Gerente de Sistema** | **Sistema** |
|---|---|
| 1. Seleciona a opção de cadastrar usuário. | |
| | 2. Solicita os dados do usuário que será cadastrado. |
| 3. Informa os dados do usuário. | |
| | 4. Valida os dados e verifica se o usuário já está cadastrado. |
| | 5. Exibe os dados informados para confirmação. |
| 6. Confirma o cadastro do usuário. | |
| | 7. Registra o usuário no sistema. |
| | 8. Exibe uma mensagem informando que o usuário foi cadastrado com sucesso. |

## Fluxo Alternativo

**A1 - Correção dos dados antes de confirmar (passo 6)**

1. O gerente de sistema, ao visualizar os dados na tela de confirmação, percebe um erro e opta por corrigir as informações.
2. O sistema retorna ao formulário de cadastro mantendo os dados já preenchidos.
3. O gerente de sistema altera os campos que deseja corrigir e solicita novamente o cadastro.
4. O sistema retorna ao passo 4 do fluxo principal e valida os dados corrigidos.

## Fluxo de Exceção

**E1 - Usuário já cadastrado (passo 4)**

1. O sistema valida os dados e identifica que já existe um usuário cadastrado com o mesmo identificador (e-mail, CPF ou matrícula).
2. O sistema exibe a mensagem "Usuário já cadastrado" e apresenta os dados do usuário existente.
3. O gerente de sistema opta por informar outros dados ou cancelar o cadastro.
4. Se optar por informar outros dados, o sistema retorna ao passo 3 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem registrar nenhum usuário.

---