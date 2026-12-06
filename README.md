<div align="center">

# Nyemoon — Portfólio Spatial UI

**Portfólio pessoal de Ketlyn Barbosa Lima (`Nyemoon`)** — Engenharia de Software, IA Aplicada e Arte Digital em uma experiência web interativa com estética *Spatial UI*, *glassmorphism* e elementos 3D em CSS e JavaScript puros.

[![License: MIT](https://img.shields.io/badge/License-MIT-f472b6.svg?style=for-the-badge)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](app/first.html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](style/style.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](app/first.html)

</div>

---

## Prévia Visual

<div align="center">
  <img src="images/previews/hero.jpg" alt="Hero Spatial UI — Nyemoon" width="100%" />
  <br /><br />
  <img src="images/previews/especialidades.jpg" alt="Órbita Circular 3D de Especialidades" width="49%" />
  <img src="images/previews/artbook.jpg" alt="Nyemoon Artbook — Livro Interativo" width="49%" />
</div>

---

## Destaques & Seções

| Seção | Experiência & Recursos |
| :--- | :--- |
| **Hero Espacial (`#topo`)** | Navbar estilo *Dynamic Island* com menu responsivo, blocos 3D `NYEMOON` com física autônoma e reativa ao ponteiro, fundo em vitral mosaico e suporte a `prefers-reduced-motion`. |
| **Sobre (`#sobre`)** | Perfil técnico: Técnica em Desenvolvimento de Sistemas pelo IFAL, com atuação em Engenharia de Software, IA aplicada (engenharia de prompt, *fine-tuning* e deploy de LLMs) e Oracle Cloud. |
| **Especialidades (`#especialidades`)** | Órbita circular 3D com 6 cubos interativos (**Python & Automação**, **IA & LLMs**, **Web & UI**, **Dados & ML**, **Cloud**, **Dev & Ops**) sincronizados com o painel de detalhes. |
| **Projetos (`#projetos`)** | Carrossel 3D com navegação por botões, indicadores, arraste e teclado, com paleta inspirada no vitral de fundo (`images/jpg.png`). |
| **Além da Programação (`#alem-do-codigo`)** | **Nyemoon Artbook**: livro 3D interativo (abertura por clique, folheamento por clique ou arraste, áudio opcional) com ilustrações autorais e *lightbox* para ampliação. |
| **Contatos (`#contatos`)** | *Dock* flutuante com acesso rápido para Instagram, GitHub, LinkedIn e E-mail. |

---

## Projetos em Destaque

1. **[Validador e Padronizador de Planilhas para Power BI](https://github.com/Nyemoon/Data_Pipeline_Validator)** — Ferramenta CLI/web em Python, Pandas e Streamlit com CI/CD e 66 testes (`pytest`).
2. **[May – Agente de IA para Análise de Dados](https://github.com/Nyemoon/May)** — Agente com *function calling* (Gemini API), cálculos via código, relatórios HTML/PDF e 124 testes.
3. **[Kanay Oware — Jogo Interativo de Mancala](https://github.com/Nyemoon/Kanay_Oware)** — Aplicação web em React 18, Vite e CSS3 com as variantes Kalah e Oware.
4. **Shinigami de Memória** — Monitor passivo de RAM e swap para Arch Linux (`psutil`, `matplotlib`, `systemd`) com alertas e gráficos via Discord Webhook.
5. **[masterpiece — Telemetria Musical](https://github.com/Nyemoon/music)** — Pipeline multiusuário com Django, PostgreSQL, Grafana, Caddy (SSO) e Docker integrando ListenBrainz/Last.fm e Deezer API.
6. **vm-lab — Laboratório KVM & Ansible** — Infraestrutura local reproduzível no Arch Linux com KVM/QEMU, `libvirt`, `cloud-init`, Ansible e Bash.

---

## Stack & Recursos

- **Core**: HTML5 semântico (`aria-*`, `inert`, `role`), CSS3 (`perspective`, `preserve-3d`, variáveis CSS, *glassmorphism*) e JavaScript Vanilla (60fps para física dos blocos, órbita 3D, carrossel, livro e *lightbox*).
- **Tipografia & Ícones**: [Google Fonts](https://fonts.google.com/) (`Cormorant Garamond`, `Manrope`, `JetBrains Mono`) e [Font Awesome 6](https://fontawesome.com/).

---

## Estrutura do Projeto

```text
Nyemoon_art/
├── app/
│   └── first.html              # Estrutura HTML e lógica interativa em JS
├── style/
│   └── style.css               # Design system Spatial UI, temas 3D e responsividade
├── images/
│   ├── foto.jpeg               # Foto de perfil
│   ├── fundo_nye.jpeg          # Imagem de apoio
│   ├── jpg.png                 # Textura vitral de fundo
│   ├── arts/                   # Ilustrações do Nyemoon Artbook (art1–art3)
│   └── previews/               # Capturas de tela exibidas neste README
│       ├── hero.jpg
│       ├── especialidades.jpg
│       └── artbook.jpg
├── LICENSE                     # Licença MIT
└── README.md
```

---

## Como Executar Localmente

Como `app/first.html` e `style/style.css` referenciam os recursos estáticos a partir da raiz (`/style/style.css` e `/images/...`), sirva o projeto a partir da pasta raiz usando um servidor HTTP local (evitando abrir diretamente via `file://`):

```bash
# Na raiz do repositório (Nyemoon_art/)
python3 -m http.server 8000
```

Acesse no navegador:

```text
http://localhost:8000/app/first.html
```

---

## Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## Contato

- **GitHub**: [@Nyemoon](https://github.com/Nyemoon)
- **LinkedIn**: [Ketlyn Barbosa Lima](https://www.linkedin.com/in/ketlynbarbosalima/)
- **Instagram**: [@_ketlyn17_lyn](https://www.instagram.com/_ketlyn17_lyn?knvt=bjR3eWUzenM4NGJi)
