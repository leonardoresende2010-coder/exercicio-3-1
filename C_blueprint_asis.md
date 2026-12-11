# Service Blueprint AS-IS — Atendimento ao Seguro-Desemprego no Canal `0800 726 0207` (Atendimento CAIXA Cidadão)

- **Ator Principal (Ótica do Cidadão):** `Trabalhador formal dispensado`
- **Recorte do Serviço:** Ciclo da jornada do Seguro-Desemprego do trabalhador formal junto ao canal **`0800 726 0207` (Atendimento CAIXA Cidadão)**, mantendo correspondência direta com o Eixo 1 de `B_relatorio_assistente_v3.md`
- **Metodologia:** Service Blueprint de Lynn Shostack (5 camadas, 3 linhas divisórias e fail points)
- **Documentos de Lastro:** `B_relatorio_assistente_v3.md` e decisões registradas nas 8 rodadas de `C_grill_transcript.md`
- **Nota de Recorte:** Canais acessórios de saque e entes sem lastro operacional confirmado neste recorte foram deliberadamente omitidos do Blueprint consolidado conforme decisões das Rodadas 3, 5 e 8 de `C_grill_transcript.md`.

### Escala Epistêmica Aplicada nas Células
- **(F) Fato documentado:** verificado diretamente em norma, contrato, termo de referência, decisão de controle ou portal oficial efetivamente lido.
- **(I) Indício, interpretação ou avaliação:** evidência parcial (notícia institucional, sumário sem leitura integral de acórdão, guia externo) ou régua analítica comparativa.
- **(H) Hipótese:** proposição explicativa testável empiricamente.
- **(L) Lacuna:** dado, trecho de documento ou evidência operacional não localizado, não lido na íntegra ou pendente de verificação (`L2`–`L8`).

---

## 1. Matriz Completa do Service Blueprint AS-IS (Shostack)

| Camada / Linha Divisória | Etapa 1: Ligar e solicitar habilitação no 0800 | Etapa 2: Consultar situação e parcelas na URA | Etapa 3: Enfrentar fricção no saque ou meio de pagamento | Etapa 4: Lidar com bloqueio ou devolução de parcela | Etapa 5: Escalonar reclamação ou buscar tutela externa |
| --- | --- | --- | --- | --- | --- |
| **Camada 1 — Evidências Físicas e Digitais** | Comprovante/documento com número `RSD/CD` de 10 dígitos **(F)**; registro/aviso de barreira ou falha de acesso na `CTPS Digital` / `Gov.br` **(I)**; chamada telefônica ao `0800 726 0207` **(F)**; orientação/encaminhamento aos canais do MTE **(F)**/`(I)`. | Áudio e interação eletrônica na URA 24/7 **(F)**; informação de CPF/NIS **(F)**; retorno verbal/eletrônico sobre habilitação, liberação ou pendência de parcelas **(F)**/`(I)`; árvore completa da URA e formato/geração de protocolo ausentes **(L)** (`L8`). | Cartão Social e senha do benefício **(F)**; telas/mensagens no `CAIXA Tem` ou canais de saque indicando bloqueio preventivo ou falha no meio de pagamento **(F)**; documento oficial e aparelho celular exigidos no atendimento presencial **(F)**; comprovante autenticado com guarda de 5 anos **(F)**. | Aviso/comunicado genérico de bloqueio, suspensão ou devolução de parcela na `CTPS Digital`/`Gov.br` ou no atendimento **(F)**/`(I)`; registro/orientação (muitas vezes imprecisa) sobre inconsistência cadastral de CPF ou decisão operacional **(F)**/`(H)`; documentação presencial ou upload na `Plataforma Facilita` **(F)**. | Número de protocolo ou registro de manifestação no `SAC CAIXA`, `Ouvidoria CAIXA`, `Central 158` ou `Fala.BR` **(F)**; documentação comprobatória de demanda externa (órgão de defesa do consumidor, defensoria, ministério público ou via judicial) **(F)**/`(I)`; ausência de protocolo interoperável de transbordo **(L)**. |
| **Camada 2 — Ações do Cidadão (`Trabalhador formal dispensado`)** | Recebe `RSD/CD` (10 dígitos) do `Empregador / RH` **(F)**; tenta solicitar entre o 7º e o 120º dia na `CTPS Digital` / `Gov.br`, enfrenta barreira digital/falha de login **(I)** e liga ao `0800 726 0207` com o `RSD/CD` em mãos para tentar habilitar ou obter orientação; ao não conseguir habilitação direta, desloca-se ou recorre aos canais do MTE **(F)**/`(I)`. | Liga ao `0800 726 0207` (URA 24/7) informando CPF/NIS para verificar calendário, valor, habilitação ou ausência de crédito **(F)**; aguarda fila ou tenta transbordo ao atendimento humano dentro da janela horária **(I)**; realiza conferência complementar nos apps para checar assincronia percebida **(I)**. | Tenta movimentar ou sacar parcela liberada **(F)**; depara-se com impedimento no `CAIXA Tem`, bloqueio preventivo de cartão/senha ou necessidade de contestar saque **(F)**; aciona o `0800 726 0207` ou `WhatsApp CAIXA` e, diante de impedimento no `CAIXA Tem`, desloca-se obrigatoriamente a uma `Agência CAIXA` com celular e documento **(F)**. | Identifica parcela bloqueada ou devolvida sem distinção clara da origem (CAIXA × MTE) **(F)**/`(H)`; liga ao `0800 726 0207` ou vai à `Agência CAIXA` **(F)**; sem resolução na ponta, percorre ciclos de pingue-pongue entre canais do MTE (protocola recurso em até 120 dias), `Empregador / RH` (retificação) ou `RFB` (regularização do CPF) **(F)**/`(I)`. | Diante de não resolução no `0800 726 0207`, demora em recurso ou bloqueio sem esclarecimento **(I)**, registra reclamação no `SAC CAIXA`, escala à `Ouvidoria CAIXA` ou `Central 158` / `Fala.BR` **(F)**, e aciona órgãos externos de defesa e tutela (`Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` ou `Justiça Federal`) **(F)**/`(I)`. |
| **═══ LINHA DE INTERAÇÃO ═══** | *Separa as ações do `Trabalhador formal dispensado` das interações visíveis de Frontstage (ponto de entrada dos Ciclos 1 e 2).* | *Separa a consulta do cidadão da interface da URA 24/7, da fila telefônica e da janela horária humana.* | *Separa o esforço de saque do atendimento remoto e do transbordo presencial forçado às `Agências CAIXA`.* | *Separa o recontato do cidadão dos múltiplos guichês visíveis de CAIXA, MTE, RH e RFB (Ciclos 1, 2 e 3).* | *Separa o escalonamento do cidadão das instâncias formais de ouvidoria, controle e tutela externa.* |
| **Camada 3 — Frontstage (Ações Visíveis)** | **`Empregador / RH`**: entrega `RSD/CD` na origem **(F)**.<br>**`CTPS Digital / Gov.br`**: tentativa prévia digital com possível barreira/falha de UI **(F)**/`(I)`.<br>**`URA 0800 726 0207 (Caixa Cidadão)`** e **`Atendentes humanos da CAIXA (0800 726 0207)`** *(restrição horária explícita: seg–sex 8h–21h, sáb 10h–16h, sem domingos **(F)**/`(L)` `L5`)*: prestam informação geral sem alçada de habilitação e remetem aos **`Canais de encaminhamento do MTE`** (**`Plataforma Facilita`**, **`Central 158`**, **`SINE`** e **`SRTb`**) **(F)**/`(I)`. | **`URA 0800 726 0207 (Caixa Cidadão)`** (24/7): recebe identificação e lê status disponível em menu **(F)** *(árvore de menus **(L)** `L8`)*.<br>**`Atendentes humanos da CAIXA (0800 726 0207)`** *(dentro da janela seg–sex 8h–21h, sáb 10h–16h, sem domingos **(F)**/`(L)`)*: consultam situação de pagamento e respondem dúvidas **(F)**/`(L)`.<br>**`Apps de consulta`** (**`Benefícios Sociais CAIXA`**, **`CAIXA Tem`** e **`CTPS Digital`**): exibem calendário/parcelas para conferência complementar **(F)**. | **`URA / Atendentes humanos da CAIXA (0800 726 0207)`** e **`WhatsApp CAIXA (0800 104 0 104)`**: orientam sobre bloqueio preventivo de cartão/senha, contestação de saque e impedimentos **(F)**/`(I)`.<br>**`CAIXA Tem`**: exibe aviso de impedimento de acesso/validação **(F)**.<br>**`Agências CAIXA`**: executam o **transbordo presencial obrigatório** (com celular e documento oficial) para desbloqueio do `CAIXA Tem`, tratamento de bloqueio preventivo (item 5.3.23.5) e recepção de contestação de saque **(F)**. | **`URA / Atendentes humanos da CAIXA (0800 726 0207)`** e **`Agências CAIXA`**: comunicam bloqueio ou devolução sem distinguir claramente origem CAIXA × MTE e sem alçada sobre mérito do MTE **(F)**/`(H)` (**`FP-5`**).<br>**`Canais de regularização do MTE`** (**`Central 158`**, **`Plataforma Facilita / CTPS Digital`**, **`SINE`** e **`SRTb`**): recebem recurso (120 dias) e orientam sem base única de conhecimento **(F)**/`(I)`.<br>**`Empregador / RH`** e **`Receita Federal do Brasil (RFB)`**: recebem demandas de retificação de vínculo ou regularização de CPF na ponta **(F)**/`(I)`. | **`SAC CAIXA (0800 726 0101)`**: recepção de reclamação de 1º nível na CAIXA **(F)**.<br>**`Ouvidoria CAIXA (0800 725 7474)`**: tratamento de 2º nível após SAC **(F)**.<br>**`Central 158`** / **`Fala.BR`**: canais de manifestação/ouvidoria do MTE e Executivo federal **(F)**.<br>**`Órgãos externos de defesa e tutela`** (**`Procons`**, **`Senacon`**, **`ANPD`**, **`DPU`**, **`MPF`** e **`Justiça Federal`**): recepção de reclamações regulatórias, de dados ou tutela judicial **(F)**/`(I)`. |
| **═══ LINHA DE VISIBILIDADE ═══** | *Oculta do cidadão a transmissão `Empregador Web`/`eSocial`, o processamento `Dataprev` e a ausência de protocolo interoperável (Ciclos 1 e 2).* | *Oculta os lotes semanais, `Contas Suprimento`, retornos `DSD`, regras da URA, telas do CRM e normativos `FP128`/`FP051` (`L8`).* | *Oculta os motores de pagamento, bloqueio preventivo antifraude, análise de contestação e comunicação à `Polícia Federal`.* | *⚠️ **PONTO DE ANCORAGEM DO `FP-5 [FAIL POINT PRINCIPAL]`**: oculta a origem dupla de bloqueios/devoluções entre `CAIXA`/`RFB` e `MTE`/`Dataprev`/`SIRCA` (Ciclos 1, 2 e 3).* | *Oculta a tramitação de exceções no `SIRCA`, o tratamento interno de bastidor no `MTE`/`CAIXA` e a eventual suboperação/BPO.* |
| **Camada 4 — Backstage (Ações Invisíveis e Sistemas)** | **`Empregador Web`** e **`eSocial`**: recepcionam dados da dispensa com risco de divergência entre bases **(F)**/`(I)`.<br>**`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`** e **`Dataprev`** *(Contrato nº 20/2024)*: processam elegibilidade, número e valor das parcelas **(F)**.<br>Lacunas explícitas: ausência de protocolo interoperável nos encaminhamentos do 0800 ao MTE/SINE/RFB/RH **(L)** e **`eventual subcontratada/BPO`** *(item 4.6.1.1 / cláusula 10.5 — indício de baixo peso probatório **(I)**/`(L)` `L6`)*. | **`Dataprev`** e **`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`**: consolidam e enviam lotes semanais de pagamento **(F)**.<br>**`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`**: recebe lotes semanais com aporte prévio de 3 dias úteis em `Contas Suprimento` (remuneradas pela Taxa SELIC), libera a partir da 1ª terça-feira, processa retornos diários/semanais `DSD` e executa roteamento IVR/consulta no CRM do `0800 726 0207` **(F)**.<br>Lacunas explícitas: árvore da URA, telas do CRM e normativos internos `FP128`/`FP051` **(L)** (`L8`). | **`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`**: realiza crédito via TED/PIX ou abertura automática de `Conta Poupança Social Digital` **(F)**; executa bloqueio preventivo de cartão/senha *(item 5.3.23.1)* **(F)** e análise de contestação de saque *(item 5.3.14)* **(F)**.<br>**`Polícia Federal`**: recebe comunicação formal da CAIXA diante de indícios de fraude *(item 5.3.23.7)* **(F)**.<br>Lacunas explícitas: telas do CRM **(L)** (`L8`) e **`eventual subcontratada/BPO`** *(cláusula 10.5 — **(I)**/`(L)` `L6`)*. | **`Receita Federal do Brasil (RFB)`**: base do CPF usada no batimento de nome e data de nascimento *(item 5.3.5)* **(F)**.<br>**`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`**: aplica devolução imediata por divergência de CPF/RFB ou CPF cancelado/nulo com estorno à `Conta Suprimento` *(item 5.3.5.2)* e opera sob isenção contratual por falhas de dados do MTE *(item 5.3.6.8)* **(F)**.<br>**`Dataprev`** e **`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`** via **`Portal de Demandas — SIRCA`**: registram bloqueio/devolução a pedido do MTE *(itens 5.3.23.8 e 5.3.15.1)*, pedido de desbloqueio *(item 5.3.23.3)*, SLA de 30 dias úteis *(item 5.3.22)*, julgamento de recursos (120 dias) e fechamento de lote em 60 dias **(F)**.<br>Lacuna explícita: ausência de protocolo interoperável **(L)**. | **`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`** e **`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`**: tratam exceções e reclamações de bastidor, com tramitação formal entre órgãos via **`Portal de Demandas — SIRCA`** **(F)**.<br>Lacunas explícitas: telas/tabulação do CRM **(L)** (`L8`) e **`eventual subcontratada/BPO`** *(cláusula 10.5 — **(I)**/`(L)` `L6`)*. |
| **═══ LINHA DE INTERAÇÃO INTERNA ═══** | *Conecta o Backstage de habilitação aos contratos MTE–Dataprev/CAIXA e à legislação estruturante do benefício.* | *Conecta a operação de lotes e URA à gestão contratual de níveis de serviço e métricas (com pendência `L2`).* | *Conecta os meios de pagamento e antifraude à regulação financeira (`BCB`), `LGPD` (`ANPD`) e régua comparativa do SAC.* | *Conecta a origem dupla de bloqueios/devoluções à governança contratual (`SPT`, `CODEFAT`) e ao acoplamento cadastral (Ciclo 3).* | *Conecta o tratamento de reclamações/exceções às normas de defesa do usuário, transparência e controle externo (`TCU`).* |
| **Camada 5 — Processos de Suporte** | `Contrato MTE–Dataprev nº 20/2024` (`Anexo A2` de SLAs **(F)**; `Anexos A1/A3` pendentes `L3` **(L)**); `Contrato MTE–CAIXA nº 07/2026` *(assinado pelo **`Secretário-Executivo do MTE`** e **`Diretor de Logística do MTE`** **(F)**; `IMR/Anexo V` e págs. 19–25 pendentes `L2` **(L)**)*; `Lei nº 7.998/1990` **(F)**; `Resolução CODEFAT nº 957/2022` *(texto consolidado vigente pendente `L4` **(L)**)*. | `Contrato MTE–CAIXA nº 07/2026` *(gestão da operação e incerteza sobre cobertura de métricas da URA/0800 no `IMR/Anexo V` — pendência `L2` **(F)**/`(L)`)*; `Contrato MTE–Dataprev nº 20/2024` *(SLAs de TI — `Anexo A2` **(F)**/`(L)` `L3`)*; `Lei nº 14.129/2021` *(Governo Digital **(I)**)*. | `Lei nº 14.075/2020` *(Poupança Social Digital **(F)**)*; regulação financeira do **`Banco Central do Brasil (BCB)`** **(F)**/`(I)`; `LGPD` (`Lei nº 13.709/2018` — MTE controlador e CAIXA operadora no item 5.3.24.2 **(F)**; CAIXA controladora autônoma na cláusula 10.3 **(I)**; fiscalização da **`ANPD`** nas cláusulas 10.12–10.13 **(F)**); `Decreto nº 13.135/2026` usado estritamente como **régua analítica comparativa `(I)`** *(incidência condicionada ao art. 1º, parágrafo único)*. | `Contrato MTE–CAIXA nº 07/2026` *(item 5.3.6.8 de isenção contratual por dados do MTE e item 7.39 de julgamento de recursos contra glosas pela **`Secretaria de Proteção ao Trabalhador (SPT)`** **(F)**)*; prestação de contas ao **`CODEFAT`** *(`Relatório Final de Execução` em até 90 dias — item 6.16.5 **(F)**, conteúdo pendente `L6` **(L)**; guarda documental por 5 anos **(F)**)*; `LGPD` (**`ANPD`**) **(F)**. | `Lei nº 13.460/2017` *(Código de Defesa dos Usuários de Serviços Públicos **(F)**)*; `Lei nº 12.527/2011` *(LAI **(I)**)*; `Decreto nº 13.135/2026` como **régua analítica comparativa `(I)`** *(arts. 14–16; `Procons` art. 22; **`Senacon / SNDC`** art. 23 **(F)**/`(I)`)*; controle externo do **`TCU`** *(`Acórdão nº 135/2024-Plenário` **(F)**; `Acórdãos nº 1114/2025` e `nº 1621/2026-Plenário` via sumário/nota oficial **(I)**/`(L)`, `L7`)*. |
| **Fail Points Marcados** | `FP-1` **(F)**/`(I)`/`(L)`<br>`FP-6` **(F)**/`(I)`/`(L)`/`(H)` | `FP-2` **(I)**/`(L)`<br>`FP-3` **(H)**/`(L)` | `FP-4` **(F)**/`(I)` | 🔴 **`FP-5 [FAIL POINT PRINCIPAL]`** **(F)**/`(H)` *(ancorado na Linha de Visibilidade)*<br>`FP-7` **(F)**/`(I)`/`(L)` | `FP-8` **(F)**/`(L)` |

> **Nota Transversal da Camada 5 (Legislação e Contratação Geral):** Toda a operação AS-IS apoia-se transversalmente na `CF/1988 (arts. 7º, II, e 201, III)` e na `Lei nº 7.998/1990` **(F)**, operacionalizadas pela repartição contratual entre o `Contrato MTE–Dataprev nº 20/2024` (Dispensa nº 165/2024, R$ 816,6 milhões, vigência até set/2027) **(F)** e o `Contrato MTE–CAIXA nº 07/2026` (Inexigibilidade nº 05/2026, vigência 2026–2031, estimativa de 170.366.759 parcelas × R$ 2,25 = R$ 383.325.207,75 / ~R$ 383,3 milhões, com conferência do quadro resumo integral pendente **(F)**/`(L)`). Os parâmetros técnicos dos arts. 14–16 do `Decreto nº 13.135/2026` (vigente em 02/11/2026) são adotados em todo este Blueprint exclusivamente como **régua analítica comparativa `(I)`**, condicionada ao enquadramento do art. 1º, parágrafo único.

---

## 2. Diagrama Visual do Service Blueprint AS-IS (Mermaid)

```mermaid
flowchart TB
    subgraph C1["Camada 1: Evidencias Fisicas e Digitais"]
        E1["E1: RSD/CD 10 digitos (F), aviso barreira CTPS/Gov.br (I), ligacao 0800 (F)"]
        E2["E2: Audio URA 24/7 (F), CPF/NIS (F), status parcela; arvore/protocolo (L8)"]
        E3["E3: Cartao/senha (F), aviso CAIXA Tem (F), celular+doc agencia (F)"]
        E4["E4: Aviso generico bloqueio/devolucao (F)/(I), doc/upload Facilita (F)"]
        E5["E5: Protocolo SAC/Ouvidoria/158/Fala.BR (F), demanda externa (I); sem interoperab. (L)"]
    end

    subgraph C2["Camada 2: Acoes do Cidadao - Trabalhador formal dispensado"]
        A1["Etapa 1: Ligar e solicitar habilitacao no 0800"]
        A2["Etapa 2: Consultar situacao e parcelas na URA"]
        A3["Etapa 3: Enfrentar friccao no saque ou meio de pagamento"]
        A4["Etapa 4: Lidar com bloqueio ou devolucao de parcela"]
        A5["Etapa 5: Escalonar reclamacao ou buscar tutela externa"]
        A1 --> A2 --> A3 --> A4 --> A5
    end

    LI["=== LINHA DE INTERACAO ==="]

    subgraph C3["Camada 3: Frontstage - Acoes Visiveis"]
        F1["Empregador/RH, CTPS/Gov.br, URA e Atendentes 0800 (seg-sex 8-21h, sab 10-16h) -> Canais MTE: Facilita, 158, SINE, SRTb (FP-1)"]
        F2["URA 0800 24/7, Atendentes 0800 na janela horaria, Apps: Beneficios Sociais CAIXA, CAIXA Tem, CTPS Digital (FP-2, FP-3)"]
        F3["URA/Atendentes 0800, WhatsApp CAIXA, CAIXA Tem -> Transbordo presencial obrigatorio em Agencias CAIXA (FP-4)"]
        F4["URA/Atendentes 0800 e Agencias CAIXA sem diagnostico de origem <-> Canais MTE (158, Facilita/CTPS, SINE, SRTb), RH e RFB (FP-7)"]
        F5["SAC CAIXA, Ouvidoria CAIXA, Central 158/Fala.BR -> Orgaos externos: Procons, Senacon, ANPD, DPU, MPF, Justica Federal (FP-8)"]
    end

    LV["=== LINHA DE VISIBILIDADE ==="]
    FP5["FAIL POINT PRINCIPAL - FP-5: Opacidade da origem dupla de bloqueios/devolucoes H1 / H3a vs H3b (F)/(H)"]

    subgraph C4["Camada 4: Backstage - Acoes Invisiveis e Sistemas"]
        B1["Empregador Web, eSocial, MTE (Coordenacao-Geral do Seguro-Desemprego e DTI), Dataprev; lacunas protocolo (L) e BPO 10.5 (I)/(L) (FP-6)"]
        B2["Dataprev, MTE, CAIXA (lotes semanais, Conta Suprimento SELIC, DSD, IVR/CRM); lacunas arvore/CRM/FP128-FP051 (L8)"]
        B3["CAIXA (TED/PIX, Poupanca Social Digital, bloqueio 5.3.23.1, contestacao 5.3.14), Policia Federal (5.3.23.7); CRM/BPO (L)"]
        B4["RFB (CPF 5.3.5), CAIXA (devolucao 5.3.5.2, isencao 5.3.6.8), Dataprev e MTE via SIRCA (5.3.15.1, 5.3.23.8, SLA 30du); sem protocolo (L)"]
        B5["CAIXA e MTE (excecoes/reclamacoes), Portal de Demandas SIRCA; lacunas CRM (L8) e BPO 10.5 (I)/(L)"]
    end

    LII["=== LINHA DE INTERACAO INTERNA ==="]

    subgraph C5["Camada 5: Processos de Suporte e Governanca"]
        S1["Contrato 20/2024 Dataprev (L3), Contrato 07/2026 CAIXA (Sec.-Exec. e Dir. Logistica MTE, L2), Lei 7.998/90, Res. CODEFAT 957/2022 (L4)"]
        S2["Contrato 07/2026 CAIXA (IMR/URA L2), Contrato 20/2024 Dataprev (Anexo A2/L3), Lei 14.129/2021 (I)"]
        S3["Lei 14.075/2020, BCB, LGPD/ANPD (5.3.24.2 e 10.3), Decreto 13.135/2026 regua comparativa (I)"]
        S4["Contrato 07/2026 (5.3.6.8 e glosas SPT 7.39), Relatorio CODEFAT 90d (6.16.5 L6, guarda 5 anos), LGPD/ANPD"]
        S5["Lei 13.460/2017, Lei 12.527/2011 (I), Decreto 13.135/2026 regua (I) (Procons/Senacon/SNDC), TCU (135/2024 F; 1114/2025 e 1621/2026 I/L L7)"]
    end

    E1 --- A1
    E2 --- A2
    E3 --- A3
    E4 --- A4
    E5 --- A5

    A1 --> LI --> F1
    A2 --> LI --> F2
    A3 --> LI --> F3
    A4 --> LI --> F4
    A5 --> LI --> F5

    F1 --> LV --> B1
    F2 --> LV --> B2
    F3 --> LV --> B3
    F4 --> FP5 --> B4
    LV -.-> FP5
    F5 --> LV --> B5

    B1 --> LII --> S1
    B2 --> LII --> S2
    B3 --> LII --> S3
    B4 --> LII --> S4
    B5 --> LII --> S5

    style FP5 fill:#ffdddd,stroke:#c00000,stroke-width:3px,color:#600000
    style LI fill:#eef2f7,stroke:#334155,stroke-dasharray: 5 5
    style LV fill:#eef2f7,stroke:#334155,stroke-dasharray: 5 5
    style LII fill:#eef2f7,stroke:#334155,stroke-dasharray: 5 5
```

---

## 3. Ficha Detalhada do Fail Point Principal (`FP-5`) e Protocolo Discriminante `H3a vs. H3b`

| Campo | Especificação |
| --- | --- |
| **Código e Título** | **`FP-5 [FAIL POINT PRINCIPAL]` — Opacidade da origem dupla de bloqueios e devoluções (`H1` / `H3a vs. H3b`)** |
| **Grau Epistêmico** | **(F)** origem dupla documentada no Termo de Referência do Contrato nº 07/2026; **(H)** efeito causal sobre contatos no canal errado e ciclos de pingue-pongue; **(L)** tabulação interna do CRM e estatísticas agregadas por motivo (`L8`). |
| **Ancoragem no Blueprint** | **Etapa 4 (`Lidar com bloqueio ou devolução de parcela`)**, atravessando a **Linha de Visibilidade** (entre **Frontstage** e **Backstage**). |
| **Mecanismo de Fricção** | No **Frontstage**, o atendente do `0800 726 0207` ou da `Agência CAIXA` (bem como as notificações na `CTPS Digital`/`Gov.br`) comunica um bloqueio ou devolução genérica sem diagnóstico preciso de causa/competência. No **Backstage**, porém, a causa real está cindida entre a devolução cadastral/antifraude executada pela `CAIXA`/`RFB` (itens 5.3.5.2, 5.3.23.1, 5.3.14) e o bloqueio/suspensão de regra determinado pelo `MTE`/`Dataprev`/`SIRCA` (itens 5.3.15.1, 5.3.23.8). Como essa fronteira permanece opaca atrás da **Linha de Visibilidade**, o `Trabalhador formal dispensado` aciona o canal errado, recebe respostas sem alçada resolutiva e entra em ciclos repetitivos de pingue-pongue. |
| **Atores e Sistemas Envolvidos** | `Trabalhador formal dispensado`, `URA / Atendentes humanos da CAIXA (0800 726 0207)`, `Agências CAIXA`, `CAIXA`, `Receita Federal do Brasil (RFB)`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev`, `Portal de Demandas — SIRCA`, `Canais de regularização do MTE` (`Central 158`, `Plataforma Facilita / CTPS Digital`, `SINE`, `SRTb`) e `Empregador / RH`. |

### Síntese do Protocolo de Observação Empírica Discriminante (`H3a vs. H3b`)
Para evitar que a atribuição de causa entre gargalos do MTE/Dataprev e gargalos da CAIXA permaneça declaratória, aplica-se o protocolo definido no Eixo 5 de `B_relatorio_assistente_v3.md`:

1. **Unidade e critério de classificação por origem formal da restrição `(H)`:**
   - **H3a — Esfera MTE / Dataprev / eSocial:** pendência de habilitação ou vínculo empregatício, divergência entre `Empregador Web` e `eSocial`, ou bloqueio/devolução solicitado pelo `MTE` nos itens 5.3.23.8 e 5.3.15.1 com tramitação via `Portal de Demandas — SIRCA` (SLA de 30 dias úteis — item 5.3.22).
   - **H3b — Esfera Operacional da CAIXA:** bloqueio preventivo de cartão/senha (item 5.3.23.1), devolução imediata por divergência de CPF na base da `RFB` (item 5.3.5.2), análise de contestação de saque (item 5.3.14) ou impedimento de acesso/conta `CAIXA Tem`.
2. **Desdobramento operacional de `H3b` `(H)`:**
   - **H3b.1:** profundidade de URA acima de 5 níveis (referência analítica do art. 16 do `Decreto nº 13.135/2026` `(I)`) ou retenção eletrônica sem transbordo humano.
   - **H3b.2:** efeito de roteiro induzido pela isenção contratual da CAIXA por dados enviados pelo MTE (item 5.3.6.8 do TR **(F)**), estimulando repasse automático ao MTE mesmo em demandas tratáveis na CAIXA.
3. **Fontes de observação e limite epistêmico `(F)`/`(H)`/`(L)`:** classificação baseada em notificações exibidas ao usuário, comprovantes/registros obtidos e relatos anonimizados em diários de jornada de campo sob protocolo ético/LGPD (sem coleta de dados pessoais identificáveis), permanecendo como **`(L)` (`L8`)** os campos internos de tabulação do CRM e as séries oficiais agregadas enquanto não acessados.

---

## 4. Fail Points Secundários Ancorados nas Respectivas Etapas

| Fail Point | Etapa Ancorada | Camada / Linha Principal | Descrição e Mecanismo de Fricção | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **`FP-1`** | Etapa 1 (`Ligar e solicitar habilitação no 0800`) | Frontstage / Linha de Interação | Limitação horária do atendimento humano no `0800 726 0207` (`seg–sex 8h–21h`, `sáb 10h–16h`, sem cobertura aos domingos), abaixo do padrão diário de 12h (8h–20h, inclusive domingos) tomado como referência comparativa no art. 14 do `Decreto nº 13.135/2026` (completude das páginas pendente em `L5`). | **(F)** trechos lidos; **(I)** referência comparativa; **(L)** completude (`L5`) |
| **`FP-6`** | Etapa 1 (`Ligar e solicitar habilitação no 0800`) | Backstage / Linha de Visibilidade | Dualidade `Empregador Web × eSocial` e assincronia entre bases (`H2`): divergências entre sistemas geram bloqueios na origem (objeto de determinação de integração em 180 dias relatada sobre o `Acórdão TCU nº 1621/2026`, com inteiro teor e data de notificação pendentes em `L7`), somadas à assincronia entre `Dataprev`, `RFB`/`CAIXA` e ordens via `SIRCA` (SLA de 30 dias úteis). | **(F)** SIRCA/RFB; **(I)**/`(L)` TCU (`L7`); **(H)** latência `H2` |
| **`FP-2`** | Etapa 2 (`Consultar situação e parcelas na URA`) | Frontstage ↔ Backstage / Linha de Visibilidade | Filas, espera e ausência de métricas públicas do `0800 726 0207`: relatos de usuários e manifestação do `MPF` indicam dificuldade de contato e filas; ausência de indicadores públicos (TMA, espera em 20s conforme referência comparativa do art. 15 do `Decreto nº 13.135/2026`, FCR, abandono e recontato) impede aferição objetiva. | **(I)** ocorrência/referência; **(L)** métricas oficiais (`L8`) |
| **`FP-3`** | Etapa 2 (`Consultar situação e parcelas na URA`) | Frontstage ↔ Backstage / Linha de Visibilidade | Profundidade de URA, retenção e roteiros de repasse (`H3b.1` e `H3b.2`): concentração de serviços na URA sem fluxograma público sustenta `H3b.1` (>5 níveis — referência do art. 16 do `Decreto nº 13.135/2026` — ou retenção sem transbordo) e `H3b.2` (efeito de roteiro da isenção do item 5.3.6.8 do TR). | **(H)** sub-hipóteses; **(L)** árvore/CRM/`FP128`/`FP051` (`L8`) |
| **`FP-4`** | Etapa 3 (`Enfrentar fricção no saque ou meio de pagamento`) | Frontstage / Linha de Interação | Transbordo presencial forçado no `CAIXA Tem` e falhas de UI na `CTPS Digital`: impedimentos de acesso/validação no `CAIXA Tem` exigem ida obrigatória a uma `Agência CAIXA` com documento e celular **(F)**; guias indicam falhas de exibição de botão de requerimento/recurso na `CTPS Digital` que forçam migração de canal **(I)**. | **(F)** regra `CAIXA Tem`; **(I)** falha UI `CTPS Digital` |
| **`FP-7`** | Etapa 4 (`Lidar com bloqueio ou devolução de parcela`) | Frontstage ↔ Backstage / Linha de Visibilidade | Ausência de alçada resolutiva na ponta e de base única de conhecimento: o `0800 726 0207` não decide mérito no `MTE` **(F)**; nota do `TCU` sobre o `Acórdão nº 1621/2026` indica dificuldade nos canais do `MTE`/`SINE` por falta de base única de conhecimento **(I)**; opacidade sobre normativos internos (`FP128`/`FP051`) **(L)**. | **(F)** cisão de alçada; **(I)** nota TCU; **(L)** base interna (`L8`) |
| **`FP-8`** | Etapa 5 (`Escalonar reclamação ou buscar tutela externa`) | Backstage ↔ Processos de Suporte / Linha de Interação Interna | Ausência de registro interoperável de encaminhamentos e incerteza sobre o `IMR`: exceções formais tramitam no `SIRCA` **(F)**, mas inexiste evidência de protocolo compartilhado nos encaminhamentos do `0800 726 0207` a `MTE`/`SINE`/`RFB`/`Empregador / RH` **(L)** nem confirmação de que o `IMR (Anexo V)` cubra o atendimento telefônico (`L2` **(L)**). | **(F)** SIRCA/IMR; **(L)** interoperabilidade e Anexo V (`L2`) |

---

## 5. Mapeamento Explícito dos 3 Ciclos de Pingue-Pongue e Linhas Divisórias Atravessadas

| Ciclo de Pingue-Pongue | Etapas Afetadas | Atores / Canais Envolvidos | Linhas Divisórias de Shostack Atravessadas e Mecanismo | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **Ciclo 1 — `0800 / CAIXA ↔ Canais do MTE`** | Etapas 1, 4 e 5 | `Trabalhador formal dispensado`, `URA / Atendentes humanos da CAIXA (0800 726 0207)`, `Agências CAIXA`, `CTPS Digital`, `Plataforma Facilita`, `Central 158`, `SINE`, `SRTb`, `CAIXA`, `MTE` | **1. Linha de Interação:** deslocamento e recontato repetido do trabalhador entre canais visíveis da CAIXA e do MTE.<br>**2. Linha de Visibilidade:** falta de integração operacional e ausência de protocolo interoperável no Backstage entre a operação da `CAIXA` e os sistemas/decisões do `MTE`. | **(F)** cisão de alçada e canais; **(I)** pingue-pongue; **(L)** ausência de protocolo interoperável |
| **Ciclo 2 — `Trabalhador formal dispensado ↔ Empregador / RH ↔ MTE` (`Empregador Web × eSocial`)** | Etapas 1 e 4 | `Trabalhador formal dispensado`, `Empregador / RH`, `Empregador Web`, `eSocial`, `Dataprev`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` | **1. Linha de Interação:** exigência de que o próprio trabalhador cobre/busque retificação diretamente junto ao `Empregador / RH` ou em canal do MTE.<br>**2. Linha de Visibilidade:** assincronia e divergência entre bases de Backstage (`Empregador Web` e `eSocial`) invisíveis ao cidadão durante a ligação ao `0800 726 0207`. | **(F)** fluxo de retificação; **(I)**/`(L)` achado TCU (`L7`); **(H)** latência `H2` |
| **Ciclo 3 — `Trabalhador formal dispensado ↔ RFB ↔ Gov.br ↔ CAIXA / MTE` (divergência de CPF/RFB)** | Etapas 4 e 5 | `Trabalhador formal dispensado`, `Receita Federal do Brasil (RFB)`, `Gov.br`, `CAIXA`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev` | **1. Linha de Interação:** cidadão remetido a regularizar dados cadastrais do CPF na ponta antes de novo envio.<br>**2. Linha de Visibilidade:** batimento cadastral (item 5.3.5) e devolução imediata com estorno à `Conta Suprimento` (item 5.3.5.2) ocorrem no Backstage sem clareza diagnóstica no Frontstage (`FP-5`).<br>**3. Linha de Interação Interna:** acoplamento estrutural entre validação cadastral na base da `RFB`, regra contratual de devolução imediata na `CAIXA` e reprocessamento sob regras do `MTE`/`Dataprev`. | **(F)** item 5.3.5 / 5.3.5.2 do TR; **(I)** pingue-pongue; **(H)** efeito no recontato |

---

## 6. Tabela Sintética de Lacunas Abertas (`L2`–`L8`)

Todas as lacunas abaixo permanecem marcadas como **`(c) pendente / em-aberto`** conforme `B_relatorio_assistente_v3.md`:

| Código | Severidade | Status | Objeto em Aberto | Impacto / Risco no Diagnóstico AS-IS |
| --- | --- | --- | --- | --- |
| **`L2`** | Alta | `(c) pendente / em-aberto` | Páginas 19–25 e **Anexo V (IMR)** do `Contrato MTE–CAIXA nº 07/2026`. | Impede confirmar se o IMR cobre métricas do `0800 726 0207`/URA (até a pág. 18 não há menção **(F)**, mas o restante do documento permanece **(L)**), afetando `FP-8` e a Camada 5 nas Etapas 1 e 2. |
| **`L3`** | Alta | `(c) pendente / em-aberto` | **Anexos A1 e A3** e medições efetivas do **Anexo A2** do `Contrato MTE–Dataprev nº 20/2024`. | Mantém em aberto a arquitetura funcional detalhada e o desempenho real dos SLAs de processamento e integração (`Empregador Web × eSocial`), limitando a validação da hipótese `H2` (`FP-6`). |
| **`L4`** | Média | `(c) pendente / em-aberto` | Texto consolidado vigente da **Resolução CODEFAT nº 957/2022** e normas posteriores a agosto/2026. | Risco de alteração infralegal pontual sobre prazos, habilitação ou fluxos procedimentais na Camada 5 (Etapa 1). |
| **`L5`** | Média | `(c) pendente / em-aberto` | Captura integral das páginas institucionais da `CAIXA` (FAQ e telefones). | A restrição horária do atendimento humano do `0800 726 0207` (`seg–sex 8h–21h`, `sáb 10h–16h`, sem domingos) é **(F)** nos trechos lidos, mas permanecem **(L)** eventuais exceções, alterações ou serviços não capturados (`FP-1`). |
| **`L6`** | Alta | `(c) pendente / em-aberto` | **Relatório Final de Execução ao CODEFAT** (item 6.16.5 do TR) e contratos de suboperação (cláusula 10.5). | Impede verificar a prestação de contas operacional consolidada ao `CODEFAT` (Etapa 4) e confirmar se há **eventual subcontratada/BPO** operando o atendimento ao público do `0800 726 0207` (mantida como indício de baixo peso probatório **(I)**/`(L)`). |
| **`L7`** | Alta | `(c) pendente / em-aberto` | Texto integral dos **Acórdãos TCU nº 1621/2026-Plenário** e **nº 1114/2025-Plenário** e data de notificação oficial ao `MTE`. | Mantém os achados sobre duplicidade `Empregador Web × eSocial`, ausência de base única de conhecimento no MTE/SINE e contagem exata do prazo de 180 dias em grau **(I)**/`(L)` (`FP-6`, `FP-7` e Etapa 5). |
| **`L8`** | Alta | `(c) pendente / em-aberto` | Fluxograma/árvore completa da URA, normativos internos **`FP128`/`FP051`** (ou sucedâneos), telas/tabulação do CRM e métricas oficiais agregadas de chamadas (TMA, espera, FCR, abandono, recontato). | Impede medir diretamente espera/filas (`FP-2`), comprovar profundidade da URA (`FP-3` / `H3b.1`), auditar roteiros de repasse (`H3b.2`) e tabular oficialmente a divisão `H3a vs. H3b` no `FP-5`. |

---

## 7. Tabela de Rastreabilidade — Regra de Cruzamento (`C_blueprint_asis.md` ↔ `C_grill_transcript.md`)

Esta tabela verifica que **100% das etapas e atores/canais/sistemas** presentes em `C_blueprint_asis.md` constam nominalmente em `C_grill_transcript.md`:

### 7.1 Etapas na Ótica do Cidadão

| # | Etapa em `C_blueprint_asis.md` | Rodadas em `C_grill_transcript.md` |
| --- | --- | --- |
| 1 | `Ligar e solicitar habilitação no 0800` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 2 | `Consultar situação e parcelas na URA` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 3 | `Enfrentar fricção no saque ou meio de pagamento` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 4 | `Lidar com bloqueio ou devolução de parcela` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 5 | `Escalonar reclamação ou buscar tutela externa` | Rodadas 1, 2, 3, 4, 5, 6, 8 |

### 7.2 Atores, Canais e Sistemas por Camada

| Ator / Canal / Sistema em `C_blueprint_asis.md` | Camada(s) | Rodadas em `C_grill_transcript.md` |
| --- | --- | --- |
| `Trabalhador formal dispensado` | Camada 2 (Ator Principal) | Rodadas 1, 2, 3, 4, 7, 8 |
| `Empregador / RH` | Camada 3 (Frontstage) | Rodadas 3, 4, 7, 8 |
| `CTPS Digital / Gov.br` | Camada 1, 2, 3 (Frontstage) | Rodadas 2, 3, 6, 7, 8 |
| `URA 0800 726 0207 (Caixa Cidadão)` / `Atendimento CAIXA Cidadão` | Camada 1, 2, 3 (Frontstage) | Rodadas 1, 2, 3, 4, 6, 7, 8 |
| `Atendentes humanos da CAIXA (0800 726 0207)` | Camada 3 (Frontstage) | Rodadas 3, 6, 8 |
| `Plataforma Facilita` | Camada 1, 3 (Frontstage) | Rodadas 2, 3, 7, 8 |
| `Central 158` | Camada 1, 3 (Frontstage) | Rodadas 2, 3, 7, 8 |
| `SINE` | Camada 3 (Frontstage) | Rodadas 2, 3, 4, 7, 8 |
| `SRTb` | Camada 3 (Frontstage) | Rodadas 2, 3, 7, 8 |
| `Benefícios Sociais CAIXA` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| `CAIXA Tem` | Camada 1, 3 (Frontstage) | Rodadas 2, 3, 6, 8 |
| `WhatsApp CAIXA (0800 104 0 104)` | Camada 3 (Frontstage) | Rodadas 3, 8 |
| `Agências CAIXA` | Camada 3 (Frontstage) | Rodadas 3, 6, 8 |
| `Receita Federal do Brasil (RFB)` | Camada 3 (Frontstage) e Camada 4 (Backstage) | Rodadas 3, 4, 6, 7, 8 |
| `SAC CAIXA (0800 726 0101)` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| `Ouvidoria CAIXA (0800 725 7474)` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| `Fala.BR` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| `Procons` | Camada 3 (Frontstage) e Camada 5 (Suporte) | Rodadas 2, 3, 5, 8 |
| `Senacon` / `Senacon / SNDC` | Camada 3 (Frontstage) e Camada 5 (Suporte) | Rodadas 2, 3, 5, 8 |
| `ANPD` | Camada 3 (Frontstage) e Camada 5 (Suporte) | Rodadas 2, 3, 5, 8 |
| `DPU` | Camada 3 (Frontstage) | Rodadas 3, 8 |
| `MPF` | Camada 3 (Frontstage) | Rodadas 3, 8 |
| `Justiça Federal` | Camada 3 (Frontstage) | Rodadas 3, 8 |
| `Empregador Web` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| `eSocial` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| `Dataprev` | Camada 4 (Backstage) | Rodadas 4, 5, 6, 7, 8 |
| `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` | Camada 4 (Backstage) | Rodadas 4, 5, 6, 7, 8 |
| `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))` | Camada 4 (Backstage) | Rodadas 4, 8 |
| `Polícia Federal` | Camada 4 (Backstage) | Rodadas 4, 8 |
| `Portal de Demandas — SIRCA` | Camada 4 (Backstage) | Rodadas 4, 6, 8 |
| `Secretário-Executivo do MTE` | Camada 5 (Processos de Suporte) | Rodadas 5, 8 |
| `Diretor de Logística do MTE` | Camada 5 (Processos de Suporte) | Rodadas 5, 8 |
| `Secretaria de Proteção ao Trabalhador (SPT)` | Camada 5 (Processos de Suporte) | Rodadas 5, 8 |
| `CODEFAT` | Camada 5 (Processos de Suporte) | Rodadas 5, 8 |
| `TCU` | Camada 5 (Processos de Suporte) | Rodadas 5, 8 |
| `Banco Central do Brasil (BCB)` | Camada 5 (Processos de Suporte) | Rodadas 5, 8 |
