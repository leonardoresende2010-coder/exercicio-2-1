# Tarefa: Elaboração de Prompt Estruturado para Deep Research

Atue como um Especialista Sênior em Engenharia de Prompts, Design de Serviços Públicos e Pesquisa de Ecossistemas (Service Design & System Mapping). Sua missão **não** é realizar a pesquisa agora, mas sim **criar um prompt de Deep Research altamente estruturado, exaustivo e otimizado** que eu utilizarei posteriormente em uma ferramenta de pesquisa profunda com acesso à web e documentos públicos.

---

## 1. O Problema Central
O atendimento telefônico automatizado (URA) da Caixa Econômica Federal para consultas e serviços relacionados ao Seguro-Desemprego apresenta gargalos críticos na experiência do cidadão. Observa-se uma alta incidência de falhas na resolução no primeiro contato (FCR), retenção indevida na árvore de navegação, desencontro de informações entre bases governamentais e a consequente geração de recontatos sucessivos ou transbordo forçado para canais presenciais (agências da Caixa ou postos do SINE). Para diagnosticar a raiz desses atritos e propor melhorias sistêmicas, é necessário compreender quem são todos os atores — visíveis e invisíveis — que operam, regulam, integram dados ou sofrem os impactos desse fluxo de atendimento.

## 2. Contexto do Serviço Escolhido
O prompt de pesquisa que você vai redigir deve instruir o pesquisador a investigar profundamente as seguintes dimensões do serviço:
* **Órgão Operador e Parceiros Institucionais:** A Caixa Econômica Federal (como agente operador/pagador do benefício via contratos de prestação de serviços) e sua interface direta com o Ministério do Trabalho e Emprego (MTE), o Conselho Deliberativo do Fundo de Amparo ao Trabalhador (CODEFAT) e a Dataprev (responsável pelo processamento dos requerimentos e validação de dados).
* **Canal Específico:** A Unidade de Resposta Audível (URA) da Caixa (telefone 0800 726 0207 e central Caixa Cidadão), considerando sua arquitetura conversacional, árvores de decisão, integração via APIs/webservices com bases externas e pontos de transbordo para atendimento humano (call centers terceirizados).
* **Público-Alvo:** Trabalhadores formais dispensados sem justa causa, muitas vezes em situação de vulnerabilidade socioeconômica, urgência financeira e diferentes níveis de letramento digital, que buscam informações sobre habilitação, parcelas, divergências cadastrais, bloqueios ou recursos.
* **Arcabouço Normativo e Contratual:** Leis e resoluções do CODEFAT que regem o Seguro-Desemprego, regras de SLA (Acordos de Nível de Serviço) entre MTE e Caixa, normativos da Anatel/DEC (SAC) aplicáveis ao atendimento telefônico e diretrizes de transparência e proteção de dados (LGPD).
* **Falhas e Recontatos:** Sintomas conhecidos como looping na URA, mensagens genéricas de erro ("divergência cadastral", "requerimento não localizado"), desconexões abruptas, falhas na sincronização entre o aplicativo Carteira de Trabalho Digital (CTPS Digital), o Caixa Tem e a base consultada pela URA.
* **Atores Invisíveis, Bastidores, Intermediários e Controle:** Empresas terceirizadas de contact center (BPOs) contratadas pela Caixa, fornecedores de tecnologia de URA/telefonia e integradores de TI (como a própria TI da Caixa e Dataprev), intermediários informais (despachantes, contadores, redes de apoio comunitário) e órgãos de controle e defesa (TCU, CGU, Defensoria Pública da União - DPU, Ministério Público Federal - MPF e Procons).

## 3. Objetivo Final da Pesquisa
O prompt de Deep Research que você vai construir deve ser desenhado para gerar um insumo estratégico que cumpra dois objetivos práticos imediatos:
1. **Mapeamento Completo de Stakeholders:** Subsidiar a identificação exaustiva de todos os atores do ecossistema, classificando-os por nível de influência, interesse, papel na jornada (frontstage vs. backstage) e poder de decisão sobre a URA e as regras de negócio.
2. **Preparação para Pesquisa de Campo (Entrevistas):** Fornecer base factual, terminologia técnica, pontos cegos e hipóteses de atrito que me permitam selecionar os informantes-chave ideais e elaborar roteiros de entrevistas em profundidade altamente direcionados com gestores, operadores, especialistas de TI e cidadãos.

## 4. Critérios de Sucesso do Prompt a Ser Gerado
Para que eu considere o seu output excelente, o prompt de Deep Research que você me entregar deve obedecer rigorosamente aos seguintes critérios:
* **Estruturação Modular:** Deve conter definição clara de Persona para a IA pesquisadora, Contexto, Perguntas Norteadoras divididas por eixos temáticos, Metodologia de Busca (tipos de fontes prioritárias: acórdãos do TCU, resoluções do CODEFAT, relatórios de ouvidoria, reclamações no Reclame Aqui/Consumidor.gov.br, editais de licitação de BPO/URA) e Formato de Saída esperado (tabelas de atores, matrizes de atrito e lacunas de informação).
* **Profundidade Investigativa:** Deve instruir a IA a não se limitar a respostas superficiais ou institucionais de fachada, exigindo a busca por evidências reais de falhas técnicas, gargalos de integração de dados e disputas de responsabilidade entre órgãos.
* **Foco Acionável:** O resultado esperado da pesquisa deve conectar cada ator identificado a possíveis perguntas ou temas de investigação para a etapa posterior de entrevistas.
* **Clareza e Precisão:** O texto do prompt gerado deve ser livre de ambiguidades, pronto para ser copiado e colado diretamente em uma ferramenta de Deep Research.