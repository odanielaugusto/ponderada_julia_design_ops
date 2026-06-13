# Auditoria DesignOps pelo Framework REACH

**Aluno:** Daniel Augusto  
**Grupo:** G01 - Kombi com Asas  

Esta auditoria compara um plano de DesignOps com a forma como o trabalho realmente aconteceu durante a sprint. O objetivo não é apenas descrever boas práticas, mas verificar se elas cabiam na realidade do grupo, considerando evidências de Git, merge requests, commits, pipeline, documentação e conversas de coordenação. Para que o documento seja autossuficiente, o plano auditado é apresentado logo no início e depois confrontado com a execução real.

A base conceitual principal é o REACH da Kate Kaplan, da Nielsen Norman Group, no artigo [Measuring DesignOps with the REACH Metrics Framework](https://www.nngroup.com/articles/measuring-designops-reach/). A leitura mais relevante para esta atividade é que DesignOps não se mede por uma métrica isolada: é preciso triangular evidências de resultado, eficiência, habilidade, clareza e saúde do time.

A aula da professora Julia sobre REACH também orienta esta análise. Existem duas camadas importantes: o REACH processual da aula, com pesquisa, engajamento, análise, criação e handover, e o REACH métrico da NN/g, com Results, Efficiency, Ability, Clarity e Health. Nesta atividade, o primeiro funciona como forma de organizar a investigação, e o segundo como critério crítico.

Para que a avaliação consiga verificar o raciocínio sem depender de acesso ao repositório original, os prints foram organizados na pasta `evidencias/`. Eles não são ilustrações genéricas: são recortes do histórico real de Git, commits, merge requests, artefatos do projeto e, em alguns pontos, conversas do WhatsApp do grupo. O WhatsApp foi usado apenas quando mostrava fluxo de trabalho, tomada de decisão ou limite humano que não aparecia tão bem no Git. As mensagens citadas aparecem em trechos curtos entre aspas, acompanhadas da explicação de sua relevância para a auditoria. Sempre que aparece um trecho do plano auditado, ele é apresentado no próprio documento para contextualizar a análise.

## Antes da auditoria: o que era o plano de DesignOps

Como o plano de DesignOps é parte da própria evidência desta auditoria, vale começar pelo que ele propunha. A ideia era tratar o design como parte da esteira de engenharia: Figma para protótipos, tokens de design como ponte com o código, GitLab CI para bloquear regressões, revisão visual nos MRs e Storybook como documentação viva dos componentes. Também estavam previstos Design Sync semanal, handover via Figma + issue no GitLab, revisão de MR com screenshot e teste visual com BackstopJS.

O print abaixo mostra o plano auditado. Ele foi incluído para que a leitura não dependa de nenhum documento externo.

![Evidência 00 - Plano de DesignOps auditado](evidencias/e00_plano_original_designops.png)

## 1. O ponto em que Efficiency e Ability quebraram

O processo auditado foi justamente esse fluxo de DesignOps para interface. A previsão era relativamente sofisticada: o design nasceria no Figma, viraria tokens via Style Dictionary, passaria por lint de CSS, build de Storybook, regressão visual com BackstopJS, revisão de MR com screenshot e, no final, publicação do Storybook. No papel, isso fazia sentido. Em uma empresa com Design System maduro, esse fluxo reduz retrabalho e deixa a entrega mais rastreável.

No entanto, o projeto não estava nesse nível de maturidade.

O primeiro sinal aparece no Merge Request que colocou o dashboard em `develop`. O MR `!36` foi real, grande e importante: entrou frontend, backend, tokens, testes e rotas. Ou seja, houve entrega concreta de interface. Mas o fluxo que sustentou essa entrega não foi o fluxo de DesignOps previsto no plano auditado. Foi muito mais direto: código, tokens CSS, Jest e ajustes de dashboard.

![Evidência 01 - MR 36 dashboard](evidencias/e01_mr36_dashboard_merge.png)

O commit abaixo deixa isso ainda mais claro. Ele mexe em `src/frontend`, `src/tokens` e `tests/frontend/app.test.js`, e a mensagem fala em indicadores de entrega confiáveis e testes Jest verdes. Isso é uma boa evidência de engenharia, mas também é uma evidência contra o plano idealizado: a entrega real foi validada com Jest e tokens versionados, não com Storybook e BackstopJS.

![Evidência 02 - Commit de UI com tokens e Jest](evidencias/e02_commit_917eec8_tokens_jest.png)

Outro commit de review confirma o mesmo caminho. A correção foi descrita como "CI com Jest real", com `escapeHtml`, escopo de MR e `package.json` para a esteira. Novamente, a equipe resolveu o problema real com ferramentas que conseguia operar. Não foi um fluxo ruim, mas foi diferente do que estava previsto no plano auditado.

![Evidência 03 - CI com Jest real](evidencias/e03_commit_fb0c7df_ci_jest_real.png)

O ponto mais forte da evidência está no print seguinte. O `package.json` tinha Jest, Lighthouse e Supertest, mas não tinha Storybook, BackstopJS, Style Dictionary nem stylelint. Além disso, em `.gitlab/app.yml`, os jobs de app estavam comentados como TODO. Então não era só "faltou usar melhor": o fluxo previsto simplesmente não estava de pé.

![Evidência 04 - Ausência de Storybook, BackstopJS e app CI ativo](evidencias/e04_gap_storybook_backstop_absentes.png)

Depois, um commit remoto registrou de forma ainda mais direta o problema: o `app_build` estava vazio e o dashboard exibia uma esteira fictícia. Essa evidência é importante porque não depende de interpretação subjetiva; o próprio histórico técnico admitiu que havia uma diferença entre o que o dashboard mostrava e o que o CI realmente fazia.

![Evidência 05 - Commit admitindo gap no CI](evidencias/e05_commit_1bef60e_admite_gap_ci.png)

O WhatsApp confirma a mesma leitura por outro ângulo. No dia 28/05, a coordenação real do time girava em torno de merge requests, code review, request changes e pipeline "verdinha". Isso é uma evidência boa porque mostra o DesignOps vivo, fora do plano formal: o time se organizava por GitLab e revisão técnica, não por ritual formal de handover visual. O fluxo existia, mas era mais enxuto e mais improvisado do que o desenho planejado.

![Evidência 10 - WhatsApp: fluxo real de MR, review e pipeline](evidencias/e10_whatsapp_fluxo_review_mrs.png)

Lendo essa conversa como registro operacional, alguns trechos são bem objetivos:

- 28/05, 08:49: "a gnt precisa fazer code review".
- 28/05, 09:13: "MR aberto", seguido do link do MR `!27`.
- 28/05, 10:25: "a medida que forem fazendo as coisas deem closed nas issues".
- 28/05, 11:04: "fix simples para deixar a pipeline toda verdinha!".
- 29/05, 09:27: "fiz request changes".
- 29/05, 09:34: "tem só detalhe de doc agr man", seguido de ajustes como "influx -> dynamo" e "magic numbers na classe".

Essas falas tornam a auditoria menos abstrata. O time tinha um processo de revisão, mas era um processo de engenharia de sprint: MR, issue, pipeline e comentário técnico. A etapa prevista de handover visual, com Storybook e regressão por screenshot, não aparece como parte natural da conversa do grupo.

Pela lente de **Efficiency**, o processo planejado falhou porque aumentava o custo operacional antes de remover gargalos. A proposta de Storybook, BackstopJS e Style Dictionary parecia profissional, mas cada ferramenta nova traria instalação, manutenção, baseline, revisão e aprendizado. Em vez de deixar o time mais rápido, ela criaria mais uma fila de tarefas.

Pela lente de **Ability**, o problema foi capacidade real. O grupo sabia entregar interface, escrever testes, mexer em tokens e fazer merge. As evidências mostram isso. Mas saber fazer frontend não é a mesma coisa que conseguir operar um ecossistema completo de Design System. Faltavam scripts, configuração, dono de manutenção e tempo para treinar o time nesse fluxo.

A autocrítica central é que o grupo confundiu maturidade desejada com maturidade disponível. Foi escrito um DesignOps de empresa, mas a execução acontecia em um grupo universitário, em sprint curta, com várias frentes pesadas ao mesmo tempo. O contorno real foi mais simples e mais honesto: tokens CSS versionados, testes Jest, Lighthouse quando necessário e revisão direta do frontend.

Em uma reformulação desse trecho, o ponto de partida deveria ser menor: checklist visual no MR, uma imagem antes/depois apenas quando a mudança afetasse fluxo crítico, Jest para comportamento, Lighthouse para acessibilidade/performance e tokens CSS como fonte mínima de verdade. Storybook e BackstopJS ficariam como evolução, não como promessa inicial.

## 2. Clarity funcionou melhor do que Results

A decisão de produto mais importante foi recortar a solução para uma "arquitetura real" do módulo. Em vez de tentar abraçar voo físico, OTA, telemetria real de campo e toda a visão ideal, o grupo focou em simulação, rastreabilidade, análise e dashboard. Essa decisão foi boa para **Clarity**, mas ainda frágil para **Results**.

As notas de alinhamento com a Jacto mostram de onde veio esse recorte. O parceiro trouxe dores muito objetivas: tudo precisaria ser rastreável por causa de auditoria futura, algumas etapas de teste eram puladas para cumprir demanda, as métricas atuais olhavam basicamente limites operacionais e a prioridade naquele momento era a esteira de desenvolvimento com plataforma de dados, não uma plataforma visual para cliente final.

O próprio print também mostra uma fragilidade: as notas foram tomadas manualmente e não foram formalmente revisadas pelo parceiro. Portanto, elas funcionam como evidência real de alinhamento, mas não como ata validada.

![Evidência 06 - Notas de alinhamento com a Jacto](evidencias/e06_notas_jacto_clareza_escopo.png)

A partir disso, a arquitetura real ficou mais clara. O documento do projeto separou o que seria ideal do que cabia no módulo. O escopo real passou a focar a cadeia requisito, código, simulação, veredito, backlog e release assinado. Voo físico e OTA ficaram como extensão futura.

![Evidência 07 - Recorte da arquitetura real](evidencias/e07_arquitetura_real_results_proxy.png)

Essa decisão não ficou só no texto. O MR `!33` mostra que o Analyzer Service e parte do deploy entraram em `develop`. Junto com o MR `!36` do dashboard, isso mostra que a clareza de escopo virou fluxo de entrega: havia uma cadeia técnica sendo construída para sustentar a proposta.

![Evidência 09 - MR 33 Analyzer/deploy](evidencias/e09_mr33_analyzer_deploy.png)

A conversa do WhatsApp ajuda a enxergar o limite dessa clareza. Em um trecho, aparece a preocupação de que havia "muita coisa" e que teria sido interessante mostrar para o cliente para saber se gostaram. Em outro, o grupo discute o que era realmente importante no frontend e o que diferenciava a solução de ferramentas como Jira ou jMav. Esse recorte é valioso porque mostra a pergunta de Results surgindo dentro do próprio time: entregar muitas telas e integrações não garante, sozinho, que a parceira reconheça valor.

![Evidência 11 - WhatsApp: dúvida sobre valor para cliente e foco do frontend](evidencias/e11_whatsapp_clarity_results_cliente.png)

Aqui, a discussão do grupo aparece com bastante clareza nos próprios termos usados:

- 01/06, 10:08: "acho que tem muita coisa".
- 01/06, 10:08: "seria muito interessante ter mostrado para o cliente pra ver se gostaram".
- 01/06, 10:14: "de inicio tava pensando em tirar as featureflags".
- 01/06, 10:18: "gostei muito das páginas que tem integração com gitlab".
- 01/06, 10:19: "precisa pensar no que é realmente importante".
- 01/06, 10:19: "o que difere o nosso frontend de outros".

Essa discussão é quase uma miniavaliação de Results feita pelo próprio grupo. Ela mostra que a equipe percebeu a diferença entre entregar volume de funcionalidade e entregar valor verificável. O dashboard podia estar tecnicamente bom, mas ainda faltava a confirmação externa de que aquela composição de telas era a melhor resposta para a Jacto.

Outro trecho do WhatsApp reforça isso quando o grupo lista pendências e pergunta, literalmente: "É possível colocar o resultado dessa segunda simulação dentro da Pipeline? Agrega valor para o cliente?". Essa frase é importante porque muda a conversa de "o que conseguimos construir?" para "por que isso deveria importar para quem vai usar ou avaliar a solução?".

![Evidência 13 - WhatsApp: pipeline e pergunta sobre valor para o cliente](evidencias/e13_whatsapp_pipeline_clarity_gap.png)

Pela lente de **Clarity**, este foi provavelmente o melhor ponto do DesignOps do grupo. O grupo conseguiu separar prioridade real de ambição futura. A discussão não ficou em "qual tela é mais bonita" ou "qual dashboard parece mais moderno". A decisão foi guiada por dor de engenharia: rastrear mudanças, simular antes de voar, reduzir risco de pular etapa de teste e transformar falha em backlog.

Isso mostra que o plano de DesignOps ajudou em clareza pelo menos em um aspecto: ele empurrou o grupo a justificar design e interface como parte da operação de engenharia, não como estética isolada. O dashboard fazia sentido porque precisava dar visibilidade a pipeline, release, veredito e rastreabilidade. Essa é uma decisão mais forte do que uma preferência visual.

Em **Results**, porém, a leitura precisa ser mais cautelosa. Há bons proxies técnicos: MR mergeado, Analyzer criado, dashboard implementado, tokens, testes e documentação. O que não existe é uma evidência final de usuário. Não há um print de representante da Jacto usando o dashboard, uma ata formal dizendo que a interface reduziu incerteza, ou uma medição simples como "tempo para identificar se uma release pode ser promovida".

Assim, a clareza foi real, mas o resultado ainda ficou parcialmente presumido. O grupo melhorou a condição técnica para gerar resultado, mas não provou plenamente o resultado percebido pela parceira. Para fechar essa lacuna, bastaria uma validação pequena: pedir para a Jacto ou para o orientador executar uma tarefa no dashboard, medir tempo, registrar dúvidas e anexar um comentário ou print. Sem isso, a entrega prova execução; não prova impacto.

## 3. A parte humana: Health

O trecho mais desconfortável desta auditoria é o de **Health**, porque ele obriga a admitir que parte do DesignOps proposto poderia ter piorado a vida do time.

Como apresentado no início, o plano previa UX/UI Lead, Dev Lead, DevOps Engineer, Design Sync semanal, handover via Figma + issue, review visual de MR com screenshot, Storybook, BackstopJS e Style Dictionary. Separadamente, cada prática é defensável. O problema é a soma de tudo isso dentro de uma sprint universitária que já tinha CI/CD, simulador PX4, Analyzer, Monolito WEB, AWS, indicadores, evidência auditável e documentação.

O print abaixo junta três sinais importantes: trechos do plano de DesignOps auditado, o feedback da Sprint 1 cobrando evidências mais auditáveis e a Sprint 3 cheia de tarefas técnicas. Esse conjunto explica por que a saúde do time entra na discussão. Não era só "falta de disciplina"; era carga operacional alta.

![Evidência 08 - Overhead operacional e Health](evidencias/e08_health_overhead_operacional.png)

O WhatsApp deixa essa limitação menos abstrata. Há mensagens cobrando que as tarefas não ficassem para quinta à noite, outras explicando demanda enquanto a pessoa estava no banco, e depois uma conversa sobre documentação em que aparece falta de contexto completo e dependência de material espalhado em PRs. Esses trechos não são usados para apontar culpa individual, mas para evidenciar que Health, no REACH, envolve disponibilidade, foco, contexto compartilhado e capacidade real de sustentar o processo.

![Evidência 12 - WhatsApp: prazo, carga e contexto espalhado](evidencias/e12_whatsapp_health_prazo_carga.png)

Alguns trechos curtos deixam essa parte bem concreta:

- 26/05, 20:27: "n deixarem pra fzr as coisas só na quinta pfvr".
- 26/05, 20:56: "combinamos de matar tudo quinta a noite".
- 26/05, 21:09: "acho uma ideia ruim com todo respeito".
- 26/05, 21:17: "Alguém tem 1 min pra me explicar o que preciso fazer na minha task".
- 12/06, 18:33: "não tenho total conhecimento do que foi produzido".
- 12/06, 18:33: "se no repo (prs e tal) houver contexto suficiente".
- 12/06, 19:11: "não vou conseguir fazer a docs não...".

Esse registro é duro, mas muito útil para a auditoria. Ele mostra que o gargalo não era falta de vontade: era fragmentação de contexto, prazo apertado e disponibilidade desigual. Nesse cenário, acrescentar Storybook, BackstopJS obrigatório e handover formal para toda alteração visual teria aumentado o custo de coordenação justamente quando o grupo precisava reduzir atrito.

A ausência de Storybook, BackstopJS e app CI ativo, mostrada na Parte 1, também é evidência de Health. Se nem o básico da esteira de app estava estável, cobrar um ritual completo de Design System para toda mudança visual seria transformar DesignOps em burocracia. E burocracia, quando não reduz retrabalho, vira ansiedade.

![Evidência 04 - Gaps de Storybook, BackstopJS e app CI](evidencias/e04_gap_storybook_backstop_absentes.png)

Pela lente de **Health**, o erro foi tentar importar maturidade de mercado sem calibrar com a capacidade humana do grupo. No caso TOTVS/Animalia apresentado na aula, faz sentido falar em guildas, governança, Design System e capacitação contínua. Existe estrutura para isso. No grupo, a mesma linguagem podia virar teatro de maturidade: muita prática bonita no documento e pouca condição de manter tudo funcionando.

Não se trata de afirmar que o time rejeitou DesignOps. O que aconteceu foi mais específico: o time escolheu, na prática, as partes do DesignOps que ajudavam a entregar e abandonou as que viravam peso. Tokens e testes ajudavam. Storybook e BackstopJS obrigatórios, naquele momento, não.

Em uma revisão mais realista do plano, deveriam ser removidos:

- BackstopJS obrigatório;
- publicação automática de Storybook;
- meta de cobertura de Design System acima de 80%;
- Design Sync semanal fixo;
- handover formal para qualquer mudança pequena;
- screenshot obrigatório em todo MR, mesmo quando a alteração não muda fluxo crítico.

Em contrapartida, faria mais sentido manter um DesignOps menor:

- tokens CSS versionados;
- checklist curto de interface em MRs relevantes;
- uma evidência visual só para fluxos críticos;
- Jest para comportamento;
- Lighthouse quando fizer sentido;
- uma retrospectiva curta por sprint perguntando: "qual processo nos fez perder tempo sem aumentar qualidade?".

Essa versão é menos impressionante no papel, mas mais saudável. E, pelo REACH, isso deveria contar muito. DesignOps não é uma coleção de ferramentas para parecer maduro; é um jeito de o time entregar melhor sem se desgastar mais do que o necessário.

## Fechamento

A conclusão é que o plano de DesignOps acertou a intenção e errou a escala.

Em **Efficiency**, o plano previa automações que ainda não existiam e que poderiam virar gargalo. Em **Ability**, o grupo demonstrou habilidade para entregar frontend, testes e tokens, mas não para sustentar Storybook, BackstopJS e Style Dictionary como rotina. Em **Clarity**, o desempenho foi melhor: o recorte da arquitetura real foi coerente com as dores da Jacto e ajudou o time a priorizar. Em **Results**, faltou uma validação externa de impacto. Em **Health**, o plano precisava ser reduzido para não virar mais uma camada de pressão.

O aprendizado principal é simples: DesignOps bom não é o mais completo. É o que cabe na realidade do time e ainda melhora a entrega. Neste caso, um DesignOps menor, verificável e humano teria sido mais honesto do que um DesignOps completo, bonito e parcialmente fictício.
