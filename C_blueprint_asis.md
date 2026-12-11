# Service Blueprint AS-IS — Atendimento ao Seguro-Desemprego em `URA 0800 726 0207 (Caixa Cidadão)`

- **Ator Principal (Ótica do Cidadão):** `Trabalhador formal dispensado`
- **Recorte do Serviço:** Ciclo da jornada do Seguro-Desemprego do trabalhador formal junto a **`URA 0800 726 0207 (Caixa Cidadão)`** e **`Atendentes humanos da CAIXA (0800 726 0207)`**, mantendo correspondência direta com o Eixo 1 de `B_relatorio_assistente_v3.md`
- **Metodologia:** Service Blueprint de Lynn Shostack (5 camadas, 3 linhas divisórias e fail points)
- **Documentos de Lastro:** `B_relatorio_assistente_v3.md` e decisões registradas nas 8 rodadas de `C_grill_transcript.md` (100% alinhado ao elenco fechado confirmado na Rodada 8 de 8)
- **Nota de Recorte:** Os seis canais/entes excluídos nas Rodadas 3, 5 e 8 de `C_grill_transcript.md` permanecem deliberadamente fora do Blueprint consolidado.

### Escala Epistêmica Aplicada nas Células
- **(F) Fato documentado:** verificado diretamente em norma, contrato, termo de referência, decisão de controle ou portal oficial efetivamente lido.
- **(I) Indício, interpretação ou avaliação:** evidência parcial (notícia institucional, sumário sem leitura integral de acórdão, guia externo) ou régua analítica comparativa.
- **(H) Hipótese:** proposição explicativa testável empiricamente.
- **(L) Lacuna:** dado, trecho de documento ou evidência operacional não localizado, não lido na íntegra ou pendente de verificação (`L2`–`L8`).

---

## 1. Matriz Completa do Service Blueprint AS-IS (Shostack)

| Camada / Linha Divisória | Etapa 1: Ligar e solicitar habilitação no 0800 | Etapa 2: Consultar situação e parcelas na URA | Etapa 3: Enfrentar fricção no saque ou meio de pagamento | Etapa 4: Lidar com bloqueio ou devolução de parcela | Etapa 5: Escalonar reclamação ou buscar tutela externa |
| --- | --- | --- | --- | --- | --- |
| **Camada 1 — Evidências Físicas e Digitais** | Comprovante/documento com número `RSD/CD` de 10 dígitos **(F)**; registro/aviso de barreira ou falha de acesso em `CTPS Digital / Gov.br` **(I)**; chamada telefônica para `URA 0800 726 0207 (Caixa Cidadão)` **(F)**; orientação/encaminhamento para `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb` **(F)**/`(I)`. | Áudio e interação eletrônica em `URA 0800 726 0207 (Caixa Cidadão)` (24/7) **(F)**; informação de CPF/NIS **(F)**; retorno verbal/eletrônico sobre habilitação, liberação ou pendência de parcelas **(F)**/`(I)`; árvore completa da URA e formato/geração de protocolo ausentes **(L)** (`L8`). | Cartão Social e senha do benefício **(F)**; telas/mensagens em `CAIXA Tem` ou `Agências CAIXA` indicando bloqueio preventivo ou falha no meio de pagamento **(F)**; documento oficial e aparelho celular exigidos no atendimento presencial em `Agências CAIXA` **(F)**; comprovante autenticado com guarda de 5 anos **(F)**. | Aviso/comunicado genérico de bloqueio, suspensão ou devolução de parcela em `CTPS Digital / Gov.br` ou no atendimento **(F)**/`(I)`; registro/orientação (muitas vezes imprecisa) sobre inconsistência cadastral de CPF ou decisão operacional **(F)**/`(H)`; documentação presencial em `SINE`/`SRTb` ou upload em `Plataforma Facilita` **(F)**. | Número de protocolo ou registro de manifestação em `SAC CAIXA (0800 726 0101)`, `Ouvidoria CAIXA (0800 725 7474)`, `Central 158` ou `Fala.BR` **(F)**; documentação comprobatória de demanda externa junto a `Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` ou `Justiça Federal` **(F)**/`(I)`; ausência de protocolo interoperável de transbordo **(L)**. |
| **Camada 2 — Ações do Cidadão (`Trabalhador formal dispensado`)** | Recebe `RSD/CD` (10 dígitos) de `Empregador / RH` **(F)**; tenta solicitar entre o 7º e o 120º dia em `CTPS Digital / Gov.br`, enfrenta barreira digital/falha de login **(I)** e liga para `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` com o `RSD/CD` em mãos para tentar habilitar ou obter orientação; ao não conseguir habilitação direta, recorre a `Plataforma Facilita`, `Central 158`, `SINE` ou `SRTb` **(F)**/`(I)`. | Liga para `URA 0800 726 0207 (Caixa Cidadão)` (24/7) informando CPF/NIS para verificar calendário, valor, habilitação ou ausência de crédito **(F)**; aguarda fila ou tenta transbordo para `Atendentes humanos da CAIXA (0800 726 0207)` dentro da janela horária **(I)**; realiza conferência complementar em `Benefícios Sociais CAIXA`, `CAIXA Tem` e `CTPS Digital / Gov.br` para checar assincronia percebida **(I)**. | Tenta movimentar ou sacar parcela liberada **(F)**; depara-se com impedimento em `CAIXA Tem`, bloqueio preventivo de cartão/senha ou necessidade de contestar saque **(F)**; aciona `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)` ou `WhatsApp CAIXA (0800 104 0 104)` e, diante de impedimento em `CAIXA Tem`, desloca-se obrigatoriamente a `Agências CAIXA` com celular e documento **(F)**. | Identifica parcela bloqueada ou devolvida sem distinção clara da origem **(F)**/`(H)`; liga para `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` ou vai a `Agências CAIXA` **(F)**; sem resolução na ponta, percorre ciclos de pingue-pongue entre `Central 158`, `Plataforma Facilita`, `CTPS Digital / Gov.br`, `SINE`, `SRTb` (protocolando recurso em até 120 dias), `Empregador / RH` (retificação) ou `Receita Federal do Brasil (RFB)` (regularização do CPF) **(F)**/`(I)`. | Diante de não resolução em `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)`, demora em recurso ou bloqueio sem esclarecimento **(I)**, registra reclamação em `SAC CAIXA (0800 726 0101)`, escala a `Ouvidoria CAIXA (0800 725 7474)`, `Central 158` ou `Fala.BR` **(F)**, e aciona `Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` ou `Justiça Federal` **(F)**/`(I)`. |
| **═══ LINHA DE INTERAÇÃO ═══** | *Separa as ações de `Trabalhador formal dispensado` das interações visíveis de Frontstage (ponto de entrada dos Ciclos 1 e 2).* | *Separa a consulta de `Trabalhador formal dispensado` da interface de `URA 0800 726 0207 (Caixa Cidadão)` (24/7), da fila telefônica e da janela horária humana.* | *Separa o esforço de saque do atendimento remoto e do transbordo presencial forçado a `Agências CAIXA`.* | *Separa o recontato de `Trabalhador formal dispensado` dos múltiplos canais visíveis (Ciclos 1, 2 e 3).* | *Separa o escalonamento de `Trabalhador formal dispensado` das instâncias formais de ouvidoria, controle e tutela externa.* |
| **Camada 3 — Frontstage (Ações Visíveis)** | **`Empregador / RH`**: entrega `RSD/CD` na origem **(F)**.<br>**`CTPS Digital / Gov.br`**: tentativa prévia digital com possível barreira/falha de UI **(F)**/`(I)`.<br>**`URA 0800 726 0207 (Caixa Cidadão)`** e **`Atendentes humanos da CAIXA (0800 726 0207)`** *(restrição horária explícita: seg–sex 8h–21h, sáb 10h–16h, sem domingos **(F)**/`(L)` `L5`)*: prestam informação geral sem alçada de habilitação e remetem para **`Plataforma Facilita`**, **`Central 158`**, **`SINE`** e **`SRTb`** **(F)**/`(I)`. | **`URA 0800 726 0207 (Caixa Cidadão)`** (24/7): recebe identificação e lê status disponível em menu **(F)** *(árvore de menus **(L)** `L8`)*.<br>**`Atendentes humanos da CAIXA (0800 726 0207)`** *(dentro da janela seg–sex 8h–21h, sáb 10h–16h, sem domingos **(F)**/`(L)` `L5`)*: consultam situação de pagamento e respondem dúvidas **(F)**/`(L)`.<br>**`Benefícios Sociais CAIXA`**, **`CAIXA Tem`** e **`CTPS Digital / Gov.br`**: exibem calendário/parcelas para conferência complementar **(F)**. | **`URA 0800 726 0207 (Caixa Cidadão)`**, **`Atendentes humanos da CAIXA (0800 726 0207)`** e **`WhatsApp CAIXA (0800 104 0 104)`**: orientam sobre bloqueio preventivo de cartão/senha, contestação de saque e impedimentos **(F)**/`(I)`.<br>**`CAIXA Tem`**: exibe aviso de impedimento de acesso/validação **(F)**.<br>**`Agências CAIXA`**: executam o **transbordo presencial obrigatório** (com celular e documento oficial) para desbloqueio de `CAIXA Tem`, tratamento de bloqueio preventivo (item 5.3.23.5) e recepção de contestação de saque **(F)**. | **`URA 0800 726 0207 (Caixa Cidadão)`**, **`Atendentes humanos da CAIXA (0800 726 0207)`** e **`Agências CAIXA`**: comunicam bloqueio ou devolução sem distinguir claramente a origem e sem alçada sobre mérito **(F)**/`(H)` (**`FP-5`**).<br>**`Central 158`**, **`Plataforma Facilita`**, **`CTPS Digital / Gov.br`**, **`SINE`** e **`SRTb`**: recebem recurso (120 dias) e orientam sem base única de conhecimento **(F)**/`(I)`.<br>**`Empregador / RH`** e **`Receita Federal do Brasil (RFB)`**: recebem demandas de retificação de vínculo ou regularização de CPF na ponta **(F)**/`(I)`. | **`SAC CAIXA (0800 726 0101)`**: recepção de reclamação de 1º nível **(F)**.<br>**`Ouvidoria CAIXA (0800 725 7474)`**: tratamento de 2º nível após `SAC CAIXA (0800 726 0101)` **(F)**.<br>**`Central 158`** e **`Fala.BR`**: canais de manifestação/ouvidoria do Executivo federal **(F)**.<br>**`Procons`**, **`Senacon`**, **`ANPD`**, **`DPU`**, **`MPF`** e **`Justiça Federal`**: recepção de reclamações regulatórias, de dados ou tutela judicial **(F)**/`(I)`. |
| **═══ LINHA DE VISIBILIDADE ═══** | *Oculta de `Trabalhador formal dispensado` a transmissão em `Empregador Web`/`eSocial`, o processamento em `Dataprev` e a ausência de protocolo interoperável (Ciclos 1 e 2).* | *Oculta os lotes semanais, `Contas Suprimento`, retornos `DSD`, regras da URA, telas do CRM e normativos `FP128`/`FP051` (`L8`).* | *Oculta os motores de pagamento, bloqueio preventivo antifraude, análise de contestação e comunicação à `Polícia Federal`.* | *⚠️ **PONTO DE ANCORAGEM DO `FP-5 [FAIL POINT PRINCIPAL]`**: oculta a origem dupla de bloqueios/devoluções entre `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` / `Receita Federal do Brasil (RFB)` e `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` / `Dataprev` / `Portal de Demandas — SIRCA` (Ciclos 1, 2 e 3).* | *Oculta a tramitação de exceções em `Portal de Demandas — SIRCA`, o tratamento interno de bastidor e `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`.* |
| **Camada 4 — Backstage (Ações Invisíveis e Sistemas)** | **`Empregador Web`** e **`eSocial`**: recepcionam dados da dispensa com risco de divergência entre bases **(F)**/`(I)`.<br>**`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`** e **`Dataprev`** *(Contrato nº 20/2024)*: processam elegibilidade, número e valor das parcelas **(F)**.<br>Lacunas explícitas: ausência de protocolo interoperável nos encaminhamentos de `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` para `Central 158`, `SINE`, `SRTb`, `Receita Federal do Brasil (RFB)` e `Empregador / RH` **(L)** e **`Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`** *(item 4.6.1.1 / cláusula 10.5 — indício de baixo peso probatório `L6`)*. | **`Dataprev`** e **`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`**: consolidam e enviam lotes semanais de pagamento **(F)**.<br>**`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`**: recebe lotes semanais com aporte prévio de 3 dias úteis em `Contas Suprimento` (remuneradas pela Taxa SELIC), libera a partir da 1ª terça-feira, processa retornos diários/semanais `DSD` e executa roteamento IVR/consulta no CRM **(F)**.<br>Lacunas explícitas: árvore da URA, telas do CRM e normativos internos `FP128`/`FP051` **(L)** (`L8`). | **`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`**: realiza crédito via TED/PIX ou abertura automática de `Conta Poupança Social Digital` **(F)**; executa bloqueio preventivo de cartão/senha *(item 5.3.23.1)* **(F)** e análise de contestação de saque *(item 5.3.14)* **(F)**.<br>**`Polícia Federal`**: recebe comunicação formal diante de indícios de fraude *(item 5.3.23.7)* **(F)**.<br>Lacunas explícitas: telas do CRM **(L)** (`L8`) e **`Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`** *(cláusula 10.5 `L6`)*. | **`Receita Federal do Brasil (RFB)`**: base do CPF usada no batimento de nome e data de nascimento *(item 5.3.5)* **(F)**.<br>**`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`**: aplica devolução imediata por divergência de CPF ou CPF cancelado/nulo com estorno à `Conta Suprimento` *(item 5.3.5.2)* e opera sob o teor literal de isenção contratual por falhas de dados remetidos pelo MTE *(item 5.3.6.8)* **(F)**.<br>**`Dataprev`** e **`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`** via **`Portal de Demandas — SIRCA`**: registram bloqueio/devolução a pedido do MTE *(itens 5.3.23.8 e 5.3.15.1)*, pedido de desbloqueio *(item 5.3.23.3)*, SLA de 30 dias úteis *(item 5.3.22)*, julgamento de recursos (120 dias) e fechamento de lote em 60 dias **(F)**.<br>Lacuna explícita: ausência de protocolo interoperável **(L)**. | **`CAIXA (Operação de Pagamentos / Central 0800 / CRM)`** e **`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`**: tratam exceções e reclamações de bastidor, com tramitação formal entre órgãos via **`Portal de Demandas — SIRCA`** **(F)**.<br>Lacunas explícitas: telas/tabulação do CRM **(L)** (`L8`) e **`Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`** *(cláusula 10.5 `L6`)*. |
| **═══ LINHA DE INTERAÇÃO INTERNA ═══** | *Conecta o Backstage de habilitação aos contratos e à legislação estruturante do benefício.* | *Conecta a operação de lotes e URA à gestão contratual de níveis de serviço e métricas (com pendência `L2`).* | *Conecta os meios de pagamento e antifraude à regulação financeira de `Banco Central do Brasil (BCB)`, à `LGPD` (`ANPD`) e à régua comparativa do SAC.* | *Conecta a origem dupla de bloqueios/devoluções à governança contratual (`Secretaria de Proteção ao Trabalhador (SPT)`, `CODEFAT`) e ao acoplamento cadastral (Ciclo 3).* | *Conecta o tratamento de reclamações/exceções às normas de defesa do usuário, transparência e controle externo (`TCU`).* |
| **Camada 5 — Processos de Suporte** | `Contrato MTE–Dataprev nº 20/2024` (`Anexo A2` de SLAs **(F)**; `Anexos A1/A3` pendentes `L3` **(L)**); `Contrato MTE–CAIXA nº 07/2026` *(assinado por **`Secretário-Executivo do MTE`** e **`Diretor de Logística do MTE`** **(F)**; `IMR/Anexo V` e págs. 19–25 pendentes `L2` **(L)**)*; `Lei nº 7.998/1990` **(F)**; `Resolução CODEFAT nº 957/2022` *(texto consolidado vigente pendente `L4` **(L)**)*. | `Contrato MTE–CAIXA nº 07/2026` *(gestão da operação e incerteza sobre cobertura de métricas da URA no `IMR/Anexo V` — pendência `L2` **(F)**/`(L)`)*; `Contrato MTE–Dataprev nº 20/2024` *(SLAs de TI — `Anexo A2` **(F)**/`(L)` `L3`)*; `Lei nº 14.129/2021` *(Governo Digital **(I)**)*. | `Lei nº 14.075/2020` *(Poupança Social Digital **(F)**)*; regulação financeira de **`Banco Central do Brasil (BCB)`** **(F)**/`(I)`; `LGPD` (`Lei nº 13.709/2018` — MTE controlador e CAIXA operadora no item 5.3.24.2 **(F)**; CAIXA controladora autônoma na cláusula 10.3 **(I)**; fiscalização de **`ANPD`** nas cláusulas 10.12–10.13 **(F)**); `Decreto nº 13.135/2026` usado estritamente como **régua analítica comparativa `(I)`** *(incidência ancorada no art. 1º, II e parágrafo único)*. | `Contrato MTE–CAIXA nº 07/2026` *(teor literal do item 5.3.6.8 de isenção contratual por dados do MTE **(F)** e item 7.39 de julgamento de recursos contra glosas por **`Secretaria de Proteção ao Trabalhador (SPT)`** **(F)**)*; prestação de contas ao **`CODEFAT`** *(`Relatório Final de Execução` em até 90 dias — item 6.16.5 **(F)**, conteúdo pendente `L6` **(L)**; guarda documental por 5 anos **(F)**)*; `LGPD` (**`ANPD`**) **(F)**. | `Lei nº 13.460/2017` *(Código de Defesa dos Usuários de Serviços Públicos **(F)**)*; `Lei nº 12.527/2011` *(LAI **(I)**)*; `Decreto nº 13.135/2026` como **régua analítica comparativa `(I)`** *(arts. 14–16; canal telefônico a `Procons` no art. 22; competência sancionadora de **`Senacon / SNDC`** no art. 23 **(F)**/`(I)`)*; controle externo de **`TCU`** *(`Acórdão nº 135/2024-Plenário` **(F)**; `Acórdãos nº 1114/2025` e `nº 1621/2026-Plenário` via sumário/nota oficial **(I)**/`(L)`, `L7`)*. |
| **Fail Points Marcados** | `FP-1` **(F)**/`(I)`/`(L)`<br>`FP-6` **(F)**/`(I)`/`(L)`/`(H)` | `FP-2` **(I)**/`(L)`<br>`FP-3` **(F)**/`(I)`/`(H)`/`(L)` | `FP-4` **(F)**/`(I)` | 🔴 **`FP-5 [FAIL POINT PRINCIPAL]`** **(F)**/`(H)`/`(L)` *(ancorado na Linha de Visibilidade)*<br>`FP-7` **(F)**/`(I)`/`(L)` | `FP-8` **(F)**/`(L)` |

> **Nota Transversal da Camada 5 (Legislação e Contratação Geral):** Toda a operação AS-IS apoia-se transversalmente na `CF/1988 (arts. 7º, II, e 201, III)` e na `Lei nº 7.998/1990` **(F)**, operacionalizadas pela repartição contratual entre o `Contrato MTE–Dataprev nº 20/2024` (Dispensa nº 165/2024, R$ 816,6 milhões, vigência até set/2027) **(F)** e o `Contrato MTE–CAIXA nº 07/2026` (Inexigibilidade nº 05/2026, vigência 2026–2031, estimativa de 170.366.759 parcelas × R$ 2,25 = R$ 383.325.207,75 / ~R$ 383,3 milhões, com conferência do quadro resumo integral pendente **(F)**/`(L)`). Os parâmetros técnicos dos arts. 14–16 do `Decreto nº 13.135/2026` (vigente em 02/11/2026) são adotados em todo este Blueprint exclusivamente como **régua analítica comparativa `(I)`**, com critério legal de incidência ancorado no art. 1º, II (provedores de serviços financeiros digitais supervisionados por `Banco Central do Brasil (BCB)`) e no art. 1º, parágrafo único.

---

## 2. Diagrama Visual do Service Blueprint AS-IS (Mermaid)

```mermaid
flowchart TB
    subgraph C1["Camada 1: Evidências Físicas e Digitais"]
        E1["E1: RSD/CD 10 dígitos (F), aviso barreira CTPS Digital / Gov.br (I), ligação URA 0800 726 0207 (Caixa Cidadão) (F)"]
        E2["E2: Áudio URA 0800 726 0207 (Caixa Cidadão) 24/7 (F), CPF/NIS (F), status parcela; árvore/protocolo (L8)"]
        E3["E3: Cartão/senha (F), aviso CAIXA Tem (F), celular+documento em Agências CAIXA (F)"]
        E4["E4: Aviso genérico bloqueio/devolução em CTPS Digital / Gov.br (F)/(I), doc/upload Plataforma Facilita (F)"]
        E5["E5: Protocolo SAC CAIXA (0800 726 0101), Ouvidoria CAIXA (0800 725 7474), Central 158 ou Fala.BR (F), demanda externa (I); sem interoperabilidade (L)"]
    end

    subgraph C2["Camada 2: Ações do Cidadão — Trabalhador formal dispensado"]
        A1["Etapa 1: Ligar e solicitar habilitação no 0800"]
        A2["Etapa 2: Consultar situação e parcelas na URA"]
        A3["Etapa 3: Enfrentar fricção no saque ou meio de pagamento"]
        A4["Etapa 4: Lidar com bloqueio ou devolução de parcela"]
        A5["Etapa 5: Escalonar reclamação ou buscar tutela externa"]
        A1 --> A2 --> A3 --> A4 --> A5
    end

    LI["=== LINHA DE INTERAÇÃO ==="]

    subgraph C3["Camada 3: Frontstage — Ações Visíveis"]
        F1["Empregador / RH, CTPS Digital / Gov.br, URA 0800 726 0207 (Caixa Cidadão), Atendentes humanos da CAIXA (0800 726 0207) (seg-sex 8h-21h, sáb 10h-16h) -> Plataforma Facilita, Central 158, SINE, SRTb (FP-1)"]
        F2["URA 0800 726 0207 (Caixa Cidadão) (24/7), Atendentes humanos da CAIXA (0800 726 0207), Benefícios Sociais CAIXA, CAIXA Tem, CTPS Digital / Gov.br (FP-2, FP-3)"]
        F3["URA 0800 726 0207 (Caixa Cidadão), Atendentes humanos da CAIXA (0800 726 0207), WhatsApp CAIXA (0800 104 0 104), CAIXA Tem -> Transbordo presencial obrigatório em Agências CAIXA (FP-4)"]
        F4["URA 0800 726 0207 (Caixa Cidadão), Atendentes humanos da CAIXA (0800 726 0207) e Agências CAIXA sem diagnóstico <-> Central 158, Plataforma Facilita, CTPS Digital / Gov.br, SINE, SRTb, Empregador / RH e Receita Federal do Brasil (RFB) (FP-7)"]
        F5["SAC CAIXA (0800 726 0101), Ouvidoria CAIXA (0800 725 7474), Central 158, Fala.BR -> Procons, Senacon, ANPD, DPU, MPF, Justiça Federal (FP-8)"]
    end

    LV["=== LINHA DE VISIBILIDADE ==="]
    FP5["FAIL POINT PRINCIPAL — FP-5: Opacidade da origem dupla de bloqueios/devoluções H1 / H3a vs. H3b (F)/(H)"]

    subgraph C4["Camada 4: Backstage — Ações Invisíveis e Sistemas"]
        B1["Empregador Web, eSocial, MTE (Coordenação-Geral do Seguro-Desemprego e DTI), Dataprev; lacunas protocolo (L) e Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L)) (FP-6)"]
        B2["Dataprev, MTE (Coordenação-Geral do Seguro-Desemprego e DTI), CAIXA (Operação de Pagamentos / Central 0800 / CRM) (lotes, Conta Suprimento SELIC, DSD, IVR/CRM); lacunas árvore/CRM/FP128-FP051 (L8)"]
        B3["CAIXA (Operação de Pagamentos / Central 0800 / CRM) (TED/PIX, Poupança Social Digital, bloqueio 5.3.23.1, contestação 5.3.14), Polícia Federal (5.3.23.7); CRM (L8) e Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))"]
        B4["Receita Federal do Brasil (RFB) (CPF 5.3.5), CAIXA (Operação de Pagamentos / Central 0800 / CRM) (devolução 5.3.5.2, isenção 5.3.6.8), Dataprev e MTE (Coordenação-Geral do Seguro-Desemprego e DTI) via Portal de Demandas — SIRCA (5.3.15.1, 5.3.23.8, SLA 30du); sem protocolo (L)"]
        B5["CAIXA (Operação de Pagamentos / Central 0800 / CRM) e MTE (Coordenação-Geral do Seguro-Desemprego e DTI) via Portal de Demandas — SIRCA; CRM (L8) e Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))"]
    end

    LII["=== LINHA DE INTERAÇÃO INTERNA ==="]

    subgraph C5["Camada 5: Processos de Suporte e Governança"]
        S1["Contrato 20/2024 Dataprev (L3), Contrato 07/2026 CAIXA (Secretário-Executivo do MTE e Diretor de Logística do MTE, L2), Lei 7.998/90, Res. CODEFAT 957/2022 (L4)"]
        S2["Contrato 07/2026 CAIXA (IMR/URA L2), Contrato 20/2024 Dataprev (Anexo A2/L3), Lei 14.129/2021 (I)"]
        S3["Lei 14.075/2020, Banco Central do Brasil (BCB), LGPD/ANPD (5.3.24.2 e 10.3), Decreto 13.135/2026 régua comparativa (I)"]
        S4["Contrato 07/2026 (5.3.6.8 e glosas Secretaria de Proteção ao Trabalhador (SPT) 7.39), Relatório CODEFAT 90d (6.16.5 L6, guarda 5 anos), LGPD/ANPD"]
        S5["Lei 13.460/2017, Lei 12.527/2011 (I), Decreto 13.135/2026 régua (I) (Procons art. 22 / Senacon / SNDC art. 23), TCU (135/2024 F; 1114/2025 e 1621/2026 I/L L7)"]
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
| **Mecanismo de Fricção** | No **Frontstage**, `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)` e `Agências CAIXA` (bem como as notificações em `CTPS Digital / Gov.br`) comunicam um bloqueio ou devolução genérica sem diagnóstico preciso de causa/competência. No **Backstage**, porém, a causa real está cindida entre a devolução cadastral/antifraude executada por `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e `Receita Federal do Brasil (RFB)` (itens 5.3.5.2, 5.3.23.1, 5.3.14) e o bloqueio/suspensão de regra determinado por `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev` e `Portal de Demandas — SIRCA` (itens 5.3.15.1, 5.3.23.8). Como essa fronteira permanece opaca atrás da **Linha de Visibilidade**, `Trabalhador formal dispensado` aciona o canal errado, recebe respostas sem alçada resolutiva e entra em ciclos repetitivos de pingue-pongue. |
| **Atores e Sistemas Envolvidos** | `Trabalhador formal dispensado`, `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)`, `Agências CAIXA`, `CAIXA (Operação de Pagamentos / Central 0800 / CRM)`, `Receita Federal do Brasil (RFB)`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev`, `Portal de Demandas — SIRCA`, `Central 158`, `Plataforma Facilita`, `CTPS Digital / Gov.br`, `SINE`, `SRTb` e `Empregador / RH`. |

### Síntese do Protocolo Operacional Prático de Observação Discriminante (`H3a vs. H3b`)
Para evitar que a atribuição de causa entre gargalos da esfera MTE/Dataprev/SIRCA e gargalos da esfera CAIXA/RFB permaneça declaratória, aplica-se o protocolo operacional prático definido na Seção 5.1 de `B_relatorio_assistente_v3.md`:

1. **Sinais, canais, registros e evidências observáveis por esfera `(F)`/`(H)`:**
   - **H3a — Esfera `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` / `Dataprev` / `Portal de Demandas — SIRCA`:**
     - *Sinais e canais:* parcela não emitida ou notificação trabalhista/cadastral em `CTPS Digital / Gov.br` (divergência `Empregador Web × eSocial`, vínculo/CNIS, CNPJ/MEI), com exigência de recurso administrativo (120 dias) em `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE` ou `SRTb`.
     - *Registros e campos:* divergência entre `RSD/CD` (`Empregador Web`) e evento `eSocial`; protocolo de recurso/upload; chamado no `Portal de Demandas — SIRCA` (itens 5.3.15.1, 5.3.22 e 5.3.23.3); registro de bloqueio/devolução a pedido do MTE (item 5.3.23.8). A reversão exige ato do MTE ou retificação por `Empregador / RH`.
   - **H3b — Esfera `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` / `Receita Federal do Brasil (RFB)`:**
     - *Sinais e canais:* parcela consta como emitida em `CTPS Digital / Gov.br`, mas há bloqueio preventivo de cartão/senha, aviso no `CAIXA Tem` exigindo ida a `Agências CAIXA` com celular e documento, contestação de saque ou devolução imediata por divergência de 1º nome, data de nascimento ou CPF irregular na `Receita Federal do Brasil (RFB)`.
     - *Registros e campos:* registro de bloqueio preventivo (item 5.3.23.1) e atendimento a bloqueado (item 5.3.23.5); devolução imediata por CPF com estorno à `Conta Suprimento` (itens 5.3.5 e 5.3.5.2); termo de contestação de saque (item 5.3.14); aviso à `Polícia Federal` em indício de fraude (item 5.3.23.7); retorno `DSD`; campos de tabulação do CRM e logs da URA (pendentes em `L8` `(L)`). A reversão ocorre na CAIXA ou via regularização do CPF na `Receita Federal do Brasil (RFB)`.
2. **Desdobramento operacional de `H3b` (`H3b.1` e `H3b.2`) `(F)`/`(I)`/`(H)`:**
   - **H3b.1:** profundidade de URA acima de 5 níveis ou espera acima de 20s (régua analítica comparativa dos arts. 15–16 do `Decreto nº 13.135/2026` `(I)`) ou retenção eletrônica sem transbordo humano.
   - **H3b.2:** separa estritamente o **teor literal do item 5.3.6.8 do TR `(F)`** (isenção da CAIXA por falhas nos dados remetidos pelo MTE) da **interpretação/hipótese comportamental `(I)`/`(H)`** de que essa alocação de risco estimule roteiros de repasse genérico ao MTE mesmo em casos de esfera CAIXA.
3. **Aplicação prática e limite epistêmico `(F)`/`(H)`/`(L)`:** aplica-se a árvore de decisão em 4 passos (emissão MTE → verificação cartão/conta/CPF → checagem de ordem posterior via `Portal de Demandas — SIRCA` → aferição de `H3b.1`/`H3b.2`) em diários anonimizados de campo sob protocolo ético/LGPD e triangulação presencial em `SINE`/`SRTb`, permanecendo como **`(L)` (`L8`)** os campos internos de tabulação do CRM e as séries agregadas oficiais enquanto não acessados.

---

## 4. Fail Points Secundários Ancorados nas Respectivas Etapas

| Fail Point | Etapa Ancorada | Camada / Linha Principal | Descrição e Mecanismo de Fricção | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **`FP-1`** | Etapa 1 (`Ligar e solicitar habilitação no 0800`) | Frontstage / Linha de Interação | Limitação horária de `Atendentes humanos da CAIXA (0800 726 0207)` (`seg–sex 8h–21h`, `sáb 10h–16h`, sem cobertura aos domingos), abaixo do padrão diário de 12h (8h–20h, inclusive domingos) tomado como referência comparativa no art. 14 do `Decreto nº 13.135/2026` (completude das páginas pendente em `L5`). | **(F)** trechos lidos; **(I)** referência comparativa; **(L)** completude (`L5`) |
| **`FP-6`** | Etapa 1 (`Ligar e solicitar habilitação no 0800`) | Backstage / Linha de Visibilidade | Dualidade `Empregador Web × eSocial` e assincronia entre bases (`H2`): divergências entre sistemas geram bloqueios na origem (objeto de determinação de integração em 180 dias relatada sobre o `Acórdão TCU nº 1621/2026`, com inteiro teor e data de notificação pendentes em `L7`), somadas à assincronia entre `Dataprev`, `Receita Federal do Brasil (RFB)`/`CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e ordens via `Portal de Demandas — SIRCA` (SLA de 30 dias úteis). | **(F)** SIRCA/RFB; **(I)**/`(L)` TCU (`L7`); **(H)** latência `H2` |
| **`FP-2`** | Etapa 2 (`Consultar situação e parcelas na URA`) | Frontstage ↔ Backstage / Linha de Visibilidade | Filas, espera e ausência de métricas públicas de `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)`: relatos de usuários e manifestação de `MPF` indicam dificuldade de contato e filas; ausência de indicadores públicos (TMA, espera em 20s conforme referência comparativa do art. 15 do `Decreto nº 13.135/2026`, FCR, abandono e recontato) impede aferição objetiva. | **(I)** ocorrência/referência; **(L)** métricas oficiais (`L8`) |
| **`FP-3`** | Etapa 2 (`Consultar situação e parcelas na URA`) | Frontstage ↔ Backstage / Linha de Visibilidade | Profundidade de `URA 0800 726 0207 (Caixa Cidadão)`, retenção e roteiros de repasse (`H3b.1` e `H3b.2`): concentração de serviços sem fluxograma público sustenta `H3b.1` (>5 níveis — referência do art. 16 do `Decreto nº 13.135/2026` — ou retenção sem transbordo) e `H3b.2`, distinguindo o **teor literal do item 5.3.6.8 `(F)`** da **hipótese comportamental `(I)`/`(H)`**. | **(F)** teor literal 5.3.6.8; **(I)**/`(H)` sub-hipóteses; **(L)** árvore/CRM/`FP128`/`FP051` (`L8`) |
| **`FP-4`** | Etapa 3 (`Enfrentar fricção no saque ou meio de pagamento`) | Frontstage / Linha de Interação | Transbordo presencial forçado em `CAIXA Tem` e falhas de UI em `CTPS Digital / Gov.br`: impedimentos de acesso/validação em `CAIXA Tem` exigem ida obrigatória a `Agências CAIXA` com documento e celular **(F)**; guias indicam falhas de exibição de botão de requerimento/recurso em `CTPS Digital / Gov.br` que forçam migração de canal **(I)**. | **(F)** regra `CAIXA Tem`; **(I)** falha UI `CTPS Digital / Gov.br` |
| **`FP-7`** | Etapa 4 (`Lidar com bloqueio ou devolução de parcela`) | Frontstage ↔ Backstage / Linha de Visibilidade | Ausência de alçada resolutiva na ponta e de base única de conhecimento: `URA 0800 726 0207 (Caixa Cidadão)` e `Atendentes humanos da CAIXA (0800 726 0207)` não decidem mérito em `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` **(F)**; nota de `TCU` sobre o `Acórdão nº 1621/2026` indica dificuldade em `Central 158`, `SINE` e `SRTb` por falta de base única de conhecimento **(I)**; opacidade sobre normativos internos (`FP128`/`FP051`) **(L)**. | **(F)** cisão de alçada; **(I)** nota TCU; **(L)** base interna (`L8`) |
| **`FP-8`** | Etapa 5 (`Escalonar reclamação ou buscar tutela externa`) | Backstage ↔ Processos de Suporte / Linha de Interação Interna | Ausência de registro interoperável de encaminhamentos e incerteza sobre o `IMR`: exceções formais tramitam em `Portal de Demandas — SIRCA` **(F)**, mas inexiste evidência de protocolo compartilhado nos encaminhamentos de `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` para `Central 158`, `SINE`, `SRTb`, `Receita Federal do Brasil (RFB)` e `Empregador / RH` **(L)** nem confirmação de que o `IMR (Anexo V)` cubra o atendimento telefônico (`L2` **(L)**). | **(F)** SIRCA/IMR; **(L)** interoperabilidade e Anexo V (`L2`) |

---

## 5. Mapeamento Explícito dos 3 Ciclos de Pingue-Pongue e Linhas Divisórias Atravessadas

| Ciclo de Pingue-Pongue | Etapas Afetadas | Atores / Canais Envolvidos | Linhas Divisórias de Shostack Atravessadas e Mecanismo | Grau Epistêmico |
| --- | --- | --- | --- | --- |
| **Ciclo 1 — `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` ↔ `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`** | Etapas 1, 4 e 5 | `Trabalhador formal dispensado`, `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)`, `Agências CAIXA`, `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE`, `SRTb`, `CAIXA (Operação de Pagamentos / Central 0800 / CRM)`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` | **1. Linha de Interação:** deslocamento e recontato repetido de `Trabalhador formal dispensado` entre canais visíveis.<br>**2. Linha de Visibilidade:** falta de integração operacional e ausência de protocolo interoperável no Backstage entre `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`. | **(F)** cisão de alçada e canais; **(I)** pingue-pongue; **(L)** ausência de protocolo interoperável |
| **Ciclo 2 — `Trabalhador formal dispensado` ↔ `Empregador / RH` ↔ `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` (`Empregador Web × eSocial`)** | Etapas 1 e 4 | `Trabalhador formal dispensado`, `Empregador / RH`, `Empregador Web`, `eSocial`, `Dataprev`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` | **1. Linha de Interação:** exigência de que `Trabalhador formal dispensado` cobre/busque retificação diretamente junto a `Empregador / RH` ou em `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`.<br>**2. Linha de Visibilidade:** assincronia e divergência entre bases de Backstage (`Empregador Web` e `eSocial`) invisíveis ao cidadão durante a ligação para `URA 0800 726 0207 (Caixa Cidadão)`. | **(F)** fluxo de retificação; **(I)**/`(L)` achado TCU (`L7`); **(H)** latência `H2` |
| **Ciclo 3 — `Trabalhador formal dispensado` ↔ `Receita Federal do Brasil (RFB)` ↔ `CTPS Digital / Gov.br` ↔ `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` / `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` (divergência de CPF/RFB)** | Etapas 4 e 5 | `Trabalhador formal dispensado`, `Receita Federal do Brasil (RFB)`, `CTPS Digital / Gov.br`, `CAIXA (Operação de Pagamentos / Central 0800 / CRM)`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev` | **1. Linha de Interação:** cidadão remetido a regularizar dados cadastrais do CPF em `Receita Federal do Brasil (RFB)` e atualizar `CTPS Digital / Gov.br` antes de novo envio.<br>**2. Linha de Visibilidade:** batimento cadastral (item 5.3.5) e devolução imediata com estorno à `Conta Suprimento` (item 5.3.5.2) ocorrem no Backstage sem clareza diagnóstica no Frontstage (`FP-5`).<br>**3. Linha de Interação Interna:** acoplamento estrutural entre validação cadastral na base de `Receita Federal do Brasil (RFB)`, regra contratual de devolução imediata em `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e reprocessamento sob regras de `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` e `Dataprev`. | **(F)** item 5.3.5 / 5.3.5.2 do TR; **(I)** pingue-pongue; **(H)** efeito no recontato |

---

## 6. Tabela Sintética de Lacunas Abertas (`L2`–`L8`)

Todas as lacunas abaixo permanecem marcadas como **`(c) pendente / em-aberto`** conforme `B_relatorio_assistente_v3.md`:

| Código | Severidade | Status | Objeto em Aberto | Impacto / Risco no Diagnóstico AS-IS |
| --- | --- | --- | --- | --- |
| **`L2`** | Alta | `(c) pendente / em-aberto` | Páginas 19–25 e **Anexo V (IMR)** do `Contrato MTE–CAIXA nº 07/2026`. | Impede confirmar se o IMR cobre métricas de `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` (até a pág. 18 não há menção **(F)**, mas o restante do documento permanece **(L)**), afetando `FP-8` e a Camada 5 nas Etapas 1 e 2. |
| **`L3`** | Alta | `(c) pendente / em-aberto` | **Anexos A1 e A3** e medições efetivas do **Anexo A2** do `Contrato MTE–Dataprev nº 20/2024`. | Mantém em aberto a arquitetura funcional detalhada e o desempenho real dos SLAs de processamento e integração (`Empregador Web × eSocial`) operados por `Dataprev`, limitando a validação da hipótese `H2` (`FP-6`). |
| **`L4`** | Média | `(c) pendente / em-aberto` | Texto consolidado vigente da **Resolução CODEFAT nº 957/2022** e normas posteriores a agosto/2026. | Risco de alteração infralegal pontual sobre prazos, habilitação ou fluxos procedimentais na Camada 5 (Etapa 1). |
| **`L5`** | Média | `(c) pendente / em-aberto` | Captura integral das páginas institucionais da CAIXA (FAQ e telefones). | A restrição horária de `Atendentes humanos da CAIXA (0800 726 0207)` (`seg–sex 8h–21h`, `sáb 10h–16h`, sem domingos) é **(F)** nos trechos lidos, mas permanecem **(L)** eventuais exceções, alterações ou serviços não capturados (`FP-1`). |
| **`L6`** | Alta | `(c) pendente / em-aberto` | **Relatório Final de Execução ao `CODEFAT`** (item 6.16.5 do TR) e contratos de suboperação (cláusula 10.5). | Impede verificar a prestação de contas operacional consolidada ao `CODEFAT` (Etapa 4) e confirmar se há `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))` operando o atendimento telefônico. |
| **`L7`** | Alta | `(c) pendente / em-aberto` | Texto integral dos **Acórdãos `TCU` nº 1621/2026-Plenário** e **nº 1114/2025-Plenário** e data de notificação oficial. | Mantém os achados sobre duplicidade `Empregador Web × eSocial`, ausência de base única de conhecimento em `Central 158`/`SINE`/`SRTb` e contagem exata do prazo de 180 dias em grau **(I)**/`(L)` (`FP-6`, `FP-7` e Etapa 5). |
| **`L8`** | Alta | `(c) pendente / em-aberto` | Fluxograma/árvore completa de `URA 0800 726 0207 (Caixa Cidadão)`, normativos internos **`FP128`/`FP051`** (ou sucedâneos), telas/tabulação do CRM e métricas oficiais agregadas de chamadas (TMA, espera, FCR, abandono, recontato). | Impede medir diretamente espera/filas (`FP-2`), comprovar profundidade da URA (`FP-3` / `H3b.1`), auditar roteiros de repasse (`H3b.2`) e tabular oficialmente a divisão `H3a vs. H3b` no `FP-5`. |

---

## 7. Tabela de Rastreabilidade — Regra de Cruzamento (`C_blueprint_asis.md` ↔ `C_grill_transcript.md`)

Esta tabela audita e certifica o cruzamento **1-para-1** entre **100% das etapas, atores, canais e sistemas** presentes em `C_blueprint_asis.md` (e em `D_diagrama_asis.md`) e o **elenco fechado confirmado na Rodada 8 de 8** de `C_grill_transcript.md`, sem rótulos de agrupamento divergentes, sem separações indevidas e sem abreviações truncadas.

### 7.1 Etapas na Ótica do Cidadão (5 Etapas — Elenco Fechado)

| # | Etapa (Nome Exato — Rodada 8 de 8) | Rodadas em `C_grill_transcript.md` |
| --- | --- | --- |
| 1 | `Ligar e solicitar habilitação no 0800` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 2 | `Consultar situação e parcelas na URA` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 3 | `Enfrentar fricção no saque ou meio de pagamento` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 4 | `Lidar com bloqueio ou devolução de parcela` | Rodadas 1, 2, 3, 4, 5, 6, 8 |
| 5 | `Escalonar reclamação ou buscar tutela externa` | Rodadas 1, 2, 3, 4, 5, 6, 8 |

### 7.2 Atores, Canais e Sistemas por Camada (Elenco Fechado — Rodada 8 de 8)

| # | Ator / Canal / Sistema (Nome Exato — Rodada 8 de 8) | Camada(s) no Blueprint (Rodada 8) | Rodadas em `C_grill_transcript.md` |
| --- | --- | --- | --- |
| 1 | `Trabalhador formal dispensado` | Camada 2 (Ator Principal) | Rodadas 1, 2, 3, 4, 7, 8 |
| 2 | `Empregador / RH` | Camada 3 (Frontstage) | Rodadas 3, 4, 7, 8 |
| 3 | `CTPS Digital / Gov.br` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 6, 7, 8 |
| 4 | `URA 0800 726 0207 (Caixa Cidadão)` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 4, 6, 7, 8 |
| 5 | `Atendentes humanos da CAIXA (0800 726 0207)` | Camada 3 (Frontstage) | Rodadas 2, 3, 4, 6, 7, 8 |
| 6 | `Plataforma Facilita` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 7, 8 |
| 7 | `Central 158` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 4, 7, 8 |
| 8 | `SINE` | Camada 3 (Frontstage) | Rodadas 2, 3, 4, 7, 8 |
| 9 | `SRTb` | Camada 3 (Frontstage) | Rodadas 2, 3, 4, 7, 8 |
| 10 | `Benefícios Sociais CAIXA` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| 11 | `CAIXA Tem` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 6, 8 |
| 12 | `WhatsApp CAIXA (0800 104 0 104)` | Camada 3 (Frontstage) | Rodadas 3, 8 |
| 13 | `Agências CAIXA` | Camada 3 (Frontstage) | Rodadas 2, 3, 6, 8 |
| 14 | `Receita Federal do Brasil (RFB)` | Camada 3 (Frontstage) e Camada 4 (Backstage) | Rodadas 3, 4, 6, 7, 8 |
| 15 | `SAC CAIXA (0800 726 0101)` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 8 |
| 16 | `Ouvidoria CAIXA (0800 725 7474)` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 8 |
| 17 | `Fala.BR` | Camada 3 (Frontstage) *(evidência/ação nas Camadas 1 e 2)* | Rodadas 2, 3, 8 |
| 18 | `Procons` | Camada 3 (Frontstage) *(referência normativa no art. 22 do Decreto nº 13.135/2026 na Camada 5)* | Rodadas 2, 3, 5, 8 |
| 19 | `Senacon` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| 20 | `ANPD` | Camada 3 (Frontstage) e Camada 5 (Processos de Suporte / Governança) | Rodadas 2, 3, 5, 8 |
| 21 | `DPU` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| 22 | `MPF` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| 23 | `Justiça Federal` | Camada 3 (Frontstage) | Rodadas 2, 3, 8 |
| 24 | `Empregador Web` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| 25 | `eSocial` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| 26 | `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| 27 | `Dataprev` | Camada 4 (Backstage) | Rodadas 4, 5, 6, 7, 8 |
| 28 | `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` | Camada 4 (Backstage) | Rodadas 4, 6, 7, 8 |
| 29 | `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))` | Camada 4 (Backstage) | Rodadas 4, 8 |
| 30 | `Polícia Federal` | Camada 4 (Backstage) | Rodadas 4, 8 |
| 31 | `Portal de Demandas — SIRCA` | Camada 4 (Backstage) | Rodadas 4, 6, 8 |
| 32 | `Secretário-Executivo do MTE` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |
| 33 | `Diretor de Logística do MTE` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |
| 34 | `Secretaria de Proteção ao Trabalhador (SPT)` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |
| 35 | `CODEFAT` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |
| 36 | `TCU` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |
| 37 | `Banco Central do Brasil (BCB)` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |
| 38 | `Senacon / SNDC` | Camada 5 (Processos de Suporte / Governança) | Rodadas 5, 8 |

### 7.3 Verificação de Conformidade Nominal (Auditoria do Elenco Fechado)
- **Totais conferidos com a Rodada 8 de 8:** 5 Etapas + 1 Ator Principal + 22 itens de Frontstage + 9 itens de Backstage + 8 itens de Processos de Suporte / Governança = **38 nomes canônicos únicos** (pois `Receita Federal do Brasil (RFB)` atua nas Camadas 3 e 4, e `ANPD` atua nas Camadas 3 e 5).
- **Exclusões mantidas fora do Blueprint (Rodadas 3, 5 e 8):** os seis canais acessórios de saque e entes sem lastro operacional confirmado listados na Rodada 8 de `C_grill_transcript.md` apresentam **0 ocorrências** neste Blueprint e em `D_diagrama_asis.md`.
- **Padronização integral aplicada:** todas as menções em matriz, diagrama Mermaid, fichas de fail points e ciclos de pingue-pongue utilizam exclusivamente os 38 nomes canônicos exatos da Rodada 8 — sem rótulos de agrupamento não confirmados, com `CTPS Digital / Gov.br` sempre unificado, `URA 0800 726 0207 (Caixa Cidadão)` e `Atendentes humanos da CAIXA (0800 726 0207)` sempre distinguidos, `Senacon` (Camada 3) e `Senacon / SNDC` (Camada 5) separados e sem siglas ou formas truncadas.
