# Especificação de Caso de Uso - UC_DarFeedback - Dar feedback da obra

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_DarFeedback - Dar feedback da obra |
|---|---|
| **Autor** | Gustavo Gerez |
| **Ator Principal** | Usuário |
| **Resumo** | Neste caso de uso, o usuário registra um comentário com a sua opinião sobre uma obra que ele recem consumiu. |
| **Pré-condições** | O usuário precisa estar autenticado no sistema e ter finalizado uma obra salva em seu historico. |
| **Pós-condições** | O feedback foi registrado e associado à obra. |

---

## Fluxo Principal

| **Usuário** | **Sistema** |
|---|---|
| 1. Seleciona a opção de dar feedback da obra. | |
| | 2. Apresenta o campo para escrever o comentário. |
| 3. Escreve o comentário sobre a obra. | |
| | 4. Valida o conteúdo do comentário. |
| | 5. Exibe o comentário para confirmação do envio. |
| 6. Confirma o envio do feedback. | |
| | 7. Registra o feedback associado à obra e ao usuário. |
| | 8. Exibe uma mensagem informando que o feedback foi registrado com sucesso. |

---

## Fluxo Alternativo

**A1 - Cancelamento do envio (passo 6)**

1. O sistema exibe o comentário escrito e solicita a confirmação do envio.
2. O usuário, ao revisar o comentário, decide não prosseguir e seleciona a opção de cancelar.
3. O sistema descarta o comentário e não registra nenhum feedback.
4. O sistema exibe uma mensagem informando que o envio foi cancelado e o caso de uso é encerrado.

## Fluxo de Exceção

**E1 - Comentário vazio ou inválido (passo 4)**

1. O sistema valida o conteúdo e identifica que o comentário está vazio, ultrapassa o limite de caracteres ou violou as diretrizes humanas do site.
2. O sistema exibe uma mensagem indicando o problema e mantém o texto já digitado.
3. O usuário opta por corrigir o comentário ou por cancelar o envio.
4. Se optar por corrigir, o sistema retorna ao passo 3 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem registrar o feedback da obra.

---