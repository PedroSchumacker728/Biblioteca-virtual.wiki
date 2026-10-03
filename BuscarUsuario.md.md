# Especificação de Caso de Uso - UC_Buscar - Buscar usuário

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_Buscar - Buscar usuário |
|---|---|
| **Autor** | Pedro Schumacker |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema busca um usuário dentro do sistema. |
| **Pré-condições** | O gerente de sistema está autenticado no sistema e possui ao menos um dado do usuário a ser buscado. |
| **Pós-condições** | Os dados do usuário foram apresentados ao gerente de sistema. |

---

## Fluxo Principal

| **Gerente de Sistema** | **Sistema** |
|---|---|
| 1. Solicita a busca de um usuário. | |
| | 2. Apresenta os campos disponíveis para realizar a busca. |
| 3. Informa os dados utilizados para localizar o usuário. | |
| | 4. Realiza a busca pelos dados informados. |
| | 5. Apresenta os usuários que correspondem aos critérios informados. |
| 6. Seleciona o usuário que deseja consultar. | |
| | 7. Apresenta os dados do usuário selecionado. |

## Fluxo Alternativo

**A1 - Nova busca sem selecionar usuário (passo 6)**

1. O gerente de sistema, ao visualizar a lista de resultados, decide não selecionar nenhum usuário e solicita uma nova busca.
2. O sistema descarta os resultados anteriores e apresenta novamente os campos disponíveis para a busca.
3. O gerente de sistema informa novos dados (outro critério ou uma combinação de critérios) para localizar o usuário.
4. O sistema retorna ao passo 4 do fluxo principal e realiza a busca com os novos dados.

## Fluxo de Exceção

**E1 - Nenhum usuário encontrado (passo 5)**

1. O sistema realiza a busca e não encontra nenhum usuário que corresponda aos critérios informados.
2. O sistema exibe a mensagem "Nenhum usuário encontrado" e sugere revisar os dados informados.
3. O gerente de sistema opta por realizar uma nova busca ou por cancelar a operação.
4. Se optar por nova busca, o sistema retorna ao passo 2 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem apresentar dados.