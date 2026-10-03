# Especificação de Caso de Uso - UC_Remover - Remover usuário

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_Remover - Remover usuário |
|---|---|
| **Autor** | Gustavo Geres |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema remove um usuário cadastrado no sistema. |
| **Pré-condições** | O gerente de sistema está autenticado no sistema e o usuário a ser removido está cadastrado. |
| **Pós-condições** | O usuário foi removido do sistema e não tem mais acesso à biblioteca. |

---

## Fluxo Principal

| **Gerente de Sistema** | **Sistema** |
|---|---|
| 1. Seleciona a opção de remover usuário. | |
| | 2. Solicita os dados do usuário que será removido. |
| 3. Informa os dados do usuário. | |
| | 4. Busca o usuário no sistema. |
| | 5. Exibe os dados do usuário encontrado para confirmação. |
| 6. Confirma a remoção do usuário. | |
| | 7. Remove o usuário do sistema. |
| | 8. Exibe uma mensagem informando que o usuário foi removido com sucesso. |

---

## Fluxo Alternativo

**A1 - Cancelamento da remoção (passo 6)**

1. O sistema exibe os dados do usuário encontrado e solicita a confirmação da remoção.
2. O gerente de sistema, ao revisar os dados, decide não prosseguir e seleciona a opção de cancelar.
3. O sistema descarta a operação, mantém o usuário cadastrado e não altera nenhum dado.
4. O sistema exibe uma mensagem informando que a remoção foi cancelada e o caso de uso é encerrado.

## Fluxo de Exceção

**E1 - Usuário não encontrado (passo 4)**

1. O sistema realiza a busca e não encontra nenhum usuário que corresponda aos dados informados.
2. O sistema exibe a mensagem "Usuário não encontrado" e sugere revisar os dados informados.
3. O gerente de sistema opta por informar novos dados ou por cancelar a operação.
4. Se optar por informar novos dados, o sistema retorna ao passo 2 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem remover nenhum usuário.

---