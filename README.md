# Rota Certa — Site de Comparativos (Cursos de Tecnologia e Inglês)

Site estático, pronto para GitHub Pages. Sem banco de dados, sem build, sem servidor.

## Estrutura de arquivos

```
/
├── index.html                 → página inicial
├── sobre.html                 → página sobre
├── admin.html                 → PAINEL ADMIN (gerador de artigos, uso local)
├── robots.txt                 → instrui buscadores, bloqueia admin.html
├── sitemap.xml                → mapa do site para o Google
├── css/
│   └── style.css              → todo o visual do site (1 arquivo só)
└── artigos/
    ├── melhores-cursos-python-iniciantes-2026.html
    ├── melhores-cursos-ingles-online-2026.html
    └── vale-a-pena-curso-programacao.html
```

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub, por exemplo `rota-certa`.
2. Suba todos esses arquivos e pastas para a raiz do repositório (mantendo a estrutura acima).
3. No repositório, vá em **Settings → Pages**.
4. Em "Source", selecione a branch `main` e a pasta `/ (root)`.
5. Salve. Em alguns minutos o site estará em:
   `https://SEUUSUARIO.github.io/rota-certa/`

### Antes de publicar, troque o domínio de exemplo

Todos os arquivos usam `https://SEUUSUARIO.github.io/rota-certa/` como URL de exemplo
(em `<link rel="canonical">`, `og:url`, `sitemap.xml` e `robots.txt`).
Depois de criar o repositório, faça um "localizar e substituir" trocando
`SEUUSUARIO` pelo seu usuário real do GitHub, e `rota-certa` pelo nome real
do repositório (ou remova essa parte se for publicar num domínio próprio).

Se preferir, no terminal, dentro da pasta do site:

```bash
grep -rl "SEUUSUARIO" . | xargs sed -i 's/SEUUSUARIO/seu-usuario-real/g'
```

## Como usar o Painel Admin (gerador de artigos)

O `admin.html` é uma ferramenta local — abra o arquivo direto no navegador
(duplo clique) ou acesse `seusite.com/admin.html` depois de publicado.
Ele **não usa banco de dados**: tudo roda no navegador e o resultado é um
arquivo `.html` pronto, no mesmo estilo do resto do site.

Passo a passo:

1. Abra `admin.html`.
2. Preencha título, slug (nome do arquivo), meta description e categoria.
3. Escreva o corpo do artigo. Linha em branco = novo parágrafo.
   Uma linha começando com `## ` vira um subtítulo (H2).
4. Adicione os cursos recomendados (nome, descrição, link de afiliado —
   pode deixar o link em branco por enquanto, ele usa `#` como placeholder).
5. Adicione perguntas frequentes (isso ajuda o Google a mostrar seu artigo
   com destaque nos resultados de busca — rich snippet de FAQ).
6. Clique em **Gerar artigo**.
7. Clique em **Baixar arquivo .html** e salve dentro da pasta `/artigos`.
8. Copie o **card** gerado e cole dentro de `index.html`, na seção
   `<div class="card-grid">`, para o artigo aparecer na home.
9. Copie a **entrada do sitemap** gerada e cole dentro de `sitemap.xml`,
   antes da tag `</urlset>`.
10. Faça commit e push. Pronto — o novo artigo está no ar.

### Quando conseguir os links de afiliado

Volte no artigo (ou gere de novo pelo admin) e troque os `href="#"` dos
botões "Ver curso" pelos links reais. É a única parte que depende do link
de afiliado — todo o resto do artigo já pode ser escrito antes disso.

## Cadastro no Google Search Console

1. Acesse https://search.google.com/search-console
2. Adicione a propriedade com a URL do seu site do GitHub Pages.
3. Verifique a propriedade (o método mais simples costuma ser via tag HTML
   ou arquivo, seguindo as instruções na própria tela do Search Console).
4. Envie o sitemap: `https://SEUUSUARIO.github.io/rota-certa/sitemap.xml`
5. Use a ferramenta "Inspeção de URL" em cada artigo novo publicado e clique
   em "Solicitar indexação" para acelerar o processo.

## Rotina sugerida

- 1 artigo novo por dia (ou a cada 2 dias), usando o painel admin.
- Sempre que publicar, atualizar `sitemap.xml` e o card na home.
- Depois de ~1-2 semanas de artigos publicados, revisitar os mais antigos
  e adicionar links internos entre eles (isso ajuda bastante o SEO).
