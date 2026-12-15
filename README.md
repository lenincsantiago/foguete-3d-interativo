# Vetor-2: foguete 3D interativo

**pt-BR** · [English below](#english)

![Foguete Vetor-2 na plataforma de lançamento ao amanhecer](og-image.jpg)

Um foguete de dois estágios em 3D, feito para rodar direto no navegador. Gire, aproxime,
toque nas peças para saber o que cada uma faz e aperte **Lançar** para ver a contagem
regressiva, a ignição, a decolagem, o corte dos motores, a separação dos estágios e o pouso
do primeiro estágio na zona de pouso.

O foguete é inspirado nos lançadores reutilizáveis de dois estágios, mas o nome, as marcas e o
modelo são originais. Todo o 3D é feito com código (sem arquivos de modelo externos).

**Demonstração:** https://lenincsantiago.github.io/foguete-3d-interativo/
(funciona depois que o GitHub Pages estiver ativado; veja [Publicar no GitHub Pages](#publicar-no-github-pages)).

## O que tem

- Foguete com primeiro e segundo estágio, carenagem, interestágio, nove motores, aletas de
  grade, pernas de pouso, juntas de solda, parafusos e painéis.
- Materiais realistas: pintura com verniz, metal, fibra de carbono e vidro.
- Base de lançamento com calha de chamas, torre de serviço, refletores e zona de pouso.
- Céu de amanhecer, sol com sombras, chama com shader próprio, fumaça com partículas,
  ondas de calor e brilho (bloom) só na chama.
- Lançamento completo numa linha do tempo que pode ser pausada e reiniciada, com altitude e
  velocidade na tela.
- Painel de informações ao clicar em cada peça e uma lista de peças para teclado e leitor de tela.
- Funciona no celular e no computador, com qualidade automática conforme o aparelho.
- Respeita a opção do sistema "reduzir movimento" (a câmera corta em vez de deslizar).
- Interface em português.

## Como instalar e rodar

Não precisa instalar nada além de um servidor local simples. O navegador não deixa abrir
módulos JavaScript com duplo clique no arquivo (`file://`), por isso o servidor é necessário.

**Requisitos**

- Um navegador atual com WebGL 2 (Chrome, Edge, Firefox ou Safari recentes).
- Python 3 **ou** Node.js (só para o servidor local).
- Internet: o three.js, o GSAP e as fontes vêm de CDN.

**Passo a passo**

1. Baixe o projeto:

   ```bash
   git clone https://github.com/lenincsantiago/foguete-3d-interativo.git
   cd foguete-3d-interativo
   ```

   Sem Git? Na página do repositório, clique em **Code → Download ZIP** e descompacte.

2. Inicie um servidor local na pasta do projeto (escolha um):

   ```bash
   python3 -m http.server 8080
   ```

   ```bash
   npx serve -l 8080
   ```

3. Abra no navegador: http://localhost:8080

## Controles

| Ação | Mouse | Toque | Teclado (com a cena em foco) |
|---|---|---|---|
| Girar a câmera | Arrastar | Arrastar com um dedo | Setas |
| Aproximar / afastar | Roda do mouse | Pinça com dois dedos | `+` e `-` |
| Ver informações de uma peça | Clicar na peça | Tocar na peça | Botão **Peças** + `Enter` |
| Lançar / pausar / continuar | Botão **Lançar** | Botão **Lançar** | `L` |
| Reiniciar | Botão **Reiniciar** | Botão **Reiniciar** | `R` |
| Fechar painel ou lista | Botão × | Botão × | `Esc` |

Use `Tab` para chegar à cena e aos botões.

## Estrutura do projeto

```
index.html          página, import map (versões fixas + verificação de integridade) e interface
css/estilo.css      visual da interface (cores, tipografia, layout responsivo)
js/main.js          renderer, câmera, laço de animação e resolução adaptativa
js/qualidade.js     escolhe a qualidade gráfica conforme o aparelho
js/pecas.js         nomes e textos das peças
js/roteiro.js       tempos das fases do voo e formatação da telemetria
js/foguete.js       modelo 3D do foguete
js/plataforma.js    base de lançamento, zona de pouso e chão
js/ambiente.js      céu, sol, sombras e luzes
js/efeitos.js       chama, fumaça, ondas de calor, brilho e antisserrilhado
js/interacao.js     câmera, clique nas peças, painel, lista e teclado
js/lancamento.js    sequência do lançamento (linha do tempo GSAP)
tests/              testes automáticos da lógica (Node.js)
favicon.svg         ícone da aba
og-image.jpg        imagem de pré-visualização ao compartilhar o link
```

## Tecnologias

- HTML5, CSS3 e JavaScript puro (sem framework e sem etapa de build).
- [three.js](https://threejs.org/) 0.187.0
- [GSAP](https://gsap.com/) 3.15.1
- Fonte [Barlow](https://fonts.google.com/specimen/Barlow) (Google Fonts)

As bibliotecas são carregadas por *import map* direto do jsDelivr, com versão fixa e hash de
integridade (SRI): se o arquivo do CDN mudar, o navegador recusa carregar.

## Testes

Os testes cobrem a lógica que não depende do navegador (qualidade gráfica, textos das peças e
roteiro do voo). Precisam do Node.js 22 ou mais novo:

```bash
node --test tests/
```

## Publicar no GitHub Pages

O site é estático, então o GitHub Pages hospeda de graça:

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)` e salve.
4. Em alguns minutos o site estará em
   `https://lenincsantiago.github.io/foguete-3d-interativo/`.

## Desempenho e acessibilidade

- Mais ou menos 60 FPS numa GPU integrada Intel em 1440×900, com resolução adaptativa se o
  aparelho não aguentar.
- Lighthouse 100 em acessibilidade, boas práticas e SEO.
- Pausa o desenho quando a aba fica oculta e libera a memória da GPU ao sair da página.

## Como contribuir

Sugestões e correções são bem-vindas. Abra uma *issue* descrevendo o problema ou a ideia, ou
envie um *pull request*. Antes de enviar, rode os testes (`node --test tests/`) e confira a
página no navegador sem erros no console.

## Licença

[MIT](LICENSE) © 2026 Lenin Cavichioli Santiago. Você pode usar, copiar e modificar,
inclusive em projetos comerciais, desde que mantenha o aviso de licença.


---

## English

**Vetor-2: interactive 3D rocket**

![Vetor-2 rocket on the launch pad at dawn](og-image.jpg)

A two-stage 3D rocket built to run right in the browser. Rotate it, zoom in, tap the parts to learn what each one does, and press **Launch** to watch the countdown, ignition, liftoff, engine cutoff, stage separation and the first stage landing on the landing zone.

The rocket is inspired by reusable two-stage launchers, but the name, the branding and the model are original. All the 3D is made with code (no external model files).

**Demo:** https://lenincsantiago.github.io/foguete-3d-interativo/
(it works once GitHub Pages is enabled; see [Publish on GitHub Pages](#publish-on-github-pages)).

## What's included

- Rocket with first and second stage, fairing, interstage, nine engines, grid fins, landing legs, weld seams, bolts and panels.
- Realistic materials: clear-coat paint, metal, carbon fiber and glass.
- Launch pad with flame trench, service tower, floodlights and landing zone.
- Dawn sky, sun with shadows, flame with a custom shader, particle smoke, heat waves and bloom on the flame only.
- Full launch on a timeline that can be paused and restarted, with altitude and speed on screen.
- Info panel when you click a part, plus a parts list for keyboard and screen reader users.
- Works on phone and desktop, with automatic quality based on the device.
- Respects the system "reduce motion" setting (the camera cuts instead of gliding).
- Interface in Brazilian Portuguese.

## How to install and run

You don't need to install anything except a simple local server. The browser won't open JavaScript modules by double-clicking the file (`file://`), which is why the server is needed.

**Requirements**

- A current browser with WebGL 2 (recent Chrome, Edge, Firefox or Safari).
- Python 3 **or** Node.js (only for the local server).
- Internet: three.js, GSAP and the fonts come from a CDN.

**Step by step**

1. Download the project:

   ```bash
   git clone https://github.com/lenincsantiago/foguete-3d-interativo.git
   cd foguete-3d-interativo
   ```

   No Git? On the repository page, click **Code → Download ZIP** and unzip it.

2. Start a local server in the project folder (pick one):

   ```bash
   python3 -m http.server 8080
   ```

   ```bash
   npx serve -l 8080
   ```

3. Open it in your browser: http://localhost:8080

## Controls

| Action | Mouse | Touch | Keyboard (with the scene focused) |
|---|---|---|---|
| Rotate the camera | Drag | Drag with one finger | Arrow keys |
| Zoom in / out | Mouse wheel | Pinch with two fingers | `+` and `-` |
| See info about a part | Click the part | Tap the part | **Peças** (parts) button + `Enter` |
| Launch / pause / resume | **Lançar** (launch) button | **Lançar** button | `L` |
| Restart | **Reiniciar** (restart) button | **Reiniciar** button | `R` |
| Close the panel or list | × button | × button | `Esc` |

Use `Tab` to reach the scene and the buttons.

## Project structure

```
index.html          page, import map (pinned versions + integrity check) and interface
css/estilo.css      interface look (colors, typography, responsive layout)
js/main.js          renderer, camera, animation loop and adaptive resolution
js/qualidade.js     picks the graphics quality based on the device
js/pecas.js         part names and texts
js/roteiro.js       flight phase timings and telemetry formatting
js/foguete.js       3D rocket model
js/plataforma.js    launch pad, landing zone and ground
js/ambiente.js      sky, sun, shadows and lights
js/efeitos.js       flame, smoke, heat waves, bloom and anti-aliasing
js/interacao.js     camera, part clicks, panel, list and keyboard
js/lancamento.js    launch sequence (GSAP timeline)
tests/              automated logic tests (Node.js)
favicon.svg         tab icon
og-image.jpg        preview image when sharing the link
```

## Technologies

- Plain HTML5, CSS3 and JavaScript (no framework, no build step).
- [three.js](https://threejs.org/) 0.187.0
- [GSAP](https://gsap.com/) 3.15.1
- [Barlow](https://fonts.google.com/specimen/Barlow) font (Google Fonts)

The libraries are loaded through an *import map* straight from jsDelivr, with a pinned version and an integrity hash (SRI): if the CDN file changes, the browser refuses to load it.

## Tests

The tests cover the logic that doesn't depend on the browser (graphics quality, part texts and flight script). They need Node.js 22 or newer:

```bash
node --test tests/
```

## Publish on GitHub Pages

The site is static, so GitHub Pages hosts it for free:

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. In a few minutes the site will be live at `https://lenincsantiago.github.io/foguete-3d-interativo/`.

## Performance and accessibility

- Roughly 60 FPS on an Intel integrated GPU at 1440×900, with adaptive resolution if the device can't keep up.
- Lighthouse 100 in accessibility, best practices and SEO.
- Pauses rendering when the tab is hidden and frees GPU memory when you leave the page.

## Contributing

Suggestions and fixes are welcome. Open an *issue* describing the problem or idea, or send a *pull request*. Before sending, run the tests (`node --test tests/`) and check the page in the browser with no console errors.

## License

[MIT](LICENSE) © 2026 Lenin Cavichioli Santiago. You may use, copy and modify it, including in commercial projects, as long as you keep the license notice.
