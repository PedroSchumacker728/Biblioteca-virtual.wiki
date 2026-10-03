# Especificação de Caso de Uso - UC_Editar - Editar usuário

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_Editar - Editar usuário |
|---|---|
| **Autor** | [Nome do Aluno] |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema edita os dados de um usuário cadastrado no sistema. |
| **Pré-condições** | O gerente de sistema está autenticado no sistema e o usuário a ser editado está cadastrado. |
| **Pós-condições** | Os dados do usuário foram atualizados e salvos no sistema. |

---

## Fluxo Principal

| **Gerente de Sistema** | **Sistema** |
|---|---|
| 1. Seleciona a opção de editar usuário. | |
| | 2. Solicita os dados para localizar o usuário. |
| 3. Informa os dados de busca do usuário. | |
| | 4. Busca o usuário no sistema e exibe seus dados. |
| 5. Altera os dados desejados. | |
| 6. Confirma a edição. | |
| | 7. Valida as informações fornecidas. |
| | 8. Atualiza os dados do usuário no sistema. |
| | 9. Exibe uma mensagem informando que o usuário foi atualizado com sucesso. |

---

## Fluxo Alternativo

**A1 - Mais de um usuário encontrado (passo 4)**

1. O sistema realiza a busca e encontra mais de um usuário que corresponde aos dados informados.
2. O sistema exibe a lista de usuários encontrados para seleção.
3. O gerente de sistema seleciona o usuário que deseja editar.
4. O sistema exibe os dados do usuário selecionado e o fluxo segue no passo 5 do fluxo principal.

## Fluxo de Exceção

**E1 - Dados inválidos ou obrigatórios em branco (passo 7)**

1. O sistema valida as informações fornecidas e identifica campos obrigatórios em branco ou com valores inválidos (por exemplo, e-mail mal formatado).
2. O sistema exibe uma mensagem de erro indicando quais campos precisam ser corrigidos, mantendo os dados já preenchidos.
3. O gerente de sistema corrige os campos indicados ou opta por cancelar a edição.
4. Se corrigir, o sistema retorna ao passo 6 do fluxo principal (confirmação da edição) e valida novamente. Se cancelar, o caso de uso é encerrado e nenhuma alteração é salva.