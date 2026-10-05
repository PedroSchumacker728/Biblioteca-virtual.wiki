# Especificação de Caso de Uso - UC_FazerQuestionario - Fazer questionário da obra

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_FazerQuestionario - Fazer questionário da obra |
|---|---|
| **Autor** | Gabriel Alonso |
| **Ator Principal** | Usuário |
| **Resumo** | Neste caso de uso, o usuário gera, com a ajuda de uma IA, um questionário sobre uma obra e o responde para testar seu conhecimento. |
| **Pré-condições** | O usuário precisa estar autenticado no sistema e precisa ao menos ter consumido uma obra completa . |
| **Pós-condições** | O questionário foi gerado, respondido pelo usuário e o resultado foi apresentado. |

---

## Fluxo Principal

| **Usuário** | **Sistema** |
|---|---|
| 1. Seleciona a opção de fazer questionário. | |
| | 2. Solicita a seleção da obra. |
| 3. Seleciona a obra desejada. | |
| | 4. Exibe os dados da obra e solicita a confirmação para gerar o questionário. |
| 5. Confirma a geração do questionário. | |
| | 6. Solicita à IA a geração do questionário com base na obra. |
| | 7. Apresenta as questões geradas. |
| 8. Responde as questões e envia o questionário. | |
| | 9. Corrige as respostas e apresenta o resultado com o gabarito. |

---

## Fluxo Alternativo

**A1 - Questionário de um conjunto de obras (passo 3)**

1. O usuário opta por gerar o questionário a partir de mais de uma obra.
2. O sistema apresenta a lista de obras com seleção múltipla.
3. O usuário seleciona as obras desejadas e confirma a seleção.
4. O sistema exibe as obras selecionadas e o fluxo segue no passo 4 do fluxo principal.

## Fluxo de Exceção

**E1 - Falha na geração do questionário (passo 6)**

1. O sistema envia o conteúdo da obra ao serviço de IA e não recebe uma resposta válida.
2. O sistema exibe a mensagem "Não foi possível gerar o questionário no momento".
3. O usuário opta por tentar novamente ou por cancelar a operação.
4. Se optar por tentar novamente, o sistema retorna ao passo 6 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem gerar o questionário.

---