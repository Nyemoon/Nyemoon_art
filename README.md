# Nyemoon — Portfólio Spatial UI

Portfólio pessoal de **Nyemoon** (Ketlyn Barbosa Lima), desenvolvido com HTML5, CSS3 avançado e JavaScript puro, explorando uma estética **Spatial UI** com *glassmorphism*, efeitos 3D interativos e animações fluidas.

---

## ✨ Funcionalidades e Seções

1. **Hero Espacial (`#topo`)**
   - Navegação superior no estilo *Dynamic Island* com menu responsivo para mobile.
   - Letras 3D interativas (`NYEMOON`) com comportamento autônomo e reativo ao ponteiro.
   - Canvas atmosférico com orbes de luz difusa e suporte a `prefers-reduced-motion`.

2. **Sobre (`#sobre`)**
   - Apresentação de perfil: Técnica em Desenvolvimento de Sistemas pelo IFAL, com foco em Engenharia de Software, IA aplicada (engenharia de prompt, *fine-tuning* e deploy de LLMs) e deploy em Oracle Cloud.

3. **Especialidades — Órbita Circular 3D (`#especialidades`)**
   - Carrossel orbital 3D interativo com 6 cubos temáticos sincronizados com um painel de detalhes:
     - **Python & Automação**
     - **IA & LLMs**
     - **Web & UI**
     - **Dados & ML**
     - **Cloud** (Oracle Cloud)
     - **Dev & Ops**

4. **Projetos (`#projetos`)**
   - Carrossel 3D com navegação por botões, indicadores e teclado para 6 projetos:
     - **Validador e Padronizador de Planilhas para Power BI** (`Data_Pipeline_Validator`)
     - **May – Agente de IA para Análise de Dados** (`May`)
     - **Kanay Oware — Jogo Interativo de Mancala** (`Kanay_Oware`)
     - **Shinigami de Memória**
     - **masterpiece — Telemetria Musical** (`music`)
     - **vm-lab — Laboratório KVM & Ansible**

5. **Além da Programação (`#alem-do-codigo`)**
   - **Nyemoon Artbook**: livro *pop-up* 3D interativo (abertura por clique e navegação entre páginas por clique ou arraste) exibindo ilustrações autorais (`art1.jpeg`, `art2.jpeg`, `art3.jpeg`) com *lightbox* para visualização ampliada.

6. **Contatos (`#contatos`)**
   - *Dock* flutuante com links para Instagram, GitHub, LinkedIn e E-mail.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** semântico e acessível (`aria-*`, `inert`, `role`)
- **CSS3** (`perspective`, `transform-style: preserve-3d`, variáveis CSS, *glassmorphism*, animações e layout responsivo)
- **JavaScript (Vanilla)** para física/reatividade dos blocos 3D, órbita de especialidades, livro *pop-up*, carrossel 3D e *lightbox*
- **Fontes e Ícones**: [Google Fonts](https://fonts.google.com/) (`Cormorant Garamond`, `Manrope`, `JetBrains Mono`) e [Font Awesome 6](https://fontawesome.com/)

---

## 📁 Estrutura do Projeto

```text
Nyemoon_art/
├── app/
│   └── first.html          # Página principal (HTML + scripts de interação)
├── style/
│   └── style.css           # Estilos globais, temas duotone, 3D e responsividade
├── images/
│   ├── foto.jpeg           # Foto de perfil
│   ├── fundo_nye.jpeg      # Imagem de apoio/capa
│   ├── jpg.png             # Textura/fundo da página
│   └── arts/               # Ilustrações exibidas no Nyemoon Artbook
│       ├── art1.jpeg
│       ├── art2.jpeg
│       └── art3.jpeg
└── README.md
```

---

## 🚀 Como Executar Localmente

Como `app/first.html` e `style/style.css` referenciam os arquivos estáticos a partir da raiz (`/style/style.css` e `/images/...`), sirva o projeto a partir da pasta raiz usando um servidor HTTP local (em vez de abrir o HTML diretamente via `file://`):

```bash
# A partir da raiz do repositório (Nyemoon_art/)
python3 -m http.server 8000
```

Depois, acesse no navegador:

```text
http://localhost:8000/app/first.html
```

---

## 📬 Contato

- **GitHub**: [@Nyemoon](https://github.com/Nyemoon)
- **LinkedIn**: [Ketlyn Barbosa Lima](https://www.linkedin.com/in/ketlynbarbosalima/)
- **Instagram**: [@_ketlyn17_lyn](https://www.instagram.com/_ketlyn17_lyn?knvt=bjR3eWUzenM4NGJi)
