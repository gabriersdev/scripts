# Scripts

Coleção de páginas e protótipos web front-end independentes, desenvolvidos em HTML5, CSS e JavaScript puro (Vanilla), voltados a formulários e fluxos operacionais de turismo.

## Projetos Incluídos

| Diretório | Descrição | Documentação |
| :--- | :--- | :--- |
| [`check-in/`](./check-in/) | Formulário de **Check-in Turístico (Visite Sabará)** com validação em tempo real, máscara de WhatsApp `(DD) XXXXX-XXXX` com teclado numérico (`inputmode="numeric"`), sugestão de cidades via `<datalist>`, persistência automática em `localStorage` com aviso de recuperação dos dados e redirecionamento pós-envio. | [`check-in/README.md`](./check-in/README.md) |
| [`registro-de-carimbo/`](./registro-de-carimbo/) | Formulário de **Registro de Carimbo (Passaporte Estrada Real)** com máscara de separador de milhares para o número do carimbo, data inicializada no dia atual em Brasília (GMT-3), máscara `DD/MM/AAAA`, datepicker nativo integrado, bloqueio de datas futuras ou anteriores a 30 dias e validação em tempo real. | [`registro-de-carimbo/README.md`](./registro-de-carimbo/README.md) |

## Tecnologias

- **HTML5**
- **Bootstrap (tema Cerulean)** — estilização local em `assets/bootstrap-cerulean.min.css`
- **JavaScript (Vanilla)** — máscaras, validações inline e persistência local
- **SweetAlert** — alertas e toasts de confirmação em `assets/sweet-alert.min.js`

## Estrutura do Repositório

```text
.
├── check-in/
│   ├── assets/
│   │   ├── bootstrap-cerulean.css
│   │   ├── bootstrap-cerulean.min.css
│   │   └── sweet-alert.min.js
│   ├── index.html
│   └── README.md
└── registro-de-carimbo/
    ├── assets/
    │   ├── bootstrap-cerulean.css
    │   ├── bootstrap-cerulean.min.css
    │   └── sweet-alert.min.js
    ├── index.html
    └── README.md
```

## Como Executar

Cada subdiretório é autocontido e não requer instalação de dependências ou etapa de build:

1. Clone o repositório.
2. Abra `check-in/index.html` ou `registro-de-carimbo/index.html` diretamente no navegador, ou utilize um servidor HTTP local (como Live Server ou `python -m http.server`).
