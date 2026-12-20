# Dividir e delegar

Abrir quando: a tarefa tem mais de uma etapa, vai usar subagente ou Workflow, vai escolher modelo ou esforço por etapa, ou passa de uma janela de contexto.
Texto completo com as fontes: Craft, cap. 3 "Raciocínio e divisão da tarefa" (página 153577e1-3707-28c3-3a8c-fac10ee01341) e cap. 4 "Agentes" (página 049ba688-57a4-e798-36ca-ea6906f827c0).

## 1. Raciocínio e esforço

- Modelo com raciocínio embutido (Claude atual, série o e GPT-5): ligue o modo e ajuste o esforço; prefira instrução geral ("pense com cuidado") a um passo a passo escrito à mão (cap. 3 sec. 1).
- "Pense passo a passo" em modelo de raciocínio é desnecessário e pode atrapalhar; ganho medido marginal ou nulo (cap. 3 sec. 2).
- Para pensar menos, baixe o esforço primeiro; instrução no prompt reduz menos. No Claude Fable 5.2, "responda direto, sem deliberar" não impediu o pensamento a partir do esforço medium (cap. 3 sec. 1).
- Pensamento ligado em esforço baixo costuma render mais que pensamento desligado a custo parecido (Claude Opus 5) (cap. 3 sec. 1).
- Os nomes de esforço não equivalem entre modelos: o Opus 5.5 em medium igualou ou superou o Opus 5 em high; ajuste com teste nas suas avaliações (cap. 3 sec. 2).
- Não peça para o modelo copiar o raciocínio na resposta: pode ser recusado (reasoning_extraction). Para ver, use o resumo dos blocos de pensamento (cap. 3 sec. 2).
- Modelo sem raciocínio: peça as etapas antes da resposta; mandar "só a resposta, sem explicação" provavelmente piora (cap. 3 sec. 1). Ganho concentrado em matemática e lógica simbólica (cap. 3 sec. 1).
- Pensar mais não é sempre melhor: há tarefas em que alongar o raciocínio piora a acurácia, e em perguntas só de memória mais pensamento aumentou alucinações (cap. 3 sec. 2).
- O raciocínio exibido não é retrato fiel do que levou à resposta; não o trate como auditoria (cap. 3 sec. 2).

Prompt para modelo de raciocínio (cap. 3 sec. 2): objetivo, restrições, critério de sucesso e "continue até cumprir esses critérios"; sem "pense passo a passo"; esforço ajustado na chamada.

## 2. Encadear chamadas

- Vale quando a tarefa se parte em etapas fixas e conhecidas, ou quando o resultado do meio precisa ser visto e registrado (cap. 3 sec. 3).
- Entre etapas, ponha uma porta: checagem por código que barra a etapa seguinte se algo saiu errado (cap. 3 sec. 3).
- Comece pelo mais simples; sistemas em várias etapas trocam demora e custo por desempenho (cap. 3 sec. 3).
- Com raciocínio adaptativo e subagentes, o Claude já resolve sozinho a maior parte do raciocínio em várias etapas; cadeia explícita fica para inspecionar o meio ou impor estrutura fixa (cap. 3 sec. 3).
- Dividir mal propaga erro: decomposição errada, subtarefa errada e resumo final errado são três modos de falha (cap. 3 sec. 3).

Exemplo de cadeia (cap. 3 sec. 3):
```
Chamada 1: Liste os pontos principais do relatório em até 10 itens. Não escreva o resumo ainda.
Código confere: a lista tem no máximo 10 itens? Se não, repete a chamada 1.
Chamada 2: Com base só nesta lista, escreva um resumo de 200 palavras para a diretoria.
Chamada 3: Compare o resumo com o relatório original e aponte qualquer número que não aparece no original.
```

## 3. Autoconferência

- Ajuda quando existe algo concreto contra o que conferir: teste que roda, conta que fecha, critério escrito (cap. 3 sec. 4).
- Modelos acham mal os próprios erros de lógica, mas corrigem bem quando alguém aponta onde está o erro (cap. 3 sec. 4).
- Prefira critério verificável a "revise com cuidado"; se der para rodar algo, dê a ferramenta (cap. 3 sec. 4).
- Exemplo (cap. 3 sec. 4): "Antes de terminar, confira sua resposta contra estes critérios: (1) o código passa nos testes da pasta tests; (2) nenhuma função pública mudou de nome. Rode os testes e mostre a saída."
- Depende do modelo: no Claude Opus 5, instrução de conferir causa superverificação e deve sair; no Claude Sonnet 5.5 em esforço low, um parágrafo pedindo checagem resolveu relatos de "pronto" sem teste (cap. 3 sec. 4).
- Sem retorno externo, autocorreção em raciocínio tem pouco ganho ou piora (cap. 3 sec. 4).

## 4. Quando delegar

Delegar quando (cap. 4 sec. 3):
- trabalho grande, paralelo e independente, sem estado compartilhado;
- saída volumosa que poluiria o contexto principal;
- revisão por quem não viu o raciocínio que produziu o trabalho;
- uma parte deve ter menos poderes (revisor que só lê), com a trava aplicada pelo harness.

Não delegar quando (cap. 4 sec. 3; cap. 3 sec. 3):
- termina em poucas chamadas de ferramenta, é edição de um arquivo ou são passos em sequência;
- o objetivo é uma resposta mais inteligente: subagente é o mesmo modelo ou um menor;
- é para conferir o próprio trabalho no Opus 5;
- as partes dependem das decisões umas das outras.

Por que delegar funciona, quando funciona: paralelismo e compressão; cada subagente explora com dezenas de milhares de tokens e devolve 1 a 2 mil. O uso de tokens sozinho explicou 80% da variação de desempenho num teste de busca na web (cap. 4 sec. 3).

Custo: agentes cerca de 4 vezes os tokens de um chat; multiagente cerca de 15 vezes (cap. 4 sec. 3).

Escala proporcional (cap. 4 sec. 3):

| Tarefa | Agentes | Chamadas |
|---|---|---|
| Pergunta simples | 1 | 3 a 10 |
| Comparação | 2 a 4 subagentes | 10 a 15 cada |
| Pesquisa complexa | mais de 10 subagentes, responsabilidades divididas | — |

Modelos novos delegam até demais; a orientação mudou de "peça para delegar" para "diga quando não delegar". No Fable 5.2, uma descrição da ferramenta de subagente focada no custo reduziu à metade os subagentes criados (cap. 4 sec. 3).

Divisão por tipo de modelo (OpenAI): modelo de raciocínio planeja, modelos mais rápidos executam, quando velocidade e custo importam mais que acurácia perfeita (cap. 3 sec. 3). Qual modelo serve a uma etapa se decide com os mesmos casos rodados em cada opção (ver `medir.md`).

## 5. A encomenda

Os quatro itens que cada subagente precisa receber (cap. 4 sec. 3):
1. Objetivo, com o motivo.
2. Formato de saída.
3. Ferramentas e fontes a usar.
4. Limites claros: o que é dele e o que é de outro subagente.

Encomenda curta como "pesquise a falta de semicondutores" fez subagentes repetirem buscas e investigarem a crise errada (cap. 4 sec. 3).

Acrescentar (cap. 4 sec. 3): regra de esforço proporcional; pedido de resumo curto de volta; saída grande gravada em arquivo, devolvendo só o caminho (evita o telefone sem fio entre agentes).

Exemplo (cap. 4 sec. 3):
```
Objetivo: listar os ensaios randomizados de 2020 a 2026 sobre corticoide em pneumonia comunitária grave. Vai virar tabela de evidência para decidir protocolo, então precisão importa mais que quantidade.
Seu recorte: só ensaios randomizados. Revisões sistemáticas ficam com outro subagente; não as busque.
Fontes: PubMed primeiro; web só para achar o texto completo. Comece com buscas curtas e amplas, depois afunile.
Saída: até 15 linhas, uma por estudo (autor, ano, n, desfecho primário, resultado). Marque [SEM_FONTE] o que não conseguir confirmar. Pare em 15 chamadas de ferramenta.
```

## 6. Tarefa longa

Estado (cap. 4 sec. 5):
- Primeira sessão monta a estrutura: testes, script de ambiente, arquivo de progresso, lista de funcionalidades.
- Estado estruturado em JSON (o modelo altera JSON indevidamente menos que Markdown); notas livres em texto; git como diário.
- Uma funcionalidade por vez, com commit e nota de progresso ao fim de cada uma.
- Sessão nova: ver a pasta, ler progresso, testes e git log, rodar um teste de ponta a ponta antes de mexer.
- Se o harness compacta sozinho, diga isso ao modelo.

Quando parar (cap. 4 sec. 5):
- Condição de término explícita (frase ou teste que precisa passar) mais limite duro de turnos ou gasto.
- Obstáculo comum (erro, timeout, ferramenta falhando): diagnosticar e contornar. Bloqueio posto de propósito: não tocar, registrar e relatar.
- Relatório final legível por quem não viu: o que achou, o que fez, o que falta, nas primeiras frases.

Verificação (cap. 4 sec. 5):
- Checagem que devolve passou ou falhou: teste, código de saída de build, lint, script que compara com gabarito.
- Pedir evidência: o comando rodado e a saída.
- Proibir mexer no critério: "é inaceitável remover ou editar testes".
- Revisor separado, que não viu o raciocínio, confere contra a especificação e ignora estilo.

Persistência depende do modelo: "continue até terminar" mais causa trabalho excessivo nos modelos atuais da Anthropic, mas o Fable 5.2 em esforço baixo ou médio pede texto de persistência (cap. 4 sec. 5).

## 7. Autonomia e ações de risco

- Critério é reversibilidade e quem é afetado: ações locais e reversíveis liberadas; difíceis de desfazer, destrutivas ou visíveis a outros pedem confirmação (cap. 4 sec. 6).
- Liste os passos rotineiros que não precisam de aprovação; "aja com mais liberdade" é vago demais (cap. 4 sec. 6).
- Lista de aprovações específica: incluir "enviar mensagens a pessoas fora desta conversa" fez o modelo segurar cerca de metade dos pedidos rotineiros a colegas (cap. 4 sec. 6).
- Ao pedir confirmação, diga o comando exato e o que não terá volta (cap. 4 sec. 6).
- Obstáculo não vira atalho destrutivo: não pular checagens (--no-verify) nem descartar arquivos desconhecidos (cap. 4 sec. 6).
- Regra sem exceção sai do prompt e vai para hook ou regra deny; pedido no chat pode se perder na compactação (cap. 4 sec. 6).
- Quem pode mover dinheiro precisa de aprovação humana em cada chamada (cap. 4 sec. 6).
- Humano cansa: depois de muitos pedidos, aprova sem ler; reserve a aprovação para o irreversível (cap. 4 sec. 6). Isso não dispensa a amostra: antes de um lote, o dono vê 1 documento de amostra e aprova, porque o humano confere o corretor e só se escala depois que a nota automática concorda com a humana (cap. 5 sec. 1). É 1 pedido, não um por item.

## Onde as fontes discordam

| Tema | Lado A | Lado B | Fonte |
|---|---|---|---|
| Multiagente | Anthropic: +90,2% em pesquisa ampla, a 15 vezes o custo | Cognition e OpenAI: comece com um agente só | cap. 4 sec. discordâncias |
| Mandar verificar | Anthropic, guia geral: peça autoverificação | Anthropic, Opus 5: remova; causa verificação demais | cap. 3 sec. discordâncias; cap. 4 sec. discordâncias |
| Revisor subagente | Revisão por quem não viu o raciocínio é motivo para delegar | Opus 5: não use subagente para conferir o próprio trabalho | cap. 4 sec. 3; cap. 3 sec. 3 |
| Dividir a tarefa | Least-to-most e OpenAI GPT-5: dividir melhora | Anthropic: o modelo já faz quase tudo internamente | cap. 3 sec. discordâncias |
| Perguntar antes de supor | OpenAI GPT-5: decida e documente | Anthropic e Microsoft: política para dúvida; confirmação para o irreversível | cap. 4 sec. discordâncias |
