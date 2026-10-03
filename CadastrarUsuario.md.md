# Especificação de Caso de Uso - UC_Cadastrar - Cadastrar usuário

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_Cadastrar - Cadastrar usuário |
|---|---|
| **Autor** | [Nome do Aluno] |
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

## Fluxos Alternativos

**A1 - Cancelamento do cadastro (passo 6)**
O gerente de sistema cancela o cadastro na tela de confirmação. Nenhum dado é salvo e o caso de uso é encerrado.

**A2 - Correção dos dados (passo 6)**
O gerente de sistema opta por corrigir os dados e o fluxo retorna ao passo 3.

**A3 - Definição do perfil do usuário (passo 3)**
O gerente de sistema define o perfil do usuário (leitor, bibliotecário etc.) junto com os demais dados. O fluxo segue no passo 4.

## Fluxos de Exceção

**E1 - Usuário já cadastrado (passo 4)**
O sistema informa que o usuário já existe e retorna ao passo 3 ou encerra o caso de uso.

**E2 - Dados obrigatórios em branco ou inválidos (passo 4)**
O sistema indica os campos com erro (por exemplo, e-mail mal formatado) e retorna ao passo 3.

**E3 - Falha ao gravar no banco de dados (passo 7)**
O sistema informa o erro, nenhum cadastro é realizado e o caso de uso é encerrado.

# Especificação de Caso de Uso - UC_Editar - Editar usuário

---