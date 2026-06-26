## 🔍 Sobre o Projeto

O **Bikcraft** é um site institucional moderno e totalmente responsivo para uma marca fictícia de bicicletas elétricas personalizadas sob medida. O projeto foi desenvolvido com foco em consolidar fundamentos de estruturação semântica em **HTML5** e estilização avançada com **CSS3**.

Este é o **marco inicial do meu portfólio profissional**, representando minha transição de conceitos teóricos para a prática de desenvolvimento web real.

---

## 🎓 Minha Jornada de Aprendizado & Evolução (Estudante 🤝 Antigravity)

O desenvolvimento deste projeto foi dividido em duas grandes etapas que demonstram minha capacidade de construir soluções reais e minha maturidade para otimizar código utilizando ferramentas de inteligência artificial de ponta.

### Etapa 1: A Fundamentação (Desenvolvimento Autônomo)
No início, projetei e codifiquei toda a estrutura do site do zero. Nesta fase, apliquei meus conhecimentos em:
* **HTML5 Semântico:** Criação de seções bem definidas (`<header>`, `<main>`, `<section>`, `<nav>`) para melhor acessibilidade e SEO.
* **Layouts Modernos:** Utilização de Flexbox para alinhamento de itens, menus e grids de imagens.
* **Organização de Estilos:** Divisão das folhas de estilo em arquivos separados por seções (como `banner.css`, `tecnologia.css`, `seguros.css`) integradas através de um arquivo de importação central.

### Etapa 2: A Refatoração Arquitetural (Pair Programming com Antigravity)
Para elevar o nível do projeto ao padrão profissional exigido pelo mercado, trabalhei em conjunto com o **Antigravity** (assistente de inteligência artificial de codificação avançada da Google DeepMind). Juntos, analisamos o código e realizamos uma refatoração arquitetural profunda para resolver gargalos de código e implementar conceitos avançados:

* **Arquitetura de CSS Variables (`:root`):** Centralizamos o guia de estilos (paleta de cores corporativa, tipografia e espaçamentos) em variáveis CSS no [global.css](css/global.css). Isso tornou o projeto facilmente customizável e seu design system reutilizável em projetos futuros.
* **Metodologia BEM (Block, Element, Modifier):** Refatoramos todas as classes do HTML e CSS para o padrão BEM (ex: `.seguro-card`, `.seguro-card--ouro`), garantindo um código altamente legível, livre de conflitos de escopo e fácil de manter.
* **Correção de Vazamento de Especificidade:** Identificamos e corrigimos bugs em seletores combinados que aplicavam propriedades a elementos globais de forma indesejada.
* **O Padrão Container:** Substituímos paddings laterais rígidos pela classe utilitária `.container`, garantindo que o conteúdo fique perfeitamente centralizado e seguro em telas ultra-wide até smartphones pequenos.
* **Responsividade Fluida de Alto Nível:**
  * **Tipografia Fluida:** Substituição de fontes rígidas pela função CSS `clamp()`, fazendo o título principal (`h1`) encolher e crescer proporcionalmente ao tamanho da tela.
  * **Auto-fit Grid:** Implementamos CSS Grid flexível nas seções de produtos e seguros. O layout se reorganiza em colunas de forma 100% automática dependendo da tela, eliminando a necessidade de dezenas de `@media queries` repetitivas.
  * **Imagens Flexíveis:** Ajustamos as imagens do banner e diferenciais para se adaptarem ao container de forma proporcional com `max-width: 100%`, `height: auto` e `object-fit: cover`.

---

## 📁 Estrutura do Projeto

Para fins de estudo e transparência do meu aprendizado, o repositório mantém a versão original e a versão refatorada:

```bash
├── index.html            # Página principal refatorada (anteriormente home.html)
├── bicicletas.html       # Página de bicicletas (pronta para expansão)
├── seguros.html          # Página de seguros (pronta para expansão)
├── contato.html          # Página de contato (pronta para expansão)
├── CONCEITOS.md          # Guia didático sobre os padrões de mercado aprendidos
├── MODIFICACOES.md       # Histórico detalhado de tudo o que foi alterado
├── css/
│   ├── import.css        # Centralizador de imports (caminhos relativos e robustos)
│   ├── global.css        # Reset, variáveis CSS, classes utilitárias (.container)
│   ├── menu.css          # Estilos do cabeçalho e menu responsivo
│   └── home-css/         # Estilos específicos de cada seção refatorados em BEM
│       ├── banner.css
│       ├── slide.css
│       ├── tecnologia.css
│       ├── logos.css
│       └── seguros.css
├── imgs/                 # Todos os assets visuais e ícones do projeto
└── versao-original/      # 📂 BACKUP INTEGRAL DO MEU CÓDIGO ANTES DA REFATORAÇÃO
```

## 🔗 Acesse o Projeto Online - PROJETO NÃO PUBLICADO

O projeto será publicado em breve no link do GitHub Pages:
👉 [Visualizar Bikcraft Online](https://JulianaMoita.github.io/bikcraft/)

