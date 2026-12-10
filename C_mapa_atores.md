# Mapa de Atores — Atendimento ao Seguro-Desemprego pela URA da Caixa (0800 726 0207)

**Data de referência:** 10 de dezembro de 2026  
**Objeto:** Ecossistema de atores do serviço de atendimento telefônico **Caixa Cidadão (0800 726 0207)** na jornada do Seguro-Desemprego do trabalhador formal.  
**Documentos de origem:** [B_relatorio_assistente_v3.md](file:///G:/Meu%20Drive/1%20-%20Mestrado_IDP/Transformação_digital/idp_governodigital/IDP_Tools/exercicio-2-1/B_relatorio_assistente_v3.md) (base documental e evidências) e [C_grill_transcript.md](file:///G:/Meu%20Drive/1%20-%20Mestrado_IDP/Transformação_digital/idp_governodigital/IDP_Tools/exercicio-2-1/C_grill_transcript.md) (decisões travadas nas 9 rodadas de `/grill-me`).

---

## 1. Regras metodológicas, escala epistêmica e critérios de corte

### 1.1 Escala epistêmica estrita

Este mapa herda e preserva integralmente a disciplina probatória da v3:

* **(F) Fato documentado:** atribuição, cláusula contratual, norma ou achado diretamente verificado em documento efetivamente lido (incluindo o **Acórdão TCU nº 135/2024-Plenário**).
* **(I) Indício, interpretação jurídica ou avaliação analítica:** evidência parcial (como os **Acórdãos TCU nº 1114/2025** e **nº 1621/2026**, baseados em sumário e nota oficial com leitura integral pendente em `L7`), subsunção jurídica (ex.: incidência condicionada do Decreto nº 13.135/2026) e avaliações analíticas de Poder, Interesse/Impacto e Incentivos.
* **(H) Hipótese de pesquisa:** mecanismo explicativo testável empiricamente (como **H1**, **H2**, **H3a** e **H3b** / **H3b.1** / **H3b.2**).
* **(L) Lacuna / pendente de confirmação:** ator, vínculo operacional ou atributo ainda não confirmado em fonte pública lida (como eventual BPO/subcontratada no 0800, ausência de base única de conhecimento especificamente no 0800 da Caixa, páginas 19–25 e Anexo V/IMR do Contrato 07/2026, Anexos A1/A3 do Contrato 20/2024 e portarias de fiscais/gestores do MTE).

### 1.2 Regra ontológica de corte (atores vs. infraestrutura)

* **Entram como atores (21 nós):** apenas pessoas, órgãos, entidades e organizações com agência, poder de decisão, execução, intermediação ou controle.
* **Desmembramento institucional:** instituições híbridas que exercem funções conflitantes ou de naturezas distintas na jornada (MTE e Caixa) são desmembradas por papel/unidade funcional, separando governança contratual de operação/retaguarda, atendimento na ponta, interesse comercial e controle interno/ouvidoria.
* **Ficam fora da lista de atores (Canais e Infraestruturas de Mediação/Integração):** sistemas e interfaces técnicas não têm agência própria; são registrados abaixo como os meios onde os atores atuam e onde os atritos trafegam.

| Canal / infraestrutura de mediação | Papel técnico no ecossistema | Atores que operam, alimentam ou dependem deste canal |
| --- | --- | --- |
| **URA / Plataforma Caixa Cidadão (0800 726 0207)** | Autoatendimento telefônico 24x7 e roteamento para atendimento humano (seg–sex 8h–21h; sáb 10h–16h; sem humano aos domingos) `(F)`. Árvore de menus e integrações não verificadas `(L)`. | `Trabalhador / Segurado`, `Caixa — Atendimento 0800 (e eventual BPO/subcontratada [L])`, `Caixa — Retaguarda Operacional e Risco`. |
| **Portal de Demandas (SIRCA)** | Trilho formal interinstitucional de comunicação e ordens de devolução/bloqueio/desbloqueio entre MTE e Caixa (TR 5.3.15.1 e 5.3.22) `(F)`. | `MTE — Decisão Operacional (SIRCA)`, `Caixa — Retaguarda Operacional e Risco`, `Caixa — Atendimento 0800`. |
| **eSocial e Empregador Web** | Sistemas paralelos de declaração de vínculos e desligamentos trabalhistas (duplicidade apontada no Acórdão TCU 1621/2026 `(I)`). | `Empregadores / RH`, `Dataprev`, `MTE — Governança e Gestão Contratual`, `MTE — Decisão Operacional (SIRCA)`. |
| **Caixa Tem / Poupança Social Digital** | Canal digital de conta social/recebimento de parcelas sob regulação bancária `(F)`/`(I)`. | `Trabalhador / Segurado`, `Caixa — Direção Contratual e Área Comercial`, `Caixa — Retaguarda Operacional e Risco`, `Banco Central do Brasil (BCB)`. |
| **Carteira de Trabalho Digital / Portal Emprega Brasil** | Canais digitais federais de requerimento e acompanhamento do benefício onde surgem divergências de status face ao 0800 `(H)`. | `Trabalhador / Segurado`, `Dataprev`, `MTE — Governança e Gestão Contratual`. |

### 1.3 Tratamento de lacunas `(L)`: exclusões e pendência sinalizada

* **Excluídos do mapa principal por ausência de evidência mínima confirmada `(L)`:**
  * `gov.br / MGI` e `Serpro` (Contrato MTE nº 21/2025 sem vínculo operacional confirmado com o Seguro-Desemprego neste recorte).
  * `CGU` (citada de forma genérica na v3, sem achado concreto ou atuação documentada sobre o fluxo).
  * `Ouvidoria Dataprev` (existência/fluxo no Fala.BR não verificados na v3).
* **Mantido com sinalização explícita de pendente de confirmação `(L)`:**
  * **Eventual BPO / subcontratada de atendimento** junto ao nó `Caixa — Atendimento 0800 (e eventual BPO/subcontratada [L])`: o TR do Contrato 07/2026 admite subcontratação de serviços acessórios em lista genérica que menciona "atendimento ao público" (item 4.6.1.1 / cláusula 10.5) `(F)`, porém o vínculo efetivo com o 0800 726 0207 permanece não comprovado `(L)`.

---

## 2. Taxonomia: as 5 categorias fixas do Mapa de Atores

1. **Demandante** *(1 ator)* — quem solicita, acompanha e vivencia o serviço.
2. **Fontes de Dados e Insumos Upstream** *(2 atores)* — agentes externos ao atendimento e à regulação do Seguro-Desemprego cuja alimentação ou base cadastral condiciona a habilitação e o pagamento, gerando bloqueios ou devoluções.
3. **Operação e Atendimento** *(8 atores)* — agentes que executam processamento técnico de retaguarda, decisões operacionais de bloqueio/desbloqueio, direção contratual/comercial da contratada, gestão de risco/fraude, atendimento telefônico 0800 e atendimento presencial.
4. **Governança e Regulação** *(3 atores — atuação ativa hoje)* — órgãos públicos que definem normas, regras financeiras/regulatórias, contratação e julgamento de sanções/glosas contratuais.
5. **Controle e Fiscalização** *(7 atores — segregados em **3 com atuação ativa hoje** e **4 de controle latente / condicional**)* — instâncias de ouvidoria, auditoria externa, persecução penal, defesa do consumidor, proteção de dados e sistema de justiça.

---

## 3. Matriz Consolidada de Atores (21 atores)

### 3.1 Categoria 1 — Demandante

| Ator | Categoria | Papel na jornada / Relação com o 0800 | Poder | Interesse / Impacto | Incentivos e Resistências |
| --- | --- | --- | --- | --- | --- |
| **Trabalhador / Segurado (requerente e beneficiário)** | Demandante *(Atuação ativa)* | Requer, consulta, acompanha pendências e recebe parcelas `(F)`. Acessa o 0800 tanto por **entrada primária** (requerimento/informação prevista na FAQ ou exclusão digital) quanto por **entradas reativas (*failure demand*)** diante de bloqueios, devoluções ou status divergentes `(F)`/`(H)`. | **Baixo** sobre regras e sistemas `(F)`; **Médio/Alto** como gerador de volume de demanda, recontatos e reclamações `(I)`. | **Muito alto:** recomposição de renda e subsistência imediata durante o desemprego `(I)`. | **Incentivo:** liberação rápida, previsível e sem deslocamentos redundantes das parcelas `(I)`. **Resistência/atrito:** baixa capacidade de resistência institucional individual; reage por recontato insistente no 0800, abandono da URA, migração presencial ou escalonamento a Ouvidorias/Justiça `(H)`. |

### 3.2 Categoria 2 — Fontes de Dados e Insumos Upstream

| Ator | Categoria | Papel na jornada / Relação com o 0800 | Poder | Interesse / Impacto | Incentivos e Resistências |
| --- | --- | --- | --- | --- | --- |
| **Empregadores / RH** | Fontes de Dados e Insumos Upstream *(Atuação ativa — invisível ao 0800)* | Alimentam sistemas de origem de vínculos e desligamentos (eSocial e Empregador Web) `(F)`. Omissão, atraso ou inconsistência cadastral trava a habilitação e funciona como gatilho upstream de chamadas reativas ao 0800 (`H3a`) `(I)`/`(H)`. Recebem também a devolução prática do encargo quando o 0800 orienta o trabalhador a corrigir dados na origem `(H)`. | **Médio/Alto** causal sobre a habilitação do benefício `(F)`; **Nulo** sobre a operação do 0800 `(I)`. | **Baixo** em relação ao desempenho do 0800; **Médio** em conformidade trabalhista própria `(I)`. | **Lastro `(F)`:** alimentam eSocial/Empregador Web sem qualquer penalidade contratual ligada ao volume de chamadas geradas no 0800. **Interpretação/Hipótese `(I)`/`(H)`:** sem incentivo econômico ou operacional para priorizar correções tempestivas em favor do 0800, externalizam o custo do erro cadastral para o trabalhador e para o atendimento telefônico. |
| **Receita Federal do Brasil (RFB)** | Fontes de Dados e Insumos Upstream *(Atuação ativa — invisível ao 0800)* | Mantém e fornece a base cadastral de CPF (nome e data de nascimento) consultada pela Caixa no fluxo de pagamento (TR 5.3.5) `(F)`. Divergência cadastral ou CPF cancelado/nulo provoca devolução de parcelas (TR 5.3.5.2) e dispara chamadas reativas ao 0800 (`H3b`) `(F)`/`(H)`. Recebe o trabalhador quando o 0800 transfere a ele o encargo de regularizar o CPF `(H)`. | **Alto** sobre a regularidade cadastral do CPF e o desbloqueio de devoluções cadastrais `(F)`. | **Baixo** quanto ao 0800 da Caixa; **Médio** em integridade da base fiscal `(I)`. | **Lastro `(F)`:** mantém a base de CPF consultada no fluxo sem penalidade ou meta vinculada ao volume de chamadas no 0800. **Interpretação/Hipótese `(I)`/`(H)`:** não tem incentivo operacional para adaptar prazos ou fluxos visando desonerar o 0800 da Caixa, externalizando o custo da inconsistência cadastral ao cidadão. |

### 3.3 Categoria 3 — Operação e Atendimento

| Ator | Categoria | Papel na jornada / Relação com o 0800 | Poder | Interesse / Impacto | Incentivos e Resistências |
| --- | --- | --- | --- | --- | --- |
| **Dataprev** | Operação e Atendimento *(Atuação ativa — backstage técnico)* | Processadora técnica de TI do Seguro-Desemprego sob o Contrato MTE–Dataprev nº 20/2024 (R$ 816,6 mi, vigência até set/2027, com Anexo A2 de níveis de serviço; detalhes funcionais dos Anexos A1/A3 pendentes `(L3)`) `(F)`. Invisível no frontstage, mas assincronias de processamento/batimento com eSocial/bases alimentam divergências entre canais e chamadas reativas ao 0800 (`H2`/`H3a`) `(I)`/`(H)`. | **Alto** na execução tecnológica, latência e disponibilidade das bases `(F)`; **Nulo** na formulação de regras legais `(I)`. | **Alto:** cumprimento do escopo técnico, estabilidade dos sistemas e remuneração contratual `(I)`. | **Lastro `(F)`:** incentivo dominante ligado à execução estável e contratualmente remunerada (R$ 816,6 mi) do processamento de retaguarda sob escopo técnico definido. **Interpretação/Hipótese `(I)`/`(H)`:** tende a priorizar estabilidade do processamento em lote/integração e resistir a mudanças de acoplamento ou regras de fluxo que exijam refatorações profundas ou exponham gargalos de sincronia sem aditivo/alteração formal de escopo contratual. |
| **MTE — Decisão Operacional (SIRCA)** | Operação e Atendimento *(Atuação ativa — retaguarda decisória)* | Solicita desbloqueios (TR 5.3.23.3), responde pelos bloqueios e devoluções feitos a seu pedido (TR 5.3.23.8) e determina devoluções formalmente via Portal de Demandas/SIRCA (TR 5.3.15.1 e 5.3.22) `(F)`. Origina parte das entradas reativas no 0800 (`H3a`) e recebe os transbordos formais registrados pela Caixa via SIRCA `(F)`/`(H)`. | **Alto** sobre concessão, suspensão, bloqueio/desbloqueio e devolução de parcelas de sua competência `(F)`. | **Alto:** controle de folha do benefício, rastreabilidade interinstitucional e resposta a determinações de controle `(I)`. | **Lastro `(F)`:** centraliza a decisão de bloqueios/desbloqueios via SIRCA; enfrenta apontamentos do TCU sobre fragmentação informacional (Acórdão 1621/2026 `(I)`). **Interpretação/Hipótese `(I)`/`(H)`:** tende a resistir à delegação de alçada decisória direta à ponta (Caixa/Sine/SRTb) pelo risco de perda de controle sobre a folha do benefício e responsabilidade fiscal. |
| **Caixa — Direção Contratual e Área Comercial** | Operação e Atendimento *(Atuação ativa — contratada e agente comercial)* | Atua como agente operador contratado de pagamentos sob o Contrato MTE–Caixa nº 07/2026 (R$ 383,3 mi, 2026–2031; sem menção expressa ao 0800 até a pág. 18 do TR `(F)`/`(L2)`). Possui cláusula de isenção por falhas em dados do MTE (item 5.3.6.8) e autorização para ofertar produtos e serviços próprios aos beneficiários "visando reforçar a política pública" (cláusula 10.3) `(F)`, deslocando-se para controladora autônoma de dados nessa finalidade comercial `(I)`. | **Alto** sobre desenho contratual da execução, políticas de canal, scripts e abertura/restrição de dados operacionais `(F)`/`(I)`. | **Alto:** remuneração contratual (R$ 383,3 mi), relacionamento bancário e potencial oferta cruzada de produtos `(F)`/`(I)`. | **Lastro `(F)`:** recebe R$ 383,3 mi sem evidência de métrica de URA no IMR (até a pág. 18 `(L2)`), tem isenção por dados do MTE (5.3.6.8), autorização comercial (cláusula 10.3) e possibilidade de invocar sigilo concorrencial (Decreto 7.724/2012 `(I)`). **Interpretação/Hipótese `(I)`/`(H)`:** tende a resistir à abertura de métricas granulares da URA, auditoria de scripts e redução de tráfego com potencial comercial, além de preferir atribuir travamentos a falhas de dados do MTE (`H3b.2`). |
| **Caixa — Retaguarda Operacional e Risco** | Operação e Atendimento *(Atuação ativa — backstage de risco/pagamentos)* | Executa bloqueios preventivos de cartões e senhas (TR 5.3.23.1), devolução de parcelas por divergência de CPF junto à RFB (TR 5.3.5.2), análise de contestação de saque (TR 5.3.14) e comunicação formal de indícios de fraude à Polícia Federal (TR 5.3.23.7) `(F)`. É gatilho direto de entradas reativas no 0800 (`H3b`) e instância de resolução interna de parte dos bloqueios `(F)`/`(H)`. | **Alto** sobre bloqueio preventivo de cartões/senhas, validação de pagamento e encaminhamento de fraude `(F)`. | **Alto:** prevenção a fraudes, proteção financeira e cumprimento de obrigações de segurança `(I)`. | **Lastro `(F)`:** opera bloqueios preventivos (5.3.23.1) e devoluções cadastrais (5.3.5.2) sob ambiente de forte escrutínio contra pagamentos indevidos. **Interpretação/Hipótese `(I)`/`(H)`:** incentivo assimétrico de aversão ao erro de pagamento ("falso positivo" de bloqueio custa menos institucionalmente do que pagar fraude/sofrer glosa), gerando resistência a flexibilizar filtros preventivos mesmo quando geram bloqueios genéricos ao cidadão. |
| **Caixa — Atendimento 0800 (e eventual BPO/subcontratada `[L]`)** | Operação e Atendimento *(Atuação ativa; vínculo de BPO pendente `[L]`)* | Executa o atendimento humano no 0800 726 0207 (seg–sex 8h–21h, sáb 10h–16h; sem atendimento humano aos domingos) `(F)` e presta atendimento a beneficiários bloqueados (TR 5.3.23.5) `(F)`. Eventual terceirização/BPO sob cláusula genérica de subcontratação de "atendimento ao público" (TR 4.6.1.1 / cláusula 10.5) tem baixo peso probatório e segue pendente de confirmação `(L)`. | **Baixo a Médio:** restrito a telas, scripts e alçadas definidas pela Caixa; sem poder sobre habilitação legal ou desbloqueio no SIRCA `(F)`/`(I)`. | **Alto** no cumprimento de metas operacionais internas; **Médio/Alto** na resolução quando dispõe de alçada `(I)`. | **Lastro `(F)`/`(L)`:** sem autonomia decisória sobre desbloqueios do MTE no SIRCA `(F)`; ausência de base única de conhecimento verificada nos canais MTE/Sine `(I)` mas ainda não verificada diretamente para o 0800 `(L)`, assim como metas de TMA/BPO `(L)`. **Interpretação/Hipótese `(I)`/`(H)`:** pressionados por tempo médio de atendimento e falta de alçada (`H3b.2`), tendem a adotar repasses defensivos ou encaminhamentos sem protocolo formal (pingue-pongue), resistindo a metas de resolutividade sem integração real de telas e alçada. |
| **Caixa — Rede Física Presencial (Agências, Lotéricas e Caixa Aqui)** | Operação e Atendimento *(Atuação ativa — ponta presencial)* | Executa pagamentos, atendimento e desbloqueios presenciais na ponta (TR 4.1.3) `(F)`. Tanto gera entradas reativas ao 0800 (por encaminhamento ou orientação inconclusiva) quanto recebe transbordos presenciais sem registro formal vindos do 0800 `(H)`. | **Médio** na execução do pagamento e desbloqueio presencial de instrumento de saque `(F)`. | **Alto:** atendimento de fila física, capilaridade e gestão da demanda de agência `(I)`. | **Lastro `(F)`:** atua na ponta de pagamento/atendimento (TR 4.1.3) sem competência sobre habilitação legal do MTE. **Interpretação/Hipótese `(I)`/`(H)`:** sob pressão de filas presenciais, tende a desviar dúvidas de status/habilitação para o 0800, alimentando ciclos de pingue-pongue com o atendimento telefônico `(H)`. |
| **SRTb (Superintendências Regionais do Trabalho)** | Operação e Atendimento *(Atuação ativa — ponta presencial MTE)* | Prestam atendimento e orientação presencial do MTE ao trabalhador `(F)`. Podem disparar entradas reativas no 0800 e receber encaminhamentos sem registro formal vindos do 0800; nos canais do MTE/Sine, o Acórdão TCU 1621/2026 apontou dificuldade de resolução por ausência de base única de conhecimento `(I)`. | **Médio/Alto** no atendimento presencial e orientação trabalhista `(F)`; limitado quanto a fluxos internos da Caixa `(I)`. | **Alto:** atendimento ao cidadão e cumprimento da missão regional do MTE `(I)`. | **Lastro `(F)`/`(I)`:** operam atendimento presencial `(F)` com dificuldade de resolução por ausência de base única de conhecimento apontada no Acórdão 1621/2026 `(I)` e sem acesso aos bloqueios internos de cartão/senha da Caixa. **Interpretação/Hipótese `(I)`/`(H)`:** comportamentos defensivos de devolução do trabalhador ao 0800 quando o problema envolve pagamento/cartão ou quando falta visão integrada, resistindo a metas de resolutividade sem base única e alçada. |
| **Rede Sine** | Operação e Atendimento *(Atuação ativa — rede pública conveniada)* | Rede pública conveniada (estados/municípios) de atendimento e orientação presencial ao trabalhador `(F)`. Recebe encaminhamentos presenciais do 0800 e também encaminha cidadãos ao 0800; enfrenta dificuldade de resolução por ausência de base única de conhecimento segundo o Acórdão TCU 1621/2026 `(I)`. | **Médio** no atendimento e encaminhamento presencial `(F)`; **Baixo** sobre os contratos MTE–Caixa e MTE–Dataprev `(I)`. | **Alto:** atendimento local ao trabalhador desempregado `(I)`. | **Lastro `(F)`/`(I)`:** atua na ponta sem governança sobre o Contrato 07/2026 `(F)` e com dificuldade de resolução por falta de base única de conhecimento (Acórdão 1621/2026 `(I)`). **Interpretação/Hipótese `(I)`/`(H)`:** diante da falta de alçada e de informação integrada, tende a redirecionar o cidadão ao 0800 da Caixa em casos de pagamento/bloqueio, perpetuando o pingue-pongue e resistindo a assumir responsabilidade por falhas de sistemas federais ou bancários. |

### 3.4 Categoria 4 — Governança e Regulação *(Atuação ativa hoje)*

| Ator | Categoria | Papel na jornada / Relação com o 0800 | Poder | Interesse / Impacto | Incentivos e Resistências |
| --- | --- | --- | --- | --- | --- |
| **MTE — Governança e Gestão Contratual (Secretaria-Executiva, Diretoria de Logística, DTI, Coordenação-Geral do SD e SPT)** | Governança e Regulação *(Atuação ativa hoje)* | Coordena a política pública e atua como contratante e controlador LGPD (TR 5.3.24.2) `(F)`. DTI gere tecnicamente o Contrato 20/2024 com a Coordenação-Geral do SD como requisitante; Secretário-Executivo e Diretor de Logística assinam o Contrato 07/2026; **SPT (Secretaria de Proteção ao Trabalhador)** julga recursos contra glosas contratuais (TR 7.39) `(F)`. Portarias de fiscais/gestores pendentes `(L5)`. | **Alto:** formulador da política, contratante dos dois contratos centrais (R$ 1,2 bi somados) e aplicador de glosas `(F)`. | **Alto:** legalidade, efetividade do programa, responsabilidade fiscal e atendimento às determinações do TCU (prazo de 180 dias do Acórdão 1621/2026 — termo inicial pendente `(L7)`) `(I)`. | **Lastro `(F)`/`(I)`:** centraliza a gestão dos Contratos 07/2026 e 20/2024 e o julgamento de glosas `(F)`; sofre cobranças do TCU por fragmentação informacional (Acórdão 1621/2026 `(I)`). **Interpretação/Hipótese `(I)`/`(H)`:** fragmentação interna entre unidades contratantes e temor de responsabilidade fiscal geram resistência a delegar alçada decisória à ponta ou alterar escopos contratuais complexos sem segurança jurídica. |
| **CODEFAT (Conselho Deliberativo do FAT)** | Governança e Regulação *(Atuação ativa hoje)* | Delibera diretrizes do FAT e normas infralegais do Seguro-Desemprego (Res. CODEFAT nº 957/2022 `(F)`; texto consolidado vigente pendente `(L4)`). Recebe o **Relatório Final de Execução** da Caixa em até 90 dias após o exercício (TR 6.16.5) `(F)`. | **Alto** no plano normativo infralegal e na supervisão programática do FAT `(F)`. | **Alto:** equilíbrio financeiro do FAT e efetividade do programa `(I)`. | **Lastro `(F)`:** define regras gerais e recebe prestação de contas consolidada da Caixa (TR 6.16.5). **Interpretação/Hipótese `(I)`/`(H)`:** foco macro em sustentabilidade do FAT e regras normativas gera baixa priorização de métricas micro-operacionais de atendimento telefônico/URA, salvo se provocado por órgãos de controle ou bancadas representativas. |
| **Banco Central do Brasil (BCB)** | Governança e Regulação *(Atuação ativa hoje)* | Regula contas de recebimento (incluindo Poupança Social Digital) e arranjos de pagamento, e supervisiona provedores de serviços financeiros digitais referidos no art. 1º, II do Decreto nº 13.135/2026 `(F)`. Condiciona indiretamente a operação bancária e o enquadramento regulatório dos canais digitais da Caixa `(I)`. | **Alto** sobre regulação prudencial, contas e arranjos de pagamento `(F)`; **Indireto** sobre o 0800 de política pública `(I)`. | **Médio:** conformidade e segurança do sistema financeiro `(I)`. | **Lastro `(F)`:** supervisiona instituições financeiras e arranjos digitais previstos no Decreto 13.135/2026 (art. 1º, II). **Interpretação/Hipótese `(I)`/`(H)`:** foco em estabilidade bancária e prevenção à fraude tende a reforçar controles de segurança nos canais financeiros, com baixo incentivo para intervir em falhas de atendimento de política pública trabalhista. |

### 3.5 Categoria 5 — Controle e Fiscalização

#### A. Atuação ativa hoje

| Ator | Categoria | Papel na jornada / Relação com o 0800 | Poder | Interesse / Impacto | Incentivos e Resistências |
| --- | --- | --- | --- | --- | --- |
| **Ouvidoria / SAC Caixa** | Controle e Fiscalização *(Atuação ativa hoje)* | Recebe reclamações e escalonamentos de cidadãos sobre o atendimento/pagamento da Caixa (SAC 0800 726 0101 e Ouvidoria divulgados `(F)`). Incidência do Decreto nº 13.135/2026 sobre o SAC Caixa depende de critérios do regulador ou enquadramento como serviço financeiro digital supervisionado pelo BCB `(I)`. | **Médio** no tratamento corretivo interno de demandas escalonadas `(I)`. | **Alto:** mitigação de reclamações recorrentes, conformidade regulatória e imagem institucional `(I)`. | **Lastro `(F)`:** opera canais formais de segunda instância/atendimento bancário da própria Caixa. **Interpretação/Hipótese `(I)`/`(H)`:** incentivo a conter escalonamentos externos (Procon/Justiça/TCU), mas com alçada limitada por ser instância interna da contratada e sujeita à separação formal entre SAC bancário e Caixa Cidadão. |
| **Ouvidoria MTE / Fala.BR** | Controle e Fiscalização *(Atuação ativa hoje)* | Canal ativo de recebimento e tratamento de reclamações, denúncias e pedidos LAI do cidadão sobre o Seguro-Desemprego e seus canais de atendimento `(F)`/`(I)`. Recebe saídas por escalonamento de trabalhadores não atendidos no 0800 `(H)`. | **Médio** na cobrança interna às áreas do MTE e na transparência passiva `(I)`. | **Alto:** defesa do usuário de serviço público (Lei 13.460/2017) e resposta a manifestações `(I)`. | **Lastro `(F)`/`(I)`:** atua sob marco da Lei 13.460/2017 e Lei 12.527/2011. **Interpretação/Hipótese `(I)`/`(H)`:** depende das áreas técnicas/contratuais do MTE e da Caixa para respostas conclusivas, tendendo a funcionar mais como repassador de manifestações do que como reformador estrutural do 0800 sem apoio da alta gestão. |
| **TCU (Tribunal de Contas da União)** | Controle e Fiscalização *(Atuação ativa hoje)* | Controle externo ativo sobre governança contratual, pagamentos e serviço digital: **Acórdão 135/2024** `(F)` (pagamentos 2018–2022 e governança Dataprev); **Acórdão 1114/2025** `(I)` (riscos de pagamentos indevidos e transparência no eSocial, leitura integral pendente `L7`); **Acórdão 1621/2026** `(I)` (serviço digital, sistemas paralelos, falta de base única em MTE/Sine e prazo de 180 dias, leitura integral e notificação pendentes `L7`). Sem auditoria direta ao 0800 nos três acórdãos examinados `(F)`. | **Alto:** poder determinativo, sancionador e de indução de planos de ação sobre o MTE `(F)`. | **Alto:** proteção do erário/FAT, conformidade contratual e efetividade de políticas públicas `(I)`. | **Lastro `(F)`/`(I)`:** acórdãos historicamente concentrados em evitar pagamentos indevidos e falhas de controle (`135/2024 (F)`, `1114/2025 (I)`), com abertura mais recente para jornada digital (`1621/2026 (I)`). **Interpretação/Hipótese `(I)`/`(H)`:** forte aversão institucional ao dano ao erário reforça o viés pró-bloqueio no ecossistema (preferência por errar bloqueando a pagar indevidamente), ainda com ponto cego específico sobre a URA 0800. |

#### B. Controle latente / condicional *(acionado sob gatilho específico)*

| Ator | Categoria | Papel na jornada / Relação com o 0800 | Poder | Interesse / Impacto | Incentivos e Resistências |
| --- | --- | --- | --- | --- | --- |
| **Polícia Federal** | Controle e Fiscalização *(Controle latente / condicional)* | Atuação condicional mediante **comunicação formal unilateral da Caixa** diante de indícios de fraude em saques/benefícios (TR 5.3.23.7) `(F)`. Não é acionada pelo cidadão no 0800, mas representa saída penal/investigativa associada a bloqueios por suspeita de fraude `(F)`/`(L)`. | **Alto** em persecução penal e investigação de fraudes `(F)`. | **Alto** quando acionada por indício de crime; **Nulo** sobre UX/espera do 0800 `(I)`. | **Lastro `(F)`:** destinatária obrigatória de comunicações de indícios de fraude (TR 5.3.23.7). **Interpretação/Hipótese `(I)`/`(H)`:** incentivo estritamente investigativo/repressivo; pode exigir sigilo sobre apurações de fraude, restringindo a transparência de explicações dadas ao cidadão em bloqueios sob suspeita `(L)`. |
| **Justiça Federal / AGU / DPU / MPF** | Controle e Fiscalização *(Controle latente / condicional)* | Foro contratual e cumprimento de ordens judiciais de pagamento ou contestação (TR 5.3.12–5.3.13) `(F)`; atuação potencial em litígios individuais ou tutela coletiva por barreiras de acesso e bloqueios não esclarecidos `(H)`. | **Alto** em decisões vinculantes individuais e estruturais `(F)`. | **Alto** quando provocados: garantia de direitos sociais (DPU/MPF/Judiciário) e defesa da União (AGU) `(I)`. | **Lastro `(F)`:** ordens judiciais impõem execução compulsória no Contrato 07/2026 (TR 5.3.12–5.3.13). **Interpretação/Hipótese `(I)`/`(H)`:** atuam de modo reativo após esgotamento ou fracasso dos canais administrativos; judicialização individual resolve o caso pontual sem necessariamente corrigir o desenho estrutural da URA. |
| **ANPD (Autoridade Nacional de Proteção de Dados)** | Controle e Fiscalização *(Controle latente / condicional)* | Fiscalização condicional de conformidade LGPD prevista nas cláusulas 10.12–10.13 do Contrato 07/2026 `(F)`. Acionável diante de incidentes de segurança ou questionamento sobre o uso secundário/comercial de dados dos beneficiários pela Caixa (cláusula 10.3) `(I)`. | **Alto** em sanções e diretrizes de proteção de dados `(F)`. | **Médio/Alto** se acionada sobre base legal, transparência na URA e uso comercial de dados `(I)`. | **Lastro `(F)`:** referida expressamente nas cláusulas 10.12–10.13 do Contrato 07/2026. **Interpretação/Hipótese `(I)`/`(H)`:** atuação dependente de denúncia, incidente ou agenda prioritária de fiscalização; sem provocação específica, a cláusula 10.3 tende a permanecer sem escrutínio ativo. |
| **Senacon e Procons / SNDC** | Controle e Fiscalização *(Controle latente / condicional)* | Controle condicional conforme o enquadramento do Decreto nº 13.135/2026 (vigência 02/11/2026): canal telefônico dedicado aos Procons (art. 22) e competência sancionadora da Senacon, sem prejuízo do SNDC (art. 23) `(F)`. Incidência sobre o 0800 726 0207 condicionada à caracterização como suporte a serviço financeiro digital (Caixa Tem/Poupança Social Digital) vs. serviço público regido pela Lei 13.460/2017 `(I)`. | **Médio a Alto** em fiscalização consumerista caso confirmada a incidência `(F)`/`(I)`. | **Alto** na defesa do consumidor caso o canal caia sob o Decreto 13.135/2026 `(I)`. | **Lastro `(F)`/`(I)`:** competência sancionadora formal no Decreto 13.135/2026 `(F)`, porém sob disputa/incerteza de regime jurídico frente à Lei 13.460/2017 `(I)`. **Interpretação/Hipótese `(I)`/`(H)`:** a zona cinzenta regulatória cria espaço para resistência da Caixa em se submeter aos padrões rígidos do decreto (5 níveis de URA, 20s de espera, atendimento humano diário) no 0800 726 0207. |

---

## 4. Matriz de Poder × Interesse / Impacto `(I)`

| Quadrante `(I)` | Atores enquadrados | Implicação estratégica para o redesenho do 0800 |
| --- | --- | --- |
| **Alto Poder / Alto Interesse-Impacto** *(Gerenciar de perto — núcleo decisório)* | `MTE — Governança e Gestão Contratual`, `MTE — Decisão Operacional (SIRCA)`, `Caixa — Direção Contratual e Área Comercial`, `Caixa — Retaguarda Operacional e Risco`, `Dataprev`, `CODEFAT`, `TCU` | Concentram os contratos (R$ 1,2 bi), as regras de bloqueio e a pressão de auditoria. Nenhuma reforma da URA, do IMR ou da integração SIRCA avança sem destravar os incentivos deste bloco. |
| **Alto Poder / Baixo-Médio Interesse no 0800** *(Manter satisfeitos / alinhar interfaces)* | `Receita Federal do Brasil (RFB)`, `Empregadores / RH` *(alto poder causal)*, `Banco Central do Brasil (BCB)`, `Polícia Federal` *(latente)*, `Justiça Federal / AGU / DPU / MPF` *(latente)*, `ANPD` *(latente)*, `Senacon e Procons / SNDC` *(latente)* | Não se importam com o desempenho diário do 0800, mas fabricam parte das devoluções/bloqueios (RFB e Empregadores) ou podem impor restrições severas quando acionados (controle latente e BCB). |
| **Baixo-Médio Poder / Alto Interesse-Impacto** *(Empoderar / dar voz e alçada)* | `Trabalhador / Segurado`, `Caixa — Atendimento 0800 (e eventual BPO/subcontratada [L])`, `Caixa — Rede Física Presencial`, `SRTb`, `Rede Sine`, `Ouvidoria / SAC Caixa`, `Ouvidoria MTE / Fala.BR` | Sofrem diretamente os custos do desalinhamento (o cidadão pela perda de renda; a linha de frente e as ouvidorias pelo volume de recontatos sem alçada resolutiva). |

---

## 5. Pontos de entrada, pontos de saída e ciclos de "pingue-pongue" na jornada do 0800

### 5.1 Pontos de entrada no 0800 726 0207

1. **Entrada primária (uso direto / informacional ou exclusão digital):**
   * O `Trabalhador / Segurado` liga diretamente ao 0800 para requerer ou obter informações sobre o benefício (conforme FAQ oficial `(F)`), seja por preferência telefônica ou por dificuldade/exclusão no acesso digital.
2. **Entradas reativas / por falha (*failure demand*) e seus atores-gatilho:**
   * `Empregadores / RH` (`H3a`): omissão, atraso ou erro no envio de vínculo/desligamento (eSocial / Empregador Web) trava a habilitação.
   * `Dataprev` (`H2` / `H3a`): assincronia ou falha no processamento/troca de informações entre bases gera divergência de status entre canais.
   * `MTE — Decisão Operacional (SIRCA)` (`H2` / `H3a`): bloqueios, suspensões ou pendências decisórias no sistema do benefício.
   * `Caixa — Retaguarda Operacional e Risco` (TR 5.3.23.1 / 5.3.14 / 5.3.5.2 — `H3b`): bloqueio preventivo de cartão/senha, contestação de saque ou devolução de parcela por divergência cadastral.
   * `Receita Federal do Brasil (RFB)` (TR 5.3.5.2 — `H3b`): divergência de nome/data de nascimento ou irregularidade na base de CPF que dispara devolução de parcela.
   * `Rede Sine`, `SRTb` e `Caixa — Rede Física Presencial`: encaminhamentos, orientações inconclusivas ou transbordo presencial para o 0800.

### 5.2 Pontos de saída a partir do 0800 726 0207

1. **Saídas resolutivas (encerramento real da demanda no canal):**
   * Resposta informacional/orientação concluída na própria URA (24x7) ou no atendimento humano (`Caixa — Atendimento 0800`), ou ação resolutiva efetivamente concluída pela `Caixa — Retaguarda Operacional e Risco` sem exigir novo deslocamento nem nova ligação.
2. **Transbordos operacionais (com e sem registro formal):**
   * **Com registro formal:** abertura/encaminhamento formal de demanda ao `MTE — Decisão Operacional (SIRCA)` para análise de bloqueio, desbloqueio ou devolução (TR 5.3.22).
   * **Sem registro formal (ou transferência de encargo):** envio do cidadão para a `Caixa — Rede Física Presencial`, `Rede Sine` ou `SRTb`, ou devolução prática do encargo para o próprio trabalhador corrigir dados junto aos `Empregadores / RH` ou à `Receita Federal do Brasil (RFB)`.
3. **Saídas por ruptura ou escalonamento:**
   * **Ruptura / abandono:** desistência do cidadão por looping na URA (`H3b.1`) ou indisponibilidade do atendimento humano fora da grade (sem domingo e após 16h aos sábados `(F)`).
   * **Escalonamento institucional / defesa / controle:** `Ouvidoria / SAC Caixa`, `Ouvidoria MTE / Fala.BR`, `Senacon e Procons / SNDC`, `ANPD` ou `Justiça Federal / AGU / DPU / MPF`.
   * **Saída unilateral de persecução penal (sem iniciativa do cidadão):** comunicação formal da `Caixa — Retaguarda Operacional e Risco` à `Polícia Federal` em caso de indício de fraude (TR 5.3.23.7 `(F)`).

### 5.3 Os 3 ciclos críticos de "pingue-pongue" (reentrada no 0800)

1. **Ciclo 1 — `Caixa — Atendimento 0800` ↔ `MTE — Decisão Operacional (SIRCA)` / `Dataprev`:** o atendente ou a URA não tem alçada/integração em tempo real ou depende de atualização na retaguarda; o trabalhador aguarda e liga novamente ao 0800 quando o status não muda.
2. **Ciclo 2 — `Caixa — Atendimento 0800` ↔ `Caixa — Rede Física Presencial` / `Rede Sine` / `SRTb`:** o cidadão é encaminhado ao atendimento presencial (sem registro formal ou sem base única de conhecimento `(I)`) e, sem resolução definitiva, retorna ao 0800.
3. **Ciclo 3 — `Caixa — Atendimento 0800` / `Caixa — Retaguarda Operacional e Risco` ↔ `Empregadores / RH` ou `Receita Federal do Brasil (RFB)`:** o trabalhador recebe o encargo de corrigir vínculo ou CPF na origem e reentra no 0800 quando o bloqueio ou a devolução persiste por latência ou novo batimento.

---

## 6. Diagrama de Relações, Fluxos e Ciclos de Pingue-Pongue

> **Legenda visual:** Linhas contínuas (`-->`) indicam fluxo principal, gatilhos de demanda, governança ativa ou transbordo formal; linhas tracejadas (`-.->`) destacam **ciclos de pingue-pongue (reentrada)**, **ruptura/abandono**, **controle latente/condicional** e a **comunicação unilateral de fraude à PF**. O nó `URA / Plataforma Caixa Cidadão (0800 726 0207)` está representado como **canal/infraestrutura de mediação**, fora das 5 categorias de atores.

```mermaid
flowchart TB
    subgraph sg_gov ["4. Governanca e Regulacao (Atuacao ativa hoje)"]
        MTE_GOV["MTE - Governanca e Gestao Contratual (Sec.-Exec., Logistica, DTI, CG-SD e SPT)"]
        CODEFAT["CODEFAT (Conselho Deliberativo do FAT)"]
        BCB["Banco Central do Brasil (BCB)"]
    end

    subgraph sg_up ["2. Fontes de Dados e Insumos Upstream"]
        EMP["Empregadores / RH"]
        RFB["Receita Federal do Brasil (RFB)"]
    end

    subgraph sg_dem ["1. Demandante"]
        TRAB["Trabalhador / Segurado (requerente e beneficiario)"]
    end

    subgraph sg_infra ["Infraestrutura / Canal de Mediacao (Nao e ator)"]
        URA(["URA / Plataforma Caixa Cidadao (0800 726 0207) - Canal 24x7"])
    end

    subgraph sg_op ["3. Operacao e Atendimento"]
        CX_DIR["Caixa - Direcao Contratual e Area Comercial (Contrato 07/2026 e cl. 10.3)"]
        CX_AT["Caixa - Atendimento 0800 (e eventual BPO/subcontratada - L)"]
        CX_RET["Caixa - Retaguarda Operacional e Risco (5.3.23.1 / 5.3.5.2 / 5.3.14)"]
        CX_FIS["Caixa - Rede Fisica Presencial (Agencias, Lotericas e Caixa Aqui)"]
        MTE_OP["MTE - Decisao Operacional (SIRCA)"]
        DATAPREV["Dataprev (Contrato 20/2024)"]
        SRTB["SRTb (Superintendencias Regionais do Trabalho)"]
        SINE["Rede Sine"]
    end

    subgraph sg_ctrl_at ["5A. Controle e Fiscalizacao (Atuacao ativa hoje)"]
        OUV_CX["Ouvidoria / SAC Caixa"]
        OUV_MTE["Ouvidoria MTE / Fala.BR"]
        TCU["TCU (Tribunal de Contas da Uniao)"]
    end

    subgraph sg_ctrl_lat ["5B. Controle e Fiscalizacao (Controle latente / condicional)"]
        PF["Policia Federal (TR 5.3.23.7)"]
        JUST["Justica Federal / AGU / DPU / MPF (TR 5.3.12-5.3.13)"]
        ANPD["ANPD (Clausulas 10.12-10.13)"]
        SENACON["Senacon e Procons / SNDC (Decreto 13.135/2026 - I)"]
    end

    %% Governanca e Regulacao
    CODEFAT -->|"Regras Res. 957/2022"| MTE_GOV
    CX_DIR -->|"Relatorio Final Execucao (TR 6.16.5)"| CODEFAT
    MTE_GOV -->|"Contrato 07/2026 e glosas (SPT)"| CX_DIR
    MTE_GOV -->|"Contrato 20/2024 (DTI/CG-SD)"| DATAPREV
    BCB -->|"Regulacao financeira/contas"| CX_DIR

    %% Entradas na jornada (Primaria e Failure Demand)
    TRAB -->|"Entrada primaria (FAQ / exclusao digital)"| URA
    EMP -->|"Gatilho H3a: erro/omissao eSocial/Empregador Web"| DATAPREV
    DATAPREV -->|"Gatilho H2/H3a: assincronia/status"| TRAB
    MTE_OP -->|"Gatilho H2/H3a: bloqueio/devolucao"| TRAB
    RFB -->|"Base CPF (TR 5.3.5)"| CX_RET
    CX_RET -->|"Gatilho H3b: bloqueio cartao/senha ou devolucao CPF"| TRAB

    %% Mediação na URA e Atendimento 0800
    URA -->|"Transbordo humano (seg-sex 8h-21h; sab 10h-16h)"| CX_AT
    URA -->|"Saida resolutiva (autoatendimento 24x7)"| TRAB
    URA -.->|"Ruptura: looping URA / fora de horario (recontato)"| TRAB
    CX_DIR -->|"Scripts, metas e diretrizes de canal"| CX_AT
    CX_AT -->|"Saida resolutiva (orientacao/acao)"| TRAB
    CX_AT -->|"Acionamento interno bloqueio/contestacao"| CX_RET
    CX_RET -->|"Saida resolutiva (desbloqueio/tratamento)"| TRAB

    %% Transbordos operacionais (com e sem registro formal)
    CX_AT -->|"Transbordo COM registro formal (via SIRCA)"| MTE_OP
    MTE_OP <-->|"Batimento / atualizacao"| DATAPREV

    %% Ciclos de Pingue-Pongue (tracejados)
    CX_AT -.->|"Pingue-pongue 1: sem resolucao/atualizacao SIRCA"| MTE_OP
    MTE_OP -.->|"Pingue-pongue 1: status inalterado gera reentrada no 0800"| CX_AT

    CX_AT -.->|"Pingue-pongue 2: envio sem registro presencial"| CX_FIS
    CX_FIS -.->|"Pingue-pongue 2: devolucao ao 0800"| CX_AT
    CX_AT -.->|"Pingue-pongue 2: envio sem registro ao Sine/SRTb"| SINE
    SINE -.->|"Pingue-pongue 2: sem base unica (1621/2026 - I) gera volta ao 0800"| CX_AT
    CX_AT -.->|"Pingue-pongue 2: envio sem registro"| SRTB
    SRTB -.->|"Pingue-pongue 2: devolucao ao 0800"| CX_AT

    CX_AT -.->|"Pingue-pongue 3: encargo de correcao na origem"| EMP
    EMP -.->|"Pingue-pongue 3: persistencia do bloqueio gera reentrada no 0800"| CX_AT
    CX_RET -.->|"Pingue-pongue 3: encargo de regularizacao CPF"| RFB
    RFB -.->|"Pingue-pongue 3: persistencia da devolucao gera reentrada no 0800"| CX_AT

    %% Controle Ativo e Latente / Escalonamentos
    TRAB -.->|"Escalonamento ativo"| OUV_CX
    TRAB -.->|"Escalonamento ativo"| OUV_MTE
    TCU -->|"Auditorias e determinacoes (135/2024 F; 1114/2025 e 1621/2026 I)"| MTE_GOV

    CX_RET -.->|"Saida unilateral: indicio de fraude (TR 5.3.23.7)"| PF
    TRAB -.->|"Escalonamento condicional: judicializacao"| JUST
    TRAB -.->|"Escalonamento condicional: LGPD / cl. 10.3"| ANPD
    TRAB -.->|"Escalonamento condicional: Decreto 13.135/2026 (I)"| SENACON
```
