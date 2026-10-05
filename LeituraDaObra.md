# Especificação de Caso de Uso - UC_RealizarLeitura - Realizar leitura da obra

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_RealizarLeitura - Realizar leitura da obra |
|---|---|
| **Autor** | Pedro Schumacker |
| **Ator Principal** | Usuário |
| **Resumo** | Neste caso de uso, o usuário lê uma obra digitalizada diretamente no sistema, que registra o progresso da leitura. |
| **Pré-condições** | O usuário estar registrado no sistema e a obra está disponível no seu acervo com o arquivo digitalizado. |
| **Pós-condições** | A obra foi lida pelo usuário e o ponto da leitura foi registrado no histórico do usuário. |

---

## Fluxo Principal

| **Usuário** | **Sistema** |
|---|---|
| 1. Seleciona a opção de ler a obra. | |
| | 2. Carrega o arquivo digitalizado da obra. |
| | 3. Exibe a obra a partir da primeira página. |
| 4. Navega pelas páginas e realiza a leitura. | |
| | 5. Registra a página atual como progresso da leitura. |
| 6. Seleciona a opção de encerrar a leitura. | |
| | 7. Salva o ponto em que a leitura parou no histórico do usuário.

---

## Fluxo Alternativo

**A1 - Continuar de onde parou (passo 3)**

1. O sistema identifica que o usuário já iniciou a leitura desta obra anteriormente.
2. O sistema pergunta se o usuário deseja continuar da última página lida ou recomeçar do início.
3. O usuário escolhe continuar de onde parou.
4. O sistema exibe a obra a partir da última página registrada e o fluxo segue no passo 4 do fluxo principal.

## Fluxo de Exceção

**E1 - Falha ao carregar a obra (passo 2)**

1. O sistema tenta carregar o arquivo digitalizado e identifica que ele está indisponível ou corrompido.
2. O sistema exibe a mensagem "Não foi possível abrir a obra no momento".
3. O usuário opta por tentar novamente ou por cancelar a leitura.
4. Se optar por tentar novamente, o sistema retorna ao passo 2 do fluxo principal. Se optar por cancelar, o caso de uso é encerrado sem exibir a obra.

---