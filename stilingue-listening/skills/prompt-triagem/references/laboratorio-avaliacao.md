# Laboratório de avaliação e Criador de Prompt

Referência da `main` do `se-triagem` na revisão `3843851` (01/12/2026). A skill não depende do repositório durante a execução. Se a interface ou o contrato disponível diferirem, confirme as diferenças antes de orientar o cadastro; não suponha integração que não exista.

## Entrega e uso

Entregue um único prompt autocontido, editável e alinhado à estrutura compilada pelo Criador de Prompt: identidade, diretrizes gerais, blocos ordenados, regras com intenção/exemplos/não confundir/classificação, fallback geral, formato JSON e checklist. Siga o [molde de classificação](./contrato-triagem.md#molde-para-gerar-o-texto-final). Produza separadamente casos individuais de teste.

O caminho mais direto e seguro para o trial é colar o prompt inteiro em **Avaliação → Prompt de teste (em memória)**. Esse campo e os resultados das execuções ficam em memória; os casos cadastrados são salvos para o cliente. A avaliação testa a LLM e a saída parseada, não configura o prompt de produção nem executa anotações ou respostas no SmartCare. Não afirme que o prompt ativo ou os casos foram salvos ou executados pela skill.

O Criador de Prompt é um editor estruturado. A interface consultada não oferece importar um prompt textual ou um lote de casos. Os campos podem ser preenchidos manualmente ou o rascunho pode ser salvo pela opção local autorizada abaixo; não apresente o JSON interno como função de importação nem prometa criar dados via MCP Stilingue. O botão **Concluir e aplicar na Avaliação** compila o rascunho e coloca o resultado no campo de teste; isso não publica a configuração do cliente.

## Salvar rascunho no Supabase da aplicação

Ofereça essa opção sempre depois da revisão das regras; a execução é opcional e exige resposta afirmativa explícita. Ela requer uma sessão local com acesso autorizado ao Supabase da aplicação triagem, configurado pelo usuário por mecanismo seguro. O servidor pode ser local ou remoto: confirme o ambiente e o projeto, sem presumir que o projeto vinculado ao diretório atual seja o correto. Não peça, mostre ou registre chaves, tokens, senhas ou strings de conexão no chat, no prompt ou nos artefatos. Se não houver ferramenta, permissão ou acesso, não contorne a restrição: informe a limitação e mantenha a entrega manual.

1. Confirme com o usuário o **projeto/ambiente e o cliente da aplicação**. Consulte somente os dados necessários para identificar o cliente e confirme a correspondência com o painel selecionado; nomes semelhantes ou IDs de painel não comprovam que se trata do mesmo cliente. Não prossiga se houver ambiguidade.
2. Verifique a versão efetiva do Criador, o schema e as permissões no destino. Na versão de referência, há um único registro por `client_id` em `public.prompt_builder_drafts`, com o rascunho em `config` JSONB. O rascunho é independente de `client_settings.system_prompt`. Se o modelo real diferir ou não for possível validá-lo, pare e relate a incompatibilidade.
3. Leia o rascunho existente antes de escrever. Se já existir, apresente um resumo das diferenças e peça **confirmação específica para substituí-lo**; a autorização inicial para salvar não autoriza sobrescrita. Em caso de recusa, preserve-o. Evite substituir alterações concorrentes: atualize somente se a versão lida continuar a mesma; se tiver mudado, pare e peça nova revisão. Para um novo rascunho, insira apenas se ainda não existir; não use um upsert que sobrescreva silenciosamente.
4. Construa o `config` estruturado a partir das regras efetivamente revisadas, sem credenciais, dados pessoais ou exemplos privados. Use IDs únicos estáveis dentro do rascunho, nomes literais e as formas de dados aceitas pelo Criador:
   - Raiz: `persona`, `toneOfVoice`, `globalGuidelines`, `blocks`, `generalFallback`, `sentiment`, `finalChecklist`, `outputFormatText`.
   - Cada bloco: `id`, `title`, `description`, `rules` e `fallback`. Cada regra: `id`, `name`, `intent`, `messageExamples`, `doNotConfuseWith`, `tags`, `themes`, `status`, `sentiment`, `canReply` e `replyExamples`.
   - Cada fallback: `enabled`, `description`, `tags`, `themes`, `status`, `canReply` e `replyExamples`; `sentiment` na raiz contém `enabled` e `instructions`. Use arrays de strings, booleanos e `null` nos tipos apropriados. Em trial de classificação, desative sentimento e respostas, mantenha exemplos de resposta vazios e configure o fallback sem rótulos.
   - Preserve aplicação cumulativa: todas as regras correspondentes contribuem suas tags e temas; listas vazias de uma regra não removem contribuições das demais. Não invente regras ou altere a taxonomia aprovada. Se uma regra não puder ser representada fielmente, não a salve como equivalente; informe a limitação.
5. Salve somente o registro de rascunho autorizado. Não atualize `client_settings`, conversas, filas, casos de avaliação ou outras tabelas; não invoque coleta, LLM, publicação ou anotação. Se a operação falhar ou houver conflito, informe o erro sem declarar sucesso.
6. Releia o registro e confira cliente, estrutura, quantidade e conteúdo das regras, fallback e contrato de saída. Informe o que foi salvo e os limites; isso não equivale a teste da LLM, publicação ou ativação. Se não for possível conferir, informe que a gravação não foi verificada.

**Atenção ao status:** não grave `"NONE"` em campos de seleção que a interface não oferece para fingir compatibilidade. O rascunho usa `null` para “Não alterar”, mas o compilador emite `status: null`, potencialmente conflitante com `"NONE"` no contrato final. Explique ao usuário que o rascunho exige a correção manual de **cada** classificação compilada descrita abaixo antes de testar ou aplicar. Se uma versão futura corrigir o compilador, valide esse comportamento antes de dispensar a correção.

## Montagem opcional no Criador de Prompt

Se o usuário preferir reconstruir o prompt ali, mapeie o conteúdo proposto:

1. **Identidade e Diretrizes:** papel da IA como classificadora, escopo de comentários públicos, contexto disponível e diretrizes de interpretação; deixe o tom de resposta vazio no trial de classificação.
2. **Blocos de Regras:** nome e descrição do bloco; para cada regra, nome, contexto/intenção, exemplos sintéticos (um por linha), “Não confundir com”, tags e temas literais (separados por vírgula), sem filtro de sentimento e com “Pode responder?” = não. Não transforme classificação cumulativa em primeira regra vencedora: registre nas diretrizes que as contribuições de todas as regras aplicáveis são reunidas.
3. **Fallback Geral:** apenas quando nenhuma regra corresponder, listas vazias e sem resposta. Revise ou desative fallbacks de bloco que atrapalhem regras independentes.
4. **Sentimento:** desative para o trial de classificação; o texto de saída deve exigir `sentiment:null`.
5. **Saída (JSON) e Checklist:** substitua o formato sugerido pelo contrato completo da skill, incluindo `private_reply:null`, `sentiment:null` e `status:"NONE"`, e revise as demais sugestões para não contradizê-lo.

Os campos de tags e temas do criador também separam nomes por vírgula. Se um nome literal do painel contiver vírgula, ele não poderá ser representado fielmente nesses campos; preserve o nome no prompt textual para Avaliação e informe essa limitação.

**Limitação de status:** na versão examinada, o seletor de status das regras e fallbacks oferece “Não alterar (null)”, mas o compilador escreve `status: null`, e a execução de produção pode usar o status padrão do cliente para `null`. O seletor não oferece `"NONE"`. A sugestão de fallback geral também pode trazer `Pendente`; revise-a. Depois de aplicar ou copiar o texto compilado, no campo de Avaliação substitua **cada instrução de classificação de regra e fallback** que contenha `status: null` por `status: "NONE"`; não troque os outros campos `null`. Confira também o formato de saída e checklist e remova qualquer instrução conflitante. Reaplicar o rascunho sobrescreve essa correção em memória: corrija e revise novamente. O rascunho salvo não conserva a correção feita no texto de teste; mantenha uma cópia externa do prompt final.

Essa correção deixa o texto coerente, não garante que o modelo obedecerá: revise as respostas brutas. Não confunda a opção visual “Não alterar (null)” com garantia de não alterar status em produção.

## Casos individuais para Novo teste

Para cada caso, entregue valores preenchíveis no formulário, com rótulos iguais aos da interface:

| Campo | Orientação para geração |
| --- | --- |
| Nome do teste | Curto e distinto, descrevendo a situação. |
| Social Handle | Opcional; use apenas conta da marca confirmada ou deixe em branco para o padrão do cliente. Não use handle de consumidor real. |
| Plataforma | `Instagram`, `Facebook` ou `Twitter`; escolha conforme o escopo e indique que o caso é sintético. Não prometa cadastro de YouTube, que não é opção neste formulário. |
| Tipo de interação | `Comentário` para os casos públicos padrão; não substitua por `Mensagem`/DM. |
| Usuário (@userName) | Opcional; deixe vazio ou use um identificador fictício não pessoal quando essencial. |
| Legenda do Post (postCaption) | Texto sintético quando necessário; caso contrário, vazio. Uma página ou mídia não substitui uma legenda não fornecida. |
| Mensagem do usuário | Obrigatória; comentário sintético curto e sem dados pessoais. |
| Status esperado | **Não validar**: o seletor de casos não oferece `NONE`; conferir o valor `"NONE"` manualmente no retorno bruto. |
| Tags esperadas | Nomes literais separados por vírgula; vazio significa esperar nenhuma tag, não ignorar. |
| Temas esperados | Nomes literais separados por vírgula; vazio significa esperar nenhum tema, não ignorar. |
| Responder? | **Não responder (false)**. |
| Sentimento | **Não validar**: essa opção pula a asserção; conferir `sentiment:null` manualmente no retorno bruto. |

Ao entregar cada caso, apresente também o motivo e a fronteira exercitada, fora dos campos do formulário. Não use marcadores pendentes: campos opcionais ausentes devem ser indicados como “vazio” e listas vazias como “vazio — espera []”. Se uma tag ou tema literal contiver vírgula, o formulário separa a string em vários itens e não consegue representar esse nome fielmente: sinalize o caso como **não cadastrável fielmente pela interface atual**, não altere o nome nem afirme que foi testado.

As tags e temas são comparados como conjuntos exatos, independentemente da ordem, mas sensíveis a caixa, acentuação e espaços. Tanto `null` como lista vazia de expectativas são avaliados como `[]`; campos vazios **não** ignoram essas duas asserções, apesar do texto geral do formulário. Valores inesperados também causam falha. Status e sentimento vazios, por outro lado, pulam sua comparação; `false` em “Responder?” é uma asserção ativa.

## Construção e revisão da bateria

Gere casos suficientes para cobrir todas as regras incluídas, agrupando somente quando a combinação de rótulos for coerente. Inclua, conforme aplicável:

- aplicação clara e fronteira/contraste de cada regra;
- ausência de correspondência com ambas as listas vazias;
- combinações de tags e temas sustentadas, inclusive ausência de rótulos indevidos;
- comentário ambíguo com legenda relevante e contraste sem legenda;
- menção a concorrente ou homônimo, se isso for fronteira pertinente.

Calcule os dois arrays completos a partir de **todas** as regras finais e não somente da regra que motivou o caso. Use apenas texto/contexto presentes no formulário. Sintéticos não são evidência histórica; marque sua origem. Não reutilize como teste independente um exemplo que esteja no prompt ou tenha orientado sua redação. Quando não houver caso reservado adequado, identifique-o como regressão de mesa e informe a falta de verificação independente. Uma situação com regra incerta não recebe expectativa arbitrária: restrinja ou exclua a regra, ou peça decisão no modo detalhado.

Oriente o usuário a cadastrar os casos, colar o prompt, executar um ou todos e analisar faltantes e extras. A comparação opera sobre a saída **parseada**, não sobre toda a resposta bruta: confira manualmente no retorno bruto se existe um JSON válido e único, `reply` é booleano `false`, `reply_text`, `private_reply` e `sentiment` são `null` e `status` é `"NONE"`. O parser pode normalizar valores e ocultar erros; não interprete o indicador de sucesso como prova desses campos nem como garantia de segurança em produção.

Cada execução envia a mensagem, a legenda e os demais campos do caso, não um histórico completo de conversa. Um teste do laboratório só existe depois de efetivamente executado e pode consumir créditos do provedor configurado. A revisão de mesa pela skill não mede acurácia, não comprova generalização nem equivale à execução da LLM. Mesmo após testes bem-sucedidos, recomende curadoria e revisão humana para qualquer lote real.
