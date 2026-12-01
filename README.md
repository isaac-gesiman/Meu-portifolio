# Portfólio — Isaac Rodrigues de Medeiros

Portfólio profissional de **Isaac Rodrigues de Medeiros**, desenvolvedor web em Mossoró, RN. O site apresenta serviços, projetos, habilidades e formas de contato, com animações feitas com **GSAP** e estilos compartilhados em `style.css`.

> O nome público em todo o site é **Isaac Rodrigues de Medeiros**. "Isaac Gesiman" aparece apenas como identidade do perfil do GitHub (`github.com/isaac-gesiman`).

## Sobre o site

O portfólio é um site estático, sem backend e sem etapa de build. Ele é dividido nestas seções:

- **Início:** nome, foto e frase de posicionamento — "Crio sites e automações para pequenos negócios em Mossoró, com entrega rápida e comunicação clara." — com botões para projetos e WhatsApp.
- **Sobre:** perfil voltado a cliente, tecnologias, formação e experiência em atendimento.
- **Serviços:** sites e landing pages, automações/integrações, manutenção e suporte local, com o passo a passo da entrega.
- **Projetos:** cartões clicáveis que abrem uma página de detalhes com problema resolvido, atuação, prazo, prints e (quando existe) demo ao vivo.
- **Habilidades:** serviços técnicos, IA aplicada a um projeto real e cursos.
- **Contato:** WhatsApp em destaque, e-mail, GitHub, telefone e botão para copiar os dados.

O menu superior rola até cada seção de forma suave com `ScrollToPlugin`, e os elementos surgem conforme a página é rolada com `ScrollTrigger`.

`portfolio.html` é apenas um redirecionamento para `index.html` (era uma cópia antiga e desatualizada).

## Projetos

Ordem pensada para cliente: primeiro os projetos comerciais, depois os estudos.

| # | Projeto | Página | Principais tecnologias |
| --- | --- | --- | --- |
| 1 | Site da Igreja Batista Getsêmani | [site-da-igreja.html](projetos/site-da-igreja.html) | HTML, CSS, SEO, Firebase Hosting |
| 2 | Lista Compartilhada | [lista-compartilhada.html](projetos/lista-compartilhada.html) | JavaScript, Firebase Authentication, Cloud Firestore |
| 3 | Biblioteca Municipal | [biblioteca-municipal.html](projetos/biblioteca-municipal.html) | Ruby on Rails, PostgreSQL, Railway, GitHub Actions |
| 4 | Reconhecimento de Movimentos Faciais | [reconhecimento-facial.html](projetos/reconhecimento-facial.html) | Python, OpenCV, MediaPipe, NumPy |
| 5 | Abrir 100 Abas com 1 Link | [abrir-100-abas.html](projetos/abrir-100-abas.html) | HTML, CSS, JavaScript puro |

O único link de demo ao vivo confirmado é o do site da igreja: <https://igreja-batista-getsemani-mossoro-rn.web.app/>. Para os demais, a página mostra o print e o link do GitHub. Os prazos reais de entrega ainda precisam ser preenchidos (marcados como `TODO` nas páginas).

## Prints

Os screenshots ficam em `projetos/assets/` em WebP otimizado (todos abaixo de 150 KB), com `loading="lazy"`. As páginas de projeto usam `assets/...` e a home usa `projetos/assets/...`.

## Animações com GSAP

- **Título:** as letras aparecem com embaralhado antes de assumir o nome completo.
- **Subtitle:** as palavras clareiam progressivamente com leve glow; os delays foram ajustados para a frase ficar legível em até ~2,5 s.
- **Blocos e cards:** surgem com fade e leve deslocamento vertical de forma gradual.
- **Parágrafos:** as palavras clareiam progressivamente de `opacity: 0.08` até `1`, com `stagger` e `scrub: 1`, acompanhando a rolagem.
- **Itens de lista:** aparecem um por um com `stagger`.
- **Rolagem suave:** `ScrollToPlugin` usado nos links de navegação e âncoras internas.
- **Acessibilidade:** o conteúdo continua legível sem JavaScript (texto padrão no HTML e `<noscript>` nas páginas de projeto). Com `prefers-reduced-motion`, o embaralhado, o deslocamento e a flutuação são desligados.

As bibliotecas `gsap.min.js`, `ScrollTrigger.min.js`, `ScrollToPlugin.min.js` e `TextPlugin.min.js` ficam em `vendor/` e funcionam **sem internet**. Cada página carrega primeiro o arquivo local e, se ele faltar, usa o CDN como fallback.

## Tecnologias utilizadas

- **HTML5:** estrutura semântica do site e das páginas de projeto.
- **CSS3:** layout responsivo, variáveis (design tokens), cards, grid e modo escuro/claro — arquivo `style.css`.
- **JavaScript:** navegação, interações, cópia de contato e animações.
- **GSAP:** animações de entrada, texto, rolagem e revelação progressiva.
- **Google Fonts:** Space Grotesk, Inter e JetBrains Mono.

## Estrutura de arquivos

```text
meu-portifolio/
├── index.html               # Página inicial
├── portfolio.html           # Redirect para index.html
├── style.css                # Folha de estilo compartilhada
├── script.js                # Animações e interações da página inicial
├── projeto.js               # Animações das páginas de projeto
├── README.md
├── vendor/                  # GSAP local (funciona sem internet)
│   ├── gsap.min.js
│   ├── ScrollTrigger.min.js
│   ├── ScrollToPlugin.min.js
│   └── TextPlugin.min.js
└── projetos/
    ├── assets/              # Prints em WebP
    ├── site-da-igreja.html
    ├── lista-compartilhada.html
    ├── biblioteca-municipal.html
    ├── reconhecimento-facial.html
    └── abrir-100-abas.html
```

> A pasta `vendor/` e o arquivo `projeto.js` precisam ficar no mesmo nível da pasta `projetos/`. Os caminhos relativos (`../vendor/...`, `../projeto.js`, `../style.css`) dependem dessa estrutura. Os prints ficam dentro de `projetos/assets/`.

## Como executar

O projeto é estático. Extraia o ZIP completo e abra `index.html` no navegador.

Se preferir servir os arquivos localmente, execute um dos comandos abaixo na pasta `meu-portifolio/`:

```bash
python -m http.server 8000
```

Ou:

```bash
npx serve .
```

Depois acesse `http://localhost:8000` (ou o endereço mostrado no terminal).

## Solução de problemas

Se o texto aparecer pronto, sem animação:

1. Confirme que a pasta `vendor/` foi extraída junto com os HTMLs.
2. Dê **Ctrl+F5** para ignorar o cache do navegador.
3. Abra o console (F12) e verifique se aparece `[projeto.js] animações ativas`. Se não aparecer, o `projeto.js` não foi carregado — confira os caminhos relativos.

## Responsividade

O layout se adapta a computadores, tablets e celulares. No celular, o menu superior continua acessível como uma faixa rolável horizontalmente. Os textos das páginas de projeto usam limites de largura, tipografia fluida com `clamp()` e animações que funcionam tanto com mouse quanto com toque.

## Autor

**Isaac Rodrigues de Medeiros** — Mossoró, RN.

- WhatsApp: (84) 99708-4078 → <https://wa.me/5584997084078>
- E-mail: [isaac.rodmed@gmail.com](mailto:isaac.rodmed@gmail.com)
- GitHub: [isaac-gesiman](https://github.com/isaac-gesiman)

© 2026 Isaac Rodrigues de Medeiros. Todos os direitos reservados.
