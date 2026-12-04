# 🦆 Ilha do Pato

Um jogo de plataforma 2D feito em **um único arquivo HTML** — sem build, sem framework, sem dependências. Abre no navegador e roda.

Três ilhas, um pato, correntes de vento e um lobo guardando a última passagem.

**[▶ Jogar agora](https://williamprado.github.io/ilha-do-pato/)** (ou baixe o `index.html` e dê dois cliques nele)

---

## Como jogar

O objetivo é simples: **atravessar cada ilha e entrar no portal no final do mapa**. No caminho dá para coletar cristais, derrotar bichos e usar correntes de vento para chegar mais alto. Na terceira fase, o Lobo bloqueia a passagem até ser derrotado.

| Ação | Teclado | Toque |
| --- | --- | --- |
| Andar | `←` `→` ou `A` / `D` | ◀ ▶ |
| Pular | `Espaço` ou `↑` | Pular ↑ |
| Reiniciar a fase | botão **Reiniciar fase** | — |

### Fases

| # | Ilha | Paleta | Cristais | Bichos | Ventos | Extra |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Lagoa Dourada** | turquesa → areia | 9 (8 + secreto) | 2 | 1 | Introdução ao pulo e às correntes |
| 2 | **Mangue Roxo** | roxo crepúsculo → pêssego | 12 (11 + secreto) | 3 | 3 | Plataformas mais altas, céu estrelado |
| 3 | **Fortaleza do Lobo** | violeta noite → carmim | 11 (10 + secreto) | 2 | 3 | Lobo como chefão + checkpoint |

Cada fase tem sua própria paleta, céu, pedras e grama — nada de reaproveitar o mesmo cenário pintado de outra cor.

### Regras e detalhes

- **Pular em cima de um bicho elimina o bicho**; encostar nele de lado custa uma vida.
- **Correntes de vento** reduzem a queda e dão *lift* extra: dá para pular mais alto lá dentro.
- **Cristal secreto** (rosa, escondido fora do caminho principal) recupera 1 vida.
- A **bandeira** é checkpoint: após perder as 3 vidas, o pato volta para ali em vez de recomeçar a fase.
- As vidas **zeram ao entrar numa fase nova** — cada ilha começa com 3.
- **Lobo**: aguenta 3 pisões, patrulha a arena e dispara projéteis. O portal só libera quando ele cai.
- A fase atual fica salva no `localStorage`, então recarregar a página não faz você voltar para a fase 1.

---

## Como o jogo foi desenvolvido

O projeto começou pela decisão de formato: **um arquivo só**. Sem build, sem bundler, sem dependências — o jogo inteiro cabe em `index.html` e abre com dois cliques, o que facilita hospedar no GitHub Pages e ler o código de ponta a ponta.

O processo foi:

1. **Ajustar a física antes de qualquer arte.** Em plataforma 2D, o "feel" vem de um punhado de constantes calibradas: pulo com peso, pouso firme e nada de escorregar demais. Estes são os valores que definem o controle do pato:

   | Sistema | Valor |
   | --- | --- |
   | Gravidade | `0,53 px/frame²` |
   | Velocidade de queda máxima | `15 px/frame` |
   | Impulso do pulo | `-13,2 px/frame` |
   | *Coyote time* | `7 frames` |
   | Velocidade de corrida | `5,7 px/frame` |
   | Suavização da aceleração | `0,24` (interpolação por frame) |
   | Passo do loop | `60 Hz` fixo, independente do monitor |
   | Colisão | AABB contra retângulos de chão e plataformas |
   | Vento | `-1,45` de sustentação por frame, teto de `-10` |

   O detalhe que mais mudou a sensação de controle foi o *coyote time*: aceitar o pulo por 7 frames depois de sair da plataforma perdoa o erro de timing sem deixar o pulo "grudado". Já a corrente de vento aplica sustentação contínua, o que dá ao jogador um segundo jeito de ganhar altura além do pulo.

2. **Modelar cada fase como dado, não como código.** Cada ilha é um objeto no array `stages`: céu, pedra, grama, plataformas, correntes de vento, bichos, cristais, checkpoint e portal. Fase nova é objeto novo, sem tocar na lógica — foi assim que as três ilhas ganharam paletas e layouts bem diferentes usando o mesmo motor.

3. **Desenhar os atores em canvas vetorial.** Em vez de recortar/embutir imagens, o pato e o lobo passaram a ser desenhados por código (`drawDuck`, `drawWolf`), com paletas próprias:

   - **Pato**: corpo `#ffe066`, asa `#ffd24d`, bico `#ff8c3a`, pés `#f2a03d` — amarelo quente, muito contraste contra os três céus.
   - **Lobo**: pelagem `#5a6a90`, sombra `#3f4a68`, barriga `#c9d3e8`, olhos `#ff4d5a` — azul-ardósia frio, para não competir com o amarelo do herói nem se confundir com ele.

   Separar herói e chefe por **matiz** (quente × frio), e não só por forma, foi uma decisão de legibilidade: em tela pequena e em movimento, cor é o que identifica o personagem primeiro.

4. **Animar a partir de estado, não de sprites.** O pato inclina no ar conforme a velocidade vertical, balança ao andar, mexe as patas no ritmo do passo e abre a asa no início do pulo. Tudo derivado de `vx`, `vy`, `ground` e do contador de frames — sem folha de sprites.

5. **Fechar tudo em um arquivo só, com acessibilidade.** Nenhuma requisição de rede, nenhuma fonte externa. O canvas tem `aria-label`, a mensagem de status usa `role="status"`, os botões têm `:focus-visible`, e o jogo funciona com teclado **ou** toque (`pointer events` com captura de ponteiro, o que evita o "dedo preso" ao arrastar para fora do botão).

### Estrutura do código

Tudo em `index.html`, na ordem:

- **CSS** — layout, HUD, botões e controles de toque; o mínimo para o canvas dominar a tela.
- **`stages`** — a "fase como dado": paleta, chão, plataformas, ventos, bichos, cristais, checkpoint, portal e se tem chefe. Adicionar uma fase é adicionar um objeto nesse array.
- **`update()`** — a simulação, um passo por frame de 1/60 s: entrada → aceleração → pulo → gravidade → colisão → coleta → inimigos → chefe → checkpoint/portal → câmera.
- **`draw()`** — só leitura de estado: céu, estrelas, nuvens, cenário, itens, atores e HUD.
- **`drawDuck()` / `drawWolf()` / `drawCritter()`** — os atores como funções puras de desenho.
- **`frame()`** — acumulador de tempo que garante passo fixo de física mesmo em telas de 144 Hz, com corte de 100 ms para não "explodir" depois de a aba ficar em background.

Separar `update` de `draw` e manter o passo fixo foi o que permitiu mudar a arte inteira sem tocar na jogabilidade.

### Próximos passos

- **Etapa 2 (planejada):** substituir os desenhos vetoriais do pato e do lobo por sprites em imagem, com *fallback* vetorial caso a imagem não carregue — mantendo a física e as cores atuais.
- Mais fases usando o formato de dados de `stages`.
- Efeitos de som via Web Audio (sem arquivos externos).

---

## Rodando localmente

Não precisa de nada instalado:

```bash
git clone https://github.com/williamprado/ilha-do-pato.git
cd ilha-do-pato
```

Depois abra o `index.html` no navegador. Se preferir servir por HTTP:

```bash
python -m http.server 8000
# http://localhost:8000
```

---

## Licença

MIT — use, estude e modifique à vontade. Veja [LICENSE](LICENSE).

Feito por **William Prado** · [GitHub](https://github.com/williamprado)
