# Efeitos Aplicados no Site

Este documento lista os efeitos visuais, animações, transições, comportamentos de scroll e recursos interativos encontrados no site. A análise foi feita principalmente em `index.html`, que é o arquivo principal do projeto. O arquivo `dist/index.html` contém uma versão gerada/buildada com os mesmos efeitos, mudando apenas os caminhos dos assets.

## 1. Tela de Introdução com Vídeo

- Nome do efeito: Intro screen / tela de abertura com vídeo
- Onde foi aplicado: `#intro-screen`, `.intro-screen`, `#intro-video`, `.intro-video`
- Arquivo: `index.html`, linhas 71-92 e 280-283
- Para que serve: exibe um vídeo em tela cheia antes do usuário ver o conteúdo principal do site.
- Como funciona: a tela fica fixa sobre todo o site com `position: fixed`, `inset: 0` e `z-index: 9999`. O vídeo ocupa 100% da largura e altura usando `object-fit: cover`.
- Detalhes técnicos: o vídeo usa `autoplay`, `muted` e `playsinline`, permitindo reprodução automática em navegadores modernos.

## 2. Fade Out da Tela de Introdução

- Nome do efeito: Fade out da intro
- Onde foi aplicado: `.intro-screen.is-hidden`
- Arquivo: `index.html`, linhas 79-86 e 424-429
- Para que serve: remove suavemente a tela inicial depois que o vídeo acaba ou depois de 6 segundos.
- Como funciona: ao adicionar a classe `is-hidden`, a tela passa para `opacity: 0`, `visibility: hidden` e `pointer-events: none`.
- Transição usada: `transition: opacity 900ms ease, visibility 900ms ease`.
- Gatilhos: evento `ended` do vídeo e `setTimeout(hideIntro, 6000)` como fallback.

## 3. Vídeo de Fundo em Loop

- Nome do efeito: Background video / vídeo de fundo
- Onde foi aplicado: `.video-container` e o vídeo dentro dela
- Arquivo: `index.html`, linhas 286-290
- Para que serve: cria movimento constante no fundo da primeira seção do site.
- Como funciona: o vídeo fica absoluto, cobrindo toda a tela com `absolute inset-0 w-full h-full`, e usa `object-cover` para preencher o espaço sem distorção.
- Detalhes técnicos: usa `autoplay`, `loop`, `muted` e `playsinline`.

## 4. Scroll Cinemático com GSAP ScrollTrigger

- Nome do efeito: ScrollTrigger pinado com timeline
- Onde foi aplicado: `#scroll-container`
- Arquivo: `index.html`, linhas 421-441
- Para que serve: transforma o scroll da página em uma sequência animada controlada pelo usuário.
- Como funciona: o GSAP cria uma timeline conectada ao scroll usando `ScrollTrigger`.
- Configurações principais: `trigger: "#scroll-container"`, `start: "top top"`, `end: "+=700%"`, `scrub: 1`, `pin: true`.
- Significado: o container fica preso na tela enquanto o usuário rola, e as animações avançam conforme o scroll.

## 5. Fade Out do Vídeo de Fundo no Scroll

- Nome do efeito: Fade out do background video
- Onde foi aplicado: `.video-container`
- Arquivo: `index.html`, linha 443
- Para que serve: remove o vídeo de fundo no início da sequência de scroll.
- Como funciona: o GSAP anima a opacidade da camada para `opacity: 0`.
- Duração: `duration: 1` dentro da timeline.

## 6. Saída Lateral dos Textos da Primeira Tela

- Nome do efeito: Slide out lateral com fade
- Onde foi aplicado: `.left-column` e `.right-column`
- Arquivo: `index.html`, linhas 444-445
- Para que serve: limpa a primeira composição visual para iniciar a transição para as próximas seções.
- Como funciona: a coluna esquerda desaparece movendo para `x: -50`; a coluna direita desaparece movendo para `x: 50`.
- Também altera: `opacity: 0`.

## 7. Reposicionamento do Título Principal no Scroll

- Nome do efeito: Centralização animada do título
- Onde foi aplicado: `.background-text-container`
- Arquivo: `index.html`, linha 446
- Para que serve: leva o título `VINICIUS JR` para o centro da tela antes do efeito de zoom.
- Como funciona: anima `top: "50%"` e `yPercent: -50`.
- Easing usado: `power2.inOut`, deixando o movimento mais suave no começo e no fim.

## 8. Fade Out do Personagem Principal

- Nome do efeito: Fade out da imagem principal
- Onde foi aplicado: `.character-img`
- Arquivo: `index.html`, linha 448
- Para que serve: remove a imagem principal do Vinicius antes do zoom da tipografia.
- Como funciona: anima a opacidade para `opacity: 0`.

## 9. Fade Out de Partes do Título

- Nome do efeito: Ocultação seletiva do texto
- Onde foi aplicado: `.text-yellow, .text-blue`
- Arquivo: `index.html`, linha 449
- Para que serve: deixa apenas a parte verde do título visível para virar o elemento principal da transição.
- Como funciona: anima as partes selecionadas para `opacity: 0`.
- Observação: no HTML principal existe `.text-yellow`; `.text-blue` está no seletor, mas não aparece como classe aplicada no conteúdo atual.

## 10. Zoom Extremo na Palavra Verde

- Nome do efeito: Typography zoom / zoom tipográfico
- Onde foi aplicado: `.text-green`
- Arquivo: `index.html`, linha 451
- Para que serve: cria uma transição de impacto usando a palavra verde como elemento de preenchimento da tela.
- Como funciona: aumenta a escala do elemento para `scale: 100`.
- Origem da transformação: `transformOrigin: "center center"`.
- Easing usado: `power2.in`, acelerando a sensação de entrada no zoom.

## 11. Fade Out do Container do Título

- Nome do efeito: Fade out do título ampliado
- Onde foi aplicado: `.background-text-container`
- Arquivo: `index.html`, linha 452
- Para que serve: remove o texto ampliado antes da entrada da seção de biografia.
- Como funciona: anima `opacity: 0` com duração curta.
- Duração: `duration: 0.5`.

## 12. Entrada da Seção de Biografia

- Nome do efeito: Reveal com autoAlpha
- Onde foi aplicado: `.section-3`
- Arquivo: `index.html`, linha 453
- Para que serve: revela a seção `VINI JR?` depois da transição tipográfica.
- Como funciona: usa `autoAlpha: 1`, recurso do GSAP que controla `opacity` e `visibility` ao mesmo tempo.
- Estado inicial: a seção começa com `invisible opacity-0`.

## 13. Saída do Texto da Biografia

- Nome do efeito: Slide out com fade da biografia
- Onde foi aplicado: `.section-3-left`
- Arquivo: `index.html`, linha 455
- Para que serve: remove o bloco de texto da biografia para destacar a imagem e preparar a virada 3D.
- Como funciona: anima para `opacity: 0` e `x: -50`.

## 14. Movimento e Redução da Imagem de Biografia

- Nome do efeito: Recuo lateral com escala
- Onde foi aplicado: `.bio-image-container`
- Arquivo: `index.html`, linha 456
- Para que serve: move e reduz a imagem antes da rotação 3D.
- Como funciona: anima `x: "-25vw"` e `scale: 0.5`.
- Easing usado: `power2.inOut`.

## 15. Flip 3D da Imagem de Biografia

- Nome do efeito: Card flip 3D / rotação 3D
- Onde foi aplicado: `.bio-image-container`, `.bio-inner`, `.perspective-1000`, `.preserve-3d`, `.backface-hidden`
- Arquivo: `index.html`, linhas 55-57, 329-335 e 457
- Para que serve: cria uma virada em 3D da imagem, revelando o verso colorido.
- Como funciona: o container tem `perspective: 1000px`, o elemento interno usa `transform-style: preserve-3d`, as faces usam `backface-visibility: hidden`, e o GSAP anima `.bio-inner` para `rotationY: 180`.
- Duração: `duration: 1.2`.
- Easing usado: `power2.inOut`.

## 16. Zoom da Imagem de Biografia

- Nome do efeito: Zoom de transição entre seções
- Onde foi aplicado: `.bio-image-container`
- Arquivo: `index.html`, linha 458
- Para que serve: amplia a imagem/face da biografia para preencher a tela e conduzir a próxima seção.
- Como funciona: anima `scale: 8`.
- Easing usado: `power2.in`.

## 17. Entrada da Seção de Linha do Tempo

- Nome do efeito: Reveal da seção `AONDE JOGOU?`
- Onde foi aplicado: `.section-4`
- Arquivo: `index.html`, linha 459
- Para que serve: exibe a seção com imagem e linha do tempo da carreira.
- Como funciona: usa `autoAlpha: 1`, revelando uma seção que inicialmente está com `invisible opacity-0`.

## 18. Fade Out do Conteúdo Direito da Linha do Tempo

- Nome do efeito: Fade out do painel de texto
- Onde foi aplicado: `.section-4-right`
- Arquivo: `index.html`, linha 461
- Para que serve: remove o painel textual para destacar a imagem da esquerda antes do final.
- Como funciona: anima `opacity: 0`.

## 19. Expansão da Imagem da Seção 4

- Nome do efeito: Expansão horizontal de imagem
- Onde foi aplicado: `.section-4-left`
- Arquivo: `index.html`, linha 462
- Para que serve: faz a imagem ocupar toda a largura da tela.
- Como funciona: anima `width: "100%"`.
- Duração: `duration: 1.5`.
- Easing usado: `power2.inOut`.

## 20. Entrada do Texto Final Grande

- Nome do efeito: Reveal do título final
- Onde foi aplicado: `.section-5-text`
- Arquivo: `index.html`, linhas 398-399 e 464
- Para que serve: mostra o texto grande `VINICIUS JR` na etapa final da experiência.
- Como funciona: a seção começa invisível e o GSAP aplica `autoAlpha: 1`.

## 21. Entrada do Fundo Azul Final

- Nome do efeito: Reveal de fundo colorido
- Onde foi aplicado: `.section-6-bg`
- Arquivo: `index.html`, linhas 402 e 466
- Para que serve: troca a atmosfera visual do final para um fundo azul sólido.
- Como funciona: a camada começa invisível e recebe `autoAlpha: 1`.
- Duração: `duration: 1.5`.

## 22. Entrada do Personagem no Rodapé

- Nome do efeito: Slide up com fade do personagem final
- Onde foi aplicado: `.footer-character`
- Arquivo: `index.html`, linhas 404-406 e 467
- Para que serve: traz a imagem do jogador de baixo para cima na composição final.
- Como funciona: o elemento começa com `translate-y-full opacity-0`; o GSAP anima para `y: "0%"` e `opacity: 1`.
- Easing usado: `power3.out`, criando uma desaceleração mais natural ao final do movimento.

## 23. Entrada do Rodapé

- Nome do efeito: Fade in do footer
- Onde foi aplicado: `.footer-content`
- Arquivo: `index.html`, linhas 408-418 e 468
- Para que serve: revela o rodapé com texto e links sociais no final da timeline.
- Como funciona: o footer começa com `invisible opacity-0` e recebe `autoAlpha: 1`.

## 24. Flutuação no Hover das Imagens Laterais

- Nome do efeito: Float hover
- Onde foi aplicado: `.float-hover:hover`
- Arquivo: `index.html`, linhas 46-53 e 312-316
- Para que serve: adiciona movimento vertical suave quando o usuário passa o mouse sobre os cards de imagem laterais.
- Como funciona: usa o `@keyframes float`, alternando entre `translateY(0)` e `translateY(-10px)`.
- Configuração: `animation: float 3s ease-in-out infinite`.

## 25. Zoom no Hover das Imagens Laterais

- Nome do efeito: Hover scale image
- Onde foi aplicado: imagens dentro da `.right-column`
- Arquivo: `index.html`, linhas 313 e 316
- Para que serve: aproxima a imagem quando o usuário passa o mouse, criando sensação de profundidade.
- Como funciona: usa classes do Tailwind `hover:scale-110`, `transition-transform` e `duration-500`.
- Duração: 500ms.

## 26. Zoom no Hover dos Ícones Sociais

- Nome do efeito: Hover scale social icons
- Onde foi aplicado: links do Instagram, Twitter e YouTube no footer
- Arquivo: `index.html`, linhas 414-416
- Para que serve: destaca os ícones sociais quando o usuário passa o mouse.
- Como funciona: usa `hover:scale-125` e `transition-transform`.

## 27. Transições Genéricas do Tailwind

- Nome do efeito: Transition all / transition transform
- Onde foi aplicado: cards da lateral direita e imagens/links com hover
- Arquivo: `index.html`, linhas 312-316 e 414-416
- Para que serve: suaviza mudanças visuais causadas por hover, principalmente escala e animação.
- Como funciona: `transition-all` permite transicionar várias propriedades; `transition-transform` limita a transição às transformações CSS.

## 28. Blur de Fundo no Card Mobile

- Nome do efeito: Backdrop blur mobile
- Onde foi aplicado: `.left-column` em telas até 768px
- Arquivo: `index.html`, linhas 132-145
- Para que serve: melhora a leitura do texto no mobile criando uma camada translúcida desfocada atrás do conteúdo.
- Como funciona: usa `background: rgba(0, 0, 0, 0.34)` e `backdrop-filter: blur(10px)`.

## 29. Responsividade com Reposicionamentos Visuais

- Nome do efeito: Layout responsivo adaptativo
- Onde foi aplicado: media queries `max-width: 768px` e `max-width: 420px`
- Arquivo: `index.html`, linhas 94-276
- Para que serve: adapta proporções, posições, tamanhos de fontes e layout para telas menores.
- Como funciona: altera altura dos personagens, posição do título, tamanho das imagens laterais, direção das seções 3 e 4, espaçamentos da timeline e composição do footer.
- Observação: não é uma animação por si só, mas altera como os efeitos aparecem em mobile.

## 30. Controle de Visibilidade Inicial das Seções

- Nome do efeito: Estado inicial invisível para animação
- Onde foi aplicado: `.section-3`, `.section-4`, `.section-5-text`, `.section-6-bg`, `.footer-content`
- Arquivo: `index.html`, linhas 321, 339, 398, 402 e 408
- Para que serve: prepara elementos para entrarem apenas no momento correto da timeline.
- Como funciona: usa classes `invisible opacity-0` no HTML e depois o GSAP altera para visível usando `autoAlpha: 1`.

## 31. Pausas na Timeline

- Nome do efeito: Pausas entre animações
- Onde foi aplicado: timeline do GSAP
- Arquivo: `index.html`, linhas 447, 450, 454, 460, 463 e 465
- Para que serve: cria respiro entre os blocos de animação durante o scroll.
- Como funciona: usa `timeline.to({}, { duration: ... })`, animando um objeto vazio apenas para consumir tempo dentro da timeline.

## Bibliotecas e Tecnologias Usadas nos Efeitos

- GSAP: biblioteca principal para animações complexas.
- ScrollTrigger: plugin do GSAP que conecta animações ao scroll.
- Tailwind CSS: usado para classes utilitárias de transição, hover, escala, opacidade, posicionamento e responsividade.
- CSS puro: usado para `@keyframes`, `transition`, `backdrop-filter`, `perspective`, `transform-style` e `backface-visibility`.
- HTML video: usado para a intro e para o vídeo de fundo em loop.

## Resumo Geral do Fluxo de Animação

1. O site abre com uma tela de introdução em vídeo.
2. A intro desaparece com fade out.
3. O usuário entra na tela principal com vídeo de fundo, título grande, personagem e cards laterais.
4. Ao rolar, o container fica fixo e o GSAP controla uma sequência de transições.
5. O vídeo e os elementos laterais somem.
6. O título centraliza, parte dele some e a palavra verde dá um zoom extremo.
7. A seção de biografia aparece.
8. A imagem da biografia move, reduz, vira em 3D e depois dá zoom.
9. A seção de linha do tempo aparece.
10. O painel textual some e a imagem expande para ocupar a tela.
11. O título final, o fundo azul, o personagem e o rodapé entram para fechar a experiência.
