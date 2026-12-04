# 🦖 Jogo do Dinossauro (Sem Internet)

Uma recriação minimalista e responsiva do clássico jogo do dinossauro do Google Chrome ("T-Rex Runner"), desenvolvida com **TypeScript**, **HTML5 Canvas** e **CSS3** — sem dependências externas, frameworks ou arquivos de imagem.

---

## 🎮 Funcionalidades

- **Gráficos Procedurais em Pixel Art:** Todo o cenário (dinossauro, cactos, pterodáctilos, nuvens e chão) é desenhado dinamicamente via código utilizando a API `CanvasRenderingContext2D`.
- **Tipagem Estática com TypeScript:** Lógica do jogo, estados, entidades (`dino`, `obstaculos`, `nuvens`) e detecção de colisão escritos com segurança de tipos.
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

- **TypeScript:** Lógica principal, física de gravidade/pulo, loop de animação (`requestAnimationFrame`) e detecção de colisão (AABB).
- **HTML5:** Estrutura semântica e elemento `<canvas>`.
- **CSS3:** Estilização responsiva, variáveis CSS (`:root`) e suporte nativo a Dark Mode.

---

## 🚀 Como Executar

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/nome-do-repositorio.git](https://github.com/seu-usuario/nome-do-repositorio.git)ario/nome-do-repositorio.git)
