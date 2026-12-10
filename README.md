# Agência Paulo Rogério Tur

Site da **Agência Paulo Rogério Tur** (PRM Turismo): passeios guiados, excursões e roteiros personalizados em Poços de Caldas (MG), com guia credenciado.

- **Endereço:** https://www.agenciapaulorogeriotur.com.br
- **Hospedagem:** GitHub Pages (branch `main`, pasta raiz). O domínio é gerenciado no Registro.br e o arquivo `CNAME` aponta para `www.agenciapaulorogeriotur.com.br`.
- **Desenvolvido por:** [AWEXPRESS Designer](https://awexpressdesigner.com.br)

## Estrutura

| Caminho | O que é |
| --- | --- |
| `index.html` | O site inteiro (HTML, CSS e JavaScript em um único arquivo). É o que vai ao ar. |
| `homenagem/` | Página da homenagem da Câmara Municipal, com fotos e vídeo. |
| `imagens/` | Fotos usadas no site e na galeria. |
| `videos/` | Vídeos da galeria (mp4). |
| `favicon.svg` | Ícone da aba do navegador. |
| `CNAME` | Domínio do GitHub Pages. Não apagar nem editar sem necessidade. |
| `vercel.json` | Sobra da hospedagem antiga. Não é usado no GitHub Pages. |
| `src/` | Sobra de uma versão anterior em React. O site publicado **não** usa esses arquivos. |
| `.claude/skills/` | Instruções para o Claude trabalhar neste site (veja abaixo). |

## Seções do site

Topo (hero com cubo 3D) · Por que nos escolher · Como funciona · Roteiros · Galeria (fotos e vídeos) · Para quem é · Depoimentos · Guias parceiros · Clima e localização · Chamada final para o WhatsApp · Rodapé.

## Visual (padrão AWEXPRESS)

- Fundo escuro `#0a0d14`, cobalto `#3b6ef6` / `#5b8aff` e âmbar `#f2a93b` / `#ffc36b`.
- Fontes: Sora (títulos) e Inter (textos).
- O cubo "PR / TUR" do topo é feito só com CSS 3D (classes `pr-orbit`, `pr-core`, `pr-face`).
- As cores ficam nas variáveis do bloco `TEMA AWEXPRESS`, no `<style>` do `index.html`.

## Como atualizar

1. Edite o `index.html` (textos, links, fotos).
2. Coloque novas fotos em `imagens/` e novos vídeos em `videos/`. Prefira imagens leves (até cerca de 300 KB) e vídeos curtos.
3. Teste abrindo o `index.html` no navegador.
4. Envie para a branch `main`: o GitHub Pages publica sozinho em alguns minutos.
5. No navegador, confira o site com **Ctrl + F5**, para não ver a versão antiga guardada.

Para mudanças maiores, trabalhe numa branch separada e só junte na `main` depois de conferir.

## Contatos usados no site

- WhatsApp: (35) 9 9885-1441 (botões de orçamento usam `wa.me/5535989851441`)
- Fixo: (35) 3014-0962
- E-mail: agenciapaulorogeriotur@gmail.com

Se algum contato mudar, troque em todos os lugares do `index.html` (há vários botões de WhatsApp).

## Domínio

Se o site sair do ar, verifique primeiro, nesta ordem:
1. Se o domínio está em dia no Registro.br.
2. Se o GitHub Pages está ativo: **Settings > Pages** no repositório (branch `main`, pasta `/ (root)`, domínio personalizado preenchido).
3. Se o DNS no Registro.br aponta para o GitHub Pages.

## Tarefas e histórico

Ponto de referência do que já foi feito e do que falta. Atualize esta seção a cada rodada de mudanças (data, o que mudou, o que ficou pendente).

### Feito

**10/12/2026**
- Página `homenagem/` (voto de congratulações da Câmara ao Paulo Rogério), com destaque na página inicial e no menu.

**27/11/2026**
- Site voltou ao ar depois da renovação do domínio no Registro.br.
- Junção do conteúdo do antigo site Roteiros Poços de Caldas neste site: detalhes dos roteiros (duração, esforço, SESC/AFEPESP), novos perfis de grupo (SESC, AFEPESP e Associações; Hotéis e Pousadas) e vídeos Cachoeira das Andorinhas e Cascata das Antas.
- Assinatura "Site desenvolvido por AWEXPRESS Designer" no rodapé.
- Novo visual no padrão AWEXPRESS (cobalto e âmbar, fundo escuro).
- Cubo 3D "PR / TUR" girando no espaço azul acima da foto "Vista do alto".
- Seção "Como funciona" (3 passos) e barra fixa "Pedir orçamento" no celular.
- Links internos sem `#` na URL, com rolagem suave.
- Criados este README e a skill do projeto em `.claude/skills/`.
- Seção de guias: adicionada a **PriscilaTur** como guia associada (pacotes e turismo para outras cidades); título trocado para "Guias associados e parceiros".

### Pendente

- PriscilaTur: informar WhatsApp/Instagram dela para colocar no card e, se quiser, uma foto ou logo.
- Confirmar qual é o WhatsApp oficial da agência. Hoje o site usa (35) 9 9885-1441; o antigo site Roteiros usava (35) 9 8895-1441 (dígitos 8 e 9 trocados).
- Decidir o destino do domínio `roteirospocosdecaldas.com.br` (hoje fora do ar; o conteúdo já foi incorporado a este site). Se for mantido, avisar no site; se não, redirecionar para cá.
- Conferir o site em outros aparelhos (celular, tablet, outros navegadores) e anotar ajustes.

### Ideias para as próximas atualizações

- Mostrar o cubo 3D também no celular, em tamanho menor.
- Otimizar imagens e vídeos para o site carregar mais rápido (os vídeos somam dezenas de MB).
- Adicionar `sitemap.xml`, `robots.txt` e imagem de compartilhamento (og:image) para melhorar o Google e o WhatsApp.
- Incluir a avaliação média (5★) no topo, se houver fonte para o dado.
- Seção de perguntas frequentes (FAQ) para reduzir dúvidas antes do orçamento.
- Remover do repositório as sobras `src/` e `vercel.json`, depois de confirmar que não são usadas.
