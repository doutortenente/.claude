# Escrever o prompt

Abrir quando: for redigir a instrução, a estrutura, o formato de saída, os exemplos ou o papel de qualquer prompt.
Texto completo com as fontes: Craft, cap. 1 "Escrita da instrução" (página 5ddf07cf-3f8a-0741-154b-4e3ee57d3265) e cap. 7 "O curso da Anthropic" (página c422bd80-abeb-113e-6960-20a542d76662).

Teste de partida: mostre o prompt a um colega sem contexto; se ele se confundiria, o modelo também (cap. 1 sec. 1; cap. 7 sec. 2).

## 1. Clareza e motivo

- Diga o resultado com critério conferível: "3 a 5 frases", não "curto". Evite "muito", "pouco", "longo" (cap. 1 sec. 1).
- Explique o motivo de cada regra. Exemplo da Anthropic: em vez de "nunca use reticências", dizer que o texto vai para um sintetizador de voz que não sabe pronunciá-las (cap. 1 sec. 1).
- Diga o que fazer em vez de só o que evitar. Proibição pode ficar, mas não sozinha (cap. 1 sec. 1).
- Nomeie a exceção. "Peça aprovação antes de apagar arquivos" em vez de "nunca apague arquivos": o Claude Fable 5.2 trata "never" como absoluto (cap. 1 sec. 1).
- Regras em cascata: escreva como árvore de decisão (se... senão se... senão), não como regras soltas que se contradizem (cap. 1 sec. 1).
- Regra do tipo "sempre faça X" precisa de saída: "você deve chamar uma ferramenta antes de responder" pode fazer o modelo inventar os dados da chamada; acrescente "se faltar informação, pergunte" (cap. 1 sec. 1).
- Quer mais que o mínimo? Peça explicitamente (cap. 7 sec. 2).
- Modelos novos seguem ao pé da letra; instrução vaga ou contraditória custa mais no GPT-5, porque o modelo gasta raciocínio tentando conciliá-la (cap. 1 sec. 1).

## 2. Ênfase, tom e incentivos

- Tire CRITICAL, MUST e maiúsculas escritos para modelos antigos: nos Claude Opus 4.5 e 4.6 eles fazem a ferramenta disparar demais (cap. 1 sec. 1; cap. 7 sec. 2).
- Gorjeta, ameaça e apelo emocional não melhoraram a média nos modelos testados; por pergunta, variaram de +36 a -35 pontos sem direção previsível (cap. 1 sec. 5).
- Educação: estudos se contradizem (rude piora; rude melhora no GPT-4o; efeito pequeno). Não use tom como alavanca (cap. 1 sec. 5).

## 3. Papel

- Uma frase de papel no prompt de sistema muda foco e tom (cap. 1 sec. 5; cap. 7 sec. 3).
- Papel de especialista não melhorou acurácia em 162 papéis e em 6 modelos; papel de leigo piorou; papel fora da área gerou recusas (cap. 1 sec. 5).
- Escreva o papel útil: para quem é a resposta e o que priorizar. Exemplo: "Você revisa protocolos de sepse para residentes de UTI. Cite a diretriz de cada recomendação e diga quando a evidência for fraca." Promessa de competência ("o maior especialista do mundo") não acrescenta informação (cap. 1 sec. 5).

## 4. Estrutura: delimitadores e ordem

- Separe ordem, dado e exemplo com marcas visíveis: etiquetas XML ou títulos Markdown. Um só estilo por prompt; nomes de etiqueta consistentes (cap. 1 sec. 2).
- O modelo precisa saber onde a variável começa e termina; no exemplo do curso, "Yo Claude" dentro do e-mail virou destinatário (cap. 7 sec. 4).
- Esqueleto em que os guias concordam (cap. 1 sec. 2):
  ```
  <papel> uma frase: quem responde e para quem </papel>
  <regras> o que fazer, com o motivo de cada regra </regras>
  <exemplos> 3 a 5 casos, cada um em <exemplo> </exemplos>
  <documentos> textos longos, cada um com fonte </documentos>
  Tarefa por último: "Com base nos documentos acima, ..."
  ```
- Texto longo (20 mil tokens ou mais) vai em cima, pergunta embaixo; a Anthropic relata até 30% de melhora "em testes", sem método publicado (cap. 1 sec. 2).
- Regra longe da pergunta: repita a essencial no fim. No GPT-4.1, instrução no começo e no fim foi melhor; regras em conflito: vale a mais perto do fim (cap. 1 sec. 2).
- O que se repete entre chamadas (regras, exemplos, material fixo) vai antes da entrada que muda, para aproveitar o cache (cap. 1 sec. 2).
- JSON foi "particularmente mal" para embrulhar documentos longos no GPT-4.1; documentos cheios de XML enfraquecem delimitador XML (cap. 1 sec. 2).
- Formatação mexe no resultado: até 76 pontos no LLaMA-2-13B só trocando forma; não há formato ótimo universal (cap. 1 sec. 2).

## 5. Formato de saída

Pedir:
- Descreva e mostre o molde da resposta (cap. 1 sec. 3).
- Formato pelo positivo: "escreva em parágrafos corridos" em vez de "não use Markdown". Tirar Markdown do prompt reduz Markdown na saída (cap. 1 sec. 3).
- Parte em prosa dentro de uma etiqueta facilita recortar depois (cap. 1 sec. 3; cap. 7 sec. 5).
- Nota ou classificação: escala em palavras, convertida em número depois; peça só os campos necessários (cap. 1 sec. 3).
- Sem prefill: a partir do Claude 4.6 devolve erro 400. Use instrução direta no prompt de sistema, saída dentro de etiqueta ou corte por código (cap. 1 sec. 3; cap. 7 sec. 5).

Garantir, quando um programa lê a saída:
- Saída estruturada (structured outputs) ou ferramenta com lista fechada de valores para classificação (cap. 1 sec. 3).
- Valide mesmo assim: recusa, resposta cortada e regra de negócio continuam por sua conta (cap. 1 sec. 3).
- Campo de raciocínio antes do campo da resposta; resposta antes do raciocínio derrubou o desempenho, mais em modelos pequenos (cap. 1 sec. 3).
- No Claude Sonnet 5.5 com saída estruturada o modelo só raciocina no pensamento interno; em tarefa com conta, peça "Think the problem through before you answer." ou suba o esforço (cap. 1 sec. 3).

## 6. Exemplos

- Exemplos estão entre as formas mais confiáveis de dirigir formato, tom e estrutura (cap. 1 sec. 4; cap. 7 sec. 7).
- Quantos: Anthropic 3 a 5; Google manda sempre e testar o número; OpenAI manda começar sem e acrescentar se não funcionar (cap. 1 sec. 4).
- Quais: parecidos com o caso real, variados, cobrindo casos de borda; mesma estrutura em todos; rótulos equilibrados (cap. 1 sec. 4).
- Separados das regras por etiqueta (cap. 1 sec. 4).
- Toda regra que o exemplo demonstra também escrita nas regras (cap. 1 sec. 4).
- O exemplo vira regra: com 2 linhas no exemplo, espere respostas de 2 linhas. Varie o que não é regra (assunto, tamanho, ordem dos rótulos) e mande variar frases (cap. 1 sec. 4).
- A ordem dos exemplos levou a acurácia de menos de 50% a mais de 90% em algumas tarefas (cap. 1 sec. 4).
- Mais exemplos sem cuidar da qualidade não melhorou de forma consistente (cap. 7 sec. 7).
- Exemplo trabalhado (problema, método, resposta) molda também o raciocínio interno (cap. 7 sec. 7).

## 7. Molde de prompt complexo (curso, atualizado)

Ordem do curso, com o que mudou (cap. 7 sec. 9): contexto e papel; tom; regras com a saída para quando não souber; exemplos em etiqueta; dados em etiquetas; a tarefa repetida perto do fim; formato da saída. Dois elementos saíram: "pense antes" virou pensamento nativo regulado por esforço, e prefill dá erro. Método do curso: comece com muitos elementos, faça funcionar, depois enxugue; nem todo prompt precisa de todos (cap. 7 sec. 9).

## Onde as fontes discordam

| Tema | Posições | Fonte |
|---|---|---|
| Onde pôr a instrução | Anthropic e Google: documento em cima, pergunta no fim. OpenAI GPT-4.1: começo e fim; se uma vez, em cima. Microsoft: ordem não mudou a resposta com GPT-4 | cap. 1 sec. 6 |
| Exemplos | Anthropic 3 a 5; OpenAI começar sem; Google sempre | cap. 1 sec. 6 |
| Papel | Fabricantes recomendam; estudos não acham ganho de acerto | cap. 1 sec. discordâncias |
| Formato de saída | Perda de raciocínio com formato imposto; some com modelos fechados recentes ou com raciocínio antes da resposta | cap. 1 sec. discordâncias |

Uma técnica citada para um modelo vale como medida naquele modelo; reconfira nos seus testes antes de usar em outro (cap. 1 sec. 6).
