# Agentes UGC — Geração de Prompts (Image + Take)

Agentes de prompt para geração de vídeos UGC (estilo TikTok/Reels) usados nas campanhas
de topo de funil no Facebook. Cada agente gera pares de prompt **IMAGE** (imagem estática)
e **TAKE** (animação Veo/Flow) por cena, seguindo regras fixas de persona, cenário,
copy e anti-bloqueio de conteúdo.

## Estrutura

| Pasta | Nicho | Mecanismo | Persona narradora |
|---|---|---|---|
| [`ed-mens-wellness/`](./ed-mens-wellness) | Disfunção erétil / men's wellness | Honey Trick, Vick Trick, Horse Gelatin, Custom | Homem 55-80 ou Mulher jovem 20-24 |
| [`wl-weight-loss/`](./wl-weight-loss) | Emagrecimento | Pink Gelatin Trick | Mulher 55-80 (+ persona "before" em vídeos Before/After) |

## Como usar

1. Abra o `.md` do agente correspondente ao nicho da campanha.
2. Cole o conteúdo como prompt de sistema na ferramenta de geração (Claude, etc.).
3. Siga o fluxo do próprio agente: modo de copy (pronta ou gerada) → coleta de
   informações → confirmação da quebra em cenas → geração de IMAGE + TAKE.

## Regras gerais entre os dois agentes

- Vídeo final: 32-48s, 4-6 cenas de ~8s.
- Estética: iPhone front camera (grain, soft focus, distorção de lente, sem "cinematic"/"studio"/"4K").
- Persona sempre descrita por completo em cada cena (nunca "the same man/woman").
- Regras anti-glitch (dez dedos, sem membros extras) e anti-bloqueio (objetos sempre
  horizontais/estáticos quando sugestivos) em todo IMAGE e TAKE.
- Copy nunca revela a receita completa nem avisa que está escondendo algo (curiosity gap).
