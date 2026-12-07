# 🎬 Catálogo de Filmes

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Acessibilidade](https://img.shields.io/badge/A11y-ARIA%20%26%20Sem%C3%A2ntica-005A9C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-2EA44F?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento front-end durante a minha graduação em **Desenvolvimento de Sistemas**. 

Meu objetivo principal com o **Catálogo de Filmes** foi consolidar o domínio sobre estruturação de dados complexos na web, arquitetura de estilos escalável e acessibilidade digital, entregando uma interface limpa, funcional e bem organizada para apresentação de lançamentos cinematográficos de 2026.

---

## 2. O que o Projeto Faz

A aplicação apresenta uma vitrine interativa de filmes organizados em duas seções principais (**Filmes em Destaque** e **Mega Lançamento**), utilizando tabelas estruturadas para facilitar a leitura e a comparação de informações.

Para cada obra exibida, o usuário tem acesso a:
* **Identidade Visual:** Cartaz oficial otimizado em formato `.webp` para carregamento rápido.
* **Sinopse e Ficha Técnica:** Título, resumo da trama, elenco principal, data de estreia e período previsto em cartaz.
* **Multimídia Integrada:** Player de vídeo incorporado (YouTube) para assistir ao trailer diretamente na página.
* **Recurso de Áudio:** Player nativo com a narração da sinopse de cada filme.

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (com Custom Properties / CSS Variables e metodologia BEM)

**Por que escolhi construir com base nativa?**
Optei por desenvolver este projeto utilizando exclusivamente **HTML5 e CSS3 puros**, sem frameworks ou bibliotecas externas, por uma decisão técnica intencional: **dominar os fundamentos da web antes de abstraí-los**. 

Construir sem dependências garante um código extremamente leve, com carregamento instantâneo e total controle sobre o comportamento do DOM e do layout. Além disso, estruturei o CSS de forma modular (`reset.css`, `design_systen.css` e `global.css`), aplicando variáveis nativas para centralizar tokens de cores e tipografia, e a metodologia **BEM** para manter as classes previsíveis e fáceis de manter.

---

## 4. Boas Práticas (HTML Semântico e `aria-label`)

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em motores de busca (SEO) quanto na experiência de usuários que utilizam tecnologias assistivas:

* **HTML Semântico:** Estruturei a página utilizando tags com significado claro (`<header>`, `<main>`, `<h1>` a `<h2>`) e construí as grades de filmes com tabelas semânticas completas (`<table>`, `<caption>` para descrever o propósito da tabela, `<thead>`, `<tbody>` e `<th scope="col">` para associar corretamente cada cabeçalho à sua respectiva coluna).
* **Acessibilidade com `aria-label` e Textos Alternativos:** Como a página reúne múltiplos players de vídeo (`<iframe>`) e áudio (`<audio>`), utilizei o atributo `aria-label` de forma descritiva em cada elemento multimídia (ex.: *"Trailer do filme..."* e *"Narração da sinopse de..."*). Isso permite que leitores de tela identifiquem exatamente a qual filme cada player pertence antes mesmo da reprodução, complementando o uso do atributo `alt` nos cartazes.

---

## 5. Como Executar Localmente

Para visualizar e testar o projeto na sua máquina, siga os passos abaixo:

### Pré-requisitos
* Ter o [Git](https://git-scm.com/) instalado.
* Ter o [Visual Studio Code (VS Code)](https://code.visualstudio.com/) instalado.

### Passo a passo

1. **Clone o repositório:**
   Abra o terminal e execute o comando:
   ```bash
   git clone (https://github.com/rafaela-camara/Catalogo_filmes.git)