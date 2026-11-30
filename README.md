# CCXP Cãomunista

Roteiro da galera para a CCXP 2026 em São Paulo (02 a 06 de dezembro).
Feito para consultar no celular.

**Site:** https://vannisson.github.io/ccxp_website/

## O que tem

- **Roteiro:** manhã, tarde e noite de cada dia, com endereço e rota de transporte público
- **Galera:** quem fica quando e onde cada um está hospedado
- **Comer:** alternativas de restaurantes por categoria, com link para o mapa
- **CCXP:** como chegar no São Paulo Expo e dicas para o sábado (05/12)

## Estrutura

Tudo fica em um único arquivo, [`index.html`](index.html), com HTML, CSS e JS inline.
Não tem build nem dependências; só as fontes vêm do Google Fonts (Bangers e Archivo).

## Rodar localmente

Dá para abrir o `index.html` direto no navegador ou subir um servidor simples:

```bash
python -m http.server 8000
# depois abra http://localhost:8000
```

## Deploy (GitHub Pages)

O site é publicado pelo GitHub Pages a partir da branch `main`, na raiz do repositório.

1. No GitHub: **Settings → Pages**
2. Em **Source**, escolha **Deploy from a branch**
3. Selecione a branch `main` e a pasta `/ (root)` e salve

Cada push na `main` atualiza o site em cerca de um minuto.
O arquivo `.nojekyll` faz o Pages servir os arquivos como estão, sem passar pelo Jekyll.
