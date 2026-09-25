# Diagrama caso de uso
![Diagran](https://github.com/PedroSchumacker728/Trabalho-Engenharia-de-Software/blob/main/Diagrama.drawio.png?raw=true)




# Especificação de Caso de Uso - UC_Buscar - Buscar usuário

## Código / Nome do Caso de Uso

| Código / Nome do Caso de Uso | UC_Buscar |
| ---------------------------- | ---------------------------------------------------------------------- |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema vai buscar um usuario dentro do sistema. |
| **Pré-condições** | O gerente de sistema deve estar conectado ao sistema e tem que ter os dados do usuario. |
| **Pós-condições** | O gerente pesquisar qual usuario ele quer buscar e ver as informacoes que necessita. |

---

| Passo | Ator/Sistema       | Descrição                                                        |
| ----: | ------------------ | ---------------------------------------------------------------- |
|     1 | Gerente de Sistema | Solicita a busca de um usuário.                                  |
|     2 | Sistema            | Apresenta os campos disponíveis para realizar a busca.           |
|     3 | Gerente de Sistema | Informa os dados utilizados para localizar o usuário.            |
|     4 | Sistema            | Realiza a busca pelos dados informados.                          |
|     5 | Sistema            | Apresenta os usuários que correspondem aos critérios informados. |
|     6 | Gerente de Sistema | Seleciona o usuário que deseja consultar.                        |
|     7 | Sistema            | Apresenta os dados do usuário selecionado.                       |
---

# Especificação de Caso de Uso - UC_Cadastrar - Cadastrar usuário

## Código / Nome do Caso de Uso

| Código / Nome do Caso de Uso | UC_Cadastrar |
| ---------------------------- | ---------------------------------------------------------------------- |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema vai cadastar um usuario no sistema. |
| **Pré-condições** | O gerente de sistema deve estar conectado ao sistema e tem que ter os dados do usuario. |
| **Pós-condições** | O gerente consegue colocaro usuario no sistema e ele tem acesso aos conteudos de la. |

---

## Fluxo Principal

| **Gerente de Sistema** | **Sistema** |
| ------------------------------------- | -------------------------------------------------------------------- |
| 1. Seleciona a opção de cadastrar usuário. | |
| | 2. Solicita os dados do usuário que será cadastrado. |
| 3. Informa os dados do usuário e confirma o cadastro. | |
| | 4. Busca o usuário no sistema. |
| | 5. Exibe os dados do usuário encontrado para confirmação. |
| 6. Confirma o cadastro do usuário. | |
| | 7. Adiciona o usuário do sistema. |
| | 8. Exibe uma mensagem informando que o usuário foi cadastrado com sucesso. |

---

# Especificação de Caso de Uso - UC_Editar - Editar usuário

## Código / Nome do Caso de Uso

| Código / Nome do Caso de Uso | UC_Editar |
|---|---|
| Ator Principal | Gerente de Sistema |
| Resumo | Neste caso de uso, o gerente de sistema vai editar os dados de um usuário cadastrado no sistema. |
| Pré-condições | O gerente de sistema deve estar conectado ao sistema e o usuário deve estar cadastrado. |
| Pós-condições | Os dados do usuário são atualizados e ficam salvos no sistema. |

## Fluxo Principal

| Gerente de Sistema | Sistema |
|---|---|
| 1. Seleciona a opção de editar usuário. | |
| | 2. Solicita os dados para localizar o usuário. |
| 3. Informa os dados de busca do usuário. | |
| | 4. Busca o usuário no sistema e exibe seus dados. |
| 5. Altera os dados desejados e confirma a edição. | |
| | 6. Valida as informações fornecidas. |
| | 7. Atualiza os dados do usuário no sistema. |
| | 8. Exibe uma mensagem informando que o usuário foi editado com sucesso. |
---

# Especificação de Caso de Uso - UC_Remover - Remover usuário

## Código / Nome do Caso de Uso

| Código / Nome do Caso de Uso | UC_Remover |
| ---------------------------- | ---------------------------------------------------------------------- |
| **Ator Principal** | Gerente de Sistema |
| **Resumo** | Neste caso de uso, o gerente de sistema remove um usuário cadastrado no sistema. |
| **Pré-condições** | O gerente de sistema deve estar conectado ao sistema e o usuário que será removido deve estar cadastrado. |
| **Pós-condições** | O usuário selecionado é removido do sistema e não pode mais acessar o sistema utilizando seu cadastro. |

---

## Fluxo Principal

| **Gerente de Sistema** | **Sistema** |
| ------------------------------------- | -------------------------------------------------------------------- |
| 1. Seleciona a opção de remover usuário. | |
| | 2. Solicita os dados do usuário que será removido. |
| 3. Informa os dados do usuário e confirma a remoção. | |
| | 4. Busca o usuário no sistema. |
| | 5. Exibe os dados do usuário encontrado para confirmação. |
| 6. Confirma a remoção do usuário. | |
| | 7. Remove o usuário do sistema. |
| | 8. Exibe uma mensagem informando que o usuário foi removido com sucesso. |

---