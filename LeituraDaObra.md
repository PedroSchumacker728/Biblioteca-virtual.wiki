# Especificação de Caso de Uso - UC_RealizarLeitura - Realizar leitura da obra

## Código / Nome do Caso de Uso

| **Código / Nome do Caso de Uso** | UC_RealizarLeitura - Realizar leitura da obra |
|---|---|
| **Autor** | Pedro Schumacker |
| **Ator Principal** | Usuário |
| **Resumo** | Neste caso de uso, o usuário lê uma obra digitalizada diretamente no sistema, que registra o progresso da leitura. |
| **Pré-condições** | O usuário está autenticado no sistema e a obra está disponível no acervo com o arquivo digitalizado. |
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