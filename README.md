# Lucas França — Desenvolvedor Full Stack

Site portfólio pessoal, publicado em https://0lucasf.github.io

Desenvolvedor Full Stack | PHP · Laravel · Java · Spring Boot · JavaScript | MySQL · PostgreSQL · Firebird

Da concepção a sistemas reais.

## O que é

Página única em HTML, CSS e JavaScript puros (sem framework e sem etapa de build), com abas por hash (Início, Sobre, Tecnologias, Meus Projetos, Open Source e Contato), tema claro/escuro com a escolha guardada no navegador e menu hambúrguer. A lista de projetos é buscada ao vivo da API pública do GitHub (`api.github.com/users/0lucasf/repos`), com uma lista fixa de reserva caso a API não responda; os 18 projetos próprios são exibidos sem contar o repositório do perfil, o deste site e os forks de contribuições open source.

Indicadores exibidos no site, conferidos via API do GitHub em 26/12/2026: 18 projetos próprios públicos, todos com CI no GitHub Actions (último run da `main` com sucesso nos 18), 237 casos de teste versionados (117 PHPUnit, 84 node:test e 36 JUnit) e 5 pull requests open source abertos, ainda não mesclados. Jakarta EE, React e TypeScript aparecem como **em estudo**, ainda sem projeto público.

## Capturas reais

Capturas da página inicial renderizada em Chromium headless a partir do `index.html` deste repositório, em 26/12/2026 — desktop 1440×900 e mobile 390×844, nos temas escuro (padrão) e claro.

### Desktop — tema escuro

![Página inicial do portfólio em desktop, tema escuro](assets/desktop-tema-escuro.png)

### Desktop — tema claro

![Página inicial do portfólio em desktop, tema claro](assets/desktop-tema-claro.png)

### Mobile — tema escuro

<img src="assets/mobile-tema-escuro.png" alt="Página inicial do portfólio em mobile, tema escuro" width="320">

### Mobile — tema claro

<img src="assets/mobile-tema-claro.png" alt="Página inicial do portfólio em mobile, tema claro" width="320">

## Responsividade e acessibilidade

Verificado na mesma rodada de capturas:

- Sem rolagem horizontal em 1440, 390 e 320 px de largura (largura do documento menor que a da janela nos três casos).
- Contraste dos textos principais acima de 4,5:1 nos dois temas (tema escuro: texto principal 15,6:1, secundário 9,6:1; tema claro: 12,5:1 e 6,8:1, medidos sobre a cor de fundo).
- `lang="pt-BR"`, foco visível (`:focus-visible`), respeito a `prefers-reduced-motion`, botões de tema e menu com `aria-label`/`aria-expanded`, menu fechado com `inert` (fora da ordem de tabulação) e fechamento com Esc.
- Logos das tecnologias são imagens decorativas (`alt=""`) ao lado do nome em texto; se uma logo falhar, a sigla aparece no lugar.

## Como rodar

Não precisa instalar nada: abra o `index.html` no navegador ou sirva a pasta com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

A publicação é o GitHub Pages deste repositório: push na branch `main` atualiza o site.

## Limitações

- As fontes (Google Fonts) e a lista ao vivo de projetos dependem de rede; sem rede, o site usa fontes do sistema e a lista fixa de reserva.
- Os números de projetos/testes escritos nos textos são conferidos manualmente e podem ficar defasados quando novos projetos forem publicados; a contagem de projetos da aba Meus Projetos é atualizada pela API.
