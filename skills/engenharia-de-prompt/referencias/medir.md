# Medir

Abrir quando: for testar um prompt ou encomenda antes do lote, comparar duas versões, escolher modelo ou esforço para uma etapa, ou migrar um prompt para outro modelo.
Texto completo com as fontes: Craft, cap. 5 "Medir e ajustar" (página ad99f58c-8c8f-cf18-17f6-f5629a280eda).

Regra-mãe: um prompt funciona quando passa num conjunto de casos reais, corrigidos por um critério escrito antes, rodados mais de uma vez. "Parece bom" é avaliação por impressão (cap. 5 resumo; cap. 5 sec. 1).

## 1. Critério de sucesso

- Escreva o que conta como acerto antes de mexer no prompt, em número e conferível. Exemplo da Anthropic: em vez de "respostas seguras", "menos de 0,1% de 10.000 respostas marcadas pelo filtro" (cap. 5 sec. 1).
- Testar só depois de lançar é avaliação por impressão (cap. 5 sec. 1).
- Boa tarefa de teste: dois especialistas chegariam sozinhos ao mesmo passou/falhou (cap. 5 sec. 1).

## 2. Corretor

Ordem de preferência das fabricantes (cap. 5 sec. 1):

| Corretor | Quando |
|---|---|
| Código (comparação exata, regra) | sempre que der: rápido, barato, reprodutível |
| Outro modelo (juiz) | quando a resposta é aberta; conferir antes de escalar |
| Humano | para conferir o juiz; antes de escalar um lote, o dono lê o documento da amostra |

Juiz-modelo (cap. 5 sec. 1):
- Rubrica detalhada; saída curta (CORRETO/INCORRETO ou nota curta); juiz pensa antes de dar a nota.
- Dê uma saída para não inventar: "se a informação não bastar, escreva INDETERMINADO".
- Comparar duas respostas lado a lado ou passa/não-passa é mais confiável.
- Só aumente a escala do juiz depois que ele concorda com a nota humana.
- Viés de posição: ao trocar a ordem das respostas, poucos juízes mantiveram o veredito; exemplos no prompt do juiz subiram a consistência de 65,0% para 77,5%.

Exemplo de prompt de corretor (cap. 5 sec. 1):
```
Avalie a resposta abaixo segundo a rubrica. Rubrica: a resposta cita a dose máxima diária e o ajuste renal; se faltar qualquer um dos dois, é incorreta. Pense primeiro, depois escreva só CORRETO ou INCORRETO na última linha. Se a informação não bastar para decidir, escreva INDETERMINADO.
```

Nota baixa pode ser defeito do teste: o Opus 4.5 tirou 42% no CORE-Bench até alguém achar correção rígida demais e tarefas ambíguas; depois, 95% (cap. 5 sec. 1).

Teste de mão única cria comportamento de mão única: testar só casos em que o agente deve buscar na web produz agente que busca para tudo. Inclua casos em que o comportamento não deve acontecer (cap. 5 sec. 1).

## 3. Quantos casos e quantas rodadas

- 20 a 50 tarefas tiradas de falhas reais são um bom começo: no início cada mudança tem efeito grande (cap. 5 sec. 1).
- Para diferenças de poucos pontos, precisa de centenas de casos ou de várias rodadas por caso (cap. 5 sec. 1).
- Compare duas versões caso a caso (diferença pareada), não só pela média (cap. 5 sec. 1).
- Rodar cada caso várias vezes reduz o ruído: com 198 questões, passar de 1 para 10 rodadas baixou a menor diferença detectável de 13,2% para 7,5% (cap. 5 sec. 1).
- Com menos de algumas centenas de casos, a margem de erro calculada do jeito habitual sai pequena demais (cap. 5 sec. 1).
- pass@k = acertou ao menos uma vez em k; pass^k = acertou todas as k. Para agente que precisa acertar sempre, use pass^k (cap. 5 sec. 1).

## 4. Sensibilidade à forma

- Trocar forma sem mudar sentido mexe na nota: até 76 pontos em modelo aberto, mediana de 6,4 a 7,5 pontos; ordem dos exemplos de menos de 50% a mais de 90% (cap. 5 sec. 2).
- Escreva 3 a 10 variantes que digam a mesma coisa e rode todas nos mesmos casos; relate a faixa (pior e melhor), não um número (cap. 5 sec. 2).
- Faixa larga: o problema é o modelo ou a tarefa, não a redação. Faixa estreita: pare de polir (cap. 5 sec. 2).
- Mude uma coisa por vez (cap. 5 sec. 2).
- Modelos grandes e recentes são mais estáveis à forma; a variação de uma rodada para outra não diminui com o tamanho e se resolve com repetição (cap. 5 sec. 2).

## 5. Trocar de modelo

- O melhor formato de um modelo pouco prevê o do outro, até na mesma família; prompt otimizado para um tamanho perdeu até 50 a 70% em outro (cap. 5 sec. 3).
- Técnica ligada a um modelo vale como medida nele; confira nos seus testes antes de ir para outro (cap. 5 sec. 3).

Ordem da migração (cap. 5 sec. 3):
1. Rode o conjunto de testes atual no modelo novo, sem mudar nada.
2. Refaça a escolha de esforço; não copie a do modelo antigo.
3. Marque no prompt, nas notas e na memória o que foi remendo para o modelo anterior; teste tirar cada remendo.
4. Rode as tarefas mais longas e anote onde o modelo novo falha.
5. Uma correção por vez; meça efeito e custo em tokens.

Pedido para achar remendos (cap. 5 sec. 3): "Abaixo está um prompt de sistema escrito para outro modelo. Liste as frases que parecem remendos de comportamento (pensar menos, ser mais minucioso, evitar listas, nunca fazer algo). Para cada uma, diga que comportamento ela tentava corrigir. Não reescreva o prompt." A lista é hipótese; a nota dos testes decide.

Atualização menor (Fable 5 para 5.1, Sonnet 5 para 5.5): a Anthropic diz que os prompts "devem funcionar bem"; sem medição independente (cap. 5 sec. 3).

## 6. O ciclo de iteração

1. Ler falhas: cerca de 50 respostas que falharam, um rótulo curto por erro, rótulos agrupados em categorias (cap. 5 sec. 4).
2. Medir: categorias viram casos de teste e corretores (cap. 5 sec. 4).
3. Mudar uma coisa por vez e comparar nos mesmos casos; medir também o custo em tokens (cap. 5 sec. 4).
4. Toda falha nova vira caso de teste (cap. 5 sec. 4).

Pedido de ajuda para a etapa 1 (cap. 5 sec. 4): "Seguem 50 respostas que reprovaram, cada uma com a entrada e o motivo. Agrupe em no máximo 6 tipos de erro. Para cada tipo, dê a contagem e dois exemplos. Não proponha correções ainda."

Otimização automática (cap. 5 sec. 4): supera o prompt humano nos relatos dos autores, mas o otimizador erra a causa do erro, pode escolher texto sem gramática e otimiza o teste, não o objetivo. Separe casos de desenvolvimento e casos de teste. Humano mais automação foi o melhor caminho no estudo de caso.

## Onde as fontes discordam

| Tema | Um lado | Outro lado | Fonte |
|---|---|---|---|
| Quantos casos | Anthropic: 20 a 50 bastam para começar | Abaixo de algumas centenas, a margem de erro habitual sai pequena demais | cap. 5 sec. discordâncias |
| Volume ou qualidade | Mais casos com correção automática | Juiz automático precisa ser calibrado contra humanos antes | cap. 5 sec. discordâncias |
| Peso da forma | Formato muda dezenas de pontos | Em modelos grandes e recentes o efeito médio é pequeno | cap. 5 sec. discordâncias |
| Migração | Prompts antigos devem funcionar em versões menores | Prompt otimizado perde muito em outro modelo | cap. 5 sec. discordâncias |
