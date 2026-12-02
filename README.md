# DungeonFall

> A masmorra despertou. Desça, lute e sobreviva!

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PixiJS](https://img.shields.io/badge/PixiJS_8-E72264?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

![DungeonFall - Menu principal](screenshots/menu.png)

## Jogue agora

DungeonFall está disponível gratuitamente e pode ser jogado diretamente pelo navegador, sem necessidade de instalação.

[![Jogar DungeonFall](https://img.shields.io/badge/JOGAR_AGORA-8B0000?style=for-the-badge&logo=gamepad&logoColor=white)](https://jogo-pixijs.pages.dev)

**Acesse:** https://jogo-pixijs.pages.dev

## Sobre o jogo

**DungeonFall** é um jogo 2D de ação e sobrevivência com elementos roguelike, desenvolvido utilizando PixiJS.

Ambientado em uma masmorra medieval de fantasia, o jogador assume o papel de um jovem mago que precisa enfrentar criaturas corrompidas, sobreviver a ondas de inimigos, derrotar chefes e aprimorar suas habilidades ao longo da jornada.

O jogo combina uma estética pixel art com combate mágico, progressão de personagem e desafios de dificuldade crescente.

## História

Uma antiga masmorra, localizada nas profundezas de uma montanha, abriga uma poderosa fonte de energia mágica.

O Guardião responsável por proteger esse poder foi consumido pela própria energia, espalhando a corrupção por toda a masmorra e transformando suas criaturas em monstros violentos.

Com a vila ameaçada, um jovem mago, aprendiz do feiticeiro Aldric, parte em uma jornada para derrotar o Guardião e destruir a fonte da corrupção.

Entretanto, durante sua aventura, descobrirá que nem todos os monstros são seus inimigos.

## Mecânicas e funcionalidades

- Combate 2D com perspectiva top-down;
- Sistema de combate baseado em ataques mágicos;
- Progressão por fases e ondas de inimigos;
- Confrontos contra chefes;
- Diferentes tipos de inimigos;
- Sistema de aprimoramentos com elementos roguelike;
- Diálogos e progressão narrativa;
- Interface com indicadores de vida e progresso;
- Sprites e animações em pixel art;
- Trilha sonora e efeitos sonoros;
- Sistema de pausa e controle de áudio.

## Controles

| Ação | Teclas |
|------|--------|
| Movimentação | `W` `A` `S` `D` ou setas direcionais |
| Lançar magia | `J` ou `Espaço` |
| Pausar / Continuar | `P` ou `Esc` |
| Selecionar aprimoramento | `1` `2` `3` |
| Avançar pela introdução | `Enter` ou `Espaço` |

Os ataques mágicos são lançados na direção para a qual o personagem estiver olhando.

## Gameplay

### Exploração e combate

| Primeira fase | Segunda fase |
|:-------------:|:------------:|
| ![Fase 1](screenshots/gameplay-fase-1.png) | ![Fase 2](screenshots/gameplay-fase-2.png) |

### Chefes e progressão

| Combate contra chefes | Sistema de aprimoramentos |
|:---------------------:|:-------------------------:|
| ![Boss](screenshots/gameplay-chefe.png) | ![Upgrades](screenshots/aprimoramentos.png) |

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|------------|------------|
| JavaScript | Lógica e mecânicas do jogo |
| PixiJS 8 | Renderização gráfica 2D |
| Vite 7 | Ambiente de desenvolvimento e build |
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização da interface |
| Cloudflare Pages | Hospedagem e distribuição |

## Estrutura do projeto

```text
jogo-pixijs/
├── public/
├── screenshots/
├── src/
│   ├── config/
│   │   ├── enemyVisuals.js
│   │   ├── phases.js
│   │   └── upgrades.js
│   ├── entities/
│   │   ├── Enemy.js
│   │   └── Player.js
│   ├── scenes/
│   │   ├── GameScene.js
│   │   └── MenuScene.js
│   ├── systems/
│   │   └── InputSystem.js
│   ├── ui/
│   │   └── HUD.js
│   ├── config.js
│   └── main.js
├── index.html
├── package.json
└── README.md
```

O código foi organizado em módulos, separando as entidades, cenas, configurações, sistemas e componentes de interface.

## Executando localmente

### Pré-requisitos

- Node.js
- npm
- Git

### Clone o repositório

```bash
git clone https://github.com/Re-Rodrigues/jogo-pixijs.git
```

### Acesse o diretório

```bash
cd jogo-pixijs
```

### Instale as dependências

```bash
npm install
```

### Inicie o ambiente de desenvolvimento

```bash
npm run dev
```

Acesse `http://localhost:5173` no navegador.

### Build de produção

```bash
npm run build
```

Os arquivos de produção serão gerados no diretório `dist/`.

Para visualizar a versão de produção localmente:

```bash
npm run preview
```

## Hospedagem

O projeto está publicado na plataforma **Cloudflare Pages**, permitindo que o jogo seja executado diretamente pelo navegador.

- **Plataforma:** Cloudflare Pages
- **Comando de build:** `npm run build`
- **Diretório de saída:** `dist`
- **URL:** https://jogo-pixijs.pages.dev

## Desenvolvedores

Projeto desenvolvido por:

- **Renan Rodrigues da Silva** — [GitHub](https://github.com/Re-Rodrigues)
- **Augusto Cezar de Almeida Pinto**

## Créditos

Parte dos recursos gráficos utilizados no jogo pertence ao pacote DungeonTileset II, desenvolvido por 0x72.

- **Artista:** 0x72
- **Assets:** [DungeonTileset II](https://0x72.itch.io/dungeontileset-ii)

Os recursos de terceiros pertencem aos seus respectivos criadores.

---

**DungeonFall — 2026**

Desenvolvido como projeto acadêmico de desenvolvimento de jogos.
