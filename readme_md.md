# Painel Operacional — Monitoramento por Zona (CD04 Bahia)

Aplicação web standalone (HTML, CSS e JavaScript em arquivo único) voltada para o acompanhamento operacional do **CD04 Bahia**, consolidando dados de **Avarias**, **Estoque** e **PVPS** por zona de separação/pulmão e por responsável.

---

## Principais Funcionalidades

* **Leitura de Múltiplas Bases (`.xlsx`, `.xls` e `.csv`):**
  * **Avarias:** lê preferencialmente a aba `Detalhes` (ou `Avarias`), extraindo zona (`Zona (SEP)`), valor (`Valor total (R$)`), quantidade (`Qtd`), motivo (`Motivo`) e situação (`Situação`).
  * **Estoque:** lê preferencialmente a aba `Mov por Zona` (ou `Movimentacao` / `Estoque`), consolidando `ValorTotal` por zona.
  * **PVPS:** lê preferencialmente a aba `Auditorias` (ou `PVPS`), contabilizando `SIT_AUD` (`nao_conforme`, `ocorrencia`, `pendente_pul`), datas de validade (`VAL_CONF_SEP` e `VAL_CONF_PUL`) em relação ao mês de corte e situações de endereço (`Vazio` e `Obstruído`).
* **Carregamento Rápido:** suporte a seleção de múltiplos arquivos via botão **Carregar Arquivos** ou *drag-and-drop* diretamente na área do painel.
* **Ordenação Interativa em Todas as Colunas:** clique em qualquer cabeçalho ordenável (`↕`) para ordenar do maior para o menor (`↓`) e alternar para crescente (`↑`) no segundo clique, incluindo ordenação natural para códigos alfanuméricos de zonas.
* **Layout Adaptativo à Tela (`100dvh`) e Modo Tela Cheia:** ajusta proporções e tipografia para evitar rolagem externa na maioria das telas de desktop/notebook, mantendo rolagem interna por painel e opção de **Tela Cheia**.
* **Dois Modos de Visualização:**
  * **Painel 4 Colunas:** *Ranking Responsáveis*, *Top 10 Zonas Críticas*, *Todos os Responsáveis* (com total consolidado de avarias no rodapé e filtro por clique no responsável) e *Detalhe por Zona*.
  * **Tabela Completa:** visão consolidada por responsável com todas as métricas lado a lado e busca textual.
* **Configuração de Equipe e Zonas:** modal **Equipe / Zonas** para adicionar, editar ou remover responsáveis e suas respectivas zonas, com persistência local no navegador (`localStorage`).
* **Exportação `.CSV`:** gera arquivo `monitoramento_zonas_cd04.csv` codificado em UTF-8 com BOM (`\uFEFF`) e separador `;`, pronto para abertura no Excel.

---

## Como Usar

1. Abra o arquivo `.html` do painel em um navegador moderno (Chrome, Edge, Firefox ou Opera).
2. Clique em **Carregar Arquivos** (ou arraste os arquivos) e selecione as planilhas de **Avarias**, **Estoque** e/ou **PVPS**.
3. Ajuste o **Corte Validade** (`AAAA-MM`), se necessário, para o cálculo de itens vencidos/próximos ao vencimento.
4. Clique nos cabeçalhos das colunas para reordenar, clique em um responsável para filtrar o **Detalhe por Zona** ou alterne entre **Painel 4 Colunas** e **Tabela Completa**.
5. Use **Equipe / Zonas** para ajustar a alocação operacional e **Exportar .CSV** para salvar o consolidado.

---

## Observações Técnicas e de Desempenho

* O processamento ocorre 100% no navegador do cliente, sem envio de dados para servidores externos.
* O recálculo agrega os registros por zona em passagem única (`O(N)`) para manter a resposta rápida mesmo com bases extensas. Para volumes muito elevados em `.xlsx`, exportar os relatórios em `.csv` pode acelerar ainda mais a leitura inicial.
* As configurações de equipe e zonas ficam salvas no `localStorage` do próprio navegador e podem ser restauradas pelo botão **Restaurar Padrão**.

---

## Autoria

Desenvolvido por **Luis Roberto dos Anjos Braga**.