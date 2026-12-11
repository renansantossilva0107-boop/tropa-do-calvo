# Tropa do Calvo — nova fonte + bordões (design curto)

## Por quê
O site parece genérico: serviria para qualquer clã. Quem vai abrir é a própria galera, então pode (e deve) ter a voz e as piadas internas da Tropa.

## Objetivo
- Trocar a tipografia por algo com personalidade.
- Fazer os bordões da Tropa aparecerem onde cabem naturalmente.

## Não-objetivos / o que seria fracasso
- Nada de "fantasia" temática (site fingindo ser telejornal, notícias inventadas). O usuário achou isso forçado.
- Não atribuir bordões a pessoas específicas sem confirmação. Eles aparecem como bordões da Tropa.
- Não mudar cores, estrutura das seções nem as correções recentes (quiz, menu mobile, acessibilidade).

## Abordagens consideradas
1. **Editar o `index.html` no lugar** — escolhida. Site é um arquivo só; mudança é de fonte e texto; o git guarda a versão anterior.
2. Cópia `index-novo.html` para comparar — descartada: dois arquivos para manter.
3. Refazer do zero — descartada: perderia as correções recentes.

## Decidido com o usuário
- Visual de hoje mantido (preto `#0b0d0b` + verde-limão `#c9fb45`).
- Títulos em **Unbounded** (800/900); textos em **Manrope**.
- Bordões: "a informação que chega", "oh jogadaa", "FUUUUUUUU" (assoprar de estresse).

## Onde os bordões entram (proposta aprovada na conversa)
- Topo: linha acima do título → "A informação que chega é..."; título continua "Calvo na cabeça. Tropa no coração."
- Cartão torto no topo: "FUUUUUUU — o som oficial de quando o jogo dá ruim".
- Faixa verde (ticker): incluir "OH JOGADAA" e "FUUUUUUUUUU" junto com "Sem caô", "Só resenha".

## Calls do builder (minhas, podem ser corrigidas)
- Unbounded é bem mais larga que Barlow Condensed: reduzir tamanhos de títulos (h1, h2, crestmark "TC", cards) para não estourar, especialmente no celular; tirar `letter-spacing` negativo forte.
- Textos que estavam em Barlow Condensed (rótulos, número dos cards, tags de jogos, citação do manifesto) passam para Unbounded em tamanho menor.
- O cartão "FUUUU" substitui o selo atual "⚡ Sem cabelo, com presença" na arte do topo (mesma posição), para não poluir.
- Frases individuais nos cards da galera ficam de fora até o usuário dizer de quem é cada bordão.
