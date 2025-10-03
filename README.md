# Scraper de Notícias G1

Este projeto é um **web scraper** que coleta notícias da home do G1, incluindo título, resumo, data de publicação e link, e salva em um arquivo CSV.

---

## Tecnologias utilizadas

- Python 3
- Bibliotecas:
  - `requests` → fazer requisições HTTP
  - `BeautifulSoup` → analisar HTML
  - `pandas` → armazenar dados em DataFrame
  - `time` / `random` → controlar pausas entre requisições
  - `logging` → registrar informações e erros
  - `urllib.parse` / `urllib.robotparser` → manipulação de URLs e verificação de robots.txt

---

## Como funciona

1. **Checagem do robots.txt**

   - Verifica se a raspagem é permitida na home do site.

2. **Coleta de links da home**

   - Procura links de notícias dentro da página inicial usando seletores CSS (`h3 a` ou outros).

3. **Extração das notícias**

   - Para cada link, coleta:
     - Título
     - Resumo
     - Data de publicação
     - URL

4. **Armazenamento dos dados**
   - Guarda tudo em um **DataFrame do Pandas**.
   - Salva em um arquivo CSV (`noticias_g1.csv`).

---

## Como usar

```python
from scraper_g1 import coletar_noticias_home

# Coletar até 10 notícias
df = coletar_noticias_home(max_n=10)

# Salvar em CSV
df.to_csv("noticias_g1.csv", index=False, encoding="utf-8-sig")
```

## Licença

Projeto para fins educativos.
