# scraping

Extração de dados do site da Fábrica do Livro, gerando planilha organizada.

## O que resolve

Coleta automaticamente todas as variações e preços de produtos de uma página
fixa do site [FabricadoLivro](https://www.fabricadolivro.com.br) usando
Playwright, salvando o resultado em `livro2_variacoes_completas.xlsx` e
`livro2_variacoes_completas.json` — sem copiar preço por preço na mão.

## Stack

Python · Playwright · pandas

## Como rodar

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install
python main.py
```

Para ver o navegador durante a coleta: `HEADLESS=0 python main.py`.
