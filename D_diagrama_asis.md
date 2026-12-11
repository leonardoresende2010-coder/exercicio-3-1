# Diagrama AS-IS — Service Blueprint do Atendimento ao Seguro-Desemprego (`0800 726 0207`)

- **Base documental:** `C_blueprint_asis.md` e `C_grill_transcript.md` (lastreados em `B_relatorio_assistente_v3.md`)
- **Ator principal:** `Trabalhador formal dispensado`
- **Escopo:** 5 etapas na ótica do cidadão, 5 camadas de Shostack, 3 linhas divisórias, **`FP-5` como Fail Point Principal** (`H3a vs. H3b` na Linha de Visibilidade), fail points secundários (`FP-1` a `FP-4` e `FP-6` a `FP-8`) e os **3 ciclos de pingue-pongue**.
- **Regra de exclusão e cruzamento:** todos os atores e etapas deste diagrama constam nominalmente em `C_grill_transcript.md` e `C_blueprint_asis.md`, mantendo fora do fluxo todos os canais e entes excluídos nas Rodadas 3, 5 e 8.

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
    subgraph SG_C1 [Camada 1 - Evidencias Fisicas e Digitais]
        E1[E1 - RSD/CD 10 digitos F, aviso barreira CTPS Digital e Gov.br I, chamada 0800 F, encaminhamento MTE F/I]
        E2[E2 - Audio URA 24x7 F, CPF/NIS F, status parcela F/I, arvore e protocolo ausentes L8]
        E3[E3 - Cartao Social e senha F, aviso bloqueio CAIXA Tem F, celular e documento agencia F, comprovante 5 anos F]
        E4[E4 - Aviso generico bloqueio ou devolucao F/I, orientacao imprecisa F/H, upload Facilita ou doc presencial F]
        E5[E5 - Protocolo SAC, Ouvidoria, 158 ou Fala.BR F, registro demanda externa F/I, sem protocolo interoperavel L]
    end

    subgraph SG_C2 [Camada 2 - Acoes do Cidadao - Trabalhador formal dispensado]
        A1[Etapa 1 - Ligar e solicitar habilitacao no 0800]
        A2[Etapa 2 - Consultar situacao e parcelas na URA]
        A3[Etapa 3 - Enfrentar friccao no saque ou meio de pagamento]
        A4[Etapa 4 - Lidar com bloqueio ou devolucao de parcela]
        A5[Etapa 5 - Escalonar reclamacao ou buscar tutela externa]
    end

    LI[LINHA DE INTERACAO - separa acoes do Trabalhador formal dispensado do Frontstage]

    subgraph SG_C3 [Camada 3 - Frontstage - Acoes Visiveis]
        F1_ORIG[Empregador / RH entrega RSD/CD F e CTPS Digital / Gov.br tentativa previa com barreira F/I]
        F1_0800[URA 0800 726 0207 Caixa Cidadao e Atendentes humanos da CAIXA - seg a sex 8h-21h, sab 10h-16h, sem domingos F/L5]
        F1_MTE[Canais de encaminhamento do MTE - Plataforma Facilita, Central 158, SINE e SRTb F]

        F2_URA[URA 0800 726 0207 24x7 F e Atendentes humanos da CAIXA na janela horaria F/L]
        F2_APPS[Apps de consulta - Beneficios Sociais CAIXA, CAIXA Tem e CTPS Digital F]

        F3_REM[URA e Atendentes 0800, WhatsApp CAIXA 0800 104 0 104 e CAIXA Tem F/I]
        F3_AG[Agencias CAIXA - transbordo presencial obrigatorio com celular e documento F]

        F4_CAIXA[URA e Atendentes 0800 e Agencias CAIXA comunicam bloqueio generico sem alcada sobre merito do MTE F/H]
        F4_MTE[Canais de regularizacao do MTE - Central 158, Plataforma Facilita, CTPS Digital, SINE e SRTb F/I]
        F4_EXT[Empregador / RH retificacao de vinculo e Receita Federal do Brasil RFB regularizacao de CPF F/I]

        F5_CAIXA[SAC CAIXA 0800 726 0101 e Ouvidoria CAIXA 0800 725 7474 F]
        F5_PUB[Central 158 e Fala.BR F]
        F5_TUT[Orgaos externos de defesa e tutela - Procons, Senacon, ANPD, DPU, MPF e Justica Federal F/I]

        FP1[FP-1 - Limitacao horaria do atendimento humano no 0800 sem domingos F/I/L5]
        FP2[FP-2 - Filas, espera e ausencia de metricas publicas do 0800 I/L8]
        FP3[FP-3 - Profundidade de URA, retencao e roteiros de repasse H3b.1 e H3b.2 H/L8]
        FP4[FP-4 - Transbordo presencial forcado no CAIXA Tem e falhas de UI na CTPS Digital F/I]
        FP7[FP-7 - Ausencia de alcada resolutiva na ponta e de base unica de conhecimento F/I/L8]
    end

    LV[LINHA DE VISIBILIDADE - separa Frontstage visivel do Backstage e sistemas internos]

    FP5[FP-5 - FAIL POINT PRINCIPAL - Opacidade da origem dupla de bloqueios e devolucoes H1 / H3a vs H3b - atravessa Linha de Visibilidade F/H]

    subgraph SG_C4 [Camada 4 - Backstage - Acoes Invisiveis e Sistemas]
        B1_BASE[Empregador Web e eSocial recepcao de dados de dispensa F/I]
        B1_MTE[MTE Coordenacao-Geral do Seguro-Desemprego e DTI e Dataprev Contrato 20/2024 F]
        B1_LAC[Lacunas Backstage - ausencia de protocolo interoperavel L e eventual subcontratada/BPO clausula 10.5 I/L6]

        B2_LOTE[Dataprev e MTE envio de lotes semanais F e CAIXA Operacao de Pagamentos, Contas Suprimento SELIC 3du, 1a terca, DSD, IVR e CRM F]
        B2_LAC[Lacunas URA e CRM - arvore da URA, telas do CRM e normativos internos FP128 e FP051 L8]

        B3_PAG[CAIXA credito TED/PIX ou Conta Poupanca Social Digital, bloqueio preventivo 5.3.23.1, contestacao de saque 5.3.14 F]
        B3_PF[Policia Federal comunicacao de indicios de fraude item 5.3.23.7 F]

        B4_CAIXA[Esfera CAIXA / H3b - batimento CPF na Receita Federal do Brasil RFB 5.3.5, devolucao imediata com estorno a Conta Suprimento 5.3.5.2 e isencao por dados MTE 5.3.6.8 F]
        B4_MTE[Esfera MTE / H3a - Dataprev e MTE via Portal de Demandas SIRCA, bloqueio/devolucao 5.3.23.8 e 5.3.15.1, desbloqueio 5.3.23.3, SLA 30du 5.3.22, recurso 120d, fechamento lote 60d F]

        B5_EXC[CAIXA e MTE tratamento de excecoes de bastidor via Portal de Demandas SIRCA F - CRM L8 e BPO clausula 10.5 I/L6]

        FP6[FP-6 - Dualidade Empregador Web vs eSocial e assincronia entre bases H2 F/I/L7/H]
        FP8[FP-8 - Ausencia de registro interoperavel de encaminhamentos e incerteza sobre o IMR F/L2]
    end

    LII[LINHA DE INTERACAO INTERNA - conecta Backstage aos Processos de Suporte e Governanca]

    subgraph SG_C5 [Camada 5 - Processos de Suporte e Governanca]
        S1[Suporte Etapa 1 - Contrato MTE-Dataprev 20/2024 Anexo A2 e L3, Contrato MTE-CAIXA 07/2026 Secretario-Executivo e Diretor de Logistica do MTE e L2, Lei 7.998/1990 e Res. CODEFAT 957/2022 L4]
        S2[Suporte Etapa 2 - Contrato MTE-CAIXA 07/2026 gestao e metricas URA L2, Contrato MTE-Dataprev 20/2024 L3 e Lei 14.129/2021 I]
        S3[Suporte Etapa 3 - Lei 14.075/2020, Banco Central do Brasil BCB, LGPD Lei 13.709/2018 com MTE controlador, CAIXA operadora 5.3.24.2 e autonoma 10.3 I, ANPD e Decreto 13.135/2026 regua comparativa I]
        S4[Suporte Etapa 4 - Contrato MTE-CAIXA 07/2026 isencao 5.3.6.8 e recurso contra glosas na Secretaria de Protecao ao Trabalhador SPT 7.39, Relatorio CODEFAT 90d 6.16.5 L6, guarda 5 anos e LGPD ANPD]
        S5[Suporte Etapa 5 - Lei 13.460/2017, Lei 12.527/2011 I, Decreto 13.135/2026 regua comparativa I arts. 14-16, Procons art. 22 e Senacon / SNDC art. 23, TCU Acordao 135/2024 F e 1114/2025 e 1621/2026 I/L7]
    end

    %% Vinculo Evidencias <-> Acoes do Cidadao
    E1 -->|evidencia etapa 1| A1
    E2 -->|evidencia etapa 2| A2
    E3 -->|evidencia etapa 3| A3
    E4 -->|evidencia etapa 4| A4
    E5 -->|evidencia etapa 5| A5

    %% Jornada sequencial nas 5 etapas
    A1 -->|apos requerimento ou remessa| A2
    A2 -->|parcela liberada para saque| A3
    A3 -->|parcela bloqueada ou devolvida| A4
    A4 -->|sem resolucao ou demora em recurso| A5

    %% Travessia da Linha de Interacao
    A1 -->|liga 0800 com RSD/CD apos barreira digital| LI
    A2 -->|consulta CPF/NIS na URA e apps| LI
    A3 -->|busca desbloqueio ou contestacao| LI
    A4 -->|recorre diante de bloqueio ou devolucao| LI
    A5 -->|registra reclamacao ou demanda externa| LI

    LI -->|entrada etapa 1| F1_ORIG
    F1_ORIG -->|barreira digital induz ligacao| F1_0800
    F1_0800 -->|sem alcada para habilitar, remete ao MTE| F1_MTE

    LI -->|entrada etapa 2| F2_URA
    F2_URA -->|conferencia complementar de credito| F2_APPS

    LI -->|entrada etapa 3| F3_REM
    F3_REM -->|impedimento no CAIXA Tem exige ida presencial| F3_AG

    LI -->|entrada etapa 4| F4_CAIXA
    F4_CAIXA -->|encaminha sem diagnostico de origem| F4_MTE
    F4_CAIXA -->|remete para retificacao de vinculo ou CPF| F4_EXT

    LI -->|entrada etapa 5| F5_CAIXA
    F5_CAIXA -->|escala sem solucao interna| F5_PUB
    F5_PUB -->|busca tutela regulatoria ou judicial| F5_TUT

    %% Travessia da Linha de Visibilidade
    F1_ORIG -->|transmissao de dados da dispensa| LV
    F1_MTE -->|protocolo de habilitacao MTE| LV
    F2_URA -->|consulta IVR e tela CRM| LV
    F3_AG -->|tratamento presencial e contestacao| LV
    F5_CAIXA -->|tratamento de excecao interna| LV
    F5_PUB -->|demanda formal ao MTE| LV

    LV -->|alimenta bases de habilitacao| B1_BASE
    B1_BASE -->|integra com processamento de TI| B1_MTE
    B1_MTE -.->|expoe lacuna de encaminhamento e BPO| B1_LAC

    LV -->|consulta lotes e status de pagamento| B2_LOTE
    B2_LOTE -.->|opacidade de arvore URA, CRM e normativos| B2_LAC

    LV -->|aciona pagamento e controle antifraude| B3_PAG
    B3_PAG -->|comunica indicios de fraude 5.3.23.7| B3_PF

    %% Ancoragem central do FP-5 atravessando a Linha de Visibilidade na Etapa 4
    F4_CAIXA -.->|comunicacao generica sem diagnostico| FP5
    LV -.->|ponto de ruptura na Linha de Visibilidade| FP5
    FP5 -.->|oculta causa H3b - esfera CAIXA e RFB| B4_CAIXA
    FP5 -.->|oculta causa H3a - esfera MTE, Dataprev e SIRCA| B4_MTE
    F4_MTE -->|protocolo de recurso 120d e desbloqueio| B4_MTE
    F4_EXT -->|regularizacao de CPF e dados cadastrais| B4_CAIXA
    B4_CAIXA -->|comunicacao formal de excecoes| B4_MTE

    LV -->|encaminha excecoes de ouvidoria e controle| B5_EXC

    %% Travessia da Linha de Interacao Interna
    B1_MTE -->|regido por contratos e lei do beneficio| LII
    B2_LOTE -->|sujeito a niveis de servico e IMR| LII
    B3_PAG -->|sujeito a regulacao bancaria e LGPD| LII
    B4_CAIXA -->|sujeito a isencao 5.3.6.8 e regra devolucao| LII
    B4_MTE -->|sujeito a glosas SPT e relatorio CODEFAT| LII
    B5_EXC -->|sujeito a normas de defesa e controle externo| LII

    LII -->|sustentacao etapa 1| S1
    LII -->|sustentacao etapa 2| S2
    LII -->|sustentacao etapa 3| S3
    LII -->|sustentacao etapa 4| S4
    LII -->|sustentacao etapa 5| S5

    %% Ancoragem dos Fail Points secundarios FP-1 a FP-4 e FP-6 a FP-8
    F1_0800 -.->|ancora FP-1 na etapa 1| FP1
    B1_BASE -.->|ancora FP-6 na etapa 1| FP6
    F2_URA -.->|ancora FP-2 na etapa 2| FP2
    F2_URA -.->|ancora FP-3 na etapa 2| FP3
    B2_LAC -.->|impede auditoria de FP-2 e FP-3| FP3
    F3_AG -.->|ancora FP-4 na etapa 3| FP4
    F4_MTE -.->|ancora FP-7 na etapa 4| FP7
    F4_CAIXA -.->|cisao de alcada alimenta FP-7| FP7
    B5_EXC -.->|ancora FP-8 na etapa 5| FP8
    S2 -.->|incerteza se IMR Anexo V cobre 0800 L2| FP8

    %% 3 Ciclos explicitos de Pingue-Pongue
    F1_MTE -.->|Ciclo 1 - 0800 CAIXA vs Canais MTE - recontato via Linha de Interacao e Visibilidade| A4
    F4_MTE -.->|Ciclo 1 - retorno sem protocolo interoperavel entre CAIXA e MTE| F4_CAIXA
    B1_BASE -.->|Ciclo 2 - Empregador Web vs eSocial exige retificacao na origem via Linha de Visibilidade| F4_EXT
    F4_EXT -.->|Ciclo 2 - Trabalhador formal dispensado cobra Empregador / RH e retorna ao MTE via Linha de Interacao| A1
    B4_CAIXA -.->|Ciclo 3 - devolucao CPF/RFB atravessa Linhas de Interacao, Visibilidade e Interacao Interna| F4_EXT
    F4_EXT -.->|Ciclo 3 - regularizacao RFB e Gov.br reinicia ciclo CAIXA e MTE| S4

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

1. **Eixo Horizontal (5 Etapas do `Trabalhador formal dispensado`):** `A1 → A2 → A3 → A4 → A5`, cada uma ligada às suas evidências físicas/digitais (`E1` a `E5`) e às respectivas faixas de **Frontstage**, **Backstage** e **Processos de Suporte/Governança**.
2. **Fail Point Principal em Destaque (`FP-5`):** posicionado exatamente sobre a **Linha de Visibilidade** na **Etapa 4**, expondo a cisão opaca entre **`H3b` (Esfera CAIXA / RFB — itens 5.3.5, 5.3.5.2 e 5.3.6.8)** e **`H3a` (Esfera MTE / Dataprev / SIRCA — itens 5.3.15.1, 5.3.23.8, 5.3.23.3 e SLA de 30 dias úteis no item 5.3.22)**.
3. **Fail Points Secundários:** `FP-1` e `FP-6` (Etapa 1), `FP-2` e `FP-3` (Etapa 2), `FP-4` (Etapa 3), `FP-7` (Etapa 4) e `FP-8` (Etapa 5), todos ancorados nos nós correspondentes com indicação das lacunas `L2`–`L8`.
4. **Os 3 Ciclos de Pingue-Pongue (arestas tracejadas `-.->`):**
   - **Ciclo 1 (`0800 / CAIXA ↔ Canais do MTE`):** atravessa a **Linha de Interação** e a **Linha de Visibilidade** sem protocolo interoperável.
   - **Ciclo 2 (`Trabalhador formal dispensado ↔ Empregador / RH ↔ MTE` — `Empregador Web × eSocial`):** atravessa a **Linha de Interação** e a **Linha de Visibilidade**.
   - **Ciclo 3 (`Trabalhador formal dispensado ↔ RFB ↔ Gov.br ↔ CAIXA / MTE` — divergência de CPF/RFB):** atravessa as **3 linhas divisórias** (**Linha de Interação**, **Linha de Visibilidade** e **Linha de Interação Interna**).
