---
tipo: guia
capitulo: Geral
tags: [mascaras, guia, obsidian]
ref: "—"
---
# Como Usar Este Vault

> [!info] Resumo
> Este vault foi feito para o **Obsidian puro**, sem plugins da comunidade. Tudo funciona com recursos nativos: links `[[...]]`, imagens embutidas, callouts, tabelas, propriedades (frontmatter), tags, busca, grafo e o plugin principal **Modelos (Templates)**. Volte ao painel em [[00 Início]].

## Estrutura de pastas

| Pasta | Conteúdo |
|---|---|
| `00 Início.md` | Painel principal: ordem da campanha, links e checklist de sessão. |
| `01 Guia do Guardião/` | Pano de fundo, linha do tempo, conselhos de narração, índice de PNJs e investigadores pré-construídos. |
| `02 Personagens Centrais/` | Notas canônicas de quem atravessa vários capítulos ([[Jackson Elias]], [[Jack Brady]], [[Sir Aubrey Penhew]]...). |
| `03 Cultos/` | Uma nota curta por culto de Nyarlathotep ([[Culto da Língua Sangrenta]] etc.). |
| `10 Peru/` … `17 China/` | Um capítulo por pasta, na ordem sugerida. |
| `11 Início da Campanha/` | O radiograma de Elias e os recortes de jornal sobre a expedição. |
| `18 Grande Conclusão/` | O fim da campanha e a avaliação do sucesso. |
| `20 Apêndices/` | `Viagem/`, `Feitiços/`, `Tomos/`, `Artefatos/`. |
| `_Anexos/` | Imagens: `Pistas/` (handouts), `PNJs/` (retratos), `Mapas/`, `Diagramas/` (fluxo de pistas), `Ilustracoes/`. |
| `_Modelos/` | Modelos de diário, cena e PNJ, mais os rastreadores de mesa. |

### Dentro de cada capítulo
```
1X País/
  País - Visão Geral.md   ← hub: comece sempre por aqui
  Cenas/                  ← "País NN - Título", na ordem sugerida
  PNJs/
  Locais/
  Pistas/                 ← handouts "Documentos Carlyle" e "Pista - ..."
  País - Fichas.md        ← estatísticas compactas
  Culto Local - País.md
```

## Convenções de nome
Os links do Obsidian dependem do nome exato do arquivo, então os nomes seguem regras fixas:

- **PNJs:** nome próprio com título curto, igual ao nome do retrato em `_Anexos/PNJs/`. Exemplos: [[Tenente Martin Poole]], [[Inspetor James Barrington]], [[Dr. Robert Ellington Huston]], [[Mukunga M’Dari]]. Atenção ao **apóstrofo tipográfico ’** em M’Weru, M’Dari e N’Kwane. Se você digitar `'` reto, o link não encontra a nota. Use o autocompletar do Obsidian (digite `[[` e parte do nome) para evitar erros.
- **Cenas:** `País NN - Título` (ex.: `América 03 - O Funeral`). O número indica a ordem sugerida, mas os jogadores podem seguir outra.
- **Locais:** nome do local; se for genérico, a cidade entre parênteses (ex.: `Hotel Chelsea (Nova York)`).
- **Handouts:** `Documentos Carlyle - Grupo NN`, igual ao nome da imagem. Grupos: Peru, A Expedição, América, Inglaterra, Egito, Quênia, Austrália, China.
- **Outras pistas:** `Pista - Descrição curta`.
- **Hubs e fichas:** `País - Visão Geral`, `País - Fichas`, `Culto Local - País`.

## Callouts usados
| Callout | Significado no vault |
|---|---|
| `> [!info]` | Resumo da nota ou da cena. |
| `> [!quote]` | Texto de ambientação para ler em voz alta ou parafrasear. |
| `> [!tip]` | Dica do Guardião (do livro ou do vault). |
| `> [!warning]` | Cuidado: ponto de virada, risco de travar a campanha, conteúdo sensível. |
| `> [!danger]` | Perigo mortal, combate, grande perda de Sanidade, segredo grave. |
| `> [!example]` | Exemplo de fala de PNJ ou de como resolver uma situação. |

Callouts podem ser recolhidos: escreva `> [!info]-` (com hífen) para começar fechado. É útil para esconder spoilers caso você projete a tela.

## Navegação

### Links e retorno
- Clique num `[[link]]` para abrir a nota; use **Ctrl/Cmd+clique** para abrir numa nova aba.
- Passe o mouse sobre um link com **Ctrl/Cmd** pressionado para ver a prévia sem sair da nota (plugin principal *Pré-visualização de página*).
- O painel **Backlinks** (menções) mostra quem aponta para a nota atual. Na nota de um PNJ, por exemplo, ele lista todas as cenas e pistas que o citam.

### Busca (Ctrl/Cmd+Shift+F)
Exemplos úteis:
- `"Montanha do Vento Agourento"`: tudo sobre o local.
- `path:"13 Inglaterra" Gavigan`: só dentro da Inglaterra.
- `tag:#handout`: todos os handouts.
- `[tipo:pnj] [papel:cultista]`: busca por propriedades do frontmatter.
- `line:(SAN 1D6)`: linhas com perdas de Sanidade.

### Tags
As notas usam tags em minúsculas sem acentos: `mascaras`, o país (`america`, `inglaterra`, `egito`, `quenia`, `australia`, `china`, `peru`) e o tipo (`cena`, `pnj`, `local`, `pista`, `handout`, `culto`, `ficha`, `guia`). Abra o painel **Tags** para ver contagens e clicar para filtrar.

### Propriedades (frontmatter)
Cada nota começa com `tipo`, `capitulo`, `tags` e `ref` (página do livro). PNJs têm também `papel` (aliado, adversário, neutro, cultista, vítima) e `local`. Você pode buscar e ordenar por essas propriedades no painel **Propriedades** nativo.

## O grafo
A **Visualização de grafo** (Ctrl/Cmd+G) mostra a teia de conexões. É útil para ver como um PNJ se liga a vários países.

> [!tip] Grafo filtrado por pasta
> O grafo inteiro fica poluído. Nas configurações do grafo (ícone de engrenagem), em **Filtros**, digite por exemplo `path:"12 América"` para ver só Nova York. Em **Grupos**, crie cores por pasta: `path:"13 Inglaterra"` em vermelho, `path:"14 Egito"` em amarelo, `path:"03 Cultos"` em roxo etc. Desmarque **Anexos** para esconder as imagens.
> Para preparar uma sessão, use o **grafo local** de uma cena (menu ⋯ da nota → *Abrir grafo local*) com profundidade 2: você vê tudo que está a dois passos daquela cena.

Outras ideias de filtro:
- `tag:#pista OR tag:#handout`: a malha de pistas da campanha (combine com [[Mapa de Pistas Global]]).
- `-path:_Anexos -path:_Modelos`: o vault sem imagens e modelos.

## Modelos (plugin principal "Modelos")
1. Em **Configurações → Plugins principais**, ative **Modelos** (*Templates*).
2. Em **Configurações → Modelos**, defina a pasta de modelos como `_Modelos`.
3. Numa nota nova, use o comando **Modelos: Inserir modelo** (ou o ícone na barra lateral) e escolha [[Modelo - Diário de Sessão]], [[Modelo - Cena]] ou [[Modelo - PNJ]].
4. As variáveis `{{title}}`, `{{date}}` e `{{time}}` são preenchidas automaticamente pelo plugin nativo.

Os arquivos [[Registro dos Investigadores]] e [[Rastreador de Pistas]] também estão em `_Modelos/`, mas são notas de uso direto: preencha-as durante a campanha (ou duplique-as se narrar para mais de um grupo).

## Imagens
- Handouts: `![[Documentos Carlyle - América 01.jpg]]`. Para mostrar aos jogadores, abra a imagem sozinha (clique com o botão direito → *Abrir em nova janela*) e compartilhe só essa janela.
- Retratos: `![[Erica Carlyle.jpg|220]]` (o número define a largura).
- Diagramas de pistas: cada hub embute o seu (ex.: `![[Diagrama de Pistas - Egito.jpg]]`).

> [!warning] Alguns handouts estão em inglês
> Na edição brasileira, os handouts [[Documentos Carlyle - A Expedição 02]] e [[Documentos Carlyle - A Expedição 03]] foram impressos com o texto original em inglês. As notas desses handouts trazem um resumo em português que você pode ler aos jogadores.

## Fluxo de uso recomendado
1. **Antes da campanha:** [[A Grande Conspiração]] → [[Linha do Tempo]] → [[Narrando a Campanha]] → [[Preparando-se para Jogar]].
2. **Antes de cada capítulo:** leia o hub (`País - Visão Geral`), o culto local e o diagrama de pistas.
3. **Antes de cada sessão:** use o [[00 Início#Checklist de sessão]].
4. **Na mesa:** deixe abertos o hub, a cena atual e a nota de Fichas, em abas fixadas.
5. **Depois:** diário de sessão, [[Registro dos Investigadores]] e [[Rastreador de Pistas]].
