# JogoDinossauro
# 🦖 Jogo do Dinossauro (Sem Internet)

Uma recriação minimalista e responsiva do clássico jogo do dinossauro do Google Chrome ("T-Rex Runner"), desenvolvida inteiramente em um único arquivo HTML utilizando **HTML5 Canvas**, **CSS3** e **JavaScript puro (Vanilla JS)** — sem dependências externas ou imagens.

---

## 🎮 Funcionalidades

- **Gráficos Procedurais em Pixel Art:** Todo o cenário (dinossauro, cactos, pterodáctilos, nuvens e chão) é desenhado dinamicamente via código utilizando a API `CanvasRenderingContext2D`.
- **Tema Claro e Escuro Automático:** Adapta-se automaticamente às preferências de tema do sistema operacional (`prefers-color-scheme: dark`).
- **Dificuldade Progressiva:** A velocidade do jogo aumenta gradualmente conforme a pontuação sobe, e pássaros em diferentes alturas passam a aparecer após atingir 300 pontos.
- **Sistema de Recorde (High Score):** Registra a maior pontuação atingida durante a sessão atual (`HI`).
- **Suporte Multiplataforma:** Funciona tanto no computador (teclado) quanto em dispositivos móveis (toque na tela).

---

## 🕹️ Controles

| Ação | Teclado (Desktop) | Tela (Mobile / Touch) |
| :--- | :---: | :---: |
| **Iniciar / Reiniciar** | `Espaço` ou `↑` | Toque na área do jogo |
| **Pular** | `Espaço` ou `↑` | Toque na área do jogo |
| **Abaixar / Cair rápido** | `↓` | — |

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estrutura semântica e elemento `<canvas>`.
- **CSS3:** Estilização responsiva, variáveis CSS (`:root`) e suporte nativo a Dark Mode.
- **JavaScript (ES6+):** Loop de animação com `requestAnimationFrame`, física de gravidade/pulo, detecção de colisão (AABB) e renderização 2D.

---

## 🚀 Como Executar

Como o projeto não possui dependências externas, basta abrir o arquivo diretamente no navegador:

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)
