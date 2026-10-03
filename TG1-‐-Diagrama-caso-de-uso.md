# Diagrama caso de uso
![Diagran](https://github.com/PedroSchumacker728/Trabalho-Engenharia-de-Software/blob/main/Diagrama.drawio.png?raw=true)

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

## Fluxos Alternativos

**A1 - Cancelamento da edição (passo 5)**
O gerente de sistema cancela a edição. Nenhuma alteração é salva e o caso de uso é encerrado.

**A2 - Alteração de perfil ou permissão (passo 5)**
O gerente de sistema altera o perfil ou a permissão do usuário. O fluxo segue no passo 6.

**A3 - Busca por outro critério (passo 3)**
O gerente de sistema busca o usuário por outro critério (nome, e-mail, matrícula etc.). O fluxo segue no passo 4.

**A4 - Mais de um usuário encontrado (passo 4)**
O sistema exibe a lista de usuários encontrados e o gerente de sistema seleciona o usuário que deseja editar. O fluxo segue no passo 5.

## Fluxos de Exceção

**E1 - Usuário não encontrado (passo 4)**
O sistema informa que o usuário não foi encontrado e permite uma nova busca (retorna ao passo 2).

**E2 - Dados inválidos ou obrigatórios em branco (passo 7)**
O sistema indica os campos com erro e retorna ao passo 5.

**E3 - Conflito com outro usuário cadastrado (passo 7)**
Os novos dados (e-mail ou matrícula, por exemplo) já pertencem a outro usuário. O sistema informa o conflito e retorna ao passo 5.

**E4 - Falha ao gravar no banco de dados (passo 8)**
O sistema informa o erro, mantém os dados anteriores e encerra o caso de uso.

---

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