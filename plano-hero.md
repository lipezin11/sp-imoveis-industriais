# Hero SP Imóveis Industriais — Plano de implementação

> Execução inline nesta sessão, conforme pedido do usuário.

**Objetivo:** entregar uma hero responsiva para a SP Imóveis Industriais, inspirada na hierarquia visual da Rio Property e fiel aos fatos e à marca da empresa.

**Arquitetura:** uma página HTML/CSS estática no diretório solicitado. Reutiliza a logo local e uma imagem de fundo original gerada para a página; os CTAs levam a destinos reais publicados pela empresa.

**Tecnologias:** HTML semântico, CSS responsivo, Montserrat via Google Fonts com fallback local, GPT Image 2.6 para a imagem.

---

### Tarefa 1: Gerar o asset de fundo

**Arquivos:** criar `hero-galpao.png`; preservar `logo-oficial.png`, `ficha-e-marca.md` e `site-homepage-referencia.png`.

- [x] Gerar fotografia editorial 16:9 de centro logístico/galpão moderno em São Paulo, luz natural de fim de tarde, edifício claramente legível no lado direito e sem marcas, texto, pessoas negociando, gráficos ou referências a venda. GPT Image 2.6, 2K.
- [x] Confirmar que a imagem funciona com a composição sobreposta em azul na esquerda.

### Tarefa 2: Montar a página

**Arquivos:** criar `index.html` e usar `logo-oficial.png` + `hero-galpao.png`.

- [x] Implementar painel `#0073C3` à esquerda, título branco atravessando a divisão, logo à esquerda e menu à direita; após feedback, recuar a faixa para 66% no desktop/73% no tablet e criar borda côncava com ponta curta.
- [x] Usar Montserrat como fonte da marca e escala grande fluida; incluir texto aprovado, “Desde 2011” e CTA `Encontrar meu galpão`.
- [x] Em tela estreita, reorganizar em coluna, garantir contraste sobre a foto e manter o título inteiro visível.
- [x] Manter acessibilidade sem dependência de animação, incluir foco de teclado e link de contato real.

### Tarefa 3: Conferir a entrega

**Arquivos:** nenhuma alteração adicional planejada.

- [x] Abrir a página e revisar a primeira dobra em desktop e celular, incluindo largura intermediária para evitar cortes de título; reduzir a escala no tablet após detectar corte em 753 px.
- [x] Conferir logo, crop da foto, contraste, texto e destinos dos links.
- [x] Não adicionar nem executar suíte automatizada: o pedido é um artefato visual local e não solicita testes.

**Restrições:** não publicar, enviar mensagens nem alterar arquivos de referência existentes. Não fazer commit.

### Revisão solicitada pelo usuário: recorte da faixa

- [x] Interpretar os esboços como uma curva côncava na borda direita, com uma pequena ponta que avança sobre a foto.
- [x] Implementar o recorte escalável com SVG `clipPath`; manter o overlay azul completo no celular.
- [x] Conferir visualmente em desktop, tablet (753 px) e celular.
