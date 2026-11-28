---
name: site-agencia-paulo-rogerio
description: Use ao editar, revisar ou publicar o site da Agência Paulo Rogério Tur (turismo em Poços de Caldas) neste repositório: textos, fotos, vídeos, visual AWEXPRESS, contatos e publicação no GitHub Pages.
---

# Site da Agência Paulo Rogério Tur

Site estático de turismo, em português do Brasil, hospedado no GitHub Pages. Todo o site está em `index.html` (HTML + CSS + JS). Leia o `README.md` para a estrutura completa.

## Antes de mexer

1. Trabalhe numa branch (`git checkout -b nome-da-mudanca`) e só junte na `main` depois de conferir. A `main` vai ao ar sozinha.
2. Não mexa em `CNAME`. Não use `src/` nem `vercel.json`: são sobras e não fazem parte do site publicado.
3. Preserve o conteúdo existente (textos, fotos, depoimentos, contatos) a menos que o pedido diga o contrário.

## Padrão visual AWEXPRESS

- Fundo `#0a0d14`, cobalto `#3b6ef6`/`#5b8aff`, âmbar `#f2a93b`/`#ffc36b`, painéis `#131826`.
- Fontes Sora (títulos) e Inter (textos).
- Use as variáveis do bloco `TEMA AWEXPRESS` no `<style>` em vez de cores soltas.
- O cubo "PR / TUR" do topo (`pr-orbit`) é CSS 3D puro. Não o esconda com `prefers-reduced-motion`: a decisão foi mantê-lo girando sempre.
- O rodapé deve manter a assinatura "Site desenvolvido por AWEXPRESS Designer", com link para `https://awexpressdesigner.com.br`.
- Links internos (`href="#secao"`) rolam suavemente e **não deixam `#` na URL**: há um script no final do arquivo para isso. Mantenha esse comportamento ao criar novos links internos.

## Conteúdo e tom

- Foco em venda: chamadas claras para pedir orçamento pelo WhatsApp.
- Não invente dados: preços, prazos, números ou depoimentos novos só com informação fornecida pelo dono.
- Telefone/WhatsApp, e-mail e fixo estão no README. Ao trocar um contato, troque em todos os botões.
- Fotos de eventos oficiais e de grupos são do acervo do guia; não use fotos de terceiros sem autorização.

## Como conferir

- Abra o `index.html` no navegador (ou renderize com um navegador sem interface) em computador (cerca de 1366 px) e celular (cerca de 390 px).
- Confira: topo com cubo, menu fixo, seção Roteiros, galeria (fotos e vídeos), rodapé e barra de orçamento no celular.
- Depois de publicar, o GitHub Pages leva alguns minutos; confira no navegador com Ctrl + F5.

## Publicação

1. `git add` e `git commit` com mensagem em português, curta e clara.
2. Junte na `main` e envie (`git push origin main`).
3. Só publique quando o dono pedir ou aprovar.

## Cuidados

- Ao terminar uma rodada de mudanças, atualize a seção "Tarefas e histórico" do `README.md`.
- Se o site sair do ar, siga a seção "Domínio" do README (Registro.br, GitHub Pages, DNS).
