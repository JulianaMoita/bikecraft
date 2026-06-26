# Diário de Modificações: O que foi alterado e por quê

Este documento detalha exatamente quais alterações foram feitas na estrutura do seu projeto Bikcraft e a justificativa técnica para cada uma delas.

---

## 1. Alterações na Estrutura de Arquivos e Organização

### 📂 Renomeação de Arquivos
* **`home.html` ➡️ `index.html`**
  * **O que mudou:** O arquivo principal foi renomeado para seguir o padrão internacional de servidores web.
* **`bibicletas.html` ➡️ `bicicletas.html`**
  * **O que mudou:** Correção do erro ortográfico ("bibicletas" para "bicicletas"). O link correspondente no cabeçalho também foi corrigido.

---

## 2. Alterações Estruturais no HTML (`index.html`)

### 🛠️ Correção de Tags Não Fechadas (Bugs Críticos)
* **O que mudou:** Fechamos as tags `div` principais que estavam abertas nas seções **Banner**, **Slide** e **Tecnologia**. 
* **Por que:** Evita comportamento imprevisível do navegador e quebras de layout repentinas quando a tela muda de tamanho.

### 🧹 Simplificação de Elementos Redundantes e Uso de `.container`
* **Antes:**
  ```html
  <section>
    <div class="banner">
      <div class="banner-conteudo">...</div>
    </div>
  </section>
  ```
* **Depois:**
  ```html
  <section class="banner">
    <div class="banner-conteudo container">
      <!-- O container centraliza o conteúdo de forma responsiva -->
    </div>
  </section>
  ```
* **Por que:** Removemos uma camada desnecessária de `div` (reduzindo a complexidade do HTML) e aplicamos a classe `.container` para que todo o conteúdo fique perfeitamente centralizado com espaçamentos fluidos em qualquer dispositivo.

### 🏷️ Nomenclatura BEM Simplificada nas Classes (com Hífen)
* Renomeamos as classes antigas para a convenção BEM simplificada, trocando o duplo underline (`__`) por um hífen simples (`-`) para melhor ergonomia de digitação:
  * `.banner-conteudo` (mantido para melhor legibilidade)
  * `.banner-img` ➡️ `.banner-imagem`
  * `.slide-conteudo` (mantido)
  * `.slide-item` (mantido)
  * `.tecnologia-conteudo` (mantido)
  * `.tecnologia-img` ➡️ `.tecnologia-imagem`
  * `.prata` / `.ouro` ➡️ `.seguro-card` com modificadores `.seguro-card--prata` e `.seguro-card--ouro`

---

## 3. Alterações nas Folhas de Estilo (CSS)

### 🎨 `global.css` (O Coração da Nova Arquitetura)
* **O que mudou:** 
  1. Adicionamos a declaração das **CSS Variables** (`:root`) com a paleta de cores (preto, cinza, amarelo Bikcraft) e fontes.
  2. Implementamos um Reset CSS simplificado e moderno para garantir que todos os navegadores exibam o site de forma consistente.
  3. Criamos a classe utilitária `.container` para centralização flexível.
  4. Implementamos tipografia fluida usando `clamp()` para o título principal (`h1`).

### 🐛 Correção dos Vazamentos de Especificidade (Bugs de Estilo Global)
Removemos as vírgulas incorretas que faziam as propriedades de estilo vazarem para elementos globais.
* **Exemplo de correção no `banner.css` e `tecnologia.css`:**
  * **Antes:** `.banner-conteudo h1, p { ... }` (afetava todos os parágrafos do site).
  * **Depois:** `.banner-conteudo h1, .banner-conteudo p { ... }` (afeta apenas os elementos dentro do banner).
* **Exemplo de correção no `slide.css`:**
  * **Antes:** `.slide-titulo, h2 { ... }` (afetava todos os `h2` do site).
  * **Depois:** `.slide-titulo, .slide-item h2 { ... }` (estilo restrito e seguro).

### 📱 Responsividade Moderna nas Seções

* **`seguros.css` (Otimização Completa):**
  * **Antes:** Não possuía nenhuma regra de responsividade, o que esmagava os planos em telas menores.
  * **Depois:** Implementamos CSS Grid responsivo usando `repeat(auto-fit, minmax(280px, 1fr))`. Os planos agora quebram de linha automaticamente em celulares de forma elegante.
  * **Unificação de Código:** Unificamos as classes repetidas dos planos `.prata` e `.ouro` sob a classe comum `.seguro-card`, aplicando modificadores apenas para a cor do preço e o estilo do botão.

* **`tecnologia.css`:**
  * Substituímos as dimensões fixas de pixel na imagem (`width: 600px; height: 1120px;`) por propriedades fluidas: `max-width: 100%`, `height: auto`, combinando com `aspect-ratio` e `object-fit: cover`. A imagem agora se adapta perfeitamente a qualquer tela sem estourar as laterais.

* **`slide.css` e `logos.css`:**
  * Ajustamos para usar a largura do `.container`, permitindo que os grids de imagens das bicicletas e dos parceiros fiquem perfeitamente alinhados e responsivos com o restante do site.
