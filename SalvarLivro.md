# Especificação de Caso de Uso - UC_SalvarLivro - Salvar livro

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_SalvarLivro - Salvar livro |
|---|---|
| **Autor** | Italo Ronsini |
| **Ator Principal** | Usuário |
| **Resumo** | Neste caso de uso, o usuário salva uma obra em sua lista para ler mais tarde ou para acompanhar uma leitura em andamento. |
| **Pré-condições** | O usuário está autenticado no sistema e está visualizando uma obra disponível no acervo. |
| **Pós-condições** | A obra foi salva na lista do usuário com o status escolhido. |

---

## Fluxo Principal

| **Usuário** | **Sistema** |
|---|---|
| 1. Seleciona a opção de salvar a obra. | |
| | 2. Apresenta as opções de status: "Ler mais tarde" e "Lendo". |
| 3. Escolhe o status desejado. | |
| | 4. Verifica se a obra já está na lista do usuário. |
| | 5. Registra a obra na lista do usuário com o status escolhido. |
| | 6. Exibe uma mensagem informando que a obra foi salva com sucesso. |

## Fluxo Alternativo

**A1 - Obra já salva com outro status (passo 4)**

1. O sistema identifica que a obra já está na lista do usuário com um status diferente do escolhido.
2. O sistema informa o status atual e pergunta se o usuário deseja alterá-lo.
3. O usuário confirma a alteração para o novo status.
4. O sistema atualiza o status da obra e segue para o passo 6 do fluxo principal.

## Fluxo de Exceção

**E1 - Falha ao salvar a obra (passo 5)**

1. O sistema tenta registrar a obra na lista do usuário e ocorre uma falha na gravação.
2. O sistema exibe uma mensagem informando que não foi possível salvar a obra.
3. O usuário opta por tentar novamente ou por cancelar a operação.
4. Se optar por tentar novamente, o sistema retorna ao passo 5 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem registrar a obra.