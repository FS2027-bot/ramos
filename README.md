# Rótulo AR — protótipo

Experiência WebAR com MindAR e A-Frame. A pessoa aponta a câmara ao rótulo e abre a apresentação do vinho. A demonstração também permite ver os conteúdos sem câmara.

## Estado do material

Os textos e vídeos incluídos servem para verificar as funcionalidades. Substitui-os por conteúdos aprovados antes do lançamento. As imagens dos alvos também devem ser confirmadas com os rótulos finais e recompiladas em `targets.mind`.

## Ficheiros

| Ficheiro | Função |
|---|---|
| `index.html` | Interface, câmara, reconhecimento, vídeo e demonstração |
| `content.json` | Conteúdo da abertura e dados de cada vinho |
| `targets.mind` | Dados de reconhecimento das imagens |
| `alvos/` | Imagens usadas para compilar os alvos |
| `videos/` | Vídeos e, opcionalmente, ficheiros de legendas `.vtt` |
| `lib/` | Bibliotecas A-Frame 1.5.0 e MindAR 1.2.5, com licenças |

## Ordem atual dos alvos

O campo `alvo` em `content.json` é o índice da imagem dentro de `targets.mind`. A ordem tem de coincidir:

| Índice | Imagem | Conteúdo |
|---:|---|---|
| 0 | `alvos/0-afluente.png` | Afluente Alvarinho |
| 1 | `alvos/1-afluente-lafoes.png` | Afluente Lafões |
| 2 | `alvos/2-juca.png` | Juca; a pessoa escolhe Tinto ou Loureiro |
| 3 | `alvos/3-zafirah.png` | Zafirah |

Ao substituir ou acrescentar rótulos, recompila `targets.mind` e atualiza os índices e nomes dos ficheiros em `content.json`.

## Conteúdo por vinho

Cada entrada pode ter `nome`, `casta`, `regiao`, `vinhas`, `frase`, `video` e `saberMais`. `vinhas` é uma lista com os nomes das vinhas ou parcelas de origem. O campo opcional `legendas` aponta para um ficheiro WebVTT, por exemplo `videos/afluente-pt.vtt`; `idiomaLegendas` pode indicar o idioma, como `pt` ou `en`.

Sem vídeo ou se a reprodução falhar, a apresentação mantém os dados do vinho e mostra uma mensagem. As legendas devem ser sincronizadas com a fala e com sons relevantes.

## Publicar no GitHub Pages

1. Carrega o conteúdo desta pasta para a raiz do repositório, incluindo `alvos/`, `lib/` e `videos/`.
2. Em **Settings → Pages**, escolhe *Deploy from a branch*, ramo `main` e pasta `/ (root)`.
3. Abre o endereço HTTPS num telemóvel e confirma as permissões e o reconhecimento dos rótulos finais.

Acrescenta `?debug=1` ao endereço para ver o tempo de reconhecimento.
