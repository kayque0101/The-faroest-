# The Faroest

Jogo de ação e aventura **2D no Velho Oeste**, inspirado em *Red Dead Redemption*, desenvolvido com auxílio do **Google Antigravity** aplicando técnicas de **Engenharia de Prompt**.

---

## Sobre o Jogo

Em **The Faroest**, você assume o papel de um pistoleiro ou pistoleira chegando à cidade fronteiriça de **Redwater**. Sem editores complexos de aparência, o jogador informa apenas o **nome do personagem** e escolhe entre **Homem** ou **Mulher**, utilizando **modelos visuais pré-definidos**.

### Funcionalidades Principais
- **Seleção de Personagem Pré-Definida:** Campo para nome e escolha entre modelo **Homem** (Pistoleiro da Fronteira) ou **Mulher** (Caçadora de Recompensas), sem opções extras de personalização.
- **Sistema Dead Eye (`Q` ou Botão Direito):** Desacelera o tempo, aplica filtro sépia/âmbar, permite marcar múltiplos inimigos com **X** e disparar uma rajada rápida fatal.
- **Montaria e Assobio (`F` e `H`):** Monte e desmonte do seu cavalo *Relâmpago* a qualquer momento ou assobie (`H`) para chamá-lo de qualquer ponto do mapa.
- **Barra de Honra & Sistema de Procurado:** Suas decisões em missões e ações na cidade alteram sua Honra entre *Fora-da-Lei Temido* e *Herói da Fronteira*. Atirar em civis ou roubar ativa o estado **Procurado** com caçadores de recompensa.
- **Campanha em 4 Missões + Modo Livre:**
  1. *Boas-vindas a Redwater* (Xerife Morgan e os batedores)
  2. *O Assalto ao Desfiladeiro* (escolha moral com o Malote de Ouro)
  3. *Fogo no Acampamento* (invasão ao Acampamento Cascavel contra o Coronel Vance)
  4. *Duelo ao Meio-Dia* (duelo final na rua principal contra Billy "Olho Frio")
  5. *Modo Livre* com contratos de Caça-Recompensa e compras no Saloon.
- **HUD Estilo Red Dead & Áudio Procedural:** Cores circulares (Vida, Stamina, Dead Eye), minimapa radar, tambor visual de 6 munições e efeitos sonoros gerados via Web Audio API.

---

## Tecnologias Utilizadas

- **HTML5 & Canvas 2D** — Renderização do mundo, prédios, personagens, cavalos e partículas.
- **CSS3** — Interface temática do Velho Oeste, HUD, modais e efeitos de vinheta/Dead Eye.
- **JavaScript (ES6+)** — Motor do jogo, física/colisões, IA dos inimigos, missões e controle de estado.
- **Web Audio API** — Síntese procedural de tiros, recarga, assobio, sino de duelo e efeitos sonoros.

---

## Como Executar

### Opção 1 — Direto no navegador
1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em qualquer navegador moderno (Chrome, Edge, Firefox).

### Opção 2 — Servidor local
```bash
python -m http.server 8000
```
Depois acesse `http://localhost:8000` no navegador.

---

## Controles

| Tecla / Ação | Função |
| --- | --- |
| `W A S D` ou `Setas` | Movimentar personagem / cavalo |
| `Shift` | Correr ou galopar mais rápido |
| `Mouse` + `Clique Esquerdo` | Mirar e atirar (ou marcar alvos no Dead Eye) |
| `Q` ou `Botão Direito` | Ativar / disparar **Dead Eye** |
| `R` | Recarregar tambor do revólver (6 balas) |
| `F` | Montar / desmontar do cavalo |
| `H` | Assobiar para chamar o cavalo |
| `E` | Interagir com NPCs, Saloon, Delegacia e objetos |
| `Esc` | Abrir manual e pausa |

---

## Estrutura do Projeto

```text
the-faroest/
├── index.html          # Estrutura da tela inicial, HUD e modais
├── css/
│   └── style.css       # Estilização temática Velho Oeste e responsividade
├── js/
│   ├── audio.js        # Efeitos sonoros procedurais (Web Audio API)
│   ├── sprites.js      # Modelos pré-definidos 2D (Homem/Mulher), cavalos e props
│   ├── world.js        # Mapa de Redwater, prédios, regiões e obstáculos
│   └── game.js         # Loop principal, Dead Eye, missões, Honra e HUD
├── DIARIO_DE_BORDO.md  # Roteiro pronto para entrega acadêmica
└── README.md           # Documentação do projeto
```

---

## Engenharia de Prompt Aplicada

O projeto foi construído iterativamente no **Google Antigravity**, partindo da definição clara de escopo e restrições (título, estilo 2D inspirado em Red Dead Redemption, escolha apenas de nome e gênero com modelos pré-definidos sem personalização) e refinado por meio de prompts focados em arquitetura modular, mecânicas de combate e validação em navegador.
