# Escolher o contexto

Abrir quando: o prompt vai levar documento, arquivo, histórico, resultado de busca ou material de consulta.
Texto completo com as fontes: Craft, cap. 2 "Contexto" (página 9691c10c-c904-22a2-d33e-7ff7ab0176e9).

Regra-mãe: dê o menor conjunto de informação relevante que resolve a tarefa, não tudo o que cabe (cap. 2 resumo). Mínimo não quer dizer curto: o agente ainda precisa de informação suficiente logo de início (cap. 2 sec. 1).

## 1. Quanto contexto

- Todo estudo lido mediu queda de desempenho quando a entrada cresce, mesmo bem abaixo do limite anunciado (cap. 2 resumo):
  - 18 modelos: desempenho cai com o tamanho em todos os experimentos (cap. 2 sec. 1).
  - Mesma pergunta com histórico inteiro (~113 mil tokens) contra só o trecho relevante (~300 tokens): bem melhor com o trecho, em todos os modelos (cap. 2 sec. 1).
  - Queda de 13,9% a 85% com o aumento do tamanho, mesmo com recuperação perfeita da evidência (cap. 2 sec. 1).
- Distrator (trecho do mesmo assunto que quase responde) piora mais que texto sem relação; 1 distrator já piora, 4 pioram mais (cap. 2 sec. 1).
- Se você já sabe onde está a resposta, mande o trecho, não o arquivo inteiro (cap. 2 sec. 1).
- Em agente, carregue "na hora": guarde referências (caminho de arquivo, link) e deixe o agente abrir o conteúdo por ferramenta quando precisar (cap. 2 sec. 1).
- Em tarefa longa: compactar o histórico, anotar progresso em arquivo fora da janela, ou delegar a subagentes que devolvem só um resumo (cap. 2 sec. 1).

Exemplo de trecho focado (cap. 2 sec. 1): "Abaixo está só a parte do prontuário de 12 a 14/out. Responda apenas com base nela: qual foi a última mudança na prescrição de noradrenalina?"

## 2. Posição

1. Documentos longos (20 mil tokens ou mais) no topo (cap. 2 sec. 2).
2. Cada documento em etiqueta, com fonte e conteúdo separados (cap. 2 sec. 2).
3. Pergunta e instruções no fim, depois de uma frase de ligação como "Com base nas informações acima..." (cap. 2 sec. 2).
4. Regra que não pode se perder: no começo e no fim (cap. 2 sec. 2).

Exemplo (cap. 2 sec. 2):
```
<documentos>
  <documento indice=1> <fonte>laudo_tc_14out.txt</fonte> <conteudo> ... </conteudo> </documento>
</documentos>
Com base nos documentos acima, liste as alterações novas entre os laudos. Use apenas o que está escrito neles.
```

Posição não salva de tamanho: houve queda mesmo com toda a evidência logo antes da pergunta (cap. 2 sec. 2).

## 3. Citações e recuperação

- Peça os trechos literais primeiro, numerados; depois a análise citando os números; sem trecho relevante, a resposta diz isso (cap. 2 sec. 3).
- Depois de escrever, peça a verificação: para cada afirmação, achar o trecho que a sustenta; sem trecho, retirar (cap. 2 sec. 3).
- Recitar a evidência antes de resolver transforma tarefa longa em curta (cap. 2 sec. 3).
- Recupere poucos trechos bons e reordene por relevância; passar de 20 para 50 documentos quase não melhorou (cap. 2 sec. 3).
- Citação não garante verdade: até os melhores modelos deixaram de sustentar a citação 50% das vezes num conjunto; conferir o trecho continua sendo trabalho de quem recebe (cap. 2 sec. 3).
- A função Citations do Claude devolve trecho e posição, mas não funciona junto com saída estruturada (cap. 2 sec. 3).

Exemplo (cap. 2 sec. 3):
```
<diretriz> ... </diretriz>
1. Copie, entre <trechos>, as frases exatas da diretriz sobre meta de PAM no choque séptico, numeradas. Se não houver, escreva "Nenhum trecho relevante".
2. Com base só nesses trechos, responda, citando o número do trecho em cada afirmação.
3. Releia cada afirmação. Se não achar trecho que a sustente, apague a afirmação.
```

## 4. Alucinação e consistência

Contra alucinação (recomendações da Anthropic, sem número publicado; reduzem, não eliminam) (cap. 2 sec. 4):
- Autorize "não sei" explicitamente.
- Restrinja aos documentos dados, não ao conhecimento geral.
- Verifique cada afirmação com trecho.
- Rode o mesmo prompt várias vezes e compare; divergência pode indicar alucinação.
- Em código: nunca opinar sobre arquivo que não foi aberto.

Frase de recusa pronta (cap. 2 sec. 4): "Responda só com base nos documentos em `<documentos>`. Se a resposta não estiver neles, escreva exatamente: 'Não encontrei essa informação nos documentos.'"

Restringir ao documento atrapalha quando a tarefa precisa ligar conceitos que não estão escritos; a OpenAI oferece o modo misto (contexto por padrão, conhecimento próprio só quando necessário e com confiança) (cap. 2 sec. 4).

Para respostas parecidas entre si (cap. 2 sec. 4): formato de saída preciso; exemplos do formato (mais eficazes que instrução abstrata), poucos, variados e canônicos; base fixa de consulta; tarefa complexa dividida em subtarefas; papel e cenários fixados no prompt de sistema.

## Onde as fontes discordam

| Ponto | Lado A | Lado B | Fonte |
|---|---|---|---|
| Onde pôr a pergunta | Anthropic e Google: no fim | OpenAI GPT-4.1: nas duas pontas; se uma, antes | cap. 2 sec. discordâncias |
| Quanto contexto | Anthropic: menor conjunto de alto sinal | Google: janela grande convida a dar tudo de uma vez | cap. 2 sec. discordâncias |
| Efeito de posição | Curva em U forte (2023) | Sem variação numa busca simples (2025) | cap. 2 sec. discordâncias |
| Abster-se | Menos alucinação | Nota menor em histórico longo, pela mesma abstenção | cap. 2 sec. discordâncias |
