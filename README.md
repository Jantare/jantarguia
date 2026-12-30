# Jantar Guia

Guia de Tibia por vocação e level: qual equipamento usar, qual monstro dropa, chance de drop e NPC que vende.

## Onde ficam as informações

| Arquivo | O que tem |
|---|---|
| `data/site.json` | Nome do site, criador, link do canal, código de streamer e lista de servidores |
| `data/tibia.json` | Base do Tibia: itens por vocação e faixa de level (8 a 600), monstros e bosses, chances de drop, NPCs e quests |
| `data/rotas.json` | Rota passo a passo por vocação: resumo, objetivo, hunts, magias (level, palavras, preço, NPC), quests e treino de cada faixa. Gerado por `rotas.py` |

O visual fica em `index.html` e `assets/`. Para atualizar o guia, só os arquivos de `data/` mudam.

## Fonte dos dados

Drops, XP, vida, level dos itens e NPCs vêm da base de dados do [Canary (OpenTibiaBR)](https://github.com/opentibiabr/canary), que espelha o Tibia 15.x. Tibia é marca da CipSoft GmbH; este é um site de fã.

### Depois de mudar o visual

Quando `assets/app.js` ou `assets/style.css` mudarem, troque o número `?v=` desses dois arquivos no `index.html` (ex.: a data e a hora). Isso faz o navegador de quem já visitou o site baixar a versão nova.
