# alura_pagina_web# 🌱 Terra do Amanhã | Acessibilidade & Sustentabilidade

Uma landing page premium que explora o futuro do agronegócio sustentável. O projeto une um design sofisticado (estilo editorial) com recursos robustos de inclusão digital e computação criativa.

---

## 🚀 Objetivo do Projeto

Demonstrar como a tecnologia pode ser aplicada tanto no campo (através da agricultura de precisão) quanto na interface do usuário (através de ferramentas de acessibilidade nativas), garantindo que a informação sobre sustentabilidade chegue a todos, sem barreiras digitais.

---

## 🛠️ Recursos Técnicos e Funcionalidades

### ♿ Hub de Acessibilidade (Custom JS)
O projeto conta com um painel de controle exclusivo que permite:
* **Controle de Fonte Proporcional:** Ajuste dinâmico do tamanho do texto (12px a 24px) alterando o `fontSize` do corpo da página, garantindo que todo o layout mude proporcionalmente através de unidades relativas.
* **Dark Mode Nativo (Alto Contraste):** Troca de variáveis de cores em tempo real para conforto visual e legibilidade sob qualquer condição de iluminação.
* **Text-to-Speech (Leitura de Voz Sequencial):** Integração avançada com a **Web Speech API** do navegador. O script lê as seções de forma ordenada e lógica, evitando "áudios fantasmas" ao pausar ou sair da página.

### 🎨 UI/UX & Design Editorial
* **Design Responsivo:** Totalmente adaptável para dispositivos móveis e desktop através do framework utilitário Tailwind CSS.
* **Scroll Animations:** Efeito de revelação gradual de elementos utilizando o padrão *Intersection Observer* no HTML e lógica de mapeamento de scroll no Canvas.
* **Estilo Revista/Editorial:** Uso de tipografia serifada (`Playfair Display` / `Georgia`) para títulos de impacto e sans-serif (`Inter` / `Helvetica`) para os blocos de leitura.

---

## 💻 Tecnologias Utilizadas

O ecossistema do projeto foi desenvolvido explorando duas abordagens distintas de Front-end:

* **Estrutura:** HTML5 Semântico (uso de tags como `main`, `section`, `header` e atributos ARIA).
* **Estilização:** Tailwind CSS (via CDN).
* **Interatividade & Lógica:** JavaScript Vanilla (ES6+) e integração com Web Speech API.
* **Computação Criativa:** Biblioteca **p5.js** (para a versão experimental baseada inteiramente em Canvas e manipulação de DOM lógico).
* **Mídia:** Banco de imagens do Unsplash.

---

## 📂 Estrutura de Arquivos

O projeto foi planejado para ser leve e centralizado, ideal para portfólios rápidos e revisões de código.

| Pasta/Arquivo | Descrição |
| :--- | :--- |
| `index.html` | Arquivo principal unificado (Estrutura HTML, estilos Tailwind e lógica JS). |
| `p5-version.js` | Versão alternativa desenvolvida para o ecossistema p5.js utilizando canvas dinâmico. |
| `README.md` | Documentação oficial do projeto (este arquivo). |

---

## 🚀 Como Executar o Projeto

### Versão Web Tradicional (HTML/JS)
1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).
3. Para testar o Text-to-Speech, certifique-se de que o som do seu dispositivo está ativado.

### Versão p5.js
1. Acesse o [Web Editor do p5.js](https://editor.p5js.org/).
2. Copie o código contido na versão do p5.js e cole no editor.
3. Clique em **Play** para ver e interagir com o Canvas.

---

## 🎓 Contexto do Desenvolvimento

Este projeto foi construído como parte prática dos estudos de **Lógica de Programação, Interação Web e Acessibilidade Digital**, aplicando conceitos fundamentais de manipulação do DOM (*Document Object Model*) e APIs nativas do ecossistema dos navegadores modernos.