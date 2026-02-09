# Zingen - Landing Page

Uma landing page moderna e responsiva para o aplicativo de karaokê **Zingen**, desenvolvida com HTML puro e CSS.

![Esboço do Site](./assets/readme.svg)

## 📚 Sobre o Projeto

Este projeto foi desenvolvido como forma de aprofundar conhecimentos em:

- **Responsividade**: Implementação completa de design mobile-first com media queries para telas maiores (80em+)
- **CSS Puro**: Uso extensivo de:
  - CSS Grid e Flexbox para layouts complexos
  - Variáveis CSS (Custom Properties) para consistência visual
  - Nested selectors para uma melhor organização do código
  - Gradientes lineares e efeitos visuais
  - Pseudo-elementos (::before, ::after) para criatividade

- **HTML Semântico**: Estrutura bem organizada com tags semânticas apropriadas

## ✨ Boas Práticas Utilizadas

### Organização de Arquivos

- Separação de estilos em múltiplos arquivos CSS por componente
- Arquivo `index.css` como ponto de entrada centralizando todos os imports

### Design System

- **Variáveis CSS** centralizadas em `global.css`:
  - Cores (brand, texto, fundo, superfície)
  - Tipografia (famílias, pesos, tamanhos)
  - Espaçamentos (padding, gaps)

### Componentes Reutilizáveis

- Classes utilitárias (`.flex`, `.grid`, `.gap-*`, `.py-*`, `.px-*`)
- Sistema de botões com variações (`.btn-sm`, `.btn-md`, `.btn-lg`)
- Cards padronizados com `.card`

### Responsividade

- Mobile-first approach
- Breakpoint único em 80em para desktop
- Ajuste dinâmico de variáveis CSS por breakpoint
- Classe `.desktop-only` para conteúdo exclusivo de desktop

### Acessibilidade

- Uso de `aria-label` em elementos interativos
- Atributo `role="list"` para listas semânticas
- Hierarquia adequada de headings

## 🛠 Estrutura do Projeto

```
LP-de-produtos/
├── index.html
├── README.md
├── assets/
│   ├── icons/
│   └── images/
└── styles/
    ├── index.css (importador principal)
    ├── global.css (variáveis e reset)
    ├── utility.css (classes utilitárias)
    ├── header.css
    ├── hero.css
    ├── about.css
    ├── features.css
    ├── pricing.css
    ├── download.css
    ├── cards.css
    ├── buttons.css
    ├── footer.css
    └── social.css
```

## 🎯 Seções da Página

- **Header**: Navegação responsiva com logo e links
- **Hero**: Seção de apresentação principal
- **About**: Informações sobre o aplicativo
- **Features**: 5 cards destacando funcionalidades principais
- **Pricing**: Planos com design diferenciado para plano premium
- **Download**: Call-to-action para baixar o app
- **Footer**: Links, redes sociais e informações legais

## 📱 Responsividade

- **Mobile**: Layout de coluna única, espaçamentos menores
- **Desktop (80em+)**:
  - Layouts multi-coluna com CSS Grid
  - Navegação expandida
  - Imagens adicionais e efeitos visuais
  - Tipografia aumentada

## 🎨 Paleta de Cores

- **Primária**: #f7b733 (Amarelo vibrante)
- **Secundária**: #fc4a1a (Laranja)
- **Fundo**: #09090b (Cinza escuro)
- **Texto**: #f4f4f5 (Branco)

---

Desenvolvido com dedicação ao aprendizado de tecnologias web modernas! 🚀
