# Diagrama caso de uso
![Diagran](https://github.com/PedroSchumacker728/Trabalho-Engenharia-de-Software/blob/main/Diagrama.drawio.png?raw=true)







# Especificação de Caso de Uso - UC_Remover - Remover usuário

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_Remover - Remover usuário |
|---|---|
| **Autor** | [Nome do Aluno] |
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

## Fluxos Alternativos

**A1 - Cancelamento da remoção (passo 6)**
O gerente de sistema cancela a remoção na tela de confirmação. Nenhum dado é alterado e o caso de uso é encerrado.

**A2 - Busca por outro critério (passo 3)**
O gerente de sistema busca o usuário por outro critério (nome, e-mail, matrícula etc.). O fluxo segue no passo 4.

**A3 - Mais de um usuário encontrado (passo 4)**
O sistema exibe a lista de usuários encontrados e o gerente de sistema seleciona o usuário que deseja remover. O fluxo segue no passo 5.

## Fluxos de Exceção

**E1 - Usuário não encontrado (passo 4)**
O sistema informa que o usuário não foi encontrado e permite uma nova busca (retorna ao passo 2).

**E2 - Usuário com pendências (passo 7)**
O usuário possui pendências que impedem a remoção (por exemplo, dados vinculados a comentários ou obras salvas, conforme a regra do sistema). O sistema informa o motivo e encerra o caso de uso sem remover o usuário.

**E3 - Falha ao remover no banco de dados (passo 7)**
O sistema informa o erro, mantém o usuário cadastrado e encerra o caso de uso.