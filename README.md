# SIMELYA.DEV — Portfólio Full Stack & Web Design

Portfólio profissional desenvolvido em arquitetura estática (One-page) com identidade visual em **vinho profundo e preto** (`#1b0303`, `#2d0505`, `#dc2626`) e detalhes técnicos em overlay SVG (`</>`). O projeto foi pensado para apresentar cases reais, competências de desenvolvimento web/back-end e infraestrutura em nuvem tanto para recrutadores de TI quanto para clientes finais.

---

## Tecnologias Utilizadas

- **Marcação & Estrutura:** HTML5 semântico com metadados completos de SEO, Open Graph, Twitter Cards e dados estruturados (`JSON-LD`)
- **Estilização:** Tailwind CSS v4 (via CDN) + CSS customizado (`style.css`) com variáveis de tema, scrollbar personalizada e overlay tech
- **Interatividade:** JavaScript Vanilla (`projects-data.js` e `core.js`)
- **Tipografia:** Inter, JetBrains Mono e Pixelify Sans (Google Fonts)
- **Favicon:** SVG embutido (`data:image/svg+xml`) com símbolo `</>`

---

## Funcionalidades

- **Smart Navbar responsiva:** Barra fixa no topo com aceleração via GPU (`transform-gpu` + `requestAnimationFrame`), deslize suave conforme a rolagem e modo transparente no mobile (exibindo apenas a logo e o botão de download do currículo).
- **Rolagem suave com URL limpa:** Navegação entre seções via `scrollIntoView` sem poluir a barra de endereços com âncoras (`#`).
- **Painel de Projetos em Destaque:** Exibição dinâmica com suporte a imagens/GIFs demonstrativos preenchendo toda a altura do card (`object-cover`) e fallback visual automático caso a mídia não carregue.
- **Swiper horizontal com Drag-to-Scroll:** Trilha lateral interativa para explorar os 5 cases, com suporte a setas de navegação, toque no celular e arraste com o mouse no desktop (sem disparar cliques acidentais).
- **Conversão & Contato:** Botão direto para WhatsApp com mensagem pré-configurada, cópia rápida de e-mail para a área de transferência, links para LinkedIn e GitHub e download direto do currículo em PDF.
- **Página 404 personalizada:** Rota de erro responsiva alinhada à identidade visual do site.

---

## Cases em Destaque

| Case | Projeto | Foco | Principais Tecnologias |
| :--- | :--- | :--- | :--- |
| **01** | **Review Cards** | Full Stack • EdTech | React, Vite, Supabase, Vercel |
| **02** | **Portal ASA Minas** | Front-end / Web | HTML5, Tailwind CSS, Django, JavaScript |
| **03** | **Study Assistant** | Desktop / Python | Python, Tkinter, JSON |
| **04** | **Automação n8n** | Infraestrutura & IA | n8n, APIs, Automação de Fluxos |
| **05** | **WhatsApp Web Prefixer** | Extensão / Bugfix | JavaScript, DOM, Chrome Extension |

*(Os dados de cada projeto ficam centralizados em `static/js/projects-data.js` para facilitar novas adições ou reordenação).*

---

## Estrutura de Pastas

```text
├── index.html                  # Página principal (One-page)
├── 404.html                    # Página de erro personalizada
└── static/
    ├── css/
    │   └── style.css           # Paleta vinho/preto, overlay </> e scrollbars
    ├── js/
    │   ├── projects-data.js    # Lista e metadados dos projetos (CASE 01–05)
    │   └── core.js             # Navbar, renderização dinâmica, swiper e drag-to-scroll
    ├── img/
    │   ├── profile/            # Foto de perfil
    │   └── projects/           # Capturas e GIFs demonstrativos dos cases
    └── docs/
        └── Currículo_Simelya.pdf
