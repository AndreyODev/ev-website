# EV-olution

Página de apresentação ("EV-olution") em React com um hero de tela cheia: o fundo e a frase de destaque alternam automaticamente e é possível trocar a imagem de fundo por um vídeo.

## Funcionalidades

- Navbar com a marca e os itens Início, Explorar, Sobre e Contato (apenas visuais, sem navegação)
- Hero com três frases em português que alternam a cada 3 segundos, cada uma com uma imagem de fundo
- Indicadores (pontos) para escolher manualmente a frase e a imagem
- Botão de play/pause que troca a imagem de fundo por um vídeo em loop (sem som)

## Tecnologias

- [React](https://react.dev/) 19
- [Vite](https://vite.dev/) 7 com `@vitejs/plugin-react-swc`
- ESLint (`eslint-plugin-react-hooks` e `eslint-plugin-react-refresh`)

## Como executar

O arquivo `.nvmrc` indica Node.js `v22.12.0`.

```bash
npm install
npm run dev
```

| Comando | Descrição |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run lint` | ESLint |
| `npm run preview` | Pré-visualização do build |

## Estrutura

```text
.
├── index.html
└── src/
    ├── App.jsx              # Estado do hero e composição
    ├── main.jsx
    ├── assets/              # Imagens, ícones e vídeo de fundo
    └── Components/
        ├── Background/      # Imagem ou vídeo de fundo
        ├── Hero/            # Texto, indicadores e botão de play
        └── Navbar/
```
