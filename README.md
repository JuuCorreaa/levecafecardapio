# Leve Café — Cardápio Digital

Cardápio digital em formato vitrine para o **Leve Café**, pronto para hospedagem estática no **GitHub** e publicação via **Cloudflare Pages**.

## Estrutura do projeto

- `index.html`: página única (HTML5, CSS3 e JavaScript puro) com busca instantânea, filtros por categoria, animações interativas no cabeçalho, convite de avaliação no Google e rodapé com a logo oficial e crédito da Corre Comunica.

## Como publicar no GitHub e Cloudflare Pages

1. Crie um repositório no GitHub (ex.: `leve-cafe-cardapio`).
2. Envie o arquivo `index.html` para a branch principal (`main`).
3. No painel da **Cloudflare**, acesse **Workers & Pages** > **Create** > **Pages** > **Connect to Git**.
4. Selecione o repositório `leve-cafe-cardapio` e clique em **Save and Deploy** (não é necessário comando de build; a pasta raiz `/` já serve o `index.html`).