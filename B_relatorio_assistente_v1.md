# B_relatorio_assistente_v1.md
# Relatório de pesquisa v1 — Ecossistema de atendimento do Seguro-Desemprego pela URA da Caixa

**Data de referência:** 10 de dezembro de 2026  
**Objeto:** atendimento telefônico Caixa Cidadão, número 0800 726 0207, no contexto da jornada do Seguro-Desemprego do trabalhador formal.  
**Natureza desta versão:** pesquisa documental inicial. Não substitui entrevistas, extração de dados operacionais nem análise de contratos internos da Caixa.

## Nota metodológica e escala de evidência

Este relatório distingue: **(F) fato documentado**, quando há fonte oficial ou documento identificável; **(I) indício**, quando há evidência parcial que não demonstra integralmente a hipótese; **(H) hipótese de pesquisa**, a ser testada; e **(L) lacuna**, informação não localizada em fonte pública consultada. A existência de reclamações individuais ou de inconsistências em sistemas não permite, isoladamente, concluir que haja falha sistêmica na URA.

O escopo concentra-se no trabalhador formal, embora algumas páginas e normas abranjam outras modalidades do Seguro-Desemprego. O telefone 0800 726 0207 é o canal Caixa Cidadão, que também atende PIS, benefícios sociais, FGTS e Cartão Social; portanto, não deve ser descrito como uma central exclusiva do Seguro-Desemprego.

---

## 1. Síntese executiva do ecossistema

A jornada do Seguro-Desemprego é institucionalmente distribuída. O Ministério do Trabalho e Emprego (MTE) responde pela política pública e pela supervisão da habilitação, concessão e pagamento; a Dataprev presta serviços de tecnologia e processamento de dados; a Caixa atua como agente pagador e oferece canais para consulta de parcelas e informações de pagamento; e a rede pública de atendimento inclui Superintendências Regionais do Trabalho e unidades do Sistema Nacional de Emprego (Sine), entre outros agentes credenciados. O trabalhador, entretanto, percebe a jornada como uma única necessidade: requerer, acompanhar, entender pendências e receber o benefício.

A página oficial da Caixa informa que o cidadão pode acompanhar a situação das parcelas pelo aplicativo Benefícios Sociais CAIXA, Caixa Tem, Portal Cidadão, Carteira de Trabalho Digital, Portal Emprega Brasil e pelo Serviço de Atendimento ao Cidadão no 0800 726 0207. A mesma página diferencia a atribuição informacional: dúvidas sobre concessão e valor devem ser verificadas nos canais do MTE. A Caixa também informa que o atendimento eletrônico do Caixa Cidadão funciona 24 horas por dia, sete dias por semana, enquanto o atendimento humano ocorre de segunda a sexta-feira, das 8h às 21h, e aos sábados, das 10h às 16h. Esses dados descrevem a oferta publicada, mas não demonstram taxa de resolução, tempo de espera, abandono ou qualidade efetiva da URA.

Há evidência robusta de desafios de governança e de sistemas no macroprocesso do benefício, mas ela não deve ser confundida com prova de defeitos específicos da URA. O Acórdão 135/2024-TCU-Plenário, referente ao processo 006.464/2022-0, examinou a eficiência e a regularidade dos pagamentos entre janeiro de 2018 e junho de 2022. O Tribunal apontou fragilidades de governança contratual e supervisão do MTE sobre a Dataprev, além de indícios de pagamentos em quantidade superior à prevista em lei. O achado demonstra riscos no processamento e nos controles do programa; não comprova, por si só, que a URA tenha baixa resolução ou que retenha chamadas indevidamente.

Em 2 de julho de 2026, o TCU divulgou auditoria do serviço digital de Seguro-Desemprego para trabalhadores formais, destacando a existência de sistemas paralelos e limitações no serviço digital, inclusive duplicidade de inserção de dados por empregadores. É um sinal atual de fragmentação e de fricção na jornada digital. A conexão entre essas limitações e a árvore de navegação do 0800, porém, precisa ser verificada separadamente.

A conclusão inicial é que o problema de pesquisa mais promissor não é presumir que a URA seja a origem de todas as falhas, mas investigar como a fragmentação de responsabilidades, sistemas, canais e critérios de encaminhamento se manifesta para o trabalhador que procura informação por telefone. As principais lacunas são: fluxograma vigente da URA; sistemas e interfaces consultados por ela; critérios de autenticação e transbordo; indicadores de FCR, abandono e repetição de chamadas; contrato e SLAs específicos do canal; e identidade dos fornecedores de contact center, caso existam contratos terceirizados aplicáveis a esse atendimento.

## 2. Matriz de atores e stakeholders

| Ator / instituição | Categoria e camada | Papel documentado ou hipótese de papel | Poder / influência | Interesse / impacto | Atritos ou interfaces a investigar |
|---|---|---|---|---|---|
| Trabalhador requerente/beneficiário | Usuário; frontstage | Requer, consulta, acompanha pendências e recebe parcelas. | Baixo sobre regras; alto poder de sinalizar falhas pela experiência e reclamações. | Muito alto: renda e subsistência. | Informações divergentes, autenticação, deslocamentos, demora e falta de explicação. |
| MTE — áreas de gestão de benefícios | Institucional; backstage/governança | Coordena a política e supervisiona habilitação, concessão e pagamento; responde pela gestão do programa. | Alto: política, regras e supervisão. | Alto: efetividade, legalidade e controle do programa. | Qualidade dos dados, fiscalização contratual, coordenação com Caixa e Dataprev. |
| CODEFAT | Governança normativa | Delibera diretrizes e normas do FAT e do Programa do Seguro-Desemprego; a Resolução 957/2022 disciplina concessão, processamento e pagamento. | Alto no plano normativo. | Alto: sustentabilidade e conformidade do programa. | Atualização normativa, clareza de responsabilidades e monitoramento. |
| Dataprev | Tecnologia e processamento; backstage | Opera soluções de TI e processamento do Seguro-Desemprego, incluindo captura de dados, batimentos com outras bases e geração de parcelas, conforme documentação contratual do MTE. | Alto na execução tecnológica; não é o formulador da política. | Alto: disponibilidade, integridade e cumprimento contratual. | Qualidade dos batimentos, regras implementadas, testes, prazos e governança contratual. |
| Caixa Econômica Federal | Agente operador/pagador e canal de atendimento | Efetua pagamentos e mantém canais de consulta; disponibiliza o Caixa Cidadão 0800 726 0207. | Alto sobre pagamento e atendimento sob sua operação; limitado sobre concessão e valor definidos pelo MTE. | Alto: continuidade, segurança e qualidade do atendimento. | Fronteira entre informação de pagamento e decisão sobre concessão; consistência entre canais. |
| URA / plataforma de telefonia Caixa Cidadão | Sistema de atendimento; frontstage tecnológico | Disponibiliza atendimento eletrônico e roteamento telefônico. O fluxo detalhado não foi localizado. | Médio: controla opções, mensagens e encaminhamentos dentro do canal. | Alto: disponibilidade e experiência do usuário. | Menu, reconhecimento de intenção, autenticação, mensagens de erro e transferência. |
| Atendente humano do Caixa Cidadão | Operacional; frontstage | Atendimento humano divulgado pela Caixa em horários determinados. | Baixo a médio; depende dos sistemas e permissões disponíveis. | Alto: resolução, qualidade e cumprimento de procedimentos. | Limites de acesso, scripts, escalonamento e dependência de áreas internas. |
| Superintendências Regionais do Trabalho | Rede pública; atendimento/execução | Unidades descentralizadas do MTE; prestam orientação e executam ações relacionadas às políticas de trabalho. | Médio/alto na orientação e em atividades descentralizadas. | Alto: acesso do cidadão e execução local. | Encaminhamentos entre atendimento telefônico, digital e presencial. |
| Sine e postos credenciados | Rede pública; frontstage/intermediário | Integram a rede de atendimento; podem receber requerimentos e orientar trabalhadores conforme credenciamento e arranjos locais. | Médio, variável por atribuição local. | Alto. | Variação de capacidade municipal/estadual, integração e informação disponível. |
| Empregadores / RH / eSocial | Fonte de dados e ator upstream | Prestam informações laborais que alimentam processos do benefício; auditoria do TCU de 2026 apontou sistemas paralelos e duplicidade de inserção em plataformas digitais. | Médio: qualidade e tempestividade dos dados de origem. | Médio/alto: conformidade e retrabalho. | Divergências cadastrais, duplicidade e correção de dados. |
| Órgãos de controle — TCU e CGU | Controle externo/interno | Avaliam governança, conformidade, resultados e controles. O TCU publicou auditorias específicas do programa e do serviço digital. | Alto por recomendações e determinações dentro de suas competências. | Alto: legalidade e eficiência. | Implementação das recomendações e qualidade de evidências de desempenho. |
| Ouvidorias e canais de defesa do usuário | Controle e manifestação | Recebem reclamações, solicitações e denúncias; a Caixa divulga SAC e Ouvidoria, e a Dataprev informa integração de sua Ouvidoria ao Fala.BR. | Médio: não operam o benefício, mas geram sinais e encaminhamentos. | Alto: tratamento e resposta às manifestações. | Classificação das demandas e encaminhamento ao órgão competente. |
| Fornecedores de contact center/BPO | Terceirizado; hipótese a confirmar | Podem prover operação humana, tecnologia ou infraestrutura, mas não foi identificada evidência pública suficiente que vincule empresas específicas ao atendimento do 0800 726 0207 no recorte. | Indeterminado. | Indeterminado. | Contratos, escopo, subcontratação, SLAs e acesso a sistemas. |
| Fornecedores de telefonia/infraestrutura | Tecnológico; backstage | Possíveis provedores de conectividade, telefonia e plataforma. | Indeterminado sem contratos e arquitetura. | Médio/alto. | Disponibilidade, gravação, segurança e integração. |
| DPU, MPF e entidades de defesa do consumidor | Defesa de direitos; controle externo | Potenciais atores em casos de barreiras de acesso e violação de direitos; não foi localizada nesta busca evidência específica suficiente de atuação relativa a essa URA. | Variável, conforme caso e instrumento. | Alto quando há barreira a direito social. | Acessibilidade, exclusão digital e reparação de danos. |

## 3. Anatomia das falhas técnicas, operacionais e contratuais

### 3.1 Governança institucional e fronteiras de responsabilidade

A Lei 7.998/1990 institui o Programa do Seguro-Desemprego e o FAT. A Resolução CODEFAT 957/2022 dispõe sobre concessão, processamento e pagamento. A página institucional de competências do MTE atribui ao Departamento de Gestão de Benefícios a supervisão e coordenação das ações de habilitação, concessão e pagamento, observadas competências específicas para modalidades como o seguro-defeso. O TCU, no Acórdão 135/2024, descreve o MTE como gestor do programa, a Dataprev como responsável pelo processamento de dados e batimentos, e a Caixa como agente responsável pelo pagamento ao beneficiário.

A página de perguntas frequentes da Caixa é particularmente útil para a delimitação da jornada: o cidadão pode consultar a parcela em canais da Caixa e do MTE, mas dúvidas sobre concessão e valor devem ser tratadas nos canais do MTE. Portanto, um atendente da Caixa pode não ter competência para alterar decisão de habilitação, corrigir dados de origem ou julgar recurso. Essa limitação não significa necessariamente falha do atendente; pode ser consequência da divisão institucional.

**Hipótese H1:** parte das chamadas repetidas decorre de o cidadão procurar o canal pagador para resolver uma questão de concessão, ou ser encaminhado entre canais sem explicação suficiente.  
**Como testar:** classificar motivos de contato, transbordos e recontatos; comparar a informação fornecida na URA com os canais recomendados pelo MTE.

### 3.2 Arquitetura e integração de dados

O Contrato MTE-Dataprev nº 20/2024 e seus anexos descrevem soluções relacionadas ao Seguro-Desemprego. A solução “SD — Seguro Desemprego Transacional” é descrita como responsável por capturar dados dos requerentes, processar informações com batimentos em outras bases, gerar parcelas para envio aos bancos, manter histórico de benefícios e apoiar recursos administrativos. Outra solução, “SD — Seguro-Desemprego Base de Gestão”, guarda e apresenta dados consolidados para gestão e transparência. Isso confirma a existência de componentes de processamento e gestão, mas não revela qual interface a URA da Caixa consulta, nem se a consulta é síncrona, por API, serviço intermediário ou base replicada.

O contrato também descreve procedimentos de homologação, correção e prazos de atendimento de demandas para soluções críticas, incluindo Seguro-Desemprego, CTPS e Abono Salarial. A existência de processos formais de manutenção e homologação indica dependência de gestão de mudanças e coordenação entre contratante e Dataprev; não prova indisponibilidade ou atraso em uma chamada específica.

**Hipótese H2:** diferentes canais podem apresentar estados distintos por diferença de atualização, regra de negócio, camada de consulta ou momento de processamento.  
**Lacuna L1:** não foi localizado diagrama público de integração entre URA Caixa, sistemas da Caixa, Dataprev, CTPS Digital e Caixa Tem.  
**Como testar:** solicitar arquitetura lógica, catálogo de APIs/serviços, frequência de atualização, logs de consulta e matriz de responsabilidade por cada dado exibido.

### 3.3 URA, atendimento humano e possível terceirização

A Caixa publica que o 0800 726 0207 oferece atendimento eletrônico 24x7 e atendimento humano em horários específicos. A página consultada não apresenta árvore de menus, gatilhos de transbordo, regra de prioridade, política de autenticação, taxa de abandono ou indicador de resolução no primeiro contato.

O briefing inicial menciona looping, mensagens genéricas e transbordo ineficiente. Nesta etapa, esses elementos são tratados como relatos/hipóteses a investigar, não como achados comprovados. Também não foi possível confirmar, por fonte pública consultada, que AeC, Atento, Almaviva, Liq, Konecta ou outra empresa opere especificamente o 0800 726 0207 no período analisado. Contratos de contact center de outras áreas da Caixa não bastariam para atribuir a operação desta linha.

**Hipótese H3:** scripts de atendimento, limites de acesso do atendente e regras de roteamento podem levar a encaminhamentos circulares quando a causa está em sistemas ou competências externas à Caixa.  
**Hipótese H4:** metas de tempo médio ou produtividade poderiam afetar a qualidade do atendimento se existirem e estiverem mal calibradas. Não há evidência documental suficiente para afirmar que isso ocorre.  
**Como testar:** obter contrato, termo de referência, matriz de níveis de serviço, relatórios mensais, scripts, árvore da URA, gravações amostrais anonimizadas e regras de escalonamento.

### 3.4 Regulação, SAC, LGPD e acessibilidade

O Decreto 11.034/2022 regulamentava o SAC no âmbito das relações de consumo. Entretanto, o Decreto 13.135, de 9 de outubro de 2026, publicado no DOU de 13 de outubro de 2026, revogou expressamente o Decreto 11.034/2022 e estabeleceu nova disciplina geral para o SAC. Assim, uma análise jurídica atual não deve citar o Decreto 11.034/2022 como norma vigente em dezembro de 2026. A incidência do regime de SAC sobre cada aspecto do atendimento Caixa Cidadão deve ser analisada considerando a natureza da relação, o serviço prestado e a legislação específica aplicável; não se deve presumir automaticamente que todas as regras consumeristas se aplicam sem ressalvas a toda atividade de execução de política pública.

A LGPD exige que o tratamento de dados pessoais pelo poder público esteja vinculado a finalidade pública, competência legal e bases jurídicas adequadas, com observância dos princípios de necessidade, adequação, transparência e segurança. A Dataprev informa que atua como operadora em tratamentos realizados para clientes governamentais, sob políticas públicas e instrumentos jurídicos. Isso não determina, sozinho, os papéis de controlador e operador em cada operação entre MTE e Caixa: a qualificação depende das decisões efetivamente tomadas sobre finalidade e meios do tratamento.

**Lacuna L2:** não foram localizados os avisos de privacidade e os procedimentos específicos de autenticação da URA para o Seguro-Desemprego, nem a matriz de compartilhamento de dados aplicável ao canal.  
**Como testar:** solicitar inventário de operações de tratamento, registro de compartilhamento, base legal, retenção de gravações, controles de acesso, procedimento para contestação de identidade e avaliação de acessibilidade.

## 4. Mapa de evidências documentais e achados de auditoria

1. **Lei nº 7.998/1990 — Planalto.** Marco legal do Programa do Seguro-Desemprego e do FAT. Deve ser lida em versão compilada e atualizada, considerando alterações posteriores.  
   Fonte: https://planalto.gov.br/ccivil_03/leis/l7998compilado.htm

2. **Resolução CODEFAT nº 957, de 21 de setembro de 2022.** Disciplina normas relativas à concessão, processamento e pagamento do benefício. É referência central para reconstruir o processo prescrito.  
   Fonte: https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf

3. **Caixa — Perguntas Frequentes sobre Seguro-Desemprego.** Identifica canais de requerimento e consulta, modalidades de pagamento e a fronteira entre dúvidas sobre concessão/valor (MTE) e canais de consulta de parcelas.  
   Fonte: https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx

4. **Caixa — Telefones e canais de atendimento.** Confirma a finalidade geral do 0800 726 0207, disponibilidade do eletrônico e horários divulgados do atendimento humano. Não apresenta indicadores de qualidade nem fluxograma da URA.  
   Fonte: https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx

5. **TCU — Acórdão 135/2024-Plenário, processo 006.464/2022-0.** Auditoria integrada de eficiência e conformidade dos pagamentos do Seguro-Desemprego entre janeiro de 2018 e junho de 2022. Identificou fragilidades de governança contratual e supervisão sobre a Dataprev e indícios de parcelas em quantidade superior à prevista. Não é auditoria específica da URA.  
   Fonte: https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio

6. **TCU — notícia de 2 de julho de 2026 sobre auditoria do serviço digital do Seguro-Desemprego.** Relata sistemas paralelos e limitações no serviço digital para trabalhadores formais, com necessidade de integração ao eSocial. É relevante para a jornada digital e para investigar reflexos no atendimento telefônico, mas não demonstra defeito da URA.  
   Fonte: https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais

7. **MTE — Contrato nº 20/2024 com a Dataprev.** Documento contratual que descreve soluções transacionais e de gestão do Seguro-Desemprego, processamento, batimentos e geração de parcelas. Deve ser analisado integralmente, incluindo anexos e níveis de serviço.  
   Fonte: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf

8. **Decreto nº 13.135, de 9 de outubro de 2026.** Nova regulamentação do SAC, com revogação expressa do Decreto nº 11.034/2022. A análise de aplicabilidade ao canal exige enquadramento jurídico específico.  
   Fonte: https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d13135.htm

9. **Dataprev — Tratamento de dados pessoais operados.** Explica a atuação da empresa como operadora em tratamentos realizados para a Administração Pública, nos termos de políticas públicas e instrumentos jurídicos. Não substitui a análise do arranjo específico MTE-Caixa-Dataprev.  
   Fonte: https://www.dataprev.gov.br/acesso-informacao-tratamento-de-dados-pessoais/tratamento-de-dados-pessoais-operados-pela-dataprev

10. **MTE — Competências institucionais.** Descreve competências do Departamento de Gestão de Benefícios, gestão do FAT e articulação com o Sine.  
    Fonte: https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/competencias

## 5. Preparação para pesquisa de campo

### 5.1 Informantes-chave prioritários

| Perfil a entrevistar | Objetivo da entrevista | Evidências/documentos a solicitar |
|---|---|---|
| Gestor do Seguro-Desemprego no MTE | Entender regras, governança, indicadores e fronteiras de competência. | Mapa do processo, indicadores, matriz de responsabilidades, relatórios de supervisão. |
| Fiscal/gestor do contrato MTE-Dataprev | Verificar entregas, níveis de serviço, incidentes e governança contratual. | Contrato vigente, termos aditivos, catálogo de serviços, SLAs, atas e relatórios de fiscalização. |
| Equipe técnica da Dataprev | Compreender processamento, batimentos, atualização e interfaces. | Arquitetura, catálogo de APIs, logs anonimizados, janelas de processamento, gestão de incidentes. |
| Gestor do Caixa Cidadão na Caixa | Entender desenho e objetivos do 0800, canais alternativos e indicadores. | Árvore da URA, scripts, relatórios de chamadas, indicadores de abandono/FCR, protocolos. |
| Supervisor e atendentes humanos | Identificar motivos de contato, limites de acesso, escalonamento e casos não resolvidos. | Procedimentos operacionais, telas disponíveis, taxonomia de motivos e regras de transferência. |
| Responsável por contratação/fornecedor de contact center | Confirmar se há terceirização e quais atividades estão no escopo. | Edital, termo de referência, contrato, subcontratos, KPIs e penalidades. |
| Gestores de Sine e Superintendências Regionais | Identificar encaminhamentos presenciais e problemas recorrentes. | Registros agregados de atendimento, orientações recebidas, fluxos de encaminhamento. |
| Trabalhadores que utilizaram a URA | Reconstruir a jornada real e localizar pontos de ruptura. | Diário de jornada, protocolos voluntariamente fornecidos e sequência de canais utilizados. |
| Ouvidorias / defesa do usuário | Entender categorias, recorrência e destino das manifestações. | Dados agregados, classificação, tempo de resposta e reincidência. |

### 5.2 Banco inicial de hipóteses e perguntas

**MTE**
- Quais demandas sobre concessão, valor, bloqueio e pagamento devem ser resolvidas pelo MTE e quais pela Caixa?
- Qual indicador mede a resolução do problema do trabalhador entre canais, e não apenas dentro de cada órgão?
- Como o MTE monitora os encaminhamentos feitos pela Caixa?
- Quais falhas identificadas pelo TCU foram corrigidas e como se comprova a correção?

**Dataprev**
- Quais serviços e bases alimentam o estado do benefício apresentado nos canais digitais?
- Qual é a frequência de atualização e como são tratados atrasos ou falhas de integração?
- Como são rastreadas divergências entre a base transacional e a base de gestão?
- Quais informações podem ser disponibilizadas a canais de atendimento externos ao MTE?

**Caixa**
- Qual é a árvore atual da URA para Seguro-Desemprego e quando há transbordo para pessoa atendente?
- A URA consulta sistemas transacionais em tempo real ou uma camada intermediária? Como isso é monitorado?
- Quais motivos de contato não podem ser resolvidos pela Caixa e qual encaminhamento é apresentado?
- Quais indicadores são acompanhados: abandono, repetição, transferência, FCR, tempo de espera e satisfação?

**Atendentes e supervisores**
- Quais são os cinco motivos mais frequentes de contato sobre Seguro-Desemprego?
- Quais situações exigem encaminhamento ao MTE, Dataprev, Sine ou agência?
- O atendente consegue registrar uma ocorrência técnica ou apenas orientar o cidadão?
- Quais mensagens ou telas geram maior incompreensão?

**Sine / Superintendências**
- Que tipo de problema chega ao atendimento presencial depois de uma tentativa no 0800?
- Há orientações diferentes entre unidades ou municípios?
- Como é feito o encaminhamento e como o cidadão acompanha a resposta?

**Trabalhadores**
- Qual era o objetivo da ligação e o que foi selecionado na URA?
- A informação recebida foi compreensível e coerente com os demais canais?
- A pessoa conseguiu falar com atendente? Se não, o que fez em seguida?
- Quantos canais e tentativas foram necessários até resolver ou desistir?

**Ouvidoria / órgãos de controle**
- Como as manifestações relacionadas ao 0800 são classificadas?
- É possível separar reclamações sobre concessão, processamento, pagamento e atendimento?
- Existem dados de recontato ou de encaminhamento entre órgãos?

## 6. Lacunas de informação e plano de obtenção

| Lacuna | Por que importa | Como obter |
|---|---|---|
| Fluxograma atualizado da URA 0800 726 0207 | Necessário para descrever opções, autenticação e transbordo. | Pedido LAI à Caixa; entrevista com gestor do canal. |
| Indicadores de FCR, abandono, tempo de espera e repetição | Sem eles não se pode afirmar baixa resolução ou looping como fenômeno sistêmico. | Dados mensais agregados, com definição metodológica e série histórica. |
| Arquitetura de integração URA-Caixa-Dataprev-MTE | Permite verificar origem e atualização das informações. | LAI, documentação técnica e entrevistas. |
| Contrato e SLAs específicos do atendimento | Necessário para identificar operador, responsabilidades, metas e penalidades. | Portal de compras/contratos da Caixa e pedido de acesso à informação, quando aplicável. |
| Identidade de BPOs e subcontratadas | Evita atribuir operação a empresas sem evidência. | Editais, contratos, notas de empenho, termos aditivos e fiscalização. |
| Regras de autenticação e retenção de gravações | Importante para privacidade, segurança e acessibilidade. | Avisos de privacidade, inventário de tratamento e normas internas disponibilizáveis. |
| Taxonomia e volume de reclamações | Permite distinguir casos individuais de padrões recorrentes. | Dados agregados da Ouvidoria Caixa, Fala.BR, Consumidor.gov.br e demais canais, respeitadas limitações de classificação. |
| Efeito da auditoria do TCU de 2026 sobre a jornada | Pode alterar sistemas e procedimentos digitais. | Relatório completo, acórdão, plano de ação e entrevistas com MTE/Dataprev. |
| Aplicabilidade do novo Decreto do SAC ao atendimento analisado | Evita enquadramento normativo incorreto. | Parecer jurídico da Caixa/MTE e análise do Decreto 13.135/2026 e normas setoriais. |

### Pedidos de informação sugeridos

1. À Caixa: cópia ou extrato do fluxo de atendimento do 0800 726 0207 para Seguro-Desemprego, incluindo menus, regras de transbordo, horários, indicadores mensais agregados e identificação dos contratos/fornecedores responsáveis pelo canal.
2. À Caixa: indicadores mensais dos últimos 24 meses de chamadas recebidas, atendidas pela URA, transferidas, abandonadas, encerradas, repetidas (se medido), tempo médio de espera e resolução no primeiro contato, com definições metodológicas.
3. Ao MTE: matriz de responsabilidades entre MTE, Dataprev, Caixa e rede Sine para concessão, processamento, pagamento, consulta e tratamento de divergências.
4. Ao MTE: relatórios de fiscalização e níveis de serviço do contrato de processamento do Seguro-Desemprego com a Dataprev, inclusive tratamento de incidentes e mudanças.
5. À Dataprev: descrição funcional das soluções do Seguro-Desemprego que podem fornecer dados a canais de atendimento, frequência de atualização e mecanismos de auditoria, sem solicitar dados pessoais de beneficiários.

## Conclusão provisória

A evidência pública confirma uma jornada distribuída entre MTE, Dataprev, Caixa e rede de atendimento, com múltiplos canais de consulta. Também confirma que o TCU identificou fragilidades de governança e processamento no programa e, em 2026, limitações no serviço digital. Não confirma, até aqui, a taxa de FCR da URA, a existência de looping sistemático, a arquitetura técnica do 0800, nem a identidade de BPOs específicos.

A pesquisa de campo deve, portanto, testar a hipótese de que a experiência fragmentada decorre da combinação entre divisão institucional de competências, múltiplas bases e canais, limitações de acesso dos atendentes e encaminhamentos pouco transparentes. A próxima iteração deverá confrontar cada afirmação com a auditoria adversarial, retirar inferências excessivas e explicitar as evidências ainda ausentes.

---

## Referências consultadas

- BRASIL. Lei nº 7.998, de 11 de janeiro de 1990. https://planalto.gov.br/ccivil_03/leis/l7998compilado.htm
- CODEFAT. Resolução nº 957, de 21 de setembro de 2022. https://portalfat.trabalho.gov.br/wp-content/uploads/2026/09/Resolucao-no-957-de-21-de-setembro-de-2022-Revisao-do-SD.pdf
- CAIXA. Perguntas Frequentes sobre Seguro-Desemprego. https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx
- CAIXA. Telefones e canais de atendimento. https://www.caixa.gov.br/atendimento/telefones-app/Paginas/default.aspx
- TCU. Acórdão 135/2024-Plenário, processo 006.464/2022-0. https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio
- TCU. Tribunal avalia serviço digital de seguro-desemprego para trabalhadores formais, 02 jul. 2026. https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
- MTE. Contrato nº 20/2024 com a Dataprev. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/licitacoes-e-contratos/contratos/pdf/202024completo.pdf
- BRASIL. Decreto nº 13.135, de 9 de outubro de 2026. https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/decreto/d13135.htm
- DATAPREV. Tratamento de dados pessoais operados pela Dataprev. https://www.dataprev.gov.br/acesso-informacao-tratamento-de-dados-pessoais/tratamento-de-dados-pessoais-operados-pela-dataprev
- MTE. Competências institucionais. https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/institucional/competencias
