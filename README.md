# Cruzadinha

![Cruzadinha — Computer architecture crossword](docs/portfolio-banner.svg)

![HTML5](https://img.shields.io/badge/HTML5-853819?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-3D3583?style=flat-square&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-584908?style=flat-square&logo=javascript&logoColor=white) ![Academic project](https://img.shields.io/badge/Academic%20project-553E83?style=flat-square)

A Portuguese-language crossword for learning computer architecture vocabulary. This academic project uses HTML, CSS and vanilla JavaScript.

## Run locally

```bash
git clone https://github.com/jhCarneiro/Cruzadinha.git
cd Cruzadinha
```

Open [teste.html](teste.html) in a browser. No server or package installation is required.

1. Select a **dica** button to reveal a clue in Portuguese.
2. Enter an answer in the crossword grid and use the validation controls.
3. Check the visual feedback. The game uses local images for correct and incorrect answers.

If you are reviewing the implementation, compare the clues with the [answer reference](respostas_arq.txt).

## Architecture

```mermaid
flowchart TD
    Player[Player input] --> UI[HTML crossword and clue controls]
    UI --> Logic[JavaScript answer checks]
    Logic --> Feedback[Correct or incorrect feedback]
    Assets[CSS and local image assets] --> UI
    Assets --> Feedback
```

## Implementation

- [teste.html](teste.html) contains the crossword, clues and client-side validation.
- [teste.css](teste.css) provides layout and styling.
- [Computer architecture source diagram](Arquitetura%20basica%20de%20computador.drawio) and [answer reference](respostas_arq.txt) accompany the game.

**Status:** Academic project that runs as a static page.
