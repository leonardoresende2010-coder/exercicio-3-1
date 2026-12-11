# Diagrama AS-IS — Service Blueprint do Atendimento ao Seguro-Desemprego em `URA 0800 726 0207 (Caixa Cidadão)`

- **Base documental:** `C_blueprint_asis.md` e `C_grill_transcript.md` (lastreados em `B_relatorio_assistente_v3.md`)
- **Ator principal:** `Trabalhador formal dispensado`
- **Escopo:** 5 etapas na ótica do cidadão, 5 camadas de Shostack, 3 linhas divisórias, **`FP-5` como Fail Point Principal** (`H3a vs. H3b` na Linha de Visibilidade), fail points secundários (`FP-1` a `FP-4` e `FP-6` a `FP-8`) e os **3 ciclos de pingue-pongue**.
- **Regra de exclusão e cruzamento:** 100% das etapas, atores, canais e sistemas deste diagrama correspondem literalmente ao elenco fechado confirmado na **Rodada 8 de 8** de `C_grill_transcript.md` e em `C_blueprint_asis.md`, mantendo fora do fluxo todos os canais e entes excluídos nas Rodadas 3, 5 e 8.

## Convenção Visual das Arestas e Blocos

| Símbolo / Cor | Significado |
| --- | --- |
| `-->` (linha contínua rotulada) | Fluxo principal da jornada, interação direta entre camadas, tramitação operacional ou sustentação contratual/normativa. |
| `-.->` (linha tracejada rotulada) | Ciclos de pingue-pongue, ancoragem de fail points, transbordos sem protocolo interoperável, lacunas `(L)` e uso comparativo `(I)` do Decreto nº 13.135/2026. |
| **Vermelho (borda espessa)** | **`FP-5` — Fail Point Principal** (opacidade da origem dupla de bloqueios e devoluções, `H3a vs. H3b`, atravessando a Linha de Visibilidade). |
| **Laranja** | Fail points secundários (`FP-1`, `FP-2`, `FP-3`, `FP-4`, `FP-6`, `FP-7`, `FP-8`). |
| **Cinza tracejado** | As 3 linhas divisórias de Shostack (`Linha de Interação`, `Linha de Visibilidade` e `Linha de Interação Interna`). |

---

## Diagrama Mermaid — Service Blueprint AS-IS Completo

```mermaid
flowchart TD
    subgraph SG_C1["Camada 1 — Evidências Físicas e Digitais"]
        E1["E1 — RSD/CD 10 dígitos (F), aviso de barreira em CTPS Digital / Gov.br (I), ligação para URA 0800 726 0207 (Caixa Cidadão) (F), encaminhamento a Plataforma Facilita, Central 158, SINE e SRTb (F)/(I)"]
        E2["E2 — Áudio em URA 0800 726 0207 (Caixa Cidadão) 24/7 (F), CPF/NIS (F), status parcela (F)/(I), árvore e protocolo ausentes (L8)"]
        E3["E3 — Cartão Social e senha (F), aviso de bloqueio em CAIXA Tem (F), celular e documento em Agências CAIXA (F), comprovante 5 anos (F)"]
        E4["E4 — Aviso genérico de bloqueio ou devolução em CTPS Digital / Gov.br (F)/(I), orientação imprecisa (F)/(H), upload em Plataforma Facilita ou doc presencial (F)"]
        E5["E5 — Protocolo em SAC CAIXA (0800 726 0101), Ouvidoria CAIXA (0800 725 7474), Central 158 ou Fala.BR (F), registro de demanda externa (F)/(I), sem protocolo interoperável (L)"]
    end

    subgraph SG_C2["Camada 2 — Ações do Cidadão — Trabalhador formal dispensado"]
        A1["Etapa 1: Ligar e solicitar habilitação no 0800"]
        A2["Etapa 2: Consultar situação e parcelas na URA"]
        A3["Etapa 3: Enfrentar fricção no saque ou meio de pagamento"]
        A4["Etapa 4: Lidar com bloqueio ou devolução de parcela"]
        A5["Etapa 5: Escalonar reclamação ou buscar tutela externa"]
    end

    LI["LINHA DE INTERAÇÃO — separa ações de Trabalhador formal dispensado do Frontstage"]

    subgraph SG_C3["Camada 3 — Frontstage — Ações Visíveis"]
        F1_ORIG["Empregador / RH entrega RSD/CD (F) e CTPS Digital / Gov.br tentativa prévia com barreira (F)/(I)"]
        F1_0800["URA 0800 726 0207 (Caixa Cidadão) e Atendentes humanos da CAIXA (0800 726 0207) — seg a sex 8h-21h, sáb 10h-16h, sem domingos (F)/(L5)"]
        F1_MTE["Plataforma Facilita, Central 158, SINE e SRTb (F)"]

        F2_URA["URA 0800 726 0207 (Caixa Cidadão) (24/7) (F) e Atendentes humanos da CAIXA (0800 726 0207) na janela horária (F)/(L5)"]
        F2_APPS["Benefícios Sociais CAIXA, CAIXA Tem e CTPS Digital / Gov.br (F)"]

        F3_REM["URA 0800 726 0207 (Caixa Cidadão), Atendentes humanos da CAIXA (0800 726 0207), WhatsApp CAIXA (0800 104 0 104) e CAIXA Tem (F)/(I)"]
        F3_AG["Agências CAIXA — transbordo presencial obrigatório com celular e documento (F)"]

        F4_CAIXA["URA 0800 726 0207 (Caixa Cidadão), Atendentes humanos da CAIXA (0800 726 0207) e Agências CAIXA comunicam bloqueio genérico sem alçada sobre mérito (F)/(H)"]
        F4_MTE["Central 158, Plataforma Facilita, CTPS Digital / Gov.br, SINE e SRTb (F)/(I)"]
        F4_EXT["Empregador / RH (retificação de vínculo) e Receita Federal do Brasil (RFB) (regularização de CPF) (F)/(I)"]

        F5_CAIXA["SAC CAIXA (0800 726 0101) e Ouvidoria CAIXA (0800 725 7474) (F)"]
        F5_PUB["Central 158 e Fala.BR (F)"]
        F5_TUT["Procons, Senacon, ANPD, DPU, MPF e Justiça Federal (F)/(I)"]

        FP1["FP-1 — Limitação horária de Atendentes humanos da CAIXA (0800 726 0207) sem domingos (F)/(I)/(L5)"]
        FP2["FP-2 — Filas, espera e ausência de métricas públicas de URA 0800 726 0207 (Caixa Cidadão) (I)/(L8)"]
        FP3["FP-3 — Profundidade de URA 0800 726 0207 (Caixa Cidadão), retenção e roteiros de repasse H3b.1 e H3b.2 (F)/(I)/(H)/(L8)"]
        FP4["FP-4 — Transbordo presencial forçado em CAIXA Tem e falhas de UI em CTPS Digital / Gov.br (F)/(I)"]
        FP7["FP-7 — Ausência de alçada resolutiva na ponta e de base única de conhecimento (F)/(I)/(L8)"]
    end

    LV["LINHA DE VISIBILIDADE — separa Frontstage visível do Backstage e sistemas internos"]

    FP5["FP-5 — FAIL POINT PRINCIPAL — Opacidade da origem dupla de bloqueios e devoluções H1 / H3a vs. H3b — atravessa Linha de Visibilidade (F)/(H)/(L8)"]

    subgraph SG_C4["Camada 4 — Backstage — Ações Invisíveis e Sistemas"]
        B1_BASE["Empregador Web e eSocial recepção de dados de dispensa (F)/(I)"]
        B1_MTE["MTE (Coordenação-Geral do Seguro-Desemprego e DTI) e Dataprev Contrato 20/2024 (F)"]
        B1_LAC["Lacunas Backstage — ausência de protocolo interoperável (L) e Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L)) (L6)"]

        B2_LOTE["Dataprev e MTE (Coordenação-Geral do Seguro-Desemprego e DTI) envio de lotes semanais (F) e CAIXA (Operação de Pagamentos / Central 0800 / CRM) Contas Suprimento SELIC 3du, 1ª terça, DSD, IVR e CRM (F)"]
        B2_LAC["Lacunas URA e CRM — árvore da URA, telas do CRM e normativos internos FP128 e FP051 (L8)"]

        B3_PAG["CAIXA (Operação de Pagamentos / Central 0800 / CRM) crédito TED/PIX ou Conta Poupança Social Digital, bloqueio preventivo 5.3.23.1, contestação de saque 5.3.14 (F)"]
        B3_PF["Polícia Federal comunicação de indícios de fraude item 5.3.23.7 (F)"]

        B4_CAIXA["Esfera CAIXA / H3b — batimento CPF em Receita Federal do Brasil (RFB) 5.3.5, CAIXA (Operação de Pagamentos / Central 0800 / CRM) devolução imediata com estorno à Conta Suprimento 5.3.5.2 e teor literal de isenção 5.3.6.8 (F)"]
        B4_MTE["Esfera MTE / H3a — Dataprev e MTE (Coordenação-Geral do Seguro-Desemprego e DTI) via Portal de Demandas — SIRCA, bloqueio/devolução 5.3.23.8 e 5.3.15.1, desbloqueio 5.3.23.3, SLA 30du 5.3.22, recurso 120d, fechamento lote 60d (F)"]

        B5_EXC["CAIXA (Operação de Pagamentos / Central 0800 / CRM) e MTE (Coordenação-Geral do Seguro-Desemprego e DTI) tratamento de exceções via Portal de Demandas — SIRCA (F) — CRM (L8) e Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L)) (L6)"]

        FP6["FP-6 — Dualidade Empregador Web vs. eSocial e assincronia entre bases H2 (F)/(I)/(L7)/(H)"]
        FP8["FP-8 — Ausência de registro interoperável de encaminhamentos e incerteza sobre o IMR (F)/(L2)"]
    end

    LII["LINHA DE INTERAÇÃO INTERNA — conecta Backstage aos Processos de Suporte e Governança"]

    subgraph SG_C5["Camada 5 — Processos de Suporte e Governança"]
        S1["Suporte Etapa 1 — Contrato MTE-Dataprev 20/2024 Anexo A2 e L3, Contrato MTE-CAIXA 07/2026 Secretário-Executivo do MTE e Diretor de Logística do MTE e L2, Lei 7.998/1990 e Res. CODEFAT 957/2022 (L4)"]
        S2["Suporte Etapa 2 — Contrato MTE-CAIXA 07/2026 gestão e métricas URA (L2), Contrato MTE-Dataprev 20/2024 (L3) e Lei 14.129/2021 (I)"]
        S3["Suporte Etapa 3 — Lei 14.075/2020, Banco Central do Brasil (BCB), LGPD Lei 13.709/2018 (5.3.24.2 e 10.3 I), ANPD e Decreto 13.135/2026 régua comparativa (I) art. 1º, II"]
        S4["Suporte Etapa 4 — Contrato MTE-CAIXA 07/2026 teor literal 5.3.6.8 e recurso contra glosas em Secretaria de Proteção ao Trabalhador (SPT) 7.39, Relatório CODEFAT 90d 6.16.5 (L6), guarda 5 anos e LGPD / ANPD"]
        S5["Suporte Etapa 5 — Lei 13.460/2017, Lei 12.527/2011 (I), Decreto 13.135/2026 régua comparativa (I) arts. 14-16, Procons art. 22 e Senacon / SNDC art. 23, TCU Acórdão 135/2024 (F) e 1114/2025 e 1621/2026 (I)/(L7)"]
    end

    %% Vínculo Evidências <-> Ações do Cidadão
    E1 -->|evidência etapa 1| A1
    E2 -->|evidência etapa 2| A2
    E3 -->|evidência etapa 3| A3
    E4 -->|evidência etapa 4| A4
    E5 -->|evidência etapa 5| A5

    %% Jornada sequencial nas 5 etapas
    A1 -->|após requerimento ou remessa| A2
    A2 -->|parcela liberada para saque| A3
    A3 -->|parcela bloqueada ou devolvida| A4
    A4 -->|sem resolução ou demora em recurso| A5

    %% Travessia da Linha de Interação
    A1 -->|liga para URA 0800 726 0207 (Caixa Cidadão) com RSD/CD após barreira| LI
    A2 -->|consulta CPF/NIS na URA e canais digitais| LI
    A3 -->|busca desbloqueio ou contestação| LI
    A4 -->|recorre diante de bloqueio ou devolução| LI
    A5 -->|registra reclamação ou demanda externa| LI

    LI -->|entrada etapa 1| F1_ORIG
    F1_ORIG -->|barreira digital induz ligação| F1_0800
    F1_0800 -->|sem alçada para habilitar, remete aos canais de habilitação| F1_MTE

    LI -->|entrada etapa 2| F2_URA
    F2_URA -->|conferência complementar de crédito| F2_APPS

    LI -->|entrada etapa 3| F3_REM
    F3_REM -->|impedimento em CAIXA Tem exige ida presencial| F3_AG

    LI -->|entrada etapa 4| F4_CAIXA
    F4_CAIXA -->|encaminha sem diagnóstico de origem| F4_MTE
    F4_CAIXA -->|remete para retificação de vínculo ou CPF| F4_EXT

    LI -->|entrada etapa 5| F5_CAIXA
    F5_CAIXA -->|escala sem solução interna| F5_PUB
    F5_PUB -->|busca tutela regulatória ou judicial| F5_TUT

    %% Travessia da Linha de Visibilidade
    F1_ORIG -->|transmissão de dados da dispensa| LV
    F1_MTE -->|protocolo de habilitação| LV
    F2_URA -->|consulta IVR e tela CRM| LV
    F3_AG -->|tratamento presencial e contestação| LV
    F5_CAIXA -->|tratamento de exceção interna| LV
    F5_PUB -->|demanda formal ao bastidor| LV

    LV -->|alimenta bases de habilitação| B1_BASE
    B1_BASE -->|integra com processamento de TI| B1_MTE
    B1_MTE -.->|expõe lacuna de encaminhamento e BPO| B1_LAC

    LV -->|consulta lotes e status de pagamento| B2_LOTE
    B2_LOTE -.->|opacidade de árvore URA, CRM e normativos| B2_LAC

    LV -->|aciona pagamento e controle antifraude| B3_PAG
    B3_PAG -->|comunica indícios de fraude 5.3.23.7| B3_PF

    %% Ancoragem central do FP-5 atravessando a Linha de Visibilidade na Etapa 4
    F4_CAIXA -.->|comunicação genérica sem diagnóstico| FP5
    LV -.->|ponto de ruptura na Linha de Visibilidade| FP5
    FP5 -.->|oculta causa H3b — esfera CAIXA e RFB| B4_CAIXA
    FP5 -.->|oculta causa H3a — esfera MTE, Dataprev e SIRCA| B4_MTE
    F4_MTE -->|protocolo de recurso 120d e desbloqueio| B4_MTE
    F4_EXT -->|regularização de CPF e dados cadastrais| B4_CAIXA
    B4_CAIXA -->|comunicação formal de exceções| B4_MTE

    LV -->|encaminha exceções de ouvidoria e controle| B5_EXC

    %% Travessia da Linha de Interação Interna
    B1_MTE -->|regido por contratos e lei do benefício| LII
    B2_LOTE -->|sujeito a níveis de serviço e IMR| LII
    B3_PAG -->|sujeito a regulação bancária e LGPD| LII
    B4_CAIXA -->|sujeito a isenção 5.3.6.8 e regra devolução| LII
    B4_MTE -->|sujeito a glosas Secretaria de Proteção ao Trabalhador (SPT) e relatório CODEFAT| LII
    B5_EXC -->|sujeito a normas de defesa e controle externo| LII

    LII -->|sustentação etapa 1| S1
    LII -->|sustentação etapa 2| S2
    LII -->|sustentação etapa 3| S3
    LII -->|sustentação etapa 4| S4
    LII -->|sustentação etapa 5| S5

    %% Ancoragem dos Fail Points secundários FP-1 a FP-4 e FP-6 a FP-8
    F1_0800 -.->|ancora FP-1 na etapa 1| FP1
    B1_BASE -.->|ancora FP-6 na etapa 1| FP6
    F2_URA -.->|ancora FP-2 na etapa 2| FP2
    F2_URA -.->|ancora FP-3 na etapa 2| FP3
    B2_LAC -.->|impede auditoria de FP-2 e FP-3| FP3
    F3_AG -.->|ancora FP-4 na etapa 3| FP4
    F4_MTE -.->|ancora FP-7 na etapa 4| FP7
    F4_CAIXA -.->|cisão de alçada alimenta FP-7| FP7
    B5_EXC -.->|ancora FP-8 na etapa 5| FP8
    S2 -.->|incerteza se IMR Anexo V cobre URA L2| FP8

    %% 3 Ciclos explícitos de Pingue-Pongue
    F1_MTE -.->|Ciclo 1 — URA 0800 726 0207 (Caixa Cidadão) e Atendentes humanos da CAIXA (0800 726 0207) vs. canais de habilitação — recontato via Linha de Interação e Visibilidade| A4
    F4_MTE -.->|Ciclo 1 — retorno sem protocolo interoperável entre CAIXA e MTE| F4_CAIXA
    B1_BASE -.->|Ciclo 2 — Empregador Web vs. eSocial exige retificação na origem via Linha de Visibilidade| F4_EXT
    F4_EXT -.->|Ciclo 2 — Trabalhador formal dispensado cobra Empregador / RH via Linha de Interação| A1
    B4_CAIXA -.->|Ciclo 3 — devolução CPF/RFB atravessa Linhas de Interação, Visibilidade e Interação Interna| F4_EXT
    F4_EXT -.->|Ciclo 3 — regularização em Receita Federal do Brasil (RFB) e CTPS Digital / Gov.br reinicia ciclo| S4

    %% Estilos visuais
    classDef evidencia fill:#f8fafc,stroke:#64748b,stroke-width:1px,color:#0f172a
    classDef etapa fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef front fill:#ecfdf5,stroke:#047857,stroke-width:1.5px,color:#064e3b
    classDef back fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px,color:#3b0764
    classDef suporte fill:#fef9c3,stroke:#a16207,stroke-width:1.5px,color:#713f12
    classDef linhaDiv fill:#e2e8f0,stroke:#334155,stroke-width:2px,stroke-dasharray: 5 5,color:#0f172a
    classDef fpPrincipal fill:#fee2e2,stroke:#b91c1c,stroke-width:4px,color:#7f1d1d
    classDef fpSecundario fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#7c2d12

    class E1,E2,E3,E4,E5 evidencia
    class A1,A2,A3,A4,A5 etapa
    class F1_ORIG,F1_0800,F1_MTE,F2_URA,F2_APPS,F3_REM,F3_AG,F4_CAIXA,F4_MTE,F4_EXT,F5_CAIXA,F5_PUB,F5_TUT front
    class B1_BASE,B1_MTE,B1_LAC,B2_LOTE,B2_LAC,B3_PAG,B3_PF,B4_CAIXA,B4_MTE,B5_EXC back
    class S1,S2,S3,S4,S5 suporte
    class LI,LV,LII linhaDiv
    class FP5 fpPrincipal
    class FP1,FP2,FP3,FP4,FP6,FP7,FP8 fpSecundario
```

---

## Síntese de Leitura do Diagrama

1. **Eixo Horizontal (5 Etapas de `Trabalhador formal dispensado`):** `A1 → A2 → A3 → A4 → A5`, cada uma ligada às suas evidências físicas/digitais (`E1` a `E5`) e às respectivas faixas de **Frontstage**, **Backstage** e **Processos de Suporte/Governança**.
2. **Fail Point Principal em Destaque (`FP-5`):** posicionado exatamente sobre a **Linha de Visibilidade** na **Etapa 4**, expondo a cisão opaca entre **`H3b`** (`CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e `Receita Federal do Brasil (RFB)` — itens 5.3.5, 5.3.5.2 e teor literal de isenção 5.3.6.8) e **`H3a`** (`MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev` e `Portal de Demandas — SIRCA` — itens 5.3.15.1, 5.3.23.8, 5.3.23.3 e SLA de 30 dias úteis no item 5.3.22).
3. **Fail Points Secundários:** `FP-1` e `FP-6` (Etapa 1), `FP-2` e `FP-3` (Etapa 2), `FP-4` (Etapa 3), `FP-7` (Etapa 4) e `FP-8` (Etapa 5), todos ancorados nos nós correspondentes com indicação das lacunas `L2`–`L8`.
4. **Os 3 Ciclos de Pingue-Pongue (arestas tracejadas `-.->`):**
   - **Ciclo 1 (`URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` ↔ `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`):** atravessa a **Linha de Interação** e a **Linha de Visibilidade** sem protocolo interoperável.
   - **Ciclo 2 (`Trabalhador formal dispensado` ↔ `Empregador / RH` ↔ `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` — `Empregador Web × eSocial`):** atravessa a **Linha de Interação** e a **Linha de Visibilidade**.
   - **Ciclo 3 (`Trabalhador formal dispensado` ↔ `Receita Federal do Brasil (RFB)` ↔ `CTPS Digital / Gov.br` ↔ `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` / `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` — divergência de CPF/RFB):** atravessa as **3 linhas divisórias** (**Linha de Interação**, **Linha de Visibilidade** e **Linha de Interação Interna**).
