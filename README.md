# Gerador de Orçamentos

Aplicativo web de arquivo único (`index.html`) para criar orçamentos e salvar em PDF.

## Recursos
- Cabeçalho com logo e dados da empresa (CNPJ, endereço, telefone, e-mail)
- Dados do cliente, com importação de planilha de clientes (.xlsx ou .csv) e busca
- Itens com importação de planilha de produtos/serviços (.xlsx ou .csv) e busca
- Desconto, forma de pagamento, prazo de término da obra e observações
- Opção de não mostrar o valor de cada item, só o total
- Geração de PDF (A4) e botão de e-mail pronto para o cliente
- Salvar e carregar os dados (empresa, logo, clientes e itens) em um arquivo `dados-orcamentos.json`

## Planilhas
- **Itens:** 1ª coluna descrição, 2ª coluna preço.
- **Clientes:** linha de títulos com nome, CNPJ/CPF, telefone e e-mail (sem títulos, use essa ordem de colunas).

## Como rodar
Abra o `index.html` no navegador ou publique com o GitHub Pages:
Settings → Pages → Deploy from a branch → `main` / root.

## Dependências (CDN, versões fixas)
- SheetJS 0.18.5 (leitura de planilhas)
- html2canvas 1.4.1 e jsPDF 2.5.1 (geração do PDF)

Os dados da empresa e a logo também ficam no `localStorage` do navegador.
