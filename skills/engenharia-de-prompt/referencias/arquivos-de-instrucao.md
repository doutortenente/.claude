# Arquivos de instrução

Abrir quando: for escrever ou revisar prompt de sistema, CLAUDE.md, AGENTS.md, skill (SKILL.md e description), nota de memória ou descrição de ferramenta.
Texto completo com as fontes: Craft, cap. 4 "Agentes" (página 049ba688-57a4-e798-36ca-ea6906f827c0).

Regra-mãe: num agente, o prompt vira o ambiente de trabalho; prompt de sistema, descrições de ferramenta, encomendas, arquivos de instrução e notas competem pela mesma atenção (cap. 4 resumo).

## 1. Prompt de sistema

O que pôr (cap. 4 sec. 1):
- Papel e objetivo: o que o agente é e o resultado esperado num pedido típico.
- Limites: o que ele não deve fazer.
- Política para dúvida: o que fazer quando falta informação ou o pedido está fora do escopo.
- Orientação de ferramentas e formato de saída, em seções separadas por títulos ou etiquetas.
- Como o produto se comporta (ex.: edições aparecem como propostas que o usuário pode rejeitar).

Nível de detalhe ("altitude") (cap. 4 sec. 1):
- Nem árvore de se-então rígida, que quebra no primeiro caso imprevisto, nem orientação vaga que supõe contexto que o modelo não tem: heurísticas.
- Comece com prompt mínimo no melhor modelo disponível e acrescente instruções e exemplos conforme as falhas observadas. Mínimo não quer dizer curto.
- Regra contraditória custa caro: o modelo gasta raciocínio tentando conciliá-la.
- Ênfase depende da geração: lembretes enfáticos ajudaram o GPT-4.1; nos modelos novos, linguagem agressiva faz a ferramenta disparar demais e "seja MINUCIOSO" levou a buscas repetidas.
- O prompt de sistema influencia, mas não garante; regra sem exceção vai para trava no programa (seção 4).

Exemplo (cap. 4 sec. 1):
```
Você é o agente de triagem de chamados do time de TI. Seu objetivo é resolver o chamado ou encaminhá-lo com diagnóstico pronto.
Pode ler logs e consultar a base de conhecimento sem pedir licença. Antes de reiniciar um serviço ou alterar uma conta, pergunte.
Se faltar informação para decidir, use as ferramentas para buscá-la antes de perguntar. Se o pedido não for de TI, diga isso em uma frase e encerre.
Termine com: o que encontrou, o que fez, o que falta.
```

## 2. Descrição de ferramenta

A descrição é prompt: decide se o agente chama a ferramenta, responde de memória ou pergunta (cap. 4 sec. 2).

- Escreva como para um funcionário novo: formato de consulta, termos do domínio, relação entre recursos (cap. 4 sec. 2).
- Nomes de parâmetro sem ambiguidade: user_id, não user (cap. 4 sec. 2).
- À prova de erro: mude a ferramenta para que o erro fique difícil; exigir caminho absoluto resolveu erros de caminho relativo (cap. 4 sec. 2).
- Poucas ferramentas, de propósito distinto; o problema é sobreposição, não número. Se um engenheiro não sabe qual usar, o agente também não (cap. 4 sec. 2).
- Prefixos por serviço quando há muitas (asana_search, jira_search); efeito varia por modelo, decida por teste (cap. 4 sec. 2).
- Resposta enxuta: nomes em vez de identificadores crípticos, paginação e filtros com padrão, erro que diga o que corrigir (cap. 4 sec. 2).
- Ação de risco: diga na descrição quando pedir confirmação (cap. 4 sec. 2).
- Exemplos de uso: Anthropic põe na descrição; OpenAI põe numa seção # Examples do prompt de sistema; sem medição comparando (cap. 4 sec. 2).

Exemplo (cap. 4 sec. 2):
```
Nome: search_patient_notes
Descrição: Busca trechos de evoluções clínicas de UM paciente por palavra-chave. Use quando precisar de um dado específico (ex.: última creatinina citada em texto). Não use para exames estruturados: para isso existe get_lab_results. Devolve no máximo 20 trechos, mais recentes primeiro; use since para restringir a data.
Parâmetros: patient_id (texto, obrigatório), query (texto, 1 a 5 palavras), since (data AAAA-MM-DD, opcional).
```

## 3. CLAUDE.md, skills e memória

O que entra no CLAUDE.md (cap. 4 sec. 4):
- Só o que o agente não acharia lendo o projeto ou levaria tempo redescobrindo. Teste: ele acharia isso lendo o código? Ele iria procurar? Se as duas respostas são sim, fica de fora.
- Entra: comandos exatos de teste, tipos e lint; armadilhas; decisões que não estão no repositório; o que já foi corrigido duas vezes.
- Não entra: arquitetura e mapa de pastas.
- Até 200 linhas no CLAUDE.md.
- Regra de uma parte do código: arquivo de regra com filtro de caminho.
- Procedimento da equipe (release, runbook): skill, não CLAUDE.md.

Skill (cap. 4 sec. 4):
- O agente vê em toda sessão só nome e descrição; o corpo é lido quando a tarefa pede.
- Descrição em terceira pessoa, dizendo o que faz e quando usar; é a única parte lida para decidir se a skill entra.
- Corpo até 500 linhas; o resto em arquivos de referência a um nível de distância.
- Skill com efeito colateral (publicar, enviar): só o usuário inicia (disable-model-invocation).
- Skills curadas por humanos subiram a aprovação média de 33,9% para 50,5%; skills focadas, com até três módulos, foram melhores que pacotes grandes; skills geradas pelo próprio agente deram pouco benefício com custo maior.

Sinais de que a linha está no lugar errado (cap. 4 sec. 4):
- Você repete ÊNFASE e o agente ainda ignora: arquivo longo demais, ou a regra não tem exceção e deve virar hook.

Manutenção (cap. 4 sec. 4):
- Limpe notas e regras antigas: cautelas acumuladas na memória ("nunca tente de novo") continuam sendo seguidas depois de perderem o motivo.
- Agentes seguem instrução desatualizada quando relevante, mesmo com a informação certa em outro lugar, e nenhum consertou o arquivo.
- Arquivo gerado pelo agente (/init) é ponto de partida; o trabalho depois é quase só remover linhas.

O que foi medido (cap. 4 sec. 4): com arquivos de contexto, a taxa de sucesso não melhorou em geral e o custo subiu mais de 20%; as instruções foram seguidas (uv citado: 1,6 uso por tarefa; não citado: menos de 0,01). Com AGENTS.md, tempo mediano 28,64% menor e 16,58% menos tokens de saída, conclusão comparável.

## 4. Trava fora do prompt

- Prompt, CLAUDE.md e skill são não determinísticos: o modelo decide se segue. Hook, regra deny e configuração gerenciada são determinísticos: o harness aplica sempre (cap. 4 sec. 6).
- Pedido no chat ("não faça push até eu revisar") pode se perder na compactação; o que importa vai numa regra de bloqueio (cap. 4 sec. 6).
- Exemplo (cap. 4 sec. 6): no prompt, "Peça confirmação antes de: apagar arquivo ou branch, git push, comando em banco de produção, enviar mensagem a terceiros. Ao pedir, diga o comando exato e o que não terá volta."; no settings.json, deny para .env e secrets/ e ask para git push.

## Onde as fontes discordam

| Tema | Lado A | Lado B | Fonte |
|---|---|---|---|
| Arquivo de instrução | Fabricantes recomendam e oferecem gerador | Sem ganho de acerto em estudos independentes; ganho de tempo em um | cap. 4 sec. discordâncias |
| Exemplos de ferramenta | Anthropic: na descrição | OpenAI: no prompt de sistema | cap. 4 sec. discordâncias |
| Ênfase e persistência | OpenAI GPT-4.1: lembretes enfáticos, quase +20% | Anthropic e Cursor: ênfase causa uso excessivo nos modelos atuais | cap. 4 sec. discordâncias |
