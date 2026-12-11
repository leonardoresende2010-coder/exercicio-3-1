# Transcrição da Entrevista de Modelagem (Grill Transcript) — Service Blueprint AS-IS

- **Objeto:** Operação AS-IS do atendimento ao Seguro-Desemprego do trabalhador formal pelo canal `0800 726 0207` (Atendimento CAIXA Cidadão)
- **Documento-base:** `B_relatorio_assistente_v3.md`
- **Metodologia:** Service Blueprint de Lynn Shostack (5 camadas, 3 linhas divisórias e fail points)
- **Formato:** Entrevista estruturada em 8 rodadas, uma pergunta por vez, com todas as decisões tomadas pelo pesquisador/usuário
- **Regra de cruzamento:** Toda etapa e ator presente em `C_blueprint_asis.md` consta nominalmente nesta transcrição
- **Data:** 11/12/2026

---

## Rodada 1 de 8 — Recorte do Serviço e as 5 Etapas na Ótica do Cidadão

### Pergunta 1 (Entrevistador)
No Eixo 1 de `B_relatorio_assistente_v3.md`, o objeto é o atendimento ao **Seguro-Desemprego do trabalhador formal** com foco no canal **`0800 726 0207` (Atendimento CAIXA Cidadão)**, estruturado nestas 5 etapas:
1. **Solicitação Inicial**
2. **Consulta Financeira**
3. **Fricção no Meio de Pagamento**
4. **Bloqueio ou Devolução**
5. **Escalonamento e Tutela**

Você quer adotar exatamente essas **5 etapas** (com esses nomes) como eixo horizontal do Service Blueprint AS-IS, ou prefere alterar o recorte/nomenclatura de alguma delas — por exemplo, focando apenas no ciclo a partir da ligação ao `0800 726 0207` ou reformulando os nomes para refletir verbos de ação do cidadão? Informe os **5 nomes exatos** que você decide usar (e se o ator principal será denominado "Trabalhador formal dispensado", "Cidadão" ou outro termo específico).

### Resposta e Decisão 1 (Pesquisador / Usuário)
O ator principal será denominado **Trabalhador formal dispensado**. Vou manter o recorte focado no ciclo da jornada junto ao `0800 726 0207` (Atendimento CAIXA Cidadão), mas reformulando as 5 etapas exatas como eixo horizontal do Service Blueprint AS-IS para expressar a ação/experiência na ótica do cidadão (sem perder a correspondência com o Eixo 1 do `B_relatorio_assistente_v3.md`):
1. **Ligar e solicitar habilitação no 0800**
2. **Consultar situação e parcelas na URA**
3. **Enfrentar fricção no saque ou meio de pagamento**
4. **Lidar com bloqueio ou devolução de parcela**
5. **Escalonar reclamação ou buscar tutela externa**

---

## Rodada 2 de 8 — Camadas 1 e 2: Evidências Físicas/Digitais e Ações do Cidadão

### Pergunta 2 (Entrevistador)
No `B_relatorio_assistente_v3.md` (Eixos 1 e 3), aparecem evidências e ações que envolvem tanto o telefone (`0800 726 0207`) quanto artefatos periféricos — com algumas tensões importantes:
- Na **Etapa 1** (*Ligar e solicitar habilitação no 0800*), o relatório registra `RSD/CD` (com identificador de 10 dígitos), documento oficial/CPF e menção a requerimento/informação no `0800 726 0207`, mas documenta como `(F)` que a solicitação formal ocorre nos canais do MTE (`CTPS Digital`, `Gov.br / Emprega Brasil`, `Facilita`, `Central 158`, `SINE`, `SRTb`), com barreira digital/falha de login induzindo o contato telefônico ou presencial.
- Na **Etapa 2** (*Consultar situação e parcelas na URA*), constam os menus/áudios da URA 24/7 e telas de conferência (`Benefícios Sociais CAIXA`, `CAIXA Tem`, `CTPS Digital`), mas a árvore completa da URA e a geração/formato de protocolo são lacunas `(L)`.
- Nas **Etapas 3, 4 e 5**, constam Cartão Social, biometria, comprovante autenticado (agência/terminal/lotérica/*Caixa Aqui*), aparelho celular + documento (para desbloqueio presencial do `CAIXA Tem`), notificações de pendência/indeferimento/bloqueio, upload no `Facilita` e registros em `SAC`, `Ouvidoria`, `Fala.BR`, `Procons/Senacon`, `ANPD` ou via judicial.

Para as camadas **Evidências Físicas (e Digitais)** e **Ações do Cidadão** nas suas 5 etapas:
1. Na **Etapa 1**, você quer retratar o `Trabalhador formal dispensado` ligando ao `0800 726 0207` com o `RSD/CD` (10 dígitos) em mãos para tentar habilitar/obter orientação após barreira na `CTPS Digital`/`Gov.br` (e sendo remetido aos canais do MTE), ou prefere retratar a solicitação inicial direta via `0800`/canais MTE em paralelo?
2. Quais evidências físicas/digitais são **indispensáveis** em cada uma das 5 etapas — e você decide manter as tags epistêmicas `(F)`, `(I)`, `(H)`, `(L)` visíveis dentro das células do Blueprint AS-IS?

### Resposta e Decisão 2 (Pesquisador / Usuário)
**Etapa 1 — Recorte de ação do trabalhador:** vou retratar o `Trabalhador formal dispensado` ligando para `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` com o `RSD/CD` (10 dígitos) em mãos para tentar habilitar/obter orientação após barreira em `CTPS Digital / Gov.br`, sendo remetido a `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb` quando o atendimento telefônico não habilita ou não resolve diretamente.

**Evidências físicas/digitais indispensáveis por etapa e tags epistêmicas:** sim, vou manter as tags epistêmicas `(F)`, `(I)`, `(H)` e `(L)` visíveis dentro das células do Blueprint AS-IS para não diluir o lastro documental do `B_relatorio_assistente_v3.md`. As evidências indispensáveis em cada etapa serão:
- **Etapa 1 (Ligar e solicitar habilitação no 0800):** documento/comprovante com o número `RSD/CD` (10 dígitos), registro/aviso de barreira em `CTPS Digital / Gov.br`, chamada telefônica para `URA 0800 726 0207 (Caixa Cidadão)` e orientação/encaminhamento a `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`.
- **Etapa 2 (Consultar situação e parcelas na URA):** áudio/interação em `URA 0800 726 0207 (Caixa Cidadão)` (24x7), informação de CPF/NIS e retorno verbal/eletrônico sobre habilitação, liberação ou pendência de parcelas.
- **Etapa 3 (Enfrentar fricção no saque ou meio de pagamento):** cartão/senha do benefício, telas/avisos em `CAIXA Tem` ou `Agências CAIXA` e mensagens/ocorrências de bloqueio preventivo ou falha no meio de pagamento.
- **Etapa 4 (Lidar com bloqueio ou devolução de parcela):** aviso/comunicado de bloqueio, suspensão ou devolução de parcela em `CTPS Digital / Gov.br` ou no atendimento, e registro/orientação sobre inconsistência cadastral ou decisão operacional.
- **Etapa 5 (Escalonar reclamação ou buscar tutela externa):** número de protocolo/manifestação em `SAC CAIXA (0800 726 0101)`, `Ouvidoria CAIXA (0800 725 7474)`, `Central 158` ou `Fala.BR`, ou documentação/registro de demanda externa junto a `Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` ou `Justiça Federal`.

---

## Rodada 3 de 8 — Linha de Interação e Camada 3: Frontstage (Atores e Canais Visíveis)

### Pergunta 3 (Entrevistador)
Atravessando a **Linha de Interação** (onde o `Trabalhador formal dispensado` interage diretamente com pessoas ou interfaces visíveis), o `B_relatorio_assistente_v3.md` cita os seguintes atores/pontos de contato de **Frontstage**:
- **Etapa 1:** `Empregador / RH` (origem do RSD/CD), `CTPS Digital` / `Gov.br`, `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)` (seg–sex 8h–21h, sáb 10h–16h, sem domingos `(F)/(L)`), e canais de encaminhamento do MTE (`Plataforma Facilita`, `Central 158`, `SINE`, `SRTb`).
- **Etapa 2:** `URA 0800 726 0207` (24/7), `Atendentes humanos da CAIXA (0800 726 0207)`, além de conferência nos apps (`Benefícios Sociais CAIXA`, `CAIXA Tem`, `CTPS Digital`).
- **Etapa 3:** `URA / Atendentes humanos da CAIXA (0800 726 0207)`, `WhatsApp CAIXA (0800 104 0 104)`, `CAIXA Tem`, `Agências CAIXA` (transbordo presencial obrigatório com celular e documento), `Rede Lotérica`, `Correspondentes Caixa Aqui` e `Terminais de Autoatendimento (ATM)`.
- **Etapa 4:** `URA / Atendentes humanos da CAIXA (0800 726 0207)`, `Agências CAIXA`, `Central 158`, `Plataforma Facilita / CTPS Digital`, `SINE`, `SRTb`, `Empregador / RH` e `Receita Federal do Brasil (RFB)`.
- **Etapa 5:** `SAC CAIXA (0800 726 0101)`, `Ouvidoria CAIXA (0800 725 7474)`, `Central 158`, `Fala.BR`, `Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` e `Justiça Federal`.

Para cumprir a regra de cruzamento sem poluir o diagrama, **quais desses atores/canais de Frontstage você decide incluir nominalmente em cada uma das 5 etapas** (e quais prefere excluir ou agrupar)? Além disso, você quer explicitar já no Frontstage a restrição horária do atendimento humano do 0800 (`seg–sex 8h–21h`, `sáb 10h–16h`, sem domingos) e o transbordo presencial obrigatório às `Agências CAIXA`?

### Resposta e Decisão 3 (Pesquisador / Usuário)
Sim, vou explicitar já no Frontstage tanto a restrição horária do atendimento humano de `Atendentes humanos da CAIXA (0800 726 0207)` (`seg–sex 8h–21h`, `sáb 10h–16h`, sem domingos `(F)/(L)`) quanto o transbordo presencial obrigatório às `Agências CAIXA` (com celular e documento), porque ambos são pontos de ruptura visíveis ao cidadão.

Para manter o blueprint e o diagrama enxutos sem perder a regra de cruzamento nominal, incluo no Frontstage exatamente estes atores e canais nominais por etapa (sem criar rótulos artificiais de agrupamento):
- **Etapa 1 (Ligar e solicitar habilitação no 0800):** `Empregador / RH` (entrega do RSD/CD na origem), `CTPS Digital / Gov.br` (tentativa prévia digital), `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)` (com a restrição horária `seg–sex 8h–21h`, `sáb 10h–16h`, sem domingos), `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb` (como destino de remessa).
- **Etapa 2 (Consultar situação e parcelas na URA):** `URA 0800 726 0207 (Caixa Cidadão)` (24/7), `Atendentes humanos da CAIXA (0800 726 0207)` (dentro da janela horária), `Benefícios Sociais CAIXA`, `CAIXA Tem` e `CTPS Digital / Gov.br` (para conferência complementar).
- **Etapa 3 (Enfrentar fricção no saque ou meio de pagamento):** `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)`, `WhatsApp CAIXA (0800 104 0 104)`, `CAIXA Tem` e `Agências CAIXA` (explicitando o transbordo presencial obrigatório com celular e documento); excluo do diagrama principal `Rede Lotérica`, `Correspondentes Caixa Aqui` e `Terminais de Autoatendimento (ATM)` para não poluir o fluxo, mantendo apenas o ponto de ruptura do desbloqueio presencial nas `Agências CAIXA`.
- **Etapa 4 (Lidar com bloqueio ou devolução de parcela):** `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)`, `Agências CAIXA`, `Central 158`, `Plataforma Facilita`, `CTPS Digital / Gov.br`, `SINE`, `SRTb`, `Empregador / RH` e `Receita Federal do Brasil (RFB)` (nos casos em que o cidadão é remetido a regularizar vínculo ou CPF na ponta).
- **Etapa 5 (Escalonar reclamação ou buscar tutela externa):** `SAC CAIXA (0800 726 0101)`, `Ouvidoria CAIXA (0800 725 7474)`, `Central 158`, `Fala.BR`, `Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` e `Justiça Federal`.

---

## Rodada 4 de 8 — Linha de Visibilidade e Camada 4: Backstage (Bastidores e Sistemas)

### Pergunta 4 (Entrevistador)
Abaixo da **Linha de Visibilidade** (operações e sistemas invisíveis ao `Trabalhador formal dispensado`), o `B_relatorio_assistente_v3.md` (Eixo 2) detalha o **Backstage** distribuído entre:
- **Habilitação e processamento (Etapas 1–2):** `Empregador Web` e `eSocial`; `Dataprev` (processamento de TI sob Contrato nº 20/2024); `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`; e, na `CAIXA`, recebimento de lotes semanais com aporte prévio de 3 dias úteis em `Contas Suprimento` (SELIC), liberação a partir da 1ª terça-feira, retornos `DSD` e roteamento IVR/consulta no CRM do `0800 726 0207`.
- **Meio de pagamento e antifraude (Etapa 3):** `CAIXA` (crédito via TED/PIX ou abertura automática de `Conta Poupança Social Digital`, bloqueio preventivo de cartão/senha — item 5.3.23.1, atendimento a bloqueados — item 5.3.23.5, contestação de saque — item 5.3.14) e comunicação de indícios de fraude à `Polícia Federal` (item 5.3.23.7).
- **Origem dupla de bloqueios/devoluções e exceções (Etapas 4–5):**
  - *Esfera CAIXA / RFB:* batimento cadastral com a base do CPF da `Receita Federal do Brasil (RFB)` (item 5.3.5), devolução imediata com estorno à Conta Suprimento (item 5.3.5.2) e isenção contratual por dados do MTE (item 5.3.6.8).
  - *Esfera MTE / Dataprev / SIRCA:* bloqueio/devolução a pedido do MTE (itens 5.3.23.8 e 5.3.15.1), pedido de desbloqueio (item 5.3.23.3), tramitação formal via `Portal de Demandas — SIRCA` (SLA de 30 dias úteis — item 5.3.22), julgamento de recursos (120 dias) e fechamento de lote em 60 dias.
- **Lacunas operacionais `(L)`:** árvore da URA, telas do CRM, normativos internos `FP128`/`FP051` (`L8`), ausência de protocolo interoperável nos encaminhamentos do 0800 ao MTE/SINE/RFB/RH e **eventual subcontratada/BPO** (item 4.6.1.1 / cláusula 10.5 — classificada no relatório como indício de baixo peso probatório `(I)/(L)`).

Quais **atores e sistemas nominais de Backstage** você decide incluir em cada uma das 5 etapas (incluindo se mantém ou não a `Polícia Federal` na Etapa 3)? E como quer tratar as lacunas `(L)` do Backstage — especificamente: **mantém** a menção a `árvore da URA / CRM / FP128-FP051 (L)` e **omite ou mantém** `eventual subcontratada/BPO (cláusula 10.5)`?

### Resposta e Decisão 4 (Pesquisador / Usuário)
Vou incluir nominalmente no Backstage os seguintes atores e sistemas por etapa, mantendo as tags epistêmicas e tratando as lacunas `(L)` de forma explícita:
- **Etapa 1 (Ligar e solicitar habilitação no 0800):** `Empregador Web`, `eSocial`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` e `Dataprev` (Contrato nº 20/2024), além das lacunas `(L)` de ausência de protocolo interoperável nos encaminhamentos de `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` para `Central 158`, `SINE`, `SRTb`, `Receita Federal do Brasil (RFB)` e `Empregador / RH`, e `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))` (item 4.6.1.1 / cláusula 10.5, mantida como indício de baixo peso probatório).
- **Etapa 2 (Consultar situação e parcelas na URA):** `Dataprev`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` e `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` (recebimento de lotes semanais com aporte prévio de 3 dias úteis em `Contas Suprimento` (SELIC), liberação a partir da 1ª terça-feira, retornos `DSD` e roteamento IVR/consulta no CRM), mantendo explicitamente as lacunas `(L)` de árvore da URA, telas do CRM e normativos internos `FP128`/`FP051` (`L8`).
- **Etapa 3 (Enfrentar fricção no saque ou meio de pagamento):** `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` (crédito via TED/PIX ou abertura automática de `Conta Poupança Social Digital`, bloqueio preventivo de cartão/senha — item 5.3.23.1, contestação de saque — item 5.3.14) e `Polícia Federal` (comunicação de indícios de fraude — item 5.3.23.7), mantendo também as lacunas `(L)` de CRM e `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`.
- **Etapa 4 (Lidar com bloqueio ou devolução de parcela):** `Receita Federal do Brasil (RFB)` (batimento cadastral de CPF — item 5.3.5), `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` (devolução imediata com estorno à `Conta Suprimento` — item 5.3.5.2 e isenção contratual por dados do MTE — item 5.3.6.8), `Dataprev` e `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` via `Portal de Demandas — SIRCA` (bloqueio/devolução a pedido do MTE — itens 5.3.23.8 e 5.3.15.1, pedido de desbloqueio — item 5.3.23.3, SLA de 30 dias úteis — item 5.3.22, julgamento de recursos em 120 dias e fechamento de lote em 60 dias), mantendo a lacuna `(L)` de ausência de protocolo interoperável.
- **Etapa 5 (Escalonar reclamação ou buscar tutela externa):** `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` no tratamento de exceções/reclamações de bastidor via `Portal de Demandas — SIRCA`, mantendo as lacunas `(L)` de CRM e `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`.

---

## Rodada 5 de 8 — Linha de Interação Interna e Camada 5: Processos de Suporte e Atores de Governança

### Pergunta 5 (Entrevistador)
Atravessando a **Linha de Interação Interna** (processos de suporte, contratação, regulação e controle que sustentam o Backstage), o `B_relatorio_assistente_v3.md` (Eixos 2 e 4) traz quatro blocos principais:
1. **Legislação e Política Pública:** `CF/1988 (arts. 7º, II, e 201, III)`, `Lei nº 7.998/1990`, `Resolução CODEFAT nº 957/2022` (consolidado vigente pendente `L4 (L)`) e `Lei nº 14.075/2020` (Poupança Social Digital).
2. **Contratação, Gestão e Prestação de Contas:** `Contrato MTE–Dataprev nº 20/2024` (`Anexo A2` de SLAs; `Anexos A1/A3` pendentes `L3 (L)`), `Contrato MTE–CAIXA nº 07/2026` (`IMR/Anexo V` e págs. 19–25 pendentes `L2 (L)`), assinaturas do `Secretário-Executivo do MTE` e `Diretor de Logística do MTE`, julgamento de recursos contra glosas pela `Secretaria de Proteção ao Trabalhador (SPT)` (item 7.39), `Relatório Final de Execução ao CODEFAT` em até 90 dias (item 6.16.5, pendente `L6 (L)`), guarda documental por 5 anos e vínculo ainda pendente de `Gov.br / MGI` e `Serpro (Contrato nº 21/2025 — (L))`.
3. **Regulação do Atendimento e Dados:** `Lei nº 13.460/2017`, `Leis nº 14.129/2021` e `nº 12.527/2011 (I)`, `Decreto nº 13.135/2026` (incidência condicionada ao art. 1º, parágrafo único — `Banco Central do Brasil (BCB)`, `Procons` art. 22, `Senacon/SNDC` art. 23; arts. 14–16 como **régua analítica comparativa `(I)`**) e `LGPD (Lei nº 13.709/2018)` (MTE controlador, CAIXA operadora no item 5.3.24.2 e controladora autônoma na cláusula 10.3 `(I)`, fiscalização da `ANPD`).
4. **Controle Interno e Externo:** `CODEFAT`, `TCU` (`Acórdão nº 135/2024-Plenário (F)`; `Acórdãos nº 1114/2025` e `nº 1621/2026-Plenário` via sumário/nota oficial `(I)/(L)`, pendência `L7`) e `CGU`.

Quais **atores nominais de governança/suporte** você decide incluir na Camada 5 (ex.: `Secretário-Executivo do MTE`, `Diretor de Logística do MTE`, `SPT`, `CODEFAT`, `TCU`, `CGU`, `ANPD`, `BCB`, `Senacon/SNDC`, e se inclui ou exclui `MGI / Serpro`)? Além disso, prefere distribuir os processos de suporte **especificamente por etapa** (além de uma nota transversal) e confirma o uso do `Decreto nº 13.135/2026` estritamente como **régua analítica comparativa `(I)`**?

### Resposta e Decisão 5 (Pesquisador / Usuário)
**Atores nominais de governança/suporte incluídos na Camada 5:** incluo `Secretário-Executivo do MTE`, `Diretor de Logística do MTE`, `Secretaria de Proteção ao Trabalhador (SPT)`, `CODEFAT`, `TCU`, `ANPD`, `Banco Central do Brasil (BCB)` e `Senacon / SNDC`. Excluo `MGI`, `Serpro (Contrato nº 21/2025)` e `CGU` do blueprint consolidado por falta de evidência operacional confirmada neste recorte (evitando inflar a camada com atores pendentes sem lastro direto no fluxo).

**Distribuição por etapa + nota transversal e Decreto nº 13.135/2026:** sim, vou distribuir os processos de suporte especificamente em cada uma das 5 etapas (além de manter uma nota transversal de legislação e contratação geral) para evidenciar qual instrumento sustenta cada ponto da jornada:
- **Etapa 1 (Ligar e solicitar habilitação no 0800):** `Contrato MTE–Dataprev nº 20/2024` (`Anexo A2` de SLAs; `Anexos A1/A3` pendentes `L3 (L)`), `Contrato MTE–CAIXA nº 07/2026` (assinado pelo `Secretário-Executivo do MTE` e `Diretor de Logística do MTE`; `IMR/Anexo V` e págs. 19–25 pendentes `L2 (L)`), `Lei nº 7.998/1990` e `Resolução CODEFAT nº 957/2022` (`L4 (L)`).
- **Etapa 2 (Consultar situação e parcelas na URA):** `Contrato MTE–CAIXA nº 07/2026` (gestão de operação e métricas da URA, pendência `L2 (L)`), `Contrato MTE–Dataprev nº 20/2024` e `Lei nº 14.129/2021` (Governo Digital).
- **Etapa 3 (Enfrentar fricção no saque ou meio de pagamento):** `Lei nº 14.075/2020` (Poupança Social Digital), regulação financeira do `Banco Central do Brasil (BCB)`, `LGPD (Lei nº 13.709/2018` — MTE controlador, CAIXA operadora no item 5.3.24.2 e controladora autônoma na cláusula 10.3 `(I)`, fiscalização da `ANPD`) e o `Decreto nº 13.135/2026` usado estritamente como **régua analítica comparativa `(I)`** (incidência ancorada no art. 1º, II e parágrafo único).
- **Etapa 4 (Lidar com bloqueio ou devolução de parcela):** `Contrato MTE–CAIXA nº 07/2026` (item 5.3.6.8 de isenção contratual e item 7.39 de julgamento de recursos contra glosas pela `Secretaria de Proteção ao Trabalhador (SPT)`), prestação de contas ao `CODEFAT` (`Relatório Final de Execução` em 90 dias — item 6.16.5, `L6 (L)`, e guarda documental por 5 anos) e `LGPD` (`ANPD`).
- **Etapa 5 (Escalonar reclamação ou buscar tutela externa):** `Lei nº 13.460/2017` (Código de Defesa dos Usuários de Serviços Públicos), `Lei nº 12.527/2011 ((I))`, `Decreto nº 13.135/2026` como **régua analítica comparativa `(I)`** (arts. 14–16, `Procons` art. 22, `Senacon / SNDC` art. 23) e controle externo do `TCU` (`Acórdão nº 135/2024-Plenário (F)`; `Acórdãos nº 1114/2025` e `nº 1621/2026-Plenário` via sumário/nota oficial `(I)/(L)`, `L7`).

---

## Rodada 6 de 8 — Seleção e Posicionamento dos Fail Points

### Pergunta 6 (Entrevistador)
O enunciado pede pelo menos **1 fail point marcado** no `C_blueprint_asis.md`, e o Eixo 5 do `B_relatorio_assistente_v3.md` cataloga 8 fail points:
- **FP-1:** Limitação horária do atendimento humano no 0800 `(F)/(I)/(L)`
- **FP-2:** Filas, espera e ausência de métricas públicas do 0800 `(I)/(L)`
- **FP-3:** Profundidade de URA, retenção e roteiros de repasse (`H3b.1` e `H3b.2`) `(H)/(L)`
- **FP-4:** Transbordo presencial forçado no `CAIXA Tem` e falhas de UI na `CTPS Digital` `(F)/(I)`
- **FP-5:** Opacidade da origem dupla de bloqueios e devoluções (`H1` / `H3a vs. H3b`) `(F)/(H)`
- **FP-6:** Dualidade `Empregador Web × eSocial` e assincronia entre bases (`H2`) `(F)/(I)/(L)/(H)`
- **FP-7:** Ausência de alçada resolutiva na ponta e de base única de conhecimento `(F)/(I)/(L)`
- **FP-8:** Ausência de registro interoperável de encaminhamentos e incerteza sobre o `IMR` `(F)/(L)`

Como você decide marcar os fail points no Blueprint AS-IS?
1. Prefere marcar **exatamente 1 fail point principal** em destaque (qual código `FP-x`?) ou marcar **1 fail point principal** + **fail points secundários** nas demais etapas (quais códigos exatos)?
2. Em qual **etapa, camada e linha divisória** o fail point principal deve ser ancorado — e você quer incluir a síntese do **protocolo discriminante `H3a vs. H3b`** (Esfera MTE/Dataprev × Esfera CAIXA) na ficha do fail point?

### Resposta e Decisão 6 (Pesquisador / Usuário)
**Fail point principal + fail points secundários distribuídos nas etapas:** vou marcar **1 fail point principal em destaque** (`FP-5`: Opacidade da origem dupla de bloqueios e devoluções (`H1` / `H3a vs. H3b`) `(F)/(H)`) e distribuir fail points secundários exatos pelas demais etapas para evidenciar todos os pontos de atrito da jornada sem perder o foco analítico:
- **Etapa 1 (Ligar e solicitar habilitação no 0800):** `FP-1` (Limitação horária do atendimento humano no 0800 `(F)/(I)/(L)`) e `FP-6` (Dualidade `Empregador Web × eSocial` e assincronia entre bases (`H2`) `(F)/(I)/(L)/(H)`).
- **Etapa 2 (Consultar situação e parcelas na URA):** `FP-2` (Filas, espera e ausência de métricas públicas do 0800 `(I)/(L)`) e `FP-3` (Profundidade de URA, retenção e roteiros de repasse (`H3b.1` e `H3b.2`) `(H)/(L)`).
- **Etapa 3 (Enfrentar fricção no saque ou meio de pagamento):** `FP-4` (Transbordo presencial forçado no `CAIXA Tem` e falhas de UI em `CTPS Digital / Gov.br` `(F)/(I)`).
- **Etapa 4 (Lidar com bloqueio ou devolução de parcela):** **`FP-5 [FAIL POINT PRINCIPAL]`** (Opacidade da origem dupla de bloqueios e devoluções (`H1` / `H3a vs. H3b`) `(F)/(H)`) e `FP-7` (Ausência de alçada resolutiva na ponta e de base única de conhecimento `(F)/(I)/(L)`).
- **Etapa 5 (Escalonar reclamação ou buscar tutela externa):** `FP-8` (Ausência de registro interoperável de encaminhamentos e incerteza sobre o `IMR` `(F)/(L)`).

**Ancoragem do FP-5 (Fail Point Principal) e protocolo discriminante `H3a vs. H3b`:**
- **Etapa, camada e linha divisória:** o `FP-5` deve ser ancorado na **Etapa 4 (Lidar com bloqueio ou devolução de parcela)**, atravessando a **Linha de Visibilidade** (entre o **Frontstage** — onde `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)` e `Agências CAIXA` comunicam um bloqueio ou devolução genérica sem diagnóstico preciso — e o **Backstage** — onde a causa real está dividida entre devolução cadastral de `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` / `Receita Federal do Brasil (RFB)` no item 5.3.5.2 e bloqueio/suspensão de regra de `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` / `Dataprev` / `Portal de Demandas — SIRCA` nos itens 5.3.15.1 e 5.3.23.8).
- **Ficha do fail point:** sim, quero incluir a síntese do protocolo discriminante `H3a vs. H3b` (`Esfera MTE/Dataprev × Esfera CAIXA`) diretamente na ficha explicativa do `FP-5` no `C_blueprint_asis.md`, para deixar explícito como a opacidade de bastidor gera o efeito pingue-pongue na jornada.

---

## Rodada 7 de 8 — As 3 Linhas Divisórias de Shostack, Ciclos de Pingue-Pongue e Quadro de Lacunas (`L2`–`L8`)

### Pergunta 7 (Entrevistador)
No modelo de Shostack, as **3 linhas divisórias** (**Linha de Interação**, **Linha de Visibilidade** e **Linha de Interação Interna**) são o que revela onde ocorrem as rupturas do serviço — especialmente, no nosso caso, os **3 ciclos de pingue-pongue** descritos no Eixo 1 do `B_relatorio_assistente_v3.md`:
1. `0800 / CAIXA ↔ Canais do MTE` (`CTPS Digital`, `Facilita`, `158`, `SINE`, `SRTb`)
2. `Trabalhador formal dispensado ↔ Empregador / RH ↔ MTE` (`Empregador Web × eSocial`)
3. `Trabalhador formal dispensado ↔ RFB ↔ Gov.br ↔ CAIXA / MTE` (divergência de CPF/RFB)

Além disso, a v3 preserva explicitamente as **7 lacunas abertas `L2` a `L8`** (`IMR/Anexo V`, `Anexos A1/A3 Dataprev`, `Res. CODEFAT 957/2022 consolidada`, `páginas CAIXA`, `Relatório Final CODEFAT/cláusula 10.5`, `inteiro teor Acórdãos TCU 1621/2026 e 1114/2025`, e `árvore URA/FP128/FP051/CRM/métricas`).

Como você decide representar esses dois elementos no `C_blueprint_asis.md`:
1. Quer incluir os **3 ciclos de pingue-pongue** explicitamente mapeados (indicando quais linhas divisórias cada ciclo atravessa) além das **3 linhas divisórias de Shostack** nomeadas diretamente dentro da matriz do Blueprint?
2. Quanto às lacunas **`L2` a `L8`**, você quer **tanto** a marcação `(L)` inline nas células **quanto** uma tabela sintética dedicada de **Lacunas Abertas (`L2`–`L8`)** no `C_blueprint_asis.md`, ou prefere deixá-las apenas inline nas células?

### Resposta e Decisão 7 (Pesquisador / Usuário)
**3 linhas divisórias de Shostack + 3 ciclos de pingue-pongue:** sim, vou nomear diretamente dentro da matriz do Blueprint as 3 linhas divisórias de Shostack (**Linha de Interação**, **Linha de Visibilidade** e **Linha de Interação Interna**) e incluir uma seção dedicada mapeando explicitamente os 3 ciclos de pingue-pongue e quais linhas divisórias cada ciclo atravessa:
- **Ciclo 1 — `URA 0800 726 0207 (Caixa Cidadão)` / `Atendentes humanos da CAIXA (0800 726 0207)` ↔ `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`:** atravessa a **Linha de Interação** (deslocamento/recontato de `Trabalhador formal dispensado` entre canais visíveis) e a **Linha de Visibilidade** (falta de integração operacional e ausência de protocolo interoperável no backstage entre `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`).
- **Ciclo 2 — `Trabalhador formal dispensado` ↔ `Empregador / RH` ↔ `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` (`Empregador Web × eSocial`):** atravessa a **Linha de Interação** (exigência de que o próprio `Trabalhador formal dispensado` cobre/busque regularização em `Empregador / RH` ou em `CTPS Digital / Gov.br`, `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`) e a **Linha de Visibilidade** (assincronia e divergência entre bases de backstage — `Empregador Web` e `eSocial` — invisíveis ao cidadão durante a chamada).
- **Ciclo 3 — `Trabalhador formal dispensado` ↔ `Receita Federal do Brasil (RFB)` ↔ `CTPS Digital / Gov.br` ↔ `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` / `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` (divergência de CPF/RFB):** atravessa a **Linha de Interação** (cidadão sendo remetido a regularizar dados cadastrais em `Receita Federal do Brasil (RFB)` e `CTPS Digital / Gov.br`), a **Linha de Visibilidade** (batimento cadastral e devolução/estorno ocorrem no backstage sem clareza diagnóstica no frontstage) e a **Linha de Interação Interna** (acoplamento entre a validação cadastral na base de CPF de `Receita Federal do Brasil (RFB)`, a regra de devolução imediata em `CAIXA (Operação de Pagamentos / Central 0800 / CRM)` e o processamento/regras de `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)` e `Dataprev`).

**Lacunas `L2` a `L8`:** quero ambos — tanto a marcação `(L)` inline nas células do Blueprint quanto uma tabela sintética dedicada de **Lacunas Abertas (`L2`–`L8`)** no `C_blueprint_asis.md` (registrando o código da lacuna, o objeto em aberto e o impacto/risco no diagnóstico AS-IS).

---

## Rodada 8 de 8 (Fechamento) — Formato Visual e Validação Final da Lista de Etapas e Atores (Regra de Cruzamento)

### Pergunta 8 (Entrevistador)
Para garantir 100% de aderência à **regra de cruzamento** (toda etapa e ator de `C_blueprint_asis.md` constando nominalmente em `C_grill_transcript.md`), consolido abaixo o elenco fechado das suas decisões:

- **5 Etapas:** (1) `Ligar e solicitar habilitação no 0800`; (2) `Consultar situação e parcelas na URA`; (3) `Enfrentar fricção no saque ou meio de pagamento`; (4) `Lidar com bloqueio ou devolução de parcela`; (5) `Escalonar reclamação ou buscar tutela externa`.
- **Ator Principal (Camada 2):** `Trabalhador formal dispensado`.
- **Frontstage (Camada 3):** `Empregador / RH`, `CTPS Digital / Gov.br`, `URA 0800 726 0207 (Caixa Cidadão)`, `Atendentes humanos da CAIXA (0800 726 0207)`, `Plataforma Facilita`, `Central 158`, `SINE`, `SRTb`, `Benefícios Sociais CAIXA`, `CAIXA Tem`, `WhatsApp CAIXA (0800 104 0 104)`, `Agências CAIXA`, `Receita Federal do Brasil (RFB)`, `SAC CAIXA (0800 726 0101)`, `Ouvidoria CAIXA (0800 725 7474)`, `Fala.BR`, `Procons`, `Senacon`, `ANPD`, `DPU`, `MPF` e `Justiça Federal`.
- **Backstage (Camada 4):** `Empregador Web`, `eSocial`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev`, `CAIXA (Operação de Pagamentos / Central 0800 / CRM)`, `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`, `Polícia Federal`, `Receita Federal do Brasil (RFB)` e `Portal de Demandas — SIRCA`.
- **Processos de Suporte / Governança (Camada 5):** `Secretário-Executivo do MTE`, `Diretor de Logística do MTE`, `Secretaria de Proteção ao Trabalhador (SPT)`, `CODEFAT`, `TCU`, `ANPD`, `Banco Central do Brasil (BCB)` e `Senacon / SNDC`.
- **Exclusões mantidas fora do Blueprint:** `Rede Lotérica`, `Correspondentes Caixa Aqui`, `Terminais de Autoatendimento (ATM)`, `MGI`, `Serpro (Contrato nº 21/2025)` e `CGU`.

Você confirma essa lista fechada de etapas e atores sem alterações? E quanto ao **formato final** de `C_blueprint_asis.md`, você quer incluir — além da matriz completa de Shostack, ficha do `FP-5` (`H3a vs. H3b`), fail points secundários, 3 ciclos de pingue-pongue e tabela `L2`–`L8` — também um **diagrama Mermaid** do Blueprint e uma **tabela de rastreabilidade (cruzamento)** apontando em qual rodada cada etapa e ator foi decidido no `C_grill_transcript.md`?

### Resposta e Decisão 8 (Pesquisador / Usuário)
Confirmo integralmente essa lista fechada de 5 etapas, atores por camada e exclusões, sem alterações.

Quanto ao formato final de `C_blueprint_asis.md`, quero incluir:
1. A matriz completa do Service Blueprint AS-IS segundo Shostack (5 camadas, 3 linhas divisórias e fail points por etapa);
2. A ficha detalhada do `FP-5` (com a síntese do protocolo discriminante `H3a vs. H3b` e tags epistêmicas);
3. Os fail points secundários (`FP-1` a `FP-4` e `FP-6` a `FP-8`) ancorados nas respectivas etapas;
4. O mapeamento explícito dos 3 ciclos de pingue-pongue e as linhas divisórias que cada um atravessa;
5. A tabela sintética de Lacunas Abertas (`L2`–`L8`) (além das marcações inline);
6. Um diagrama Mermaid do Blueprint e uma tabela de rastreabilidade (cruzamento) indicando em qual rodada de `C_grill_transcript.md` cada etapa e ator foi decidido.

---

## Quadro-Síntese das Decisões Consolidadas (Encerramento)

| Rodada | Dimensão Metodológica (Shostack) | Decisão Consolidada |
| --- | --- | --- |
| **1** | Escopo, Ator Principal e 5 Etapas | Ator: `Trabalhador formal dispensado`. Recorte no ciclo do `0800 726 0207`. Etapas 1 a 5 reformuladas em verbos de ação na ótica do cidadão. |
| **2** | Camada 1 (Evidências) e Camada 2 (Ações) | Etapa 1 retrata ligação a `URA 0800 726 0207 (Caixa Cidadão)` com `RSD/CD` após barreira em `CTPS Digital / Gov.br` e remessa a `Plataforma Facilita`, `Central 158`, `SINE` e `SRTb`; tags `(F)/(I)/(H)/(L)` mantidas visíveis; evidências indispensáveis definidas por etapa. |
| **3** | Linha de Interação e Camada 3 (Frontstage) | Elenco nominal fechado de atores/canais de Frontstage por etapa, com restrição horária de `Atendentes humanos da CAIXA (0800 726 0207)` e transbordo presencial obrigatório às `Agências CAIXA` explicitados; exclusão de `Rede Lotérica`, `Correspondentes Caixa Aqui` e `Terminais de Autoatendimento (ATM)`. |
| **4** | Linha de Visibilidade e Camada 4 (Backstage) | Elenco nominal fechado de Backstage (`Empregador Web`, `eSocial`, `MTE (Coordenação-Geral do Seguro-Desemprego e DTI)`, `Dataprev`, `CAIXA (Operação de Pagamentos / Central 0800 / CRM)`, `Eventual subcontratada/BPO (cláusula 10.5 — (I)/(L))`, `Polícia Federal`, `Receita Federal do Brasil (RFB)`, `Portal de Demandas — SIRCA`) e tratamento explícito das lacunas `(L)` (`árvore da URA`, `CRM`, `FP128/FP051`, ausência de protocolo interoperável). |
| **5** | Linha de Interação Interna e Camada 5 (Processos de Suporte) | Elenco nominal fechado de governança (`Secretário-Executivo do MTE`, `Diretor de Logística do MTE`, `Secretaria de Proteção ao Trabalhador (SPT)`, `CODEFAT`, `TCU`, `ANPD`, `Banco Central do Brasil (BCB)`, `Senacon / SNDC`); exclusão de `MGI`, `Serpro (Contrato nº 21/2025)` e `CGU`; distribuição por etapa + nota transversal; `Decreto nº 13.135/2026` como régua analítica comparativa `(I)`. |
| **6** | Fail Points | **`FP-5 [FAIL POINT PRINCIPAL]`** ancorado na Etapa 4 atravessando a **Linha de Visibilidade**, com protocolo discriminante `H3a vs. H3b`; fail points secundários `FP-1` a `FP-4` e `FP-6` a `FP-8` ancorados nas respectivas etapas. |
| **7** | Linhas Divisórias, Pingue-Pongue e Lacunas `L2`–`L8` | As 3 linhas divisórias nomeadas diretamente na matriz; seção dedicada aos 3 ciclos de pingue-pongue e linhas atravessadas; lacunas `L2`–`L8` inline e em tabela dedicada. |
| **8** | Validação Final e Formato | Confirmação integral do elenco fechado de etapas, atores e exclusões; inclusão de diagrama Mermaid e tabela de rastreabilidade (cruzamento). |
