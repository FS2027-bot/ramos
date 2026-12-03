# Rótulo AR — protótipo (Constantino Ramos)

Página WebAR (MindAR + A-Frame): a câmara reconhece o rótulo e abre uma apresentação do vinho em ecrã completo.

## Conteúdo da pasta

| Ficheiro | Para quê |
|---|---|
| `index.html` | A página (código) |
| `content.json` | Textos e vídeos de cada vinho |
| `targets.mind` | Imagens que a câmara reconhece (3 alvos) |
| `lib/` | Bibliotecas A-Frame 1.5.0 e MindAR 1.2.5 (licença MIT), guardadas aqui para não dependerem de redes externas |
| `alvos/` | As imagens originais dos alvos, para recompilar mais tarde |
| `videos/` | Os vídeos (**ainda por adicionar**, ver `videos/LEIA-ME.txt`) |

## Ordem dos alvos (importante)

O campo `alvo` do `content.json` corresponde à posição no `targets.mind`:

| alvo | Imagem | Vinho |
|---|---|---|
| 0 | `alvos/0-afluente.png` | Afluente Alvarinho |
| 1 | `alvos/1-afluente-lafoes.png` | Afluente Lafões |
| 2 | `alvos/2-juca.png` | Juca (o utilizador escolhe Tinto ou Loureiro) |
| 3 | `alvos/zafirah.png` | Zafirah (o utilizador escolhe Tinto ou Loureiro) |

Se recompilares o `targets.mind`, carrega as imagens **por esta ordem**.

## Publicar no GitHub Pages

1. Cria um repositório público no GitHub (por exemplo `ar-rotulo`).
2. **Add file → Upload files** e arrasta o **conteúdo** desta pasta (não a pasta em si), incluindo `alvos/` e `videos/`. Confirma com **Commit changes**.
3. **Settings → Pages → Build and deployment**: *Deploy from a branch*, ramo `main`, pasta `/ (root)`. Grava.
4. Ao fim de 1 a 2 minutos o endereço aparece nessa página: `https://<utilizador>.github.io/<repositório>/`
5. Abre-o no telemóvel (precisa de HTTPS, que o GitHub Pages dá) e toca em **Começar**.

Acrescenta `?debug=1` ao endereço para ver o tempo de reconhecimento.

Limite do upload pelo browser: 25 MB por ficheiro.

## Pontos a saber

- O `targets.mind` foi compilado a partir das imagens em `alvos/`. O alvo do **Juca** é provisório: vem de uma prancha de design (com marcas de guia) e deve ser substituído pelo ficheiro final de impressão.
- Para acrescentar um vinho: junta a imagem ao `targets.mind` (compilador online do MindAR, pela ordem), e acrescenta uma entrada ao `content.json` com o número `alvo` seguinte.
- Alvos ainda por fazer: Zafirah e Zafirah Vinha da Rocha (faltam os ficheiros atuais em boa resolução).
