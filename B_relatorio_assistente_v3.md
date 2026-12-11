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
| **(b.4) Critério discriminante H3a vs. H3b declaratório** | Falta de protocolo operacional de observação sobre como a origem será identificada na prática. | **(a) Corrigido com texto novo** | **Corrigido** no Eixo 5 e na seção de Desenho de Campo: detalhado o protocolo operacional prático de observação com sinais, registros, campos, canais e evidências observáveis que distinguem a esfera MTE/Dataprev/SIRCA (`H3a`) da esfera CAIXA/RFB/operação (`H3b`), árvore de decisão em 4 passos e regra de falseamento, mantendo ressalva explícita de `(L)` onde o CRM/tabulação interna não é público (`L8`). |
| **(b.5) Uso irregular da "régua" do Decreto nº 13.135/2026** | Ambiguidade entre tratar arts. 14–16 como norma aplicável ou como referência analítica. | **(a) Corrigido com texto novo** | **Corrigido** nos Eixos 1, 4 e 5: uniformizado o tratamento dos parâmetros dos arts. 14–16 do Decreto nº 13.135/2026 como **régua analítica comparativa `(I)`**, mantendo a incidência ancorada explicitamente no **art. 1º, II** (provedores de serviços financeiros digitais supervisionados pelo BCB) e no art. 1º, parágrafo único. |
| **(b.6) Lacuna de rastreabilidade interna entre versões** | Tabela da v2 cobria a auditoria da v1, mas não registrava alterações de redação por eixo da v2 para a v3. | **(a) Corrigido com texto novo** | **Corrigido** nesta seção e ao longo das seções evoluídas: incluído quadro de regressão por eixo (Eixos 1 a 5 + seções de fechamento) citando os gatilhos específicos da `audit_v2` que motivaram cada alteração. |

#### 2. Registro de Regressão por Eixo (v2 → v3) com Gatilhos da `audit_v2`

* **Introdução e Eixo 1:** ajustado o tom narrativo sobre os Acórdãos 1621/2026 e 1114/2025 para refletir leitura parcial/secundária (`(I)`/`(L)`) *[gatilho: `audit_v2 (b.1)`]*; explicitada a reconciliação aritmética do Contrato nº 07/2026 (`170.366.759 × R$ 2,25 = R$ 383.325.207,75`) *[gatilho: `audit_v2 (b.2)`]*; delimitada a completude dos horários humanos do 0800 (`(F)` nos trechos lidos vs. `(L)` em `L5`) *[gatilho: `audit_v2 (b.3)`]*; e uniformizado o uso dos parâmetros do Decreto nº 13.135/2026 como régua analítica comparativa (`(I)`) *[gatilho: `audit_v2 (b.5)`]*.
* **Eixo 2:** alinhadas as classificações de completude documental (`(F)` no trecho lido vs. `(L)` na íntegra) *[gatilho: `audit_v2 (b.3)`]*, separando de forma inequívoca o teor literal do item 5.3.6.8 `(F)` de hipóteses comportamentais `(I)`/`(H)` e explicitando as fronteiras de observação entre *frontstage* e *backstage*.
* **Eixo 3:** refinada a separação entre evidências verificadas e lacunas de acesso/integridade (`(L)`) *[gatilhos: `audit_v2 (b.1)`, `(b.3)` e `(c)`]*.
* **Eixo 4:** padronizada a incidência condicionada do Decreto nº 13.135/2026 ancorada explicitamente no **art. 1º, II** e no art. 1º, parágrafo único *[gatilho: `audit_v2 (b.5)`]*, explicitada a reconciliação dos valores do Contrato nº 07/2026 *[gatilho: `audit_v2 (b.2)`]* e calibrado o grau epistêmico dos Acórdãos TCU 1114/2025 e 1621/2026 *[gatilho: `audit_v2 (b.1)`]*.
* **Eixo 5 e Seções de Fechamento:** detalhado o protocolo operacional prático de observação para discriminar **H3a** vs. **H3b** *[gatilho: `audit_v2 (b.4)`]*, eliminados truncamentos após `FP-8`, e concluídas as seções de Desenho de Campo (protocolo ético/LGPD, amostragem e mitigação de recusas), Plano de Fechamento das Lacunas `L2`–`L8` (priorizando `L2`, `L3`, `L6`, `L7` e `L8`), Mapa de Fontes e Síntese Conclusiva *[gatilhos: `audit_v2 (b.6)`, `(c)` e Recomendação final]*.

#### 3. Pontos Abertos / Pendências (`L2` a `L8` — Seção `c` do `audit_v2`)

Todas as lacunas listadas na Seção `(c)` do `audit_v2` são **marcadas explicitamente como `(c) pendente / em-aberto`** nesta v3 — nenhuma delas é dada como encerrada sem fonte primária integral:

* **`L2` (Severidade Alta) — Pendente / em-aberto:** páginas 19–25 e **Anexo V (IMR)** do Contrato MTE–CAIXA nº 07/2026. Permanece como **(L)**; a conclusão de que não há evidência de cobertura do 0800 até a pág. 18 é `(F)` quanto ao trecho lido e `(L)` quanto ao restante do documento/anexo.
* **`L3` (Severidade Alta) — Pendente / em-aberto:** **Anexos A1 e A3** e medições do **Anexo A2** do Contrato MTE–Dataprev nº 20/2024. Arquitetura funcional detalhada e SLAs efetivos permanecem como **(L)**.
* **`L4` (Severidade Média) — Pendente / em-aberto:** texto consolidado vigente da **Resolução CODEFAT nº 957/2022** e normas posteriores a agosto/2026. Permanece como **(L)**.
* **`L5` (Severidade Média) — Pendente / em-aberto:** captura integral das páginas institucionais da CAIXA (FAQ e telefones). Permanece como **(L)** quanto à completude/eventuais alterações fora do trecho lido.
* **`L6` (Severidade Alta) — Pendente / em-aberto:** **Relatório Final de Execução** ao CODEFAT (item 6.16.5 do TR) e contratos de suboperação (cláusula 10.5). Permanece como **(L)**.
* **`L7` (Severidade Alta) — Pendente / em-aberto:** texto integral dos **Acórdãos TCU nº 1621/2026-Plenário** e **nº 1114/2025-Plenário** e **data de notificação oficial** ao MTE. Permanece como **(L)** quanto ao inteiro teor e ao termo inicial exato dos 180 dias.
* **`L8` (Severidade Alta) — Pendente / em-aberto:** fluxograma da URA, normativos internos **`FP128`/`FP051`** (ou sucedâneos) e métricas/séries agregadas de chamadas. Permanece como **(L)**.

---

### Panorama Estrutural e Delimitação do Objeto

A operação atual (**AS-IS**) do atendimento ao Seguro-Desemprego do trabalhador formal pelo canal **0800 726 0207 (Atendimento CAIXA Cidadão)** estrutura-se sobre a repartição de atribuições entre o **Ministério do Trabalho e Emprego (MTE)**, a **Dataprev** e a **Caixa Econômica Federal (CAIXA)** **(F)**. O MTE conduz a política pública, define o número e o valor das parcelas e julga recursos administrativos **(F)**. A **Dataprev** presta serviços de tecnologia da informação e processamento do Seguro-Desemprego sob o **Contrato MTE–Dataprev nº 20/2024** (Dispensa de Licitação nº 165/2024, valor de R$ 816,6 milhões, vigência até setembro de 2027, sucessor do Contrato nº 17/2021, com ao menos dois termos aditivos) **(F)**. A **CAIXA** atua como agente operador de pagamentos sob o **Contrato MTE–CAIXA nº 07/2026** (Inexigibilidade de Licitação nº 05/2026, vigência 2026–2031, com estimativa de 170.366.759 parcelas em 5 anos ao valor unitário de R$ 2,25 — cujo produto aritmético `170.366.759 × R$ 2,25 = R$ 383.325.207,75` corresponde ao valor global de `R$ 383,3 milhões` mencionado na v2, sujeito à conferência integral do quadro resumo no PNCP/gov.br **(L)** *[gatilho: `audit_v2 (b.2)`]*) **(F)**.

Embora o objeto contratual do Contrato nº 07/2026 seja a **operacionalização de pagamentos** — e as 18 primeiras páginas analisadas do Termo de Referência (TR) não contenham menção expressa à URA ou ao `0800 726 0207` —, o TR prevê atuação da CAIXA em **bloqueios preventivos de cartões e senhas** (item 5.3.23.1), **atendimento a beneficiários com benefício bloqueado** (item 5.3.23.5), **devolução de parcelas por divergência de CPF na Receita Federal** (item 5.3.5.2) e **análise de contestação de saque** (item 5.3.14), além da comunicação formal com o MTE via **Portal de Demandas — SIRCA** (item 5.3.22) **(F)**. Nos trechos lidos das páginas institucionais da CAIXA, o **0800 726 0207 (Caixa Cidadão)** informa atendimento eletrônico 24x7 e atendimento humano de segunda a sexta-feira, das 8h às 21h, e aos sábados, das 10h às 16h (sem atendimento humano aos domingos), abrangendo **Seguro-Desemprego, PIS, FGTS e Cartão Social** **(F)**; a completude integral das páginas e eventual cobertura de outros programas permanecem como **(L)** (`L5`) *[gatilho: `audit_v2 (b.3)`]*.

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


* **Esfera MTE:** solicitação de desbloqueio (item 5.3.23.3), responsabilidade por bloqueios/devoluções efetuados a pedido do MTE (item 5.3.23.8) e ordens de devolução via **Portal de Demandas — SIRCA** (`atendimentogoverno.caixa.gov.br`, perfis Técnico e Gestor, SLA de **30 dias úteis** no item 5.3.22; devolução via SIRCA no item 5.3.15.1) **(F)**. No plano da alocação de risco, o **teor literal do item 5.3.6.8** limita-se a isentar a CAIXA de responsabilidade por falhas decorrentes de dados enviados pelo MTE **(F)**, sem prescrever roteiros de atendimento telefônico (sendo qualquer hipótese sobre incentivo comportamental tratada separadamente como **(I)**/`(H)` no Eixo 5).





| Domínio do Processo | Frontstage (Cidadão) | Backstage (Bastidores e Sistemas) | Atores Envolvidos | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **Habilitação e Processamento** | RSD; solicitação na CTPS Digital, Gov.br, Facilita, 158, SINE ou SRTb | Empregador Web + eSocial; processamento Dataprev sob Contrato nº 20/2024 (Anexo A2 de SLAs; Anexos A1/A3 pendentes **(L)**) | Empregador/RH, Trabalhador, MTE (DTI / Coord.-Geral SD), Dataprev, SINE, SRTb | **(F)** contrato/atores; **(L)** Anexos A1/A3

 |
| **URA e Teleatendimento `0800 726 0207`** | Menu 24/7 (Seguro-Desemprego, PIS, FGTS, Cartão Social); humano seg–sex 8h–21h e sáb 10h–16h *(Árvore e completude: **(L)**)* | Roteamento IVR e consulta em tela ao status de pagamento. *(Págs. 19–25 do TR, CRM e suboperação da cláusula 10.5: **(L)**)* | CAIXA, Atendentes, Eventual subcontratada (item 4.6.1.1 / cláusula 10.5 **(L)**) | **(F)** trechos lidos; **(L)** árvore/CRM/BPO/completude |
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


* **Regulação do Atendimento, SAC e LGPD:** incidem diretrizes de serviço público e transparência (**Lei nº 13.460/2017**, citada na carta de serviços do Seguro-Desemprego no Gov.br **(F)**; **Leis nº 14.129/2021** e **nº 12.527/2011** **(I)**). O **Decreto nº 13.135/2026** (DOU de 13/10/2026, vigente em 02/11/2026, revogando o Decreto nº 11.034/2022) ancora expressamente o critério de incidência no **art. 1º, II** (provedores de serviços financeiros digitais supervisionados pelo **BCB**) em conjunto com o **art. 1º, parágrafo único** (fornecedores de serviços regulados pelo Poder Executivo federal, conforme critérios do respectivo órgão regulador), prevendo canal telefônico aos **Procons** (art. 22) e competência sancionadora da **Senacon** sem prejuízo do **SNDC** (art. 23) **(F)**. Sua aplicação ao **SAC CAIXA (`0800 726 0101`)** e ao **Caixa Cidadão (`0800 726 0207`)** é **condicionada** ao enquadramento no **art. 1º, II** (suporte a serviço financeiro digital supervisionado pelo BCB, como Poupança Social Digital/CAIXA Tem) ou às regras do regulador **(I)**, sendo seus parâmetros técnicos (arts. 6º, II, 14, 15 e 16) empregados em todo este relatório exclusivamente como **régua analítica comparativa `(I)`** *[gatilho: `audit_v2 (b.5)`]*. Na **LGPD (Lei nº 13.709/2018)**, o item **5.3.24.2** qualifica o **MTE como controlador** e a **CAIXA como operadora** na execução dos pagamentos, enquanto a **cláusula 10.3** autoriza o tratamento para oferta de produtos próprios *"visando [...] reforçar a política pública"*, sob fiscalização da **ANPD** (cláusulas 10.12–10.13) **(F)**, deslocando a CAIXA a controladora autônoma nessa finalidade comercial **(I)**.

* **Controle Externo (TCU):** *[gatilho: `audit_v2 (b.1)`]* o **Acórdão nº 135/2024-Plenário (TC 006.464/2022-0)** examinou pagamentos de jan/2018 a jun/2022 (pagamentos indevidos/acima do limite legal e supervisão contratual) **(F)**. Já os **Acórdãos nº 1114/2025-Plenário (TC 008.443/2024-6)** e **nº 1621/2026-Plenário (TC 015.553/2025-6, sessão de 24/06/2026)** são analisados a partir de sumário/nota oficial (com leitura integral e data de notificação oficial pendentes em `L7` **(L)**), indicando, respectivamente, riscos de pagamentos indevidos/transparência de dados do eSocial **(I)** e duplicidade Empregador Web × eSocial, dificuldade nos canais do MTE/SINE por falta de base única de conhecimento e prazo de **180 dias** para medidas de integração ao eSocial **(I)**.



| Categoria | Marco Normativo, Contratual ou de Controle | Conteúdo e Incidência na Operação AS-IS | Grau Epistêmico |
| --- | --- | --- | --- |
| **Legislação e CODEFAT** | CF/1988 (arts. 7º, II, e 201, III); Lei nº 7.998/1990; Res. CODEFAT nº 957/2022; Resoluções 1027/2025, 1031/2025 e 1043/2026 | Resoluções 1027/2025 (pescador artesanal), 1031/2025 e 1043/2026 (resgatado) não alteram diretamente o trabalhador formal; texto consolidado vigente da Res. 957/2022 pendente (`L4`). | **(F)** normas lidas; **(L)** consolidado

 |
| **Contrato MTE–CAIXA** | Contrato nº 07/2026 (Inexigibilidade nº 05/2026; 2026–2031) e Termo de Referência | Operacionalização de pagamentos; origem dupla de bloqueios/devoluções; isenção por dados MTE (5.3.6.8); SIRCA (5.3.22); PF (5.3.23.7); Relatório CODEFAT (6.16.5); recurso glosa na SPT (7.39); IMR (Anexo V). Págs. 19–25 e Anexo V pendentes (`L2`). | **(F)** cláusulas lidas; **(L)** Anexo V / págs. 19–25

 |
| **Contrato MTE–Dataprev** | Contrato nº 20/2024 (Dispensa nº 165/2024; R$ 816,6 mi; até set/2027) | TI e processamento do Seguro-Desemprego; DTI/MTE e Coord.-Geral SD; Anexo A2 (SLAs). Anexos A1/A3 e medições pendentes (`L3`). | **(F)** contrato; **(L)** Anexos A1/A3

 |
| **Regulação, SAC e LGPD** | Lei nº 14.075/2020; Decreto nº 13.135/2026 (vigente 02/11/2026); Leis nº 13.460/2017, nº 14.129/2021, nº 12.527/2011 e nº 13.709/2018 | Critério de incidência do Decreto nº 13.135/2026 ancorado explicitamente no **art. 1º, II** (provedores de serviços financeiros digitais supervisionados pelo BCB) e no art. 1º, parágrafo único (Procons art. 22; Senacon/SNDC art. 23); parâmetros dos arts. 14–16 usados exclusivamente como régua analítica comparativa *(gatilho: `audit_v2 (b.5)`)*; papéis LGPD (5.3.24.2), cláusula 10.3 e ANPD (10.12–10.13). | **(F)** textos lidos; **(I)** enquadramento/régua |
| **Controle Externo (TCU)** | Acórdãos nº 135/2024, nº 1114/2025 e nº 1621/2026-Plenário | 135/2024: pagamentos indevidos jan/2018–jun/2022 **(F)**; 1114/2025 e 1621/2026: achados via sumário/nota oficial, com leitura integral e data de notificação pendentes (`L7`). | **(F)** 135/2024; **(I)**/`(L)` 1114/2025 e 1621/2026

 |

---

### Eixo 5: Fail Points Conhecidos, Protocolo Operacional Discriminante (`H3a vs. H3b`) e Hipóteses

Em resposta direta ao gatilho **`audit_v2 (b.4)`** (segundo o qual um critério discriminante sem protocolo operacional de observação permanece declaratório), estabelece-se abaixo um **protocolo operacional prático de observação** para distinguir, em campo e em registros administrativos, se a origem da restrição/decisão que dispara falhas no `0800 726 0207` reside na **Esfera MTE / Dataprev / SIRCA (`H3a`)** ou na **Esfera CAIXA / RFB / Operação Bancária (`H3b`)**.

#### 5.1 Protocolo Operacional Prático de Observação (`H3a vs. H3b`)

1. **Unidade de análise e taxonomia de codificação:** cada jornada ou episódio de contato com o `0800 726 0207` (incluindo eventuais recontatos em 7 e 30 dias) recebe um código mutuamente exclusivo de origem primária: **`H3a` (Esfera MTE/Dataprev/SIRCA)**, **`H3b` (Esfera CAIXA/RFB/Operação)**, **`Mista/Encadeada`** (quando coexistem restrição na esfera MTE e falha operacional/de roteiro na CAIXA) ou **`Indeterminada (L)`** (quando não há evidência verificável que permita atribuir a esfera de origem) **(H)**.

2. **Matriz Operacional de Sinais, Registros, Campos, Canais e Evidências Observáveis:**

| Dimensão Observável | Indicadores de Origem na Esfera MTE / Dataprev / SIRCA (`H3a`) | Indicadores de Origem na Esfera CAIXA / RFB / Operação (`H3b`) | Limite Epistêmico / Pendência |
| --- | --- | --- | --- |
| **Canais onde o sinal aparece** | `CTPS Digital / Gov.br` (aba de requerimento, notificações e recurso), `Plataforma Facilita`, `Central 158`, `SINE`, `SRTb` e interface de *back-office* `Portal de Demandas — SIRCA` (`atendimentogoverno.caixa.gov.br`). | `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)`, `Benefícios Sociais CAIXA`, `CAIXA Tem`, `WhatsApp CAIXA (0800 104 0 104)`, `Agências CAIXA` e base de CPF da `Receita Federal do Brasil (RFB)`. | **(F)** canais documentados; **(L)** completude páginas CAIXA (`L5`) |
| **Sinais e mensagens visíveis ao cidadão** | Status de parcela **não emitida/não habilitada** ou **notificação de divergência trabalhista/cadastral** na `CTPS Digital / Gov.br` (divergência `Empregador Web × eSocial`, vínculo em aberto no CNIS, CNPJ/MEI, prazo/carência), acompanhada de instrução para protocolar **recurso administrativo** (120 dias) ou cobrar retificação do `Empregador / RH`. | Parcela consta como **emitida/liberada** pelo MTE na `CTPS Digital / Gov.br`, mas não é creditada ou sofre impedimento no saque: aviso no `CAIXA Tem` exigindo ida obrigatória a `Agências CAIXA` com celular e documento; Cartão Social/senha bloqueados preventivamente; devolução de parcela por divergência de 1º nome/data de nascimento ou status irregular do CPF na `RFB` (*cancelado por multiplicidade*, *nulo* ou *cancelado de ofício*); ou contestação de saque por terceiro. | **(F)** regras contratuais e de canal; **(I)** rótulos de tela em guias |
| **Registros, artefatos e campos técnicos** | Número do `RSD/CD` (10 dígitos) confrontado com evento rescisório no `eSocial`/extrato CNIS; protocolo de recurso na `CTPS Digital / Gov.br` ou upload na `Plataforma Facilita`; número de chamado/ordem formal no `Portal de Demandas — SIRCA` (itens 5.3.15.1, 5.3.22 e 5.3.23.3); registro de bloqueio ou devolução efetuado **a pedido do MTE** (item 5.3.23.8). | Registro/comprovante de **bloqueio preventivo de cartão/senha** (item 5.3.23.1) e atendimento a beneficiário bloqueado (item 5.3.23.5); registro/motivo de **devolução imediata por batimento CPF/RFB** com estorno à `Conta Suprimento` (itens 5.3.5 e 5.3.5.2); protocolo/termo de **contestação de saque** (item 5.3.14); comunicação de indício de fraude à `Polícia Federal` (item 5.3.23.7); registros de retorno bancário `DSD` (diário/semanal); campos de tabulação no CRM do `0800 726 0207` e logs da URA (quando obtidos). | **(F)** artefatos do TR; **(L)** campos internos do CRM, códigos DSD/SIRCA e logs URA (`L8`) |
| **Teste de alçada resolutiva (quem consegue destravar)** | A reversão exige **ato decisório do MTE** (deferimento de recurso, retificação de base via `Dataprev` ou emissão de ordem de desbloqueio no `SIRCA` — item 5.3.23.3) ou correção prévia pelo `Empregador / RH`. A `CAIXA` não possui competência para alterar o mérito. | A reversão ocorre mediante **ato operacional da CAIXA** (validação presencial em `Agências CAIXA`, desbloqueio de `CAIXA Tem`/Cartão Social/senha, conclusão de contestação de saque) ou **regularização cadastral do CPF na `RFB`** seguida de rebatimento, sem necessidade de reanálise trabalhista de mérito pelo `MTE`. | **(F)** repartição contratual; **(H)** comportamento real na ponta |

3. **Árvore de Decisão Prática em 4 Passos (aplicação em diários de campo, observação presencial e entrevistas):**
   * **Passo 1 — Verificação da emissão/habilitação no MTE (`CTPS Digital / Gov.br`):** checar se a parcela foi habilitada e enviada em lote semanal. Caso o benefício esteja indeferido, sem parcela emitida ou com notificação de vínculo/salário/MEI/recurso (`Empregador Web × eSocial`), classificar preliminarmente como **`H3a`**.
   * **Passo 2 — Verificação do meio de pagamento, conta e CPF (`CAIXA` / `RFB`):** caso a parcela conste como emitida/liberada pelo MTE, verificar se há (a) bloqueio preventivo de cartão/senha (item 5.3.23.1), (b) impedimento no `CAIXA Tem` com remessa presencial à agência, (c) contestação de saque (item 5.3.14) ou (d) devolução imediata por divergência de 1º nome, data de nascimento ou CPF irregular na `RFB` (itens 5.3.5 / 5.3.5.2). Presente qualquer um desses sinais, classificar como **`H3b`**.
   * **Passo 3 — Verificação de ordem posterior do MTE via `SIRCA`:** se a parcela foi emitida e posteriormente bloqueada ou estornada por determinação formal do MTE via `Portal de Demandas — SIRCA` (itens 5.3.15.1 e 5.3.23.8) ou reprocessamento `Dataprev`, reclassificar para **`H3a`** (ou **`Mista/Encadeada`** caso o atendimento no `0800 726 0207` tenha omitido a esfera correta ou gerado redirecionamento indevido).
   * **Passo 4 — Aferição específica das sub-hipóteses de `H3b` (`H3b.1` e `H3b.2`):** em cada ligação observada/relatada, registrar (i) a profundidade de níveis na URA, o tempo de espera até atendente humano e eventual retenção/looping — testando **`H3b.1`** frente à régua analítica comparativa de 5 níveis e 20 segundos dos arts. 15–16 do Decreto nº 13.135/2026 **(I)**; e (ii) se o atendente classificou corretamente a esfera de origem ou aplicou roteiro de repasse genérico ao MTE em episódio comprovadamente de esfera CAIXA — testando **`H3b.2`**. Nesse teste, mantém-se a separação inequívoca entre o **teor literal do item 5.3.6.8 do TR `(F)`** (que apenas isenta a CAIXA de responsabilidade por falhas em dados remetidos pelo MTE, sem estipular scripts de atendimento) e a **interpretação/hipótese comportamental (`H3b.2`) `(I)`/`(H)`** (proposição empírica de que tal isenção, somada a eventuais metas de tempo, induza repasses defensivos ao MTE).

4. **Critério de Falseamento e Limite Epistêmico (`L8`):** `H3a` e `H3b` não são mutuamente excludentes. Se as taxas de não resolução no primeiro contato, recontato (7/30 dias) e ciclos de pingue-pongue forem significativamente mais elevadas nos episódios classificados em `H3b`, a hipótese operacional da CAIXA ganha suporte empírico frente a `H3a`; se concentrarem-se nos episódios de `H3a`, prevalece o gargalo de habilitação/integração MTE–Dataprev–eSocial **(H)**. Enquanto os campos internos do CRM do `0800 726 0207`, os normativos `FP128`/`FP051` e as séries agregadas oficiais não forem obtidos (`L8`), a observação direta apoia-se em notificações exibidas ao usuário, comprovantes anonimizados, triangulação em unidades SINE/SRTb e registros públicos do `SIRCA`/CODEFAT **(F)**/`(H)`/`(L)`.

#### 5.2 Matriz de Fail Points Conhecidos (`FP-1` a `FP-8`)

| Fail Point | Descrição e Mecanismo de Fricção | Grau Epistêmico | Atores e Infraestruturas Envolvidos |
| --- | --- | --- | --- |
| **FP-1: Limitação horária do atendimento humano no 0800** | Nos trechos lidos dos portais da CAIXA, a URA opera 24/7 e o atendimento humano ocorre de seg–sex (8h–21h) e sáb (10h–16h), sem cobertura aos domingos — abaixo do padrão diário de 12h (8h–20h, inclusive domingos) tomado como referência comparativa no art. 14 do Decreto nº 13.135/2026 (completude pendente em `L5`) *[gatilhos: `audit_v2 (b.3)` e `(b.5)`]*. | **(F)** trechos lidos; **(I)** referência comparativa; **(L)** completude (`L5`) | URA `0800 726 0207`, CAIXA |
| **FP-2: Filas, espera e ausência de métricas públicas do 0800** | Relatos de usuários e manifestação do MPF indicam dificuldade de contato e filas em canais 0800 da CAIXA; ausência de indicadores públicos (TMA, espera em 20s conforme art. 15 do Decreto nº 13.135/2026 como referência comparativa, FCR, abandono e recontato) impede aferição objetiva *[gatilhos: `audit_v2 (b.5)` e `(c) L8`]*. | **(I)** ocorrência/referência; **(L)** métricas oficiais (`L8`) | Central `0800 726 0207`, CAIXA |
| **FP-3: Profundidade de URA, retenção e roteiros de repasse (`H3b.1` e `H3b.2`)** | Concentração de serviços na URA sem fluxograma público sustenta **`H3b.1`** (>5 níveis de menu — referência comparativa do art. 16 do Decreto nº 13.135/2026 — ou retenção sem transbordo) e **`H3b.2`**, separando-se estritamente o **teor literal do item 5.3.6.8 do TR `(F)`** (isenção da CAIXA por falhas em dados enviados pelo MTE) da **interpretação/hipótese comportamental `(I)`/`(H)`** de que essa cláusula estimule roteiros de repasse genérico ao MTE. | **(F)** teor literal item 5.3.6.8; **(I)**/`(H)` sub-hipóteses; **(L)** árvore/CRM/`FP128`/`FP051` (`L8`) | URA `0800 726 0207`, Atendentes CAIXA |
| **FP-4: Transbordo presencial forçado no CAIXA Tem e falhas de UI na CTPS Digital** | Impedimentos de acesso/validação no CAIXA Tem exigem ida à agência com documento e celular **(F)**; guias indicam falhas de exibição de botão de requerimento/recurso na CTPS Digital que forçam migração de canal **(I)**. | **(F)** regra CAIXA Tem; **(I)** falha UI CTPS Digital | CAIXA Tem, Agências CAIXA, CTPS Digital (Dataprev) |
| **FP-5: Opacidade da origem dupla de bloqueios e devoluções (`H1` / `H3a vs. H3b`)** | A exibição genérica de bloqueio/devolução sem distinguir origem **CAIXA/RFB** (itens 5.3.23.1, 5.3.5.2, 5.3.14 — **`H3b`**) ou **MTE/Dataprev/SIRCA** (itens 5.3.23.8, 5.3.15.1 — **`H3a`**) favorece contatos no canal errado e ciclos de *pingue-pongue*, exigindo aplicação do protocolo operacional da Seção 5.1 *[gatilho: `audit_v2 (b.4)`]*. | **(F)** origem dupla no TR; **(H)** efeito no recontato; **(L)** tabulação CRM (`L8`) | CAIXA, RFB, MTE, Dataprev, SIRCA |
| **FP-6: Dualidade Empregador Web × eSocial e assincronia entre bases (`H2`)** | Duplicidade Empregador Web × eSocial gera bloqueios (objeto de determinação de integração em 180 dias relatada sobre o Acórdão TCU nº 1621/2026, com leitura integral e data de notificação pendentes em `L7` **(I)**/`(L)` *[gatilho: `audit_v2 (b.1)`]*), somada à assincronia entre Dataprev, RFB/CAIXA e ordens via SIRCA (SLA 30 dias úteis) **(F)**/`(H)`. | **(F)** SIRCA/RFB; **(I)**/`(L)` TCU (`L7`); **(H)** latência H2 | Empregadores/RH, Empregador Web, eSocial, Dataprev, MTE, CAIXA, SIRCA |
| **FP-7: Ausência de alçada resolutiva na ponta e de base única de conhecimento** | Ausência de alçada do `0800 726 0207` sobre mérito no MTE **(F)**; indício em nota do TCU (Acórdão nº 1621/2026) de dificuldade nos canais do MTE/SINE por falta de base única de conhecimento **(I)** *[gatilho: `audit_v2 (b.1)`]*; opacidade sobre normativos internos (`FP128`/`FP051`) **(L)**. | **(F)** cisão de alçada; **(I)** nota TCU; **(L)** base interna (`L8`) | `0800 726 0207`, Central 158, SINE, SRTb, MTE, CAIXA |
| **FP-8: Ausência de registro interoperável de encaminhamentos e incerteza sobre o IMR** | Exceções tramitam no SIRCA **(F)**, mas inexiste evidência de protocolo compartilhado nos encaminhamentos do 0800 a MTE/SINE/RFB/RH **(L)** nem confirmação de que o **IMR (Anexo V)** cubra o atendimento telefônico (`L2` **(L)** *[gatilho: `audit_v2 (c) L2`]*). | **(F)** SIRCA/IMR; **(L)** interoperabilidade e Anexo V (`L2`) | CRM `0800 726 0207`, SIRCA, MTE (Fiscalização / SPT) |

---

### Desenho de Campo: Informantes-Chave, Roteiro Neutro, Protocolo Ético/LGPD, Amostragem e Mitigação de Recusas

Para operacionalizar o protocolo discriminante (`H3a vs. H3b`, gatilho `audit_v2 (b.4)`) e atender às exigências éticas e de viabilidade empírica sem extrapolar os limites das lacunas abertas (`audit_v2 (c)`), a fase de campo estrutura-se em três componentes:

#### 1. Informantes-Chave e Roteiro Neutro para Teste Discriminante
* **Informantes prioritários:** (i) gestores e fiscais dos Contratos nº 07/2026 e nº 20/2024 no MTE (Secretaria-Executiva, Diretoria de Logística, DTI, SPT e Coordenação-Geral do Seguro-Desemprego); (ii) equipe técnica da Dataprev; (iii) gestores operacionais do Contrato nº 07/2026 e supervisores/atendentes do `0800 726 0207` na CAIXA; (iv) gestores e atendentes presenciais de unidades SINE/SRTb; (v) trabalhadores formais dispensados usuários do `0800 726 0207`; e (vi) ouvidorias (CAIXA, MTE/Fala.BR) e órgãos do SNDC (`Procons`/`Senacon`).
* **Perguntas neutras de verificação:**
  * *Distinção da origem na tela (`H3a vs. H3b`):* nas telas do atendimento humano do `0800 726 0207`, o operador consegue diferenciar imediatamente um bloqueio preventivo de cartão/senha (item 5.3.23.1) ou uma devolução por CPF/RFB (item 5.3.5.2) de um bloqueio/devolução solicitado pelo MTE/Dataprev (itens 5.3.23.8 / 5.3.15.1)?
  * *Procedimento em dados do MTE (`H3b.2`):* quando a restrição decorre de dados remetidos pelo MTE (item 5.3.6.8), qual é o fluxo padrão executado — registro no `SIRCA` (item 5.3.22), orientação direcionada a canal específico do MTE ou encerramento com orientação verbal sem registro interoperável?
  * *Desempenho da URA (`H3b.1`):* quantos níveis de menu a URA do `0800 726 0207` exige até o autoatendimento do Seguro-Desemprego e até o transbordo humano, qual a distribuição do tempo de espera e qual a taxa de recontato em 7 e 30 dias?
  * *Latência interinstitucional (`H2`):* qual o intervalo real entre uma ordem de desbloqueio no `SIRCA` (item 5.3.23.3) e a atualização da resposta na URA `0800 726 0207` e no `CAIXA Tem`?

#### 2. Protocolo Ético e Conformidade LGPD (Lei nº 13.709/2018)
* **Minimização e anonimização na origem:** nenhum dado pessoal identificável (CPF, PIS/NIS, nome completo, número telefônico, protocolo vinculável ao titular ou áudio identificável) é coletado ou armazenado nos diários de jornada ou nas fichas de observação.
* **Termo de Consentimento Livre e Esclarecido (TCLE):** todas as entrevistas com trabalhadores e profissionais dependem de TCLE em linguagem acessível, assegurando participação voluntária, confidencialidade da identidade, uso estritamente acadêmico/analítico dos dados agregados e desvinculação total frente à tramitação do benefício.
* **Segurança e descarte:** registros brutos anonimizados são mantidos em repositório criptografado com acesso restrito à equipe de pesquisa e eliminados após a consolidação estatística.

#### 3. Amostragem Estratificada e Mitigação de Recusas
* **Plano de amostragem estratificada:**
  * *Trabalhadores usuários do `0800 726 0207` (meta de 30 a 45 jornadas completas):* amostra intencional estratificada em três grupos — (i) atraso/divergência de parcela sem bloqueio explícito; (ii) bloqueio preventivo de cartão/senha, impedimento no `CAIXA Tem` ou devolução por CPF/RFB (esfera CAIXA — `H3b`); e (iii) pendência de habilitação/vínculo `Empregador Web × eSocial` ou bloqueio a pedido do MTE (esfera MTE/Dataprev — `H3a`).
  * *Triangulação presencial:* observação e entrevistas em pelo menos **3 unidades presenciais (SINE/SRTb)** para validar os encaminhamentos provenientes do `0800 726 0207`.
* **Mitigação de recusas institucionais e de campo:**
  * *Contorno a eventuais negativas por sigilo empresarial/concorrencial (art. 5º, § 1º, do Decreto nº 7.724/2012):* priorização de fontes públicas obrigatórias — com destaque para o **Relatório Final de Execução da CAIXA ao CODEFAT** (item 6.16.5 do TR) e autos públicos de fiscalização contratual do MTE — e formulação de pedidos LAI restritos a indicadores estatísticos agregados de serviço público, fluxos de atendimento ao cidadão e atos decisórios já concluídos (observando o art. 7º, § 3º, da Lei nº 12.527/2011).
  * *Mitigação de recusas/desistências de respondentes:* aplicação de instrumento curto e modular (diário estruturado de jornada), flexibilidade de modalidade (presencial ou remota), garantia formal de anonimato e **reserva de reposição por estrato** para preservar o balanceamento entre `H3a` e `H3b`.

---

### Plano de Fechamento das Lacunas Abertas (`L2`–`L8`) e Pedidos de Informação (LAI)

Em estrito alinhamento à Seção `(c)` e à recomendação final da **`audit_v2`** — que condiciona qualquer afirmação conclusiva sobre o desempenho do `0800 726 0207`, a prevalência de `H3a vs. H3b` ou a aplicabilidade definitiva do Decreto nº 13.135/2026 ao fechamento prévio das lacunas de alta severidade (**`L2`**, **`L3`**, **`L6`**, **`L7`** e **`L8`**) — consolida-se o plano operacional de saneamento documental:

| ID | Severidade (`audit_v2`) | Objeto Pendente | Impacto Analítico | Estratégia de Obtenção / Pedido LAI |
| --- | --- | --- | --- | --- |
| **`L2`** | **Alta** *(prioritária)* | Páginas 19–25 e **Anexo V (IMR)** do Contrato MTE–CAIXA nº 07/2026 | Confirma o escopo integral do IMR e verifica se existe qualquer métrica de URA/`0800` fora das 18 primeiras páginas lidas. | Download integral do PDF no PNCP/gov.br sem truncamento + pedido LAI ao MTE pelos relatórios mensais de apuração do IMR. |
| **`L3`** | **Alta** *(prioritária)* | **Anexos A1 e A3** e medições efetivas do **Anexo A2** do Contrato MTE–Dataprev nº 20/2024 | Esclarece a arquitetura funcional de integração (`Empregador Web × eSocial`) e o desempenho real dos SLAs de TI (`H2`). | Consulta ao PDF integral no portal do MTE + pedido LAI ao MTE pelas medições consolidadas do Anexo A2. |
| **`L4`** | Média | Texto consolidado vigente da **Resolução CODEFAT nº 957/2022** e normas posteriores a ago/2026 | Garante que nenhuma atualização infralegal recente alterou prazos ou fluxos do trabalhador formal. | Coleta direta no Portal FAT e no Diário Oficial da União (DOU). |
| **`L5`** | Média | Captura integral das páginas institucionais da CAIXA (FAQ e Telefones) + portarias de fiscais/gestores | Encerra a pendência sobre completude de horários/serviços do `0800 726 0207` (`audit_v2 (b.3)`) e confirma formalmente os gestores dos contratos no MTE. | Captura em navegador institucional (sem bloqueio anti-bot) + consulta ao DOU / Portal da Transparência. |
| **`L6`** | **Alta** *(prioritária)* | **Relatório Final de Execução da CAIXA ao CODEFAT** (item 6.16.5 do TR) e contratos de suboperação (cláusula 10.5) | Fonte pública mais promissora de indicadores operacionais de pagamento/execução e verificação objetiva sobre eventual BPO no `0800`. | Consulta às atas/repositórios do CODEFAT, Portal de Transparência da CAIXA e pedido LAI ao MTE pela cópia do último relatório entregue. |
| **`L7`** | **Alta** *(prioritária)* | Texto integral dos **Acórdãos TCU nº 1621/2026-Plenário** e **nº 1114/2025-Plenário** + **data de notificação oficial** ao MTE | Eleva os achados de `(I)`/`(L)` para `(F)` (`audit_v2 (b.1)`) e determina o termo inicial exato do prazo de 180 dias para integração ao eSocial. | Consulta direta na Pesquisa Integrada do TCU (`TC 015.553/2025-6` e `TC 008.443/2024-6`) + pedido LAI ao MTE pelo plano de ação já aprovado (ato concluído, art. 7º, § 3º, LAI). |
| **`L8`** | **Alta** *(prioritária)* | Fluxograma/árvore completa da URA `0800 726 0207`, normativos internos **`FP128`/`FP051`** (ou sucedâneos), campos de tabulação CRM e séries agregadas de chamadas | Núcleo operacional para testar `FP-2`, `FP-3` (`H3b.1`/`H3b.2`) e calibrar quantitativamente o protocolo `H3a vs. H3b` (`audit_v2 (b.4)`). | Pedido LAI à CAIXA focado estritamente em árvore de opções apresentada ao cidadão, regras públicas de atendimento e séries mensais agregadas (24 meses) por motivo (5.3.23.1, 5.3.5.2, 5.3.14), somado a pedido LAI ao MTE por estatísticas agregadas do `SIRCA` (5.3.15.1 e 5.3.23.8). |

---

### Mapa Consolidado de Fontes e Evidências Documentais

1. **Legislação e Atos Infralegais:** CF/1988 (arts. 7º, II, e 201, III); Lei nº 7.998/1990 (`planalto.gov.br`); Lei nº 14.075/2020 (Poupança Social Digital); Lei nº 13.460/2017; Lei nº 14.129/2021; Lei nº 12.527/2011 (LAI) e Decreto nº 7.724/2012; Lei nº 13.709/2018 (LGPD); Decreto nº 13.135/2026 (DOU de 13/10/2026, vigente em 02/11/2026, revogando o Decreto nº 11.034/2022); Resolução CODEFAT nº 957/2022 e Resoluções nº 1027/2025, nº 1031/2025 e nº 1043/2026 (`portalfat.trabalho.gov.br`, texto consolidado pendente em `L4`).
2. **Contratos Administrativos e Termos de Referência:** Contrato MTE–CAIXA nº 07/2026 e TR (Inexigibilidade nº 05/2026, `gov.br` / PNCP, págs. 19–25 e Anexo V pendentes em `L2`; conferência do quadro resumo integral do valor global `R$ 383,3 mi` pendente conforme `audit_v2 (b.2)`); Contrato MTE–Dataprev nº 20/2024 e Termos Aditivos (Dispensa nº 165/2024, `gov.br`, Anexos A1/A3 e medições A2 pendentes em `L3`).
3. **Decisões de Controle Externo (TCU):** Acórdão nº 135/2024-Plenário (`TC 006.464/2022-0`, leitura integral `(F)`); Acórdão nº 1114/2025-Plenário (`TC 008.443/2024-6`, sumário/registro público `(I)`/`(L)`); Acórdão nº 1621/2026-Plenário (`TC 015.553/2025-6`, sessão de 24/06/2026, nota oficial TCU `(I)`/`(L)`; inteiro teor e data de notificação pendentes em `L7`).
4. **Portais Institucionais e Literatura Secundária:** Portais oficiais da CAIXA (FAQ Seguro-Desemprego e Telefones/Canais — trechos lidos `(F)`, captura integral pendente em `L5`); Portal Gov.br / Carta de Serviços do Seguro-Desemprego `(F)`; referência acadêmica (curso de governo digital — IDP) citando `FP128` e `FP051` `(I)` (conteúdo pendente em `L8`).

---

### Síntese Conclusiva e Condições de Prontidão (Fechamento da v3)

Esta terceira versão (**v3**) fecha integralmente todas as falhas residuais identificadas na Seção `(b)` da **`audit_v2`**: **(i)** rebaixa o tom narrativo sobre os Acórdãos TCU nº 1621/2026 e nº 1114/2025 ao grau compatível com fontes secundárias (`(b.1)`); **(ii)** explicita a reconciliação aritmética do Contrato nº 07/2026 (`(b.2)`); **(iii)** delimita o alcance factual dos horários do atendimento humano do `0800 726 0207` frente a `L5` (`(b.3)`); **(iv)** transforma o critério discriminante `H3a vs. H3b` em um **protocolo operacional prático de observação** apoiado em sinais, registros, campos, canais e árvore de decisão em 4 passos (`(b.4)`); **(v)** uniformiza o uso dos arts. 14–16 do Decreto nº 13.135/2026 como régua analítica comparativa `(I)` com critério de incidência ancorado no art. 1º, II (`(b.5)`); e **(vi)** estabelece rastreabilidade por eixo de cada evolução (`(b.6)`).

Em conformidade com a Seção `(c)` e a recomendação final da **`audit_v2`**, registra-se expressamente que a v3 constitui uma **base metodológica e diagnóstica estabilizada para modelagem AS-IS (Service Blueprint) e preparação de campo**, mas **não autoriza afirmações empíricas conclusivas** sobre o desempenho operacional do `0800 726 0207`, a prevalência quantitativa entre **`H3a`** e **`H3b`** ou o enquadramento definitivo do canal sob o Decreto nº 13.135/2026 antes do fechamento das lacunas prioritárias de alta severidade (**`L2`**, **`L3`**, **`L6`**, **`L7`** e **`L8`**) e da execução da coleta de campo sob protocolo ético/LGPD.