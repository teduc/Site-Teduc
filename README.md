# Site Teduc

Site institucional da Teduc. Página única, com roteamento por hash e 14 rotas.
Não há build: os arquivos deste pacote são os arquivos servidos.

Gerado em 22 de dezembro de 2026, a partir da versão publicada do site.

## Conteúdo

```
index.html           a página inteira: markup, estilos e scripts
assets/
  iara.js            a assistente IAra (conteúdo, motor e idiomas)
  iara.css           os estilos da IAra
  iara-avatar.webp   o avatar da assistente
  og-teduc.png       a imagem de compartilhamento
  lideranca.jpg      a foto da seção de liderança
  logo-*.png         8 logotipos de organizações
  teduc-lockup-*.png 8 variações do logotipo da Teduc
```

## Como atualizar o repositório

Substitua **apenas** estes três itens:

- `index.html`
- `assets/` (a pasta inteira)
- `README.md`

Não mexa em `vercel.json` nem em `site.webmanifest`: eles já estão no repositório
e esta página não depende deles.

Duas observações sobre o que ficou no repositório:

- As pastas `en/`, `es/` e `fr/` servem conteúdo antigo. A tradução hoje acontece
  em tempo de execução, dentro do próprio `index.html`, pelo seletor de idiomas —
  essas pastas não são mais usadas e podem servir conteúdo desatualizado a quem
  chegar nelas por link direto.
- A pasta `fonte/` e o `site.webmanifest` não são referenciados por esta página.
- Vale conferir se as regras de reescrita do `vercel.json` ainda correspondem a
  esta estrutura antes do deploy.

## Hospedagem

Qualquer servidor de arquivos estáticos. Em um host que suporte SPA, nenhuma
reescrita é necessária: o roteamento é por hash (`#/solucoes`), que o navegador
resolve sem pedir a rota ao servidor.

## Dependências externas

- **Inter**, servida pelo Google Fonts. Sem ela, a página cai para a fonte de
  sistema e continua legível.
- **Google Tag Manager**, contêiner `GTM-TPCR997S`. Medição com consentimento
  configurado por padrão: `analytics_storage` concedido, os sinais de anúncio
  negados. Cada mudança de rota envia um evento `teduc_pageview`.

Nada mais é carregado de fora. A IAra não faz nenhuma requisição de rede: a
conversa vive inteira no navegador de quem visita.

## Contato

contato@teduc.com.br
