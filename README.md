<div align="center">

# DS KOMBAT

**Protótipo de luta 2D para navegador**

![Frontend: HTML + CSS](https://img.shields.io/badge/Frontend-HTML%20%2B%20CSS-1B4675?style=flat-square&labelColor=161B22) ![Engine: JavaScript Canvas](https://img.shields.io/badge/Engine-JavaScript%20Canvas-1B4675?style=flat-square&labelColor=161B22) ![Modo: Local / CPU](https://img.shields.io/badge/Modo-Local%20%2F%20CPU-1B4675?style=flat-square&labelColor=161B22) ![Status: Protótipo](https://img.shields.io/badge/Status-Prot%C3%B3tipo-1B4675?style=flat-square&labelColor=161B22)

[Jogar no navegador](https://lucasdavii.github.io/ds-kombat/) · [Código](src) · [Artes](assets)

</div>

---

Protótipo de luta 2D para navegador, feito com HTML, CSS e JavaScript Canvas. Tem sete personagens, jogo local para duas pessoas e modo contra CPU.

## Abrir o jogo

1. Abra o terminal na pasta do jogo.
2. Execute `python3 -m http.server 8000`.
3. Acesse `http://localhost:8000` no navegador.

Também é possível abrir `index.html` diretamente. O servidor local costuma evitar bloqueios do navegador ao carregar imagens.

## Controles

| Ação | Jogador 1 | Jogador 2 |
|---|---|---|
| Mover, pular, agachar | A, D, W, S | Setas |
| Soco, chute, defesa | F, G, H | J, K, L |
| Especial 1 e 2 | R, T | U, I |
| Ultimate | Y | O |
| Pausar | Esc | Esc |

No controle Xbox, A é soco, B é chute, LB é Especial 1, RB é Especial 2, LT é ultimate e RT é bloqueio. O direcional ou analógico esquerdo move o lutador.

## Onde mexer

- Regras dos golpes: `src/combat.js`. Movimento e tempo da luta: `src/simulation.js`.
- Controles, menus e tela de luta: `src/input.js`, `src/menu.js` e `src/render.js`.
- Aparência da página: `style.css` e `index.html`.
- Dados dos lutadores e golpes: `data/`.
- Desenho das poses: `revision-render.js`.
- Efeitos animados dos poderes: `power-fx.js`.
- Artes do jogo: `assets/`.

## Checklist de validação manual

Roteiro de regressão para executar no navegador após alterar o jogo:

- [ ] Iniciar uma partida local e uma contra a CPU.
- [ ] Verificar movimento, ataques, bloqueio e especiais de ambos os jogadores.
- [ ] Pausar e retomar; verificar se o tempo da luta continua corretamente.
- [ ] Finalizar um round por K.O. e conferir reinício e resultado.
- [ ] Verificar se as imagens e os sons carregam pelo servidor local.

Checklist proposto; as caixas não representam testes já executados.

## Sprites e estado atual

As artes preparadas ficam em [`assets/fighters/`](assets/fighters). Spritesheets foram montadas a partir das poses disponíveis. Algumas ações ainda usam quadros aproximados e precisam de revisão artística.

Os antigos relatórios, fichas de referência e páginas de prévia mencionados na documentação anterior não estão na versão atual do repositório. Para explorar recursos disponíveis, consulte [`assets/`](assets/) e [`data/`](data/).
