# Site institucional da Teduc

Site de uma página, em HTML, CSS e JavaScript sem dependências e sem build. Para publicar, basta servir esta pasta.

## Estrutura

```
index.html              a página inteira: conteúdo, estilos, roteamento e traduções
assets/
  iara.css              estilos da assistente IAra
  iara.js               motor da IAra: roteiro, base de conhecimento e camada de modelo
  iara-avatar.webp      retrato da assistente
  og-teduc.png          imagem de compartilhamento
  lideranca.jpg         foto da página Sobre
  logo-*.png            organizações da seção "Empresas que constroem com a Teduc"
  teduc-lockup-*.png    variações do logotipo usadas pelo seletor da marca
```

Nenhum arquivo depende de servidor, banco de dados ou processo de build. As fontes vêm do Google Fonts; o restante é local.

## Publicação

Qualquer hospedagem de arquivos estáticos serve. Na Vercel, importar o repositório e publicar sem configuração: não há framework a detectar nem comando de build.

Depois de publicar em um endereço definitivo, conferir em `index.html` a meta `og:image`, que aponta para `https://teduc.com.br/assets/og-teduc.png`. Ela precisa ser absoluta para que a prévia apareça no WhatsApp e em outros aplicativos de mensagem.

## Idiomas

Português é o idioma de referência. Inglês, espanhol e francês são traduzidos em tempo de execução pelo dicionário `I18N`, dentro de `index.html`, com as frases em português como chave. Para corrigir uma tradução, procurar a frase em português no dicionário e ajustar o valor do idioma correspondente.

## Medição de audiência

O Google Tag Manager (`GTM-TPCR997S`) é carregado no `<head>` com o Consent Mode. A medição de audiência fica concedida; publicidade, dados de anúncios e personalização ficam negados. Como o site usa rota por hash, cada troca de página envia um evento `teduc_pageview` com `page_path` e `page_title` — é esse evento que o contêiner deve usar para contar páginas, e não o disparo inicial.

## Assistente IAra

Toda a conversa acontece no navegador de quem visita. Nada é transmitido para a Teduc: o encaminhamento consiste em a própria pessoa enviar, pelo WhatsApp ou por e-mail, um resumo que ela pode editar antes.

O conteúdo do roteiro e a base de conhecimento ficam em `assets/iara.js`. Cada registro da base traz situação de aprovação e, quando aplicável, validade: registros em rascunho ou vencidos não são usados em resposta.

## Privacidade

O site não tem formulários. Guarda três itens funcionais no navegador — idioma escolhido, cache do logotipo e a conversa com a assistente — descritos em Preferências de cookies, no rodapé, que também permite apagá-los.
