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

## Fluxos Alternativos

**A1 - Busca por outro critério ou por mais de um critério (passo 3)**
O gerente de sistema informa outro critério (nome, e-mail, matrícula etc.) ou combina mais de um. O fluxo segue no passo 4.

**A2 - Cancelamento ou nova busca (passo 6)**
O gerente de sistema cancela a busca ou realiza uma nova busca sem selecionar nenhum usuário. O sistema retorna ao passo 2 ou encerra o caso de uso.

## Fluxos de Exceção

**E1 - Nenhum usuário encontrado (passo 5)**
O sistema informa que nenhum usuário corresponde aos critérios e permite uma nova busca (retorna ao passo 2).

**E2 - Campos vazios ou inválidos (passo 3)**
O gerente de sistema envia a busca sem preencher nenhum campo ou com dados inválidos. O sistema exibe uma mensagem de erro e retorna ao passo 2.

**E3 - Falha na comunicação com o banco de dados (passo 4)**
O sistema informa o erro e retorna à tela de busca.

---