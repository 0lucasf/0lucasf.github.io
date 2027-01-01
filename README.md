# Lucas França — Portfólio

Site portfólio pessoal de Lucas França.

Desenvolvedor Full Stack | PHP · Laravel · Java · Spring Boot · JavaScript | MySQL · PostgreSQL · Firebird

Da concepção a sistemas reais. Publicado em **https://0lucasf.github.io** pelo GitHub Pages, a partir da branch `main` deste repositório.

O objetivo é apresentar, em um só lugar e sem exagero, quem ele é, o que sabe fazer com evidência pública e onde conferir: projetos no GitHub, contribuições open source e canais de contato (LinkedIn, GitHub, Currículo Lattes, e-mail e Instagram).

## O que o site mostra

Seis abas, navegáveis pelo menu e por âncoras na URL (`#sobre`, `#tecnologias`, `#projetos`, `#open-source`, `#contato`):

- **Início** — apresentação, tecnologias em destaque, contadores (projetos no GitHub, projetos FACEPE, contribuições open source) e links de contato.
- **Sobre** — trajetória, formação (Técnico em Redes de Computadores integrado ao Ensino Médio, ETE Francisco de Matos Sobrinho, dezembro de 2026), pesquisa FACEPE, monitoria e Grêmio Estudantil.
- **Tecnologias** — stack organizada por área, com logos.
- **Meus Projetos** — lista buscada ao vivo da API pública do GitHub (`api.github.com/users/0lucasf/repos`), com nome, descrição e linguagem de cada projeto; só entram os projetos da lista curada do portfólio embutida no arquivo (forks de contribuições e repositórios fora da lista ficam de fora). Se a API não responder, o site usa uma lista de reserva embutida no próprio arquivo.
- **Open Source** — as contribuições a projetos de outras comunidades, separadas dos projetos próprios, com o estado de cada pull request.
- **Contato** — LinkedIn, GitHub, Currículo Lattes, e-mail (com botão de copiar) e Instagram.

## Indicadores exibidos

Conferidos em 01/01/2027: 19 projetos próprios públicos, todos com licença MIT (19/19), documentação revisada, diagramas em 10 repositórios e integração contínua aprovada (19/19, último run da `main` com sucesso nos 19). São 658 casos de teste nos 19 repositórios — 1.037 execuções por rodada completa de CI, contando as repetições por banco e versão de PHP (casos contados no código de cada suíte, parametrizados expandidos, e conferidos contra os logs do CI; a suíte de segurança de login tem 17 casos no mesmo template nos 9 projetos PHP sem framework). Jakarta EE, React e TypeScript aparecem como **em estudo**, ainda sem projeto público. Contribuições open source: 5 (2 incorporadas, 2 abertas aguardando revisão e 1 fechada sem incorporar). A contagem de repositórios é 26 no total: 19 projetos, 5 forks de contribuições, o repositório do perfil e o deste site.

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

## Tecnologias reais

Sem framework e sem etapa de build:

- **HTML5, CSS3 e JavaScript puro** em um único arquivo, `index.html` (cerca de 230 KB, incluindo foto e logos embutidos em base64/SVG).
- **Tema claro/escuro** com preferência salva no navegador (`localStorage`, chave `lucas-franca-tema`).
- **API pública do GitHub** para a lista de projetos, com reserva local em caso de falha ou limite de requisições.
- **Google Fonts** para a tipografia.
- **GitHub Pages** para a publicação: todo push na `main` atualiza o site.

## Estrutura

```
0lucasf.github.io/
├── index.html   # o site inteiro: marcação, estilos, scripts, foto e logos
├── assets/      # capturas reais usadas neste README
└── README.md    # este arquivo
```

Dentro do `index.html`, cada aba é uma `<section data-view="...">`; o JavaScript troca a aba visível conforme a âncora da URL e atualiza o título da página. A lista de reserva dos projetos fica no objeto `INFO`, no script ao final do arquivo.

## Como rodar localmente

Não há dependências para instalar. Clone e sirva a pasta com qualquer servidor estático:

```bash
git clone https://github.com/0lucasf/0lucasf.github.io.git
cd 0lucasf.github.io
python3 -m http.server 8000
# abra http://localhost:8000
```

Abrir o `index.html` direto no navegador também funciona; o servidor local é recomendado para reproduzir o comportamento do site publicado.

## Acessibilidade

- Documento em `lang="pt-BR"`, com títulos de página por aba.
- Rótulos `aria-label` nos controles (menu, tema, voltar, copiar e-mail, links de contato) e textos alternativos nas imagens informativas; imagens decorativas com `alt=""`.
- Foco visível para navegação por teclado (`:focus-visible`).
- Respeito a `prefers-reduced-motion`: animações e transições são reduzidas para quem pede menos movimento no sistema.
- Menu fechado com `inert`, fora da ordem de tabulação, e fechamento com Esc.
- Sem rolagem horizontal em 1440, 390 e 320 px de largura, medido em Chromium headless em 26/12/2026.
- Contraste dos textos principais acima de 4,5:1 nos dois temas (escuro: 15,6:1 e 9,6:1; claro: 12,5:1 e 6,8:1, sobre a cor de fundo).

## Manutenção

- **Conteúdo e visual:** editar o `index.html` e dar push na `main`; o GitHub Pages publica sozinho, sem build.
- **Projeto novo no GitHub:** a aba Meus Projetos pega da API automaticamente. Para o projeto também aparecer na lista de reserva (quando a API falha), adicionar uma entrada no objeto `INFO` do script, com nome de exibição, tag, descrição curta e linguagem.
- **Estado dos pull requests open source:** atualizar os cartões da aba Open Source quando um PR for mesclado, fechado ou sair de draft — o site não consulta esse estado ao vivo.
- **Alinhamento:** manter nome, formação e tecnologias coerentes com o [perfil no GitHub](https://github.com/0lucasf) e o [LinkedIn](https://www.linkedin.com/in/lucas-franca-dev); tecnologia em estudo não deve ser apresentada como comprovada.
- Antes de publicar, conferir o site em tema claro e escuro e em largura de celular, e validar que nenhum dado pessoal além dos canais de contato públicos entrou no arquivo.

## Limitações conhecidas

- Arquivo único grande: simples de publicar, mas qualquer edição exige cuidado para não quebrar outra aba; não há testes automatizados do site.
- A lista de projetos depende da API pública do GitHub (limite de requisições sem autenticação); a reserva embutida cobre a falha, mas pode ficar atrás de um repositório recém-criado até ser atualizada.
- O estado dos pull requests open source é texto fixo e envelhece se não for revisado.
