# Pixelar Studio

Editor de foto e vídeo que roda no navegador. Comecei fazendo uma ferramenta pra transformar imagem em pixel art e ela foi crescendo: hoje tem simulação de filme, ajustes de luz e cor, texturas, paletas reduzidas e dithering, tudo processado na placa de vídeo com WebGL2.

Nada sai do seu computador. As imagens são abertas e exportadas localmente, na resolução original.

Abrir: https://henrictrl.github.io/pixelar/

## O que dá pra fazer

- Aplicar looks de filme, incluindo filmes vencidos e câmeras antigas, com controle de intensidade
- Ajustar luz, curva de tons, cores (HSL), grão, halação e vinheta, com histograma ao vivo
- Endireitar, corrigir perspectiva e distorção de lente
- Reduzir a imagem a poucas cores (duotone, tritone, até 256 cores) e aplicar pixel art com dithering
- Editar várias fotos de uma vez e exportar tudo em .zip
- Abrir vídeos, inclusive os .AVI de câmeras Sony Cyber-shot antigas, e exportar em MP4 ou WebM
- Exportar em PNG, JPEG ou WebP, ou salvar o ajuste como LUT `.cube` pra usar no Lightroom e no DaVinci Resolve

O layout muda sozinho no computador, no iPad e no celular. Pra ver outro layout no navegador, coloque `?mode=desktop`, `?mode=ipad` ou `?mode=iphone` no fim do endereço.

Também funciona como app instalável (PWA) e offline depois do primeiro acesso.

## Como o código está organizado

```text
index.html                   versão publicada (computador, iPad e celular)
pixelar_studio_v2_pc.html    versão só para computador, em um arquivo
src/                         código separado por parte: shaders, presets, vídeo, interface
build_unified.py             junta o src/ na versão responsiva
build_html.py                junta o src/ na versão para computador
sw.js, manifest.webmanifest  arquivos do PWA
icons/                       ícones
macos/                       app para Mac (Swift, abre o editor numa janela própria)
presentations/               apresentação do projeto em PDF
```

## Rodar localmente

```bash
python3 build_unified.py
cp pixelar_studio_unified.html index.html
python3 -m http.server 8000
```

Depois abra http://localhost:8000.

## Apresentação

- [Apresentação completa (PDF)](presentations/Pixelar_Studio_Apresentacao.pdf)
- [Resumo em uma página (PDF)](presentations/Pixelar_Studio_Resumo_Executivo.pdf)

Feito por [Henrique Marinhos](https://henrictrl.github.io/).
