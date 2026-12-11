### Nota Metodológica e Escala Epistêmica

Esta terceira versão (**v3**) mantém a estrutura analítica dos cinco eixos obrigatórios definidos no meta-prompt e aplica rigorosamente a escala epistêmica:

* **(F) Fato documentado:** afirmação diretamente verificada no texto de norma, contrato, termo de referência, decisão de controle ou portal oficial efetivamente lido.


* **(I) Indício, interpretação ou avaliação:** evidência parcial (notícia institucional, sumário sem leitura integral de acórdão, guia de terceiros), subsunção normativa realizada pelo pesquisador ou avaliação analítica.


* **(H) Hipótese:** proposição explicativa testável empiricamente.


* **(L) Lacuna:** dado, trecho de documento ou evidência operacional não localizado, não lido na íntegra ou pendente de verificação.



---

### Tratamento dos Apontamentos da Segunda Auditoria (`audit_v2`) e Pontos Abertos

#### 1. Falhas Novas ou Residuais da v2 (Seção `b` do `audit_v2`)

| Item `audit_v2` | Falha / Risco Apontado | Decisão | Tratamento na v3 e Localização |
| --- | --- | --- | --- |
| **(b.1) Rótulos `(F)` e tom narrativo em fontes secundárias/parciais** | Acórdão 135/2024 é `(F)`, mas trechos sobre os Acórdãos 1621/2026 e 1114/2025 mantinham tom de certeza factual apesar da leitura parcial/notícia/sumário. | **(a) Corrigido com texto novo** | **Corrigido** na Introdução, Eixos 1, 2, 4 e 5: rebaixado o tom narrativo sobre os Acórdãos 1621/2026 e 1114/2025 para `(I)`/`(L)` (achados relatados em fonte secundária/sumário, sem leitura integral), reservando `(F)` para o Acórdão 135/2024 e para a existência/data de sessão do 1621/2026. |
| **(b.2) Valor e volume do Contrato nº 07/2026** | Reconciliação não explicitada entre o valor global ("R$ 383,3 milhões"), a estimativa de "170.366.759 parcelas" em 5 anos e o valor unitário ("R$ 2,25/parcela") da v1. | **(a) Corrigido com texto novo** | **Corrigido** na Introdução e Eixo 4: explicitada a relação aritmética registrada no acervo (`170.366.759 parcelas × R$ 2,25 = R$ 383.325.207,75`, compatível com `R$ 383,3 milhões` citados na v2), mantendo como `(L)` a conferência direta do quadro resumo final do documento integral no PNCP/gov.br. |
| **(b.3) Horário humano do 0800 como `(F)` absoluto** | Horários (`seg–sex 8h–21h`, `sáb 10h–16h`) tratados como `(F)` absoluto apesar de `L5` (captura integral das páginas da Caixa pendente). | **(a) Corrigido com texto novo** | **Corrigido** na Introdução, Eixos 1, 2, 3 e 5: classificado como `(F)` o que consta literalmente nos trechos lidos dos portais da Caixa e como `(L)` a completude integral das páginas/eventuais exceções ou alterações não capturadas (`L5`). |
| **(b.4) Critério discriminante H3a vs. H3b declaratório** | Falta de protocolo operacional de observação sobre como a origem será identificada na prática. | **(a) Corrigido com texto novo** | **Corrigido** no Eixo 5: definido protocolo observacional explícito para o critério discriminante (separação entre evidências documentais/contratuais de origem CAIXA vs. MTE, tabulação/campo quando disponível e diários/telas de campo anonimizados), com ressalva explícita de `(L)` onde o CRM/tabulação interna não é público (`L8`). |
| **(b.5) Uso irregular da "régua" do Decreto nº 13.135/2026** | Ambiguidade entre tratar arts. 14–16 como norma aplicável ou como referência analítica. | **(a) Corrigido com texto novo** | **Corrigido** nos Eixos 1, 4 e 5: uniformizado o tratamento dos parâmetros dos arts. 14–16 do Decreto nº 13.135/2026 como **régua analítica comparativa `(I)**`, condicionada à incidência do art. 1º, parágrafo único (serviços regulados conforme critérios do regulador ou provedores digitais supervisionados pelo BCB). |
| **(b.6) Lacuna de rastreabilidade interna entre versões** | Tabela da v2 cobria a auditoria da v1, mas não registrava alterações de redação por eixo da v2 para a v3. | **(a) Corrigido com texto novo** | **Corrigido** nesta seção: incluído quadro de regressão por eixo (Eixos 1 a 5) detalhando as mudanças introduzidas na v3. |

#### 2. Registro de Regressão por Eixo (v2 → v3)

* **Introdução e Eixo 1:** ajustado o tom sobre os Acórdãos 1621/2026 e 1114/2025 para refletir leitura parcial/secundária (`(I)`/`(L)`), explicitada a reconciliação aritmética do Contrato nº 07/2026 e uniformizado o uso dos parâmetros do Decreto nº 13.135/2026 como referência comparativa (`(I)`).
* **Eixo 2:** alinhadas as classificações de completude documental (`(F)` no trecho lido vs. `(L)` na íntegra) e explicitadas as fronteiras de observação entre *frontstage* e *backstage*.
* **Eixo 3:** refinada a separação entre evidências verificadas e lacunas de acesso/integridade (`(L)`).
* **Eixo 4:** padronizada a incidência condicionada do Decreto nº 13.135/2026 e a reconciliação dos valores do Contrato nº 07/2026.
* **Eixo 5:** detalhado o protocolo de observação empírica para discriminar **H3a** e **H3b** e mantida a coerência epistêmica de todos os *fail points*.

#### 3. Pontos Abertos / Pendências (`L2` a `L8` — Seção `c` do `audit_v2`)

Todas as lacunas listadas na Seção `(c)` do `audit_v2` são **marcadas explicitamente como `(c) pendente / em-aberto**` nesta v3 — nenhuma delas é dada como encerrada sem fonte primária integral:

* **`L2` (Severidade Alta) — Pendente / em-aberto:** páginas 19–25 e **Anexo V (IMR)** do Contrato MTE–CAIXA nº 07/2026. Permanece como **(L)**; a conclusão de que não há evidência de cobertura do 0800 até a pág. 18 é `(F)` quanto ao trecho lido e `(L)` quanto ao restante do documento/anexo.
* **`L3` (Severidade Alta) — Pendente / em-aberto:** **Anexos A1 e A3** e medições do **Anexo A2** do Contrato MTE–Dataprev nº 20/2024. Arquitetura funcional detalhada e SLAs efetivos permanecem como **(L)**.
* **`L4` (Severidade Média) — Pendente / em-aberto:** texto consolidado vigente da **Resolução CODEFAT nº 957/2022** e normas posteriores a agosto/2026. Permanece como **(L)**.
* **`L5` (Severidade Média) — Pendente / em-aberto:** captura integral das páginas institucionais da CAIXA (FAQ e telefones). Permanece como **(L)** quanto à completude/eventuais alterações fora do trecho lido.
* **`L6` (Severidade Alta) — Pendente / em-aberto:** **Relatório Final de Execução** ao CODEFAT (item 6.16.5 do TR) e contratos de suboperação (cláusula 10.5). Permanece como **(L)**.
* **`L7` (Severidade Alta) — Pendente / em-aberto:** texto integral dos **Acórdãos TCU nº 1621/2026-Plenário** e **nº 1114/2025-Plenário** e **data de notificação oficial** ao MTE. Permanece como **(L)** quanto ao inteiro teor e ao termo inicial exato dos 180 dias.
* **`L8` (Severidade Alta) — Pendente / em-aberto:** fluxograma da URA, normativos internos **`FP128`/`FP051**` (ou sucedâneos) e métricas/séries agregadas de chamadas. Permanece como **(L)**.

---

### Panorama Estrutural e Delimitação do Objeto

A operação atual (**AS-IS**) do atendimento ao Seguro-Desemprego do trabalhador formal pelo canal **0800 726 0207 (Atendimento CAIXA Cidadão)** estrutura-se sobre a repartição de atribuições entre o **Ministério do Trabalho e Emprego (MTE)**, a **Dataprev** e a **Caixa Econômica Federal (CAIXA)** **(F)**. O MTE conduz a política pública, define o número e o valor das parcelas e julga recursos administrativos **(F)**. A **Dataprev** presta serviços de tecnologia da informação e processamento do Seguro-Desemprego sob o **Contrato MTE–Dataprev nº 20/2024** (Dispensa de Licitação nº 165/2024, valor de R$ 816,6 milhões, vigência até setembro de 2027, sucessor do Contrato nº 17/2021, com ao menos dois termos aditivos) **(F)**. A **CAIXA** atua como agente operador de pagamentos sob o **Contrato MTE–CAIXA nº 07/2026** (Inexigibilidade de Licitação nº 05/2026, vigência 2026–2031, com estimativa de 170.366.759 parcelas em 5 anos ao valor unitário de R$ 2,25 — cujo produto aritmético `170.366.759 × R$ 2,25 = R$ 383.325.207,75` corresponde ao valor global de `R$ 383,3 milhões` mencionado na v2, sujeito à conferência integral do quadro resumo no PNCP/gov.br **(L)**) **(F)**.

Embora o objeto contratual do Contrato nº 07/2026 seja a **operacionalização de pagamentos** — e as 18 primeiras páginas analisadas do Termo de Referência (TR) não contenham menção expressa à URA ou ao `0800 726 0207` —, o TR prevê atuação da CAIXA em **bloqueios preventivos de cartões e senhas** (item 5.3.23.1), **atendimento a beneficiários com benefício bloqueado** (item 5.3.23.5), **devolução de parcelas por divergência de CPF na Receita Federal** (item 5.3.5.2) e **análise de contestação de saque** (item 5.3.14), além da comunicação formal com o MTE via **Portal de Demandas — SIRCA** (item 5.3.22) **(F)**. Nos trechos lidos das páginas institucionais da CAIXA, o **0800 726 0207 (Caixa Cidadão)** informa atendimento eletrônico 24x7 e atendimento humano de segunda a sexta-feira, das 8h às 21h, e aos sábados, das 10h às 16h (sem atendimento humano aos domingos), abrangendo **Seguro-Desemprego, PIS, FGTS e Cartão Social** **(F)**; a completude integral das páginas e eventual cobertura de outros programas permanecem como **(L)** (`L5`).

---

### Eixo 1: Jornada na Ótica do Cidadão (Fora para Dentro)

A jornada do trabalhador formal dispensado sem justa causa inicia-se com o recebimento do Requerimento do Seguro-Desemprego (RSD) e da Comunicação de Dispensa (CD) transmitidos pelo **Empregador Web**, portando identificador de 10 dígitos **(F)**. Entre o 7º e o 120º dia corrido da dispensa, o trabalhador solicita o benefício pela **Carteira de Trabalho Digital (CTPS Digital)**, pelo portal **Gov.br / Emprega Brasil**, pela **Plataforma Facilita**, pela **Central 158** ou presencialmente nas unidades do **SINE** e das **Superintendências Regionais do Trabalho (SRTb)** **(F)**. Barreiras de acesso digital ou falhas de autenticação no Gov.br tendem a deslocar o usuário ao atendimento presencial ou telefônico **(I)**.

O contato com o **0800 726 0207** ocorre tanto para consulta informativa quanto, com frequência, como **demanda reativa (*failure demand*)** diante de atrasos, ausência de crédito na conta indicada, bloqueios de acesso no **CAIXA Tem**, emissão/desbloqueio do Cartão Social ou interrupção de parcelas **(F)**/`(I)`. Na URA 24/7, o atendimento humano nos trechos verificados funciona de segunda a sexta (8h–21h) e aos sábados (10h–16h), sem cobertura aos domingos **(F)**/`(L)` — o que, tomado como referência analítica comparativa diante do art. 14 do Decreto nº 13.135/2026 (atendimento diário de 12 horas, das 8h às 20h, incluindo domingos), evidencia diferença relevante de cobertura horária **(I)**. Impedimentos de acesso ou validação no **CAIXA Tem** exigem **transbordo presencial obrigatório** a uma agência da CAIXA com documento de identificação e aparelho celular **(F)**.

Quando o motivo é parcela não paga ou bloqueada, a jornada apresenta rupturas e ciclos de **pingue-pongue** conforme a origem da restrição **(F)**/`(I)`:

1. **0800 / CAIXA ↔ Canais do MTE (CTPS Digital, Facilita, 158, SINE, SRTb):** quando a restrição envolve habilitação, vínculo ou determinação do MTE, o 0800 não decide o mérito nem libera a parcela, remetendo o cidadão aos canais do MTE para recurso administrativo (prazo de 120 dias da notificação) ou atendimento presencial **(F)**/`(I)`. Conforme nota oficial do TCU sobre o **Acórdão nº 1621/2026-Plenário** (sem leitura integral do acórdão **(L)**), há indício de dificuldade de resolução nos próprios canais do MTE e da rede SINE por falta de base única de conhecimento **(I)**.


2. **Cidadão ↔ Empregador/RH ↔ MTE (Empregador Web × eSocial):** divergências entre o **Empregador Web** e o **eSocial** bloqueiam o fluxo e exigem retificações do empregador antes de nova análise **(F)**/`(I)`.


3. **Cidadão ↔ RFB ↔ Gov.br ↔ CAIXA/MTE:** divergências de nome, data de nascimento ou situação cadastral do CPF na **RFB** levam à devolução imediata da parcela pela CAIXA (item 5.3.5.2 do TR), exigindo regularização na RFB antes de novo envio **(F)**/`(I)`.



As escalas ocorrem para o **SAC CAIXA (`0800 726 0101`)**, **Ouvidoria CAIXA (`0800 725 7474`)**, **Central 158**, **Fala.BR**, **Procons**, **Senacon**, **ANPD** e **Justiça Federal / DPU / MPF** **(F)**/`(I)`.

| Etapa da Jornada | Gatilho / Necessidade do Cidadão | Entrada e Canais Acionados | Transbordos, Rupturas e Ciclos de Pingue-Pongue | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **1. Solicitação Inicial** | Dispensa sem justa causa; RSD (10 dígitos) ou dificuldade digital | CTPS Digital, Gov.br, Facilita, 158, SINE, SRTb; menção a requerimento/info no 0800 726 0207 | Barreira digital, falha de login Gov.br ou erro de botão na CTPS Digital induzem ida ao SINE/SRTb ou ligação ao 158 | **(F)** canais/prazos; **(I)** falhas UI/login

 |
| **2. Consulta Financeira** | Dúvida sobre calendário, valor ou crédito após protocolo | Benefícios Sociais CAIXA, CAIXA Tem, CTPS Digital, **0800 726 0207** | Assincronia percebida entre liberação no MTE e crédito bancário alimenta chamadas repetidas ao 0800 | **(F)** canais; **(I)** *failure demand*

 |
| **3. Fricção no Meio de Pagamento** | Impedimento no CAIXA Tem, cartão/senha bloqueados ou contestação de saque | **0800 726 0207**, WhatsApp `0800 104 0 104`, Agências CAIXA, Lotéricas, *Caixa Aqui* | Impedimentos do CAIXA Tem exigem agência com celular e documento; bloqueio preventivo de cartão/senha (5.3.23.1) e contestação de saque (5.3.14) tramitam na CAIXA | **(F)** regras CAIXA Tem/TR; **(I)** fluxo Cartão

 |
| **4. Bloqueio ou Devolução** | Parcela bloqueada ou devolvida sem distinção clara da origem (CAIXA × MTE) | **0800 726 0207** seguido de CTPS Digital, Facilita, 158, SINE, SRTb, RH ou RFB | Sem alçada no 0800 sobre mérito do MTE; devolução imediata por CPF/RFB (5.3.5.2); *pingue-pongue* entre Empregador Web × eSocial e canais do MTE (recurso em 120 dias) | **(F)** origem dupla/prazos; **(I)** *pingue-pongue*

 |
| **5. Escalonamento e Tutela** | Não resolução no 0800, demora em recurso ou bloqueio sem esclarecimento | SAC (`0800 726 0101`), Ouvidoria (`0800 725 7474`), 158, Fala.BR, Procons/Senacon, ANPD, Justiça Federal | Falta de protocolo interoperável entre CAIXA e MTE; incidência condicionada do Decreto nº 13.135/2026 vs. Lei nº 13.460/2017 | **(F)** canais/normas; **(I)** enquadramento jurídico; **(L)** registro de transbordo

 |

---

### Eixo 2: Processos de Frontstage e de Backstage

* **Frontstage (experiência do cidadão):** interfaces do MTE (`CTPS Digital`, `Gov.br`, `Facilita`, `158`, `SINE`, `SRTb`), interfaces bancárias/físicas da CAIXA (`Benefícios Sociais CAIXA`, `CAIXA Tem`, terminais, lotéricas, *Caixa Aqui* e agências) e canais telefônicos/digitais (`0800 726 0207`, `WhatsApp 0800 104 0 104`, `SAC 0800 726 0101`, `Ouvidoria 0800 725 7474`) **(F)**. Árvore de menus/áudios da URA e telas do CRM permanecem como **(L)** (`L8`).


* **Backstage — Habilitação e TI (MTE / Dataprev):** alimentação via **Empregador Web** e **eSocial** **(F)**; processamento pela **Dataprev** sob o **Contrato nº 20/2024** (DTI/MTE como gestora técnica, Coordenação-Geral do Seguro-Desemprego, Abono e Identificação Profissional como requisitante, e **Anexo A2** de Níveis de Serviço) **(F)**. Detalhes dos **Anexos A1 e A3** permanecem como **(L)** (`L3`).


* **Backstage — Pagamento e Exceções (CAIXA / RFB / SIRCA):** sob o **Contrato nº 07/2026** (assinado pelo **Secretário-Executivo** e pelo **Diretor de Logística** do MTE), lotes semanais recebem aporte prévio de **3 dias úteis** em **Contas Suprimento** (remuneradas pela **Taxa SELIC**), batimento de nome e data de nascimento com a base do CPF da **RFB** (item 5.3.5), liberação a partir da **primeira terça-feira** após o recebimento do lote (trabalhador formal), crédito via TED/PIX ou abertura automática de **Conta Poupança Social Digital** (Lei nº 14.075/2020) e retornos diários/semanais (**DSD**) **(F)**.


* **Backstage — Origem Dupla de Bloqueios e Devoluções:**
* **Esfera CAIXA:** bloqueios preventivos de cartões/senhas (item 5.3.23.1), atendimento a beneficiários bloqueados (item 5.3.23.5), devolução imediata por divergência de CPF/RFB ou CPF cancelado/nulo (item 5.3.5.2), análise de contestação de saque (item 5.3.14) e comunicação de indícios de fraude à **Polícia Federal** (item 5.3.23.7) **(F)**.


* **Esfera MTE:** solicitação de desbloqueio (item 5.3.23.3), responsabilidade por bloqueios/devoluções efetuados a pedido do MTE (item 5.3.23.8) e ordens de devolução via **Portal de Demandas — SIRCA** (`atendimentogoverno.caixa.gov.br`, perfis Técnico e Gestor, SLA de **30 dias úteis** no item 5.3.22; devolução via SIRCA no item 5.3.15.1), além da isenção contratual da CAIXA por falhas decorrentes de dados enviados pelo MTE (item 5.3.6.8) **(F)**.





| Domínio do Processo | Frontstage (Cidadão) | Backstage (Bastidores e Sistemas) | Atores Envolvidos | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **Habilitação e Processamento** | RSD; solicitação na CTPS Digital, Gov.br, Facilita, 158, SINE ou SRTb | Empregador Web + eSocial; processamento Dataprev sob Contrato nº 20/2024 (Anexo A2 de SLAs; Anexos A1/A3 pendentes **(L)**) | Empregador/RH, Trabalhador, MTE (DTI / Coord.-Geral SD), Dataprev, SINE, SRTb | **(F)** contrato/atores; **(L)** Anexos A1/A3

 |
| **URA e Teleatendimento `0800 726 0207**` | Menu 24/7 (Seguro-Desemprego, PIS, FGTS, Cartão Social); humano seg–sex 8h–21h e sáb 10h–16h *(Árvore e completude: **(L)**)* | Roteamento IVR e consulta em tela ao status de pagamento. *(Págs. 19–25 do TR, CRM e suboperação da cláusula 10.5: **(L)**)* | CAIXA, Atendentes, Eventual subcontratada (item 4.6.1.1 / cláusula 10.5 **(L)**) | **(F)** trechos lidos; **(L)** árvore/CRM/BPO/completude

 |
| **Pagamento e Contas** | Benefícios Sociais CAIXA; CAIXA Tem; ATM, Lotérica, *Caixa Aqui* e Agência | Lotes semanais; aporte 3 dias úteis antes em Conta Suprimento (SELIC); Poupança Social Digital ou TED/PIX; retorno DSD | CAIXA, MTE, Rede Lotérica, *Caixa Aqui*, Trabalhador | **(F)**

 |
| **Bloqueios, Devoluções e Fraudes** | Notificação na CTPS Digital/Gov.br; bloqueio no saque/cartão ou devolução | **CAIXA:** bloqueio cartão/senha (5.3.23.1), devolução CPF/RFB (5.3.5.2), contestação saque (5.3.14), aviso à PF (5.3.23.7). **MTE:** desbloqueio (5.3.23.3), bloqueio/devolução a pedido (5.3.23.8 / 5.3.15.1) | CAIXA, RFB, MTE, Dataprev, Polícia Federal | **(F)**

 |
| **Exceções e Recursos** | Recurso em 120 dias e upload no Facilita/CTPS Digital; SINE/SRTb | Tramitação formal via **SIRCA** (5.3.22, SLA 30 dias úteis); fechamento de lote em 60 dias e devolução financeira até dia 10 | MTE, Dataprev, CAIXA, SIRCA, SINE, SRTb | **(F)**

 |
| **Governança Contratual e Contas** | SAC (`0800 726 0101`), Ouvidoria (`0800 725 7474`), Fala.BR, Procons, Senacon, ANPD | Fiscalização técnica; **IMR (Anexo V)**; recurso contra glosas na **SPT** (7.39); **Relatório Final ao CODEFAT** em até 90 dias (6.16.5); guarda por 5 anos | MTE (Sec.-Executiva, Dir. Logística, DTI, SPT), CAIXA, CODEFAT, TCU, CGU, ANPD | **(F)**

 |

---

### Eixo 3: Evidências Físicas e Digitais por Etapa

| Etapa / Processo | Evidências Físicas | Evidências Digitais | Artefatos de Integração, Logs e Trilhas | Lacunas Documentais **(L)** |
| --- | --- | --- | --- | --- |
| **1. Dispensa e Requerimento** | RSD e CD emitidos pelo empregador **(F)**; documento oficial/CPF **(F)**

 | Identificador de 10 dígitos do RSD **(F)**; telas da CTPS Digital e Gov.br **(F)**

 | Transmissão Empregador Web e eventos eSocial integrados pela Dataprev (Contrato nº 20/2024) **(F)**

 | Especificações dos Anexos A1/A3 (`L3`); logs atuais de divergência Empregador Web × eSocial

 |
| **2. Triagem e Atendimento no 0800 726 0207** | Não aplicável | Menus/áudios 24/7 e atendimento humano nos horários divulgados nos trechos lidos **(F)**; citações informais em guias externos **(I)**

 | Comunicação de dados pessoais sob sigilo bancário condicionada ao canal do titular **(F)**

 | Árvore completa da URA (`L8`); normativos internos `FP128` e `FP051` ou sucedâneos (`L8`); telas do CRM; geração/formato de protocolo; métricas (FCR, espera, abandono, recontato)

 |
| **3. Pagamento e Movimentação** | Comprovante autenticado em agência, terminal, lotérica ou *Caixa Aqui* (guarda de 5 anos) **(F)**; Cartão Social e biometria **(F)**

 | Telas do Benefícios Sociais CAIXA e do CAIXA Tem **(F)**

 | Lotes semanais MTE→CAIXA; confirmação/rejeição de lote; processamento DSD (diário/semanal); guarda de autenticação por 5 anos **(F)**

 | Relatórios do **IMR (Anexo V)** (`L2`) e do **Anexo A2** (`L3`); latência entre TED/PIX e atualização nos apps

 |
| **4. Bloqueio, Devolução e Contestação** | Documentação física em agência CAIXA ou SINE/SRTb **(F)**

 | Notificações de pendência/indeferimento na CTPS Digital/Gov.br **(F)**/`(I)`; aviso de agência no CAIXA Tem **(F)**

 | Batimento CAIXA × base CPF RFB (5.3.5); bloqueio preventivo cartão/senha (5.3.23.1); contestação de saque (5.3.14); aviso à PF (5.3.23.7); estorno à Conta Suprimento **(F)**

 | Estatísticas agregadas por motivo de bloqueio; modelo da notificação formal de bloqueio preventivo; parâmetros antifraude

 |
| **5. Recurso, SIRCA e Prestação de Contas** | Protocolo presencial no SINE/SRTb; comprovantes cadastrais/MEI citados em guias **(I)**

 | Upload documental na Plataforma Facilita e acompanhamento na CTPS Digital/Gov.br **(F)**

 | Tramitação no **Portal SIRCA** (5.3.22 / 5.3.15.1, SLA 30 dias úteis); **Relatório Final ao CODEFAT** em até 90 dias (6.16.5) **(F)**

 | Registro formal de encaminhamentos do 0800 para 158/SINE/RFB/RH; interoperabilidade de protocolos; conteúdo do Relatório Final ao CODEFAT (`L6`)

 |

---

### Eixo 4: Processos de Suporte e Marcos Normativos Aplicáveis

* **TI, Mediação e Contratação:** **Dataprev** opera sob o **Contrato nº 20/2024** (Dispensa nº 165/2024, R$ 816,6 milhões, até set/2027, sucessor do Contrato nº 17/2021, com ao menos dois termos aditivos) e **CAIXA** opera pagamentos sob o **Contrato nº 07/2026** (Inexigibilidade nº 05/2026, vigência 2026–2031, estimativa de 170.366.759 parcelas a R$ 2,25 = R$ 383.325.207,75 / ~R$ 383,3 milhões) **(F)**. O item **4.6.1.1** do TR admite subcontratação de serviços acessórios em lista genérica (incluindo *"atendimento ao público"*), remetendo contratos de suboperação ao portal da CAIXA (**cláusula 10.5**) **(F)** — indício de baixo peso probatório quanto ao 0800 **(I)**/`(L)`. Vínculo operacional de **Gov.br/MGI** e **Contrato nº 21/2025 (Serpro)** com o Seguro-Desemprego permanece como **(L)**.


* **Gestão Contratual, IMR e Glosas:** no MTE, a **DTI** e a **Coordenação-Geral do Seguro-Desemprego** atuam no Contrato nº 20/2024, o **Secretário-Executivo** e o **Diretor de Logística** assinam o Contrato nº 07/2026, e a **Secretaria de Proteção ao Trabalhador (SPT)** julga recursos contra glosas (**item 7.39**) **(F)**. O TR prevê o **IMR (Anexo V)** para a qualidade da operacionalização de pagamentos, sem evidência até a pág. 18 de cobertura de métricas da URA/0800 **(F)**/`(L)`, e determina a entrega do **Relatório Final de Execução ao CODEFAT** em até 90 dias (item 6.16.5) **(F)**.


* **Regulação do Atendimento, SAC e LGPD:** incidem diretrizes de serviço público e transparência (**Lei nº 13.460/2017**, citada na carta de serviços do Seguro-Desemprego no Gov.br **(F)**; **Leis nº 14.129/2021** e **nº 12.527/2011** **(I)**). O **Decreto nº 13.135/2026** (DOU de 13/10/2026, vigente em 02/11/2026, revogando o Decreto nº 11.034/2022) fixa critérios de incidência no **art. 1º, parágrafo único** (serviços regulados conforme critérios do regulador e provedores de serviços financeiros digitais supervisionados pelo **BCB** no inciso II), canal telefônico aos **Procons** (art. 22) e competência sancionadora da **Senacon** sem prejuízo do **SNDC** (art. 23) **(F)**. Sua aplicação ao **SAC CAIXA (`0800 726 0101`)** e ao **Caixa Cidadão (`0800 726 0207`)** é **condicionada** ao enquadramento regulatório **(I)**, sendo seus parâmetros técnicos (arts. 6º, II, 14, 15 e 16) empregados aqui apenas como **régua analítica comparativa `(I)**`. Na **LGPD (Lei nº 13.709/2018)**, o item **5.3.24.2** qualifica o **MTE como controlador** e a **CAIXA como operadora** na execução dos pagamentos, enquanto a **cláusula 10.3** autoriza o tratamento para oferta de produtos próprios *"visando [...] reforçar a política pública"*, sob fiscalização da **ANPD** (cláusulas 10.12–10.13) **(F)**, deslocando a CAIXA a controladora autônoma nessa finalidade comercial **(I)**.


* **Controle Externo (TCU):** o **Acórdão nº 135/2024-Plenário (TC 006.464/2022-0)** examinou pagamentos de jan/2018 a jun/2022 (pagamentos indevidos/acima do limite legal e supervisão contratual) **(F)**. Já os **Acórdãos nº 1114/2025-Plenário (TC 008.443/2024-6)** e **nº 1621/2026-Plenário (TC 015.553/2025-6, sessão de 24/06/2026)** são analisados a partir de sumário/nota oficial (com leitura integral e data de notificação oficial pendentes em `L7` **(L)**), indicando, respectivamente, riscos de pagamentos indevidos/transparência de dados do eSocial **(I)** e duplicidade Empregador Web × eSocial, dificuldade nos canais do MTE/SINE por falta de base única de conhecimento e prazo de **180 dias** para medidas de integração ao eSocial **(I)**.



| Categoria | Marco Normativo, Contratual ou de Controle | Conteúdo e Incidência na Operação AS-IS | Grau Epistêmico |
| --- | --- | --- | --- |
| **Legislação e CODEFAT** | CF/1988 (arts. 7º, II, e 201, III); Lei nº 7.998/1990; Res. CODEFAT nº 957/2022; Resoluções 1027/2025, 1031/2025 e 1043/2026 | Resoluções 1027/2025 (pescador artesanal), 1031/2025 e 1043/2026 (resgatado) não alteram diretamente o trabalhador formal; texto consolidado vigente da Res. 957/2022 pendente (`L4`). | **(F)** normas lidas; **(L)** consolidado

 |
| **Contrato MTE–CAIXA** | Contrato nº 07/2026 (Inexigibilidade nº 05/2026; 2026–2031) e Termo de Referência | Operacionalização de pagamentos; origem dupla de bloqueios/devoluções; isenção por dados MTE (5.3.6.8); SIRCA (5.3.22); PF (5.3.23.7); Relatório CODEFAT (6.16.5); recurso glosa na SPT (7.39); IMR (Anexo V). Págs. 19–25 e Anexo V pendentes (`L2`). | **(F)** cláusulas lidas; **(L)** Anexo V / págs. 19–25

 |
| **Contrato MTE–Dataprev** | Contrato nº 20/2024 (Dispensa nº 165/2024; R$ 816,6 mi; até set/2027) | TI e processamento do Seguro-Desemprego; DTI/MTE e Coord.-Geral SD; Anexo A2 (SLAs). Anexos A1/A3 e medições pendentes (`L3`). | **(F)** contrato; **(L)** Anexos A1/A3

 |
| **Regulação, SAC e LGPD** | Lei nº 14.075/2020; Decreto nº 13.135/2026 (vigente 02/11/2026); Leis nº 13.460/2017, nº 14.129/2021, nº 12.527/2011 e nº 13.709/2018 | Incidência condicionada do Decreto nº 13.135/2026 (art. 1º, parágrafo único; Procons art. 22; Senacon/SNDC art. 23); parâmetros usados como régua comparativa; papéis LGPD (5.3.24.2), cláusula 10.3 e ANPD (10.12–10.13). | **(F)** textos lidos; **(I)** enquadramento/régua

 |
| **Controle Externo (TCU)** | Acórdãos nº 135/2024, nº 1114/2025 e nº 1621/2026-Plenário | 135/2024: pagamentos indevidos jan/2018–jun/2022 **(F)**; 1114/2025 e 1621/2026: achados via sumário/nota oficial, com leitura integral e data de notificação pendentes (`L7`). | **(F)** 135/2024; **(I)**/`(L)` 1114/2025 e 1621/2026

 |

---

### Eixo 5: Fail Points Conhecidos, Protocolo Discriminante e Hipóteses

Para evitar que a discriminação entre **H3a** (gargalos originados na esfera MTE/Dataprev/eSocial) e **H3b** (gargalos originados na esfera operacional da CAIXA) fique restrita ao plano declaratório, estabelece-se o seguinte **protocolo de observação empírica**:

1. **Unidade e critério de classificação:** cada ocorrência/jornada observada é classificada pela **origem formal da restrição ou evento** — **Esfera CAIXA** (bloqueio preventivo de cartão/senha no item 5.3.23.1, devolução por CPF/RFB no item 5.3.5.2, contestação de saque no item 5.3.14 ou impedimento de acesso/conta CAIXA) versus **Esfera MTE/Dataprev** (pendência de habilitação/vínculo, divergência Empregador Web × eSocial ou bloqueio/devolução solicitado pelo MTE nos itens 5.3.23.8 / 5.3.15.1 / SIRCA) **(H)**.
2. **Fontes de observação e limite epistêmico:** a classificação apoia-se em notificações exibidas ao usuário, comprovantes/registros obtidos e relatos anonimizados em diários de jornada de campo sob protocolo ético/LGPD (sem coleta de dados pessoais identificáveis), tratando-se como **(L)** (`L8`) os campos internos de tabulação do CRM e as séries agregadas oficiais enquanto não acessados **(F)**/`(H)`/`(L)`.


3. **Sub-hipóteses operacionais de H3b:** desdobram-se em **H3b.1** (árvore de menus acima de 5 níveis — referência do art. 16 do Decreto nº 13.135/2026 — ou retenção na URA sem transbordo) e **H3b.2** (isenção contratual do item 5.3.6.8 do TR por dados do MTE estimulando roteiros de repasse ao MTE mesmo em demandas tratáveis na CAIXA) **(H)**.



| Fail Point | Descrição e Mecanismo de Fricção | Grau Epistêmico | Atores e Infraestruturas Envolvidos |
| --- | --- | --- | --- |
| **FP-1: Limitação horária do atendimento humano no 0800** | Nos trechos lidos dos portais da CAIXA, a URA opera 24/7 e o atendimento humano ocorre de seg–sex (8h–21h) e sáb (10h–16h), sem cobertura aos domingos — abaixo do padrão diário de 12h (8h–20h, inclusive domingos) tomado como referência comparativa no art. 14 do Decreto nº 13.135/2026 (completude pendente em `L5`). | **(F)** trechos lidos; **(I)** referência comparativa; **(L)** completude (`L5`)

 | URA `0800 726 0207`, CAIXA

 |
| **FP-2: Filas, espera e ausência de métricas públicas do 0800** | Relatos de usuários e manifestação do MPF indicam dificuldade de contato e filas em canais 0800 da CAIXA; ausência de indicadores públicos (TMA, espera em 20s conforme art. 15 do Decreto nº 13.135/2026 como referência, FCR, abandono e recontato) impede aferição objetiva. | **(I)** ocorrência/referência; **(L)** métricas oficiais (`L8`)

 | Central `0800 726 0207`, CAIXA

 |
| **FP-3: Profundidade de URA, retenção e roteiros de repasse (H3b.1 e H3b.2)** | Concentração de serviços na URA sem fluxograma público sustenta **H3b.1** (>5 níveis de menu — referência do art. 16 do Decreto nº 13.135/2026 — ou retenção sem transbordo) e **H3b.2** (efeito de roteiro da isenção do item 5.3.6.8 do TR). | **(H)** sub-hipóteses; **(L)** árvore/CRM/`FP128`/`FP051` (`L8`)

 | URA `0800 726 0207`, Atendentes CAIXA

 |
| **FP-4: Transbordo presencial forçado no CAIXA Tem e falhas de UI na CTPS Digital** | Impedimentos de acesso/validação no CAIXA Tem exigem ida à agência com documento e celular **(F)**; guias indicam falhas de exibição de botão de requerimento/recurso na CTPS Digital que forçam migração de canal **(I)**. | **(F)** regra CAIXA Tem; **(I)** falha UI CTPS Digital

 | CAIXA Tem, Agências CAIXA, CTPS Digital (Dataprev)

 |
| **FP-5: Opacidade da origem dupla de bloqueios e devoluções (H1 / H3a vs. H3b)** | A exibição genérica de bloqueio/devolução sem distinguir origem **CAIXA** (itens 5.3.23.1, 5.3.5.2, 5.3.14 — **H3b**) ou **MTE** (itens 5.3.23.8, 5.3.15.1 — **H3a**) favorece contatos no canal errado e ciclos de *pingue-pongue*. | **(F)** origem dupla no TR; **(H)** efeito no recontato

 | CAIXA, RFB, MTE, Dataprev, SIRCA

 |
| **FP-6: Dualidade Empregador Web × eSocial e assincronia entre bases (H2)** | Duplicidade Empregador Web × eSocial gera bloqueios (objeto de determinação de integração em 180 dias relatada sobre o Acórdão TCU nº 1621/2026, com leitura integral e data de notificação pendentes em `L7` **(I)**/`(L)`), somada à assincronia entre Dataprev, RFB/CAIXA e ordens via SIRCA (SLA 30 dias úteis) **(F)**/`(H)`. | **(F)** SIRCA/RFB; **(I)**/`(L)` TCU (`L7`); **(H)** latência H2

 | Empregadores/RH, Empregador Web, eSocial, Dataprev, MTE, CAIXA, SIRCA

 |
| **FP-7: Ausência de alçada resolutiva na ponta e de base única de conhecimento** | Ausência de alçada do `0800 726 0207` sobre mérito no MTE **(F)**; indício em nota do TCU (Acórdão nº 1621/2026) de dificuldade nos canais do MTE/SINE por falta de base única de conhecimento **(I)**; opacidade sobre normativos internos (`FP128`/`FP051`) **(L)**. | **(F)** cisão de alçada; **(I)** nota TCU; **(L)** base interna (`L8`)

 | `0800 726 0207`, Central 158, SINE, SRTb, MTE, CAIXA

 |
| **FP-8: Ausência de registro interoperável de encaminhamentos e incerteza sobre o IMR** | Exceções tramitam no SIRCA **(F)**, mas inexiste evidência de protocolo compartilhado nos encaminhamentos do 0800 a MTE/SINE/RFB/RH **(L)** nem confirmação de que o **IMR (Anexo V)** cubra o atendimento telefônico (`L2` **(L)**). | **(F)** SIRCA/IMR; **(L)** interoperabilidade e Anexo V (`L2`)

 | CRM `0800 726 0207`, SIRCA, MTE (Fiscalização / SPT)

 |