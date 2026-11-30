# Site — Azevedo Carvalho Advocacia

Site estático: HTML e CSS escritos à mão, sem framework, sem build e sem
dependência externa além das fontes do Google. Publicado pelo Cloudflare
Pages — todo push no branch `main` vira deploy em cerca de um minuto.

Uma pasta por página, com `index.html` dentro, para que as URLs fiquem
limpas (`/atuacao/contratos/` em vez de `/contratos.html`).

## Blog

Desde nov/2026 os artigos são publicados pela ClickHunt, em
https://blog.azevedocarvalho.adv.br/ (CNAME na Cloudflare). O site não
hospeda mais a lista de artigos: o item "Blog" do menu aponta para lá, e
`/blog/`, `/artigos/` e `/conteudo/` redirecionam para o blog (ver
`_redirects`). O primeiro artigo, `blog/recebi-uma-notificacao-do-crm/`,
continua no site, no mesmo endereço.

A cada artigo novo publicado na ClickHunt, uma edição aqui:

1. **Atualizar a faixa da home.** Em `index.html`, na seção "Artigos
   recentes", acrescente o novo no topo da `<ul class="artigos-lista">`,
   com o link completo do artigo no blog, o título e uma linha de resumo.
   Se já houver três, remova o mais antigo: a faixa mostra três. Atualize o
   `<lastmod>` da home no `sitemap.xml`.

O sitemap do site não lista os artigos do blog: o blog tem o próprio.

Qualquer outra página que tiver o conteúdo alterado deve ter o `<lastmod>`
atualizado no `sitemap.xml` com a data da alteração.

## SEO e medição

- **Dados estruturados.** Todas as páginas trazem um bloco JSON-LD com o
  mesmo nó do escritório (`#escritorio`) e o nó próprio da página
  (serviço, artigo, contato etc.). Os sócios têm nós `#paulo-victor` e
  `#pedro-paulo`. Se mudar telefone, e-mail ou Instagram, mude em todas.
- **Compartilhamento.** A imagem de prévia em links (WhatsApp, redes) é
  `imagens/og-azevedo-carvalho.png`, 1200×630.
- **Origem do contato.** Cada página tem mensagem própria no WhatsApp
  ("Vim pelo site, pela página de…"). A da home é a padrão, sem página.
- **Audiência.** Cloudflare Web Analytics, sem cookies, ativado no painel
  da Cloudflare. A política de privacidade descreve o uso.
- **Formulário de contato.** Na home e no fim das páginas de atuação.
  Não envia nada a servidor: `js/formulario.js` monta a mensagem e abre o
  WhatsApp para o visitante conferir e enviar. O `data-origem` do `<form>`
  diz de qual página veio, e cada página de atuação já deixa o assunto
  pré-selecionado. A política de privacidade descreve esse funcionamento.

Depois, commit e push. O Cloudflare publica sozinho.

## Cache

O `_headers` faz CSS e JS serem revalidados a cada visita. Sem isso, o
Cloudflare Pages os serve com 4 horas de cache enquanto o HTML vem sempre
fresco — e quem ja visitou o site fica com HTML novo e estilo velho ate o
cache vencer, o que na pratica quebra a pagina.

**Enquanto isso nao for feito, bump obrigatorio:** toda vez que `estilo.css`
ou `menu.js` mudarem, troque o `?v=` nas 13 paginas por uma data nova. Sem
isso, quem ja visitou o site fica com o estilo velho por ate 4 horas.

    sed -i "s/?v=[0-9]*/?v=$(date +%Y%m%d)/g" index.html */index.html */*/index.html

## Regras que valem para qualquer texto do site

O documento de construção (`site-azevedo-carvalho.md`, fora do
repositório de propósito) traz as restrições do Provimento 205/2021 do
CFOAB. As que mais pegam na hora de escrever um artigo:

- Nada de valor de honorário, forma de pagamento, desconto ou gratuidade.
- Nada de promessa ou sugestão de resultado.
- Nada de caso concreto do escritório, decisão obtida ou número de
  processos. O conteúdo é informativo e geral.
- Nada de depoimento, avaliação, nota, selo ou prêmio.
- A palavra "especialista" não se aplica aos advogados nem ao escritório.
- O rodapé de toda página leva os dois nomes com as inscrições na OAB.

## Identidade visual

Paleta, escala tipográfica e elementos gráficos estão na seção 2 do
documento de construção e nos comentários de `css/estilo.css`. Dois
pontos que já custaram retrabalho:

- **Ardósia não é usada em texto.** Sobre Papel ela mede 3,87:1, abaixo
  do mínimo de 4,5:1. Kickers, legendas e inscrições da OAB usam Azul.
- **Os únicos elementos gráficos são o filete e o losango.** Sem sombra,
  gradiente, canto arredondado em cartão ou ícone decorativo. Os ícones
  de WhatsApp, e-mail e Instagram são exceção consciente: identificam
  canais, não decoram.
