# Rótulo AR — protótipo (Constantino Ramos)

Página WebAR (MindAR + A-Frame): a câmara reconhece o rótulo e abre uma apresentação do vinho em ecrã completo.
A versão da aplicação aparece no canto inferior direito do ecrã principal (por exemplo `v1.3.1 · dados 1.3.1`).

## Conteúdo da pasta

| Ficheiro | Para quê |
|---|---|
| `index.html` | A página (código) |
| `content.json` | Versão, textos do ecrã de abertura e dados de cada vinho |
| `targets.mind` | Imagens que a câmara reconhece (6 alvos) |
| `alvos/` | Imagens originais dos alvos, para recompilar mais tarde |
| `lib/` | Bibliotecas A-Frame 1.5.0 e MindAR 1.2.5 (licença MIT), guardadas aqui |
| `videos/` | Os vídeos (**ainda por adicionar**, ver `videos/LEIA-ME.txt`) |

## Ordem dos alvos (importante)

O campo `alvo` do `content.json` é a posição da imagem no `targets.mind`. Se recompilares, usa **esta ordem**:

| alvo | Imagem | Vinho |
|---|---|---|
| 0 | `alvos/0-afluente.png` | Afluente Alvarinho |
| 1 | `alvos/1-afluente-lafoes.png` | Afluente Lafões |
| 2 | `alvos/2-zafirah.png` | Zafirah |
| 3 | `alvos/3-zafirah-vinha-da-rocha.png` | Zafirah Vinha da Rocha |
| 4 | `alvos/4-juca-tinto.png` | Juca Tinto (vermelho) |
| 5 | `alvos/5-juca-loureiro.png` | Juca Loureiro (azul) |

**Porquê esta ordem:** quando dois alvos correspondem à mesma imagem da câmara, o MindAR devolve o de **índice mais baixo**. Os dois Juca são iguais em tons de cinzento, por isso ficam no fim: assim não "roubam" o reconhecimento aos outros rótulos.

## Como o Juca vermelho e o azul são separados

O reconhecimento de imagem ignora a cor, por isso o MindAR devolve sempre o primeiro Juca (alvo 4), seja qual for a garrafa. A página corrige isto **medindo a cor**: na janela central da câmara conta os píxeis de vermelho vivo e de azul vivo.

- Vermelho vivo claro e sem azul: **Juca Tinto**. Azul vivo claro e sem vermelho: **Juca Loureiro**.
- Sem certeza (reflexo, fundo muito colorido, pouca luz): a página **pergunta** ao utilizador qual das duas versões tem na mão.
- A lista dos alvos que passam por esta verificação está em `verificacao_cor` no `content.json`; cada vinho aí incluído tem o campo `cor_viva` (`vermelho` ou `azul`).
- **A cor é lida várias vezes** (cerca de 0,45 s, uma leitura a cada 80 ms) e usa-se a **mediana**, para que um reflexo ou um movimento isolado não decida. Se o rótulo sair do campo durante a leitura, esta é cancelada e recomeça quando voltar a ser reconhecido.

## Língua

Os textos aparecem na **língua do dispositivo**: a página percorre a lista de línguas do telemóvel, tablet ou computador e usa a primeira que existir (português, inglês ou japonês). Se nenhuma existir, usa **inglês**.

- Para forçar uma língua (por exemplo numa demonstração ou num link para um mercado): acrescenta `?lang=pt`, `?lang=en` ou `?lang=ja` ao endereço.
- **Interface** (botões, mensagens, erros): dicionário `UI` no início do script do `index.html`.
- **Ecrã de abertura**: bloco `abertura` do `content.json`, com um conjunto de textos por língua (`pt`, `en`, `ja`).
- **Dados de cada vinho** (`nome`, `casta`, `regiao`, `frase`, `rotulo`, `saberMais`): texto simples, ou `{"pt": "...", "en": "...", "ja": "..."}`. Se faltar a tradução, usa o português.
- **Mensagens de erro** aparecem na língua do utilizador, com um detalhe técnico entre parênteses retos no fim (por exemplo `[targets.mind: HTTP 404]`).
- **Acrescentar uma língua:** juntar o código a `IDIOMAS`, copiar o bloco `pt` do dicionário `UI` e do `abertura` e traduzir.
- **As traduções em inglês e japonês são rascunhos.** O japonês, em particular, deve ser revisto por um falante nativo antes de uso público, incluindo o aviso de idade (no Japão a idade mínima é 20 anos) e os nomes de castas e regiões em katakana.
- **Os vídeos não mudam com a língua.** Legendas por língua são o passo seguinte.

## Testar

- Abre o endereço com `?debug=1` no fim: ao reconhecer, aparece o alvo devolvido, o tempo, o número de leituras, as percentagens de vermelho e azul e a decisão.
- **Registo de leituras para calibrar:** com `?debug=1`, cada reconhecimento do Juca fica registado (no próprio telemóvel). O botão **Copiar registo** copia uma tabela CSV (hora, alvo, amostras, vermelho, azul, decisão, leituras, língua, dispositivo); **Limpar** apaga-a. Cola-a numa folha de cálculo ou envia-a para análise. Convém recolher 20 a 30 leituras de cada garrafa (dia, luz interior, reflexo, de perto e de longe).
- Compara a versão no canto inferior direito do ecrã principal com a esperada. Se os **dados** tiverem uma versão diferente da da página (assinalada com `≠` a laranja), o browser está a usar ficheiros de momentos diferentes: limpa a cache.
- **Ao atualizar a aplicação:** muda a constante `VERSAO` no `index.html` e o campo `versao` no `content.json` para o mesmo valor.

## Ecrã de abertura e demonstração

A **ilustração** do ecrã de abertura (telemóvel a ler um rótulo, com linha de leitura animada) é um SVG inline no `index.html` (bloco `.scanner-illustration`); respeita `prefers-reduced-motion` e tem legenda acessível traduzida (`ilustracao` no dicionário `UI`). O campo `cartao` do `content.json` já não é usado e pode ser apagado. **Atenção ao editar o SVG:** o filtro de brilho da linha de leitura usa `filterUnits="userSpaceOnUse"`. Com a região relativa por defeito, uma linha horizontal (altura 0) fica sem filtro e **desaparece**. Os cantos de enquadramento em cobre fazem parte do SVG (`#C88A6B`).

Os textos do ecrã de abertura estão no bloco `"abertura"` do `content.json`. Uma quebra de linha no título escreve-se `\n`. O botão **Ver demonstração** lista todos os vinhos e abre cada apresentação **sem câmara** (útil como plano B).

## Publicar no GitHub Pages

1. Cria um repositório público e carrega o **conteúdo** desta pasta (não a pasta), incluindo `lib/`, `alvos/` e `videos/`.
2. **Settings → Pages**: *Deploy from a branch*, `main`, `/ (root)`.
3. Abre `https://<utilizador>.github.io/<repositório>/` no telemóvel (precisa de HTTPS).

## Pontos a saber

- **Os alvos do Juca são pranchas de design** (com marcas de guia e margens brancas), não fotografias do rótulo impresso. Quando houver o ficheiro final de impressão, substituir e recompilar.
- **Simulação (60 quadros, código real do MindAR):** os rótulos Afluente, Lafões, Zafirah e Vinha da Rocha foram identificados em 40 de 40 quadros; os Juca em 18 de 20 (os 2 erros foram de muito perto, devolvidos como Lafões). Não substitui o teste com câmara real.
- Para acrescentar um vinho: junta a imagem ao fim do `targets.mind` (compilador do MindAR), e acrescenta uma entrada ao `content.json` com o número `alvo` seguinte.
