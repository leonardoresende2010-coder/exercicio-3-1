# Auditoria Crítica Adversarial da v1

**Objeto auditado:** `B_relatorio_assistente_v1.md` (*Levantamento Técnico AS-IS: Atendimento ao Seguro-Desemprego pela URA da Caixa Cidadão — 0800 726 0207*)  
**Referência metodológica:** requisitos dos cinco eixos e escala epistêmica `(F)/(I)/(H)/(L)` definidos em `A_meta_prompt.md`.  
**Critério de auditoria:** verificação factual, normativa, contratual, epistêmica e metodológica estrita. Não são contabilizadas questões cosméticas ou de estilo; todos os achados abaixo correspondem a falhas substantivas que comprometem a validade diagnóstica do levantamento AS-IS.

---

## Síntese Executiva do Veredito

Embora `B_relatorio_assistente_v1.md` cubra formalmente os cinco eixos exigidos, o relatório **não está apto a embasar modelagem AS-IS nem trabalho de campo** sem revisão profunda. A auditoria identificou **nove falhas substantivas** — incluindo **erros factuais diretos rotulados como `(F)`**, **desatualização normativa grave incompatível com o marco temporal declarado ("final de 2026")**, **omissão de contratos, cláusulas e atores essenciais de bastidor**, **inflação sistemática de rótulos `(F)` sobre fontes secundárias/fracas** e **empilhamento de premissas nos *fail points* sem critério discriminante testável**.

| # | Achado Crítico | Tipo de Falha | Severidade | Localização na v1 |
| --- | --- | --- | --- | --- |
| **1** | Generalização indevida das Resoluções CODEFAT "até 2026" no recorte do trabalhador formal e apoio em fonte secundária | Imprecisão normativa / escopo / fonte fraca | Alta | Introdução; Eixo 1; Eixo 4 |
| **2** | Citação do revogado Decreto nº 11.034/2022 como vigente e omissão integral do Decreto nº 13.135/2026 (Novo Decreto do SAC) | Erro factual / desatualização normativa grave | Crítica | Introdução; Eixo 4 |
| **3** | Confusão entre o objeto do Contrato MTE–CAIXA nº 07/2026 (pagamentos) e a regulação ampla do `0800 726 0207` | Inferência contratual mal sustentada / omissão de escopo | Alta | Introdução; Eixo 2; Eixo 4 |
| **4** | Falsa afirmação de que "IMR" e "glosa" não aparecem no Contrato nº 07/2026 e omissão da competência da SPT (item 7.39) | Erro factual direto rotulado como `(F)` | Crítica | Eixo 4 (texto e tabela) |
| **5** | Mistura de bloqueios e devoluções sem segregação da origem contratual dupla (CAIXA × MTE) e omissão do item 5.3.6.8 | Omissão estrutural de bastidor / erro analítico | Alta | Eixo 2; Eixo 5 (`FP-5`) |
| **6** | Omissão do Contrato MTE–Dataprev nº 20/2024 e tratamento monolítico das unidades gestoras do MTE | Omissão grave de contrato, atores e SLA | Alta | Eixo 2; Eixo 4 |
| **7** | Inflação epistêmica de rótulos `(F)` (escopo do 0800, acórdãos TCU sem leitura integral, subsunções jurídicas e blogs de terceiros) + tabela sem fontes | Violação da escala epistêmica / fontes fracas | Crítica | Eixos 1, 2, 4, 5 e apêndice |
| **8** | Omissão da cláusula 10.3 (uso secundário de dados), ANPD, comunicação de fraudes à Polícia Federal, Relatório ao CODEFAT e subcontratação atual | Omissão de cláusulas críticas e atores de governança | Alta | Eixo 2; Eixo 3; Eixo 4 |
| **9** | Empilhamento de premissas em `FP-2`/`FP-3`, extrapolação indevida de reclamação do FGTS e ausência de critério discriminante (`H3a` vs. `H3b`) e desenho de campo | Inferência mal sustentada / lacuna metodológica | Alta | Eixo 5 (`FP-2`, `FP-3`, `FP-5`) |

---

## Detalhamento Crítico dos Achados (com Citações Literais da v1)

### Achado 1 — Resoluções CODEFAT "até 2026" tratadas de forma genérica e sem delimitação ao trabalhador formal *(Severidade: Alta)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Introdução: *"a Resolução CODEFAT nº 957/2022 e alterações até 2026 (F)"*
  * Tabela do Eixo 4: *"Resolução CODEFAT nº 957/2022 (e alterações, ex.: 968/2022, 1036/2026, 1043/2026)"*
  * Eixo 1 e Eixo 2: *"o trabalhador dispensado sem justa causa (modalidade formal ou empregado doméstico), o pescador artesanal ou o trabalhador resgatado"* / *"segunda terça-feira no Pescador Artesanal"*
  * Lista de fontes (final do arquivo): *"legisweb.com.br — Resolução CODEFAT Nº 957 DE 21/09/2022 - Federal - LegisWeb"*
* **Justificativa substantiva:** A v1 agrupa indiscriminadamente alterações recentes do CODEFAT sob o rótulo `(F)` como se todas incidissem sobre a mesma base operacional, sem delimitar o recorte do trabalhador formal. Normas recentes do conselho — como a **Resolução CODEFAT nº 1027/2025** (pescador artesanal), a **nº 1031/2025** e a **nº 1043/2026** (trabalhador resgatado) — tratam de modalidades específicas e **não alteram diretamente o regime do trabalhador formal**. Além disso, a v1 apoia-se em repositório privado secundário (`legisweb.com.br`) sem comprovar consulta ao texto consolidado oficial vigente da Resolução nº 957/2022 no Portal FAT/DOU.
* **Correção exigida para a v2:** Delimitar explicitamente o objeto ao trabalhador formal, esclarecer o alcance específico das Resoluções nº 1027/2025, nº 1031/2025 e nº 1043/2026 e registrar como lacuna `(L)` a conferência integral do texto consolidado vigente da Resolução nº 957/2022 e eventuais normas posteriores a agosto/2026.

---

### Achado 2 — Erro factual por desatualização normativa: citação do revogado Decreto nº 11.034/2022 e omissão do Decreto nº 13.135/2026 *(Severidade: Crítica)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Introdução: *"Os dados normativos, contratuais e de controle consolidados refletem o quadro vigente até o final de 2026"*
  * Eixo 4: *"já a aplicação direta do Código de Defesa do Consumidor (Lei nº 8.078/1990) e do Decreto nº 11.034/2022 (Decreto do SAC) (que fixa prazo conclusivo de 7 dias corridos) possui incidência condicionada, pois o Decreto nº 11.034/2022 rege serviços regulados pelo poder público federal"*
  * Tabela do Eixo 4: *"CDC (Lei nº 8.078/1990) e Decreto nº 11.034/2022"* / *"regras condicionadas de SAC (7 dias)"*
* **Justificativa substantiva:** Trata-se de erro normativo frontal e contraditório com a data de corte declarada pela própria v1 ("final de 2026"). O Decreto nº 11.034/2022 foi **revogado pelo Decreto nº 13.135, de 9 de outubro de 2026** (publicado no DOU de 13/10/2026, com vigência em 02/11/2026, art. 25). A omissão compromete três pontos nucleares da análise de teleatendimento:
  1. **Critério legal de incidência:** o novo decreto ancora o escopo expressamente no **art. 1º, II** (provedores de serviços financeiros digitais supervisionados pelo Banco Central do Brasil — BCB) em conjunto com o **art. 1º, parágrafo único** (serviços regulados pelo Poder Executivo federal, conforme critérios do respectivo órgão regulador), elemento indispensável para discutir a incidência condicionada sobre o **SAC CAIXA (`0800 726 0101`)** e sobre o **Caixa Cidadão (`0800 726 0207`)** (por exemplo, quando atua no suporte à Poupança Social Digital / CAIXA Tem vs. atendimento de política pública);
  2. **Parâmetros técnicos de URA e espera:** a v1 perde a régua analítica comparativa trazida pelo novo decreto — vedação à repetição de demanda (**art. 6º, II**), atendimento humano diário das 8h às 20h (**art. 14**, em contraste com a grade da Caixa sem domingos e encerrada às 16h aos sábados), espera de até 20 segundos em 80% das chamadas (**art. 15**) e limite de 5 níveis de menu na URA (**art. 16**);
  3. **Fiscalização e sanção:** omite a previsão de canal telefônico específico para os **Procons (art. 22)** e a competência sancionadora da **Senacon**, sem prejuízo dos demais órgãos do **SNDC (art. 23)**.
* **Correção exigida para a v2:** Substituir integralmente a referência ao revogado Decreto nº 11.034/2022 pelo **Decreto nº 13.135/2026**, explicitando o critério de incidência do art. 1º, II e parágrafo único, os arts. 22 e 23 e o uso dos arts. 6º, II, 14, 15 e 16 como régua comparativa `(I)`.

---

### Achado 3 — Confusão entre o objeto do Contrato MTE–CAIXA nº 07/2026 (pagamentos) e a regulação do `0800 726 0207` *(Severidade: Alta)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Introdução: *"enquanto a Caixa Econômica Federal (CAIXA) atua como agente pagador contratado por inexigibilidade de licitação (Contrato nº 07/2026) (F). Como consequência direta dessa arquitetura, o 0800 726 0207 funciona como porta de atendimento eletrônico (URA 24 horas por dia, 7 dias por semana) e humano (segunda a sexta-feira, das 8h às 21h, e sábados, das 10h às 16h) para informações pessoais protegidas por sigilo bancário, consulta de pagamentos e suporte ao Cartão Social/Cidadão (F)"*
  * Tabela do Eixo 4: *"Contrato nº 07/2026 (SEI 19965.202436/2025-28; Lei nº 14.133/2021) e Termo de Referência (PNCP 2026/7)"*
* **Justificativa substantiva:** A v1 induz o leitor a tratar o canal telefônico `0800 726 0207` como obrigação contratual ampla diretamente regulada pelo Contrato nº 07/2026 (Inexigibilidade nº 05/2026, valor estimado de R$ 383,3 milhões, vigência 2026–2031). Contudo, o objeto estrito desse ajuste é a **operacionalização de pagamentos** do Seguro-Desemprego; o atendimento ao cidadão aparece no Termo de Referência apenas de modo específico para **beneficiários com benefício bloqueado (item 5.3.23.5)**, e **as 18 primeiras páginas analisadas do TR sequer mencionam expressamente a URA ou o número `0800 726 0207`**. Essa lacuna contratual sobre o canal telefônico é um achado estrutural central da governança AS-IS, mas passa completamente despercebida na v1.
* **Correção exigida para a v2:** Delimitar o objeto estrito do Contrato nº 07/2026 como operacionalização de pagamentos, isolar as cláusulas específicas de atendimento/bloqueio no TR, registrar a ausência de menção expressa ao `0800 726 0207` nas 18 primeiras páginas analisadas e marcar como lacuna `(L)` a leitura das páginas 19–25 e do Anexo V do TR.

---

### Achado 4 — Erro factual direto: negação da existência de "IMR" e "glosa" no Contrato nº 07/2026 e omissão da SPT *(Severidade: Crítica)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Eixo 4: *"Contudo, nos documentos disponíveis do Contrato nº 07/2026 e de seu Termo de Referência/anexo, os termos "glosa" e "IMR" não aparecem literalmente (F)."*
  * Tabela do Eixo 4: *"fiscal técnico e descontos; sem menção literal a IMR/glosa"*
* **Justificativa substantiva:** Trata-se de **erro factual objetivo** classificado como `(F)`. Ao contrário do que a v1 afirma peremptoriamente, o Termo de Referência do Contrato MTE–CAIXA nº 07/2026 prevê expressamente o **Instrumento de Medição de Resultados (IMR — Anexo V)** voltado à avaliação da qualidade da prestação do serviço contratado e estabelece, no **item 7.39**, que compete à **Secretaria de Proteção ao Trabalhador (SPT)** julgar os recursos administrativos interpostos contra **glosas** contratuais. A v1 confundiu ausência de acesso ao conteúdo detalhado do Anexo V com inexistência de previsão contratual de IMR e glosa. O verdadeiro ponto em aberto a documentar como `(L)` é se o **Anexo V (IMR)** limita-se a indicadores de pagamento ou se contempla métricas aplicáveis à URA/`0800`.
* **Correção exigida para a v2:** Retificar integralmente o Eixo 2 e o Eixo 4 para registrar o **IMR (Anexo V)** e o recurso de glosas na **SPT (item 7.39)** como `(F)`, ressalvando explicitamente que não há evidência até a pág. 18 de cobertura de métricas do `0800` e mantendo a leitura do Anexo V como pendência `(L)`.

---

### Achado 5 — Mistura da origem de bloqueios e devoluções (CAIXA × MTE) e omissão da cláusula de alocação de risco (item 5.3.6.8) *(Severidade: Alta)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Eixo 2: *"a CAIXA efetua bloqueios preventivos de cartões e senhas diante de indícios de irregularidade ou inconsistência cadastral da empresa ou do trabalhador, comunicando formalmente ao MTE as parcelas afetadas e as razões (F). O MTE pode requisitar o não bloqueio ou o desbloqueio a qualquer tempo — hipótese em que a CAIXA fica isenta de ressarcir o FAT caso ocorra contestação posterior de saque (F)."*
  * Eixo 5 (`FP-5`): *"Bloqueios preventivos da CAIXA (cartões/senhas) e travas automáticas do MTE/Dataprev atingem cidadãos elegíveis (ex.: MEI sem movimento, vínculo antigo em aberto no CNIS, alteração de sobrenome ou divergência no 1º nome/data de nascimento na RFB), gerando devolução imediata ou suspensão entre parcelas"*
* **Justificativa substantiva:** A v1 mistura sob um mesmo *fail point* restrições de naturezas operacionais e responsabilidades contratuais distintas, omitindo o desenho bipartite do TR do Contrato nº 07/2026. Na realidade, bloqueios e devoluções têm **origem dupla** formalmente segregada:
  * **Esfera CAIXA:** bloqueio preventivo de cartões e senhas (**item 5.3.23.1**), atendimento a beneficiários bloqueados (**item 5.3.23.5**), devolução imediata por divergência cadastral de CPF junto à Receita Federal (**item 5.3.5.2**) e análise de contestação de saque (**item 5.3.14**);
  * **Esfera MTE:** solicitações de desbloqueio (**item 5.3.23.3**), responsabilidade integral do MTE por bloqueios e devoluções efetuados a seu pedido (**item 5.3.23.8**) e ordens de devolução formalizadas via Portal de Demandas — SIRCA (**item 5.3.15.1** e **item 5.3.22**).
  Adicionalmente, a v1 omite o **item 5.3.6.8 do TR** (que isenta a CAIXA de responsabilidade por falhas decorrentes de dados enviados pelo MTE). Sem essa separação, o diagnóstico não distingue quando o trabalhador que liga ao `0800 726 0207` enfrenta um problema solucionável pela própria CAIXA ou uma trava originada no MTE/Dataprev.
* **Correção exigida para a v2:** Segregar formalmente a origem dupla de bloqueios e devoluções nos Eixos 1, 2 e 5, citar os itens específicos do TR (inclusive o teor literal do item 5.3.6.8) e ancorar nessa divisão as hipóteses causais concorrentes (`H3a` vs. `H3b`).

---

### Achado 6 — Omissão do Contrato MTE–Dataprev nº 20/2024 e visão monolítica da governança interna do MTE *(Severidade: Alta)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Eixo 4: *"No suporte de TI e infraestrutura de mediação, a Dataprev desenvolve e opera os sistemas do MTE (Seguro-Desemprego, Plataforma Facilita, integração eSocial–CNIS e cruzamentos com a RFB) (F)"*
  * Tabela do Eixo 2: *"Fiscal técnico do Contrato 07/2026 anota ocorrências e instrui processo para descontos por danos/vícios... Atores Envolvidos: MTE (Fiscal/Gestor), CAIXA, CGU, TCU"*
* **Justificativa substantiva:** O Eixo 4 exige o mapeamento dos processos habilitadores de TI e dos contratos aplicáveis, mas a v1 trata a Dataprev de forma genérica sem identificar o instrumento que rege o processamento tecnológico do Seguro-Desemprego: o **Contrato MTE–Dataprev nº 20/2024** (Dispensa de Licitação nº 165/2024, valor de R$ 816,6 milhões, vigência até setembro/2027, sucessor do Contrato nº 17/2021, com ao menos dois termos aditivos) e seu **Anexo A2 (Níveis de Serviço)** — deixando também de registrar os **Anexos A1 e A3** como pendência documental `(L)`. Paralelamente, a v1 reduz o MTE a um ator homogêneo, omitindo a divisão interna de atribuições documentada nos instrumentos contratuais: **DTI/MTE** (gestão técnica do TR do Contrato nº 20/2024), **Coordenação-Geral do Seguro-Desemprego, Abono e Identificação Profissional** (área requisitante), **Secretário-Executivo** e **Diretor de Logística** (signatários do Contrato nº 07/2026) e **SPT** (recurso contra glosas), bem como o vínculo ainda não confirmado do **Gov.br (MGI)** e do **Contrato MTE nº 21/2025 com o Serpro**.
* **Correção exigida para a v2:** Incorporar o Contrato nº 20/2024 (com Anexo A2 e pendência dos Anexos A1/A3), desagregar as unidades reais do MTE segundo os documentos lidos (marcando portarias de fiscais/gestores como `(L)`) e registrar a pendência sobre Gov.br/Serpro.

---

### Achado 7 — Inflação epistêmica (rótulos `(F)` sem respaldo primário), uso de fontes fracas e tabela de *fail points* sem lastro documental *(Severidade: Crítica)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Eixo 1 e Eixo 2 (escopo inflado do 0800): *"URA eletrônica 24/7, que concentra diversos serviços sociais e trabalhistas (PIS, Benefícios Sociais, FGTS, Cartão Social e Seguro-Desemprego) (F)"*
  * Eixo 4 e Eixo 5 (acórdãos TCU sem leitura integral e auditoria sem número): *"auditoria do TCU sobre o Seguro-Desemprego revelou fragilidades estruturais severas: 324.826 parcelas irregulares pagas além do limite legal..."* e *"o Acórdão nº 1621/2026-TCU-Plenário (TC 015.553/2025-6) avaliou o serviço digital de Seguro-Desemprego e determinou a integração do benefício ao eSocial para eliminar a duplicidade com o Empregador Web e os bloqueios dela decorrentes (F)"*
  * Eixo 4 (interpretação jurídica rotulada como fato bruto): *"Incidem sobre o tratamento de dados os direitos previstos na LGPD (Lei nº 13.709/2018)... conforme destacado em análise jurídica especializada (F) — e, no plano administrativo federal, as diretrizes de urbanidade, presunção de boa-fé e eficiência da Lei nº 13.460/2017... (F)"*
  * Eixo 1 (guias informais/comerciais rotulados como `(F)`): *"contendo um número identificador de 10 dígitos (iniciado por 77, segundo orientação municipal e guias de RH) (F). De posse desse número e do CPF, o cidadão formaliza o pedido entre o 7º e o 120º dia corrido após a dispensa (ou entre o 7º e o 90º dia para empregado doméstico, segundo guia setorial)... (F)"*
  * Eixo 5 e apêndice de fontes: coluna **`Base Documental`** integralmente vazia de `FP-1` a `FP-9`; bloco final despejando referências não verificadas e fontes comerciais/informais sem URL (`alertatrabalhador.com.br`, `blog.caju.com.br`, `soubrasilia.com`, `mobills.com.br`, `folha10.com.br`, `creditas.com`, `meutudo.com.br`, `comunidade.nubank.com.br`, `serasa.com.br`, `finanzero.com.br`, `reclameaqui.com.br`, `contabeis.com.br`, `youtube.com`, `octadesk.com`, `projuris.com.br`, além de `A_meta_prompt.md`).
* **Justificativa substantiva:** A v1 viola reiteradamente a própria escala epistêmica enunciada na Introdução:
  1. **Escopo do 0800:** rotula "Benefícios Sociais" (escopo genérico/amplo) como `(F)` sem captura integral das páginas institucionais da Caixa; apenas **Seguro-Desemprego, PIS, FGTS e Cartão Social** estão verificados nos trechos oficiais lidos, devendo Abono Salarial e outros programas permanecer como `(L)`;
  2. **Acórdãos do TCU:** rotula como `(F)` conclusões do **Acórdão nº 1621/2026-Plenário** extraídas de notícia jornalística (`capitaldigital.com.br`) e resumo, sem leitura do inteiro teor nem verificação da data de notificação oficial ao MTE (que define o termo inicial do prazo de 180 dias). Além disso, cita uma auditoria sem número de acórdão (que corresponde ao **Acórdão nº 135/2024-Plenário**, TC 006.464/2022-0, sobre pagamentos de jan/2018 a jun/2022) e omite o **Acórdão nº 1114/2025-Plenário** (TC 008.443/2024-6, relativo a riscos de pagamentos indevidos e transparência nos dados do eSocial);
  3. **Subsunção normativa como `(F)`:** a existência de uma lei ou sua menção na carta de serviços é `(F)`, mas o juízo de subsunção jurídica (como a incidência da Lei nº 13.460/2017, da LGPD ou do Decreto do SAC sobre canais específicos) é **interpretação jurídica `(I)`**;
  4. **Detalhes internos de TI e guias de terceiros:** afirmar rotinas internas Dataprev/eSocial–CNIS sem ler os Anexos A1/A3 e classificar informações oriundas de *"guias de RH"* e *"guia setorial"* como `(F)` destrói a auditabilidade do relatório — agravada pela coluna `Base Documental` em branco no Eixo 5 e pelo apêndice bruto de blogs comerciais.
* **Correção exigida para a v2:** Recalibrar rigorosamente todos os rótulos `(F)` (restringindo o escopo do 0800 ao verificado, rebaixando os Acórdãos 1621/2026 e 1114/2025 para `(I)`/`(L)` e mantendo `(F)` apenas para o Acórdão 135/2024 lido integralmente, classificando subsunções jurídicas como `(I)` e Anexos A1/A3 como `(L)`), além de substituir o apêndice bruto por fontes oficiais verificadas.

---

### Achado 8 — Omissão de cláusulas críticas de LGPD (cláusula 10.3), ANPD, Polícia Federal, Relatório ao CODEFAT e subcontratação vigente *(Severidade: Alta)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Eixo 4 (subcontratação): *"Embora haja registro histórico de contratação terceirizada de contact center pela CAIXA para serviços 0800/0300 (como o Contrato 263/2017 com a Tivit em planilha de execução contratual da CAIXA) (F), a identificação do prestador vigente em 2026, da arquitetura URA/CRM e do modelo de monitoramento do 0800 726 0207 constitui lacuna (L)."*
  * Eixo 4 (LGPD e governança): *"Na governança de dados, proteção ao usuário e ouvidorias, a CAIXA enquadra informações de Seguro-Desemprego, PIS e FGTS sob sigilo bancário, negando acesso via e-SIC e direcionando o titular ao 0800 726 0207 e aplicativos oficiais (F). Incidem sobre o tratamento de dados os direitos previstos na LGPD (Lei nº 13.709/2018)..."*
* **Justificativa substantiva:** A v1 deixa de fora quatro elementos documentados no próprio Contrato MTE–CAIXA nº 07/2026 que alteram significativamente o mapa de governança, riscos e atores:
  1. **Uso secundário de dados e ANPD:** omite o **item 5.3.24.2** do TR (que designa o MTE como controlador e a CAIXA como operadora) e a **cláusula 10.3**, que autoriza a CAIXA a tratar dados dos beneficiários para ofertar produtos e serviços próprios *"visando [...] reforçar a política pública"*, bem como a previsão expressa da **ANPD** nas **cláusulas 10.12–10.13** — criando tensão jurídica direta sobre a atuação da CAIXA como controladora autônoma em finalidade comercial;
  2. **Polícia Federal:** omite o **item 5.3.23.7** do TR, que determina comunicação de indícios de fraude à **Polícia Federal**, ator essencial na análise de bloqueios antifraude;
  3. **Prestação de contas ao CODEFAT:** omite o **item 6.16.5** do TR, que prevê a entrega do **Relatório Final de Execução da CAIXA ao CODEFAT** em até 90 dias após o exercício — fonte pública estratégica para auditar a execução contratual;
  4. **Trilha vigente de subcontratação:** apoia-se em um contrato de 2017 (`Contrato 263/2017 com a Tivit`), mas ignora o **item 4.6.1.1** do TR (que admite subcontratação de serviços acessórios em lista genérica, incluindo *"atendimento ao público"*) e a **cláusula 10.5** (que remete contratos de suboperação ao portal de transparência da CAIXA), pista atual que deve ser citada com peso probatório calibrado `(I)`/`(L)`.
* **Correção exigida para a v2:** Incorporar nos Eixos 2, 3 e 4 a cláusula 10.3 (com o trecho literal *"visando [...] reforçar a política pública"*), o item 5.3.24.2, a ANPD (cláusulas 10.12–10.13), a Polícia Federal (item 5.3.23.7), o Relatório Final ao CODEFAT (item 6.16.5) e a cláusula de subcontratação genérica (item 4.6.1.1 / cláusula 10.5).

---

### Achado 9 — Empilhamento de premissas em `FP-2`/`FP-3`, ausência de separação literal vs. hipótese no item 5.3.6.8 e falta de desenho de campo *(Severidade: Alta)*

* **Trechos citados de `B_relatorio_assistente_v1.md`:**
  * Eixo 5 (`FP-2`): *"Registros de consumidores e peça do MPF apontam dificuldade de contato e atendimento inadequado em canais 0800 da CAIXA; ausência de métricas oficiais (TMA, fila, abandono) impede dimensionamento"* (apoiado no apêndice em `reclameaqui.com.br — Dificuldade para solicitar saque FGTS via app`)
  * Eixo 5 (`FP-3`): *"A concentração de múltiplos benefícios (PIS, FGTS, Cartão Social, Benefícios Sociais, Seguro-Desemprego) em uma única URA, aliada à restrição horária humana, sustenta a hipótese de loopings ou retenção sem transbordo; fluxograma oficial da URA não é público"*
* **Justificativa substantiva:** O Eixo 5 apresenta três fragilidades analíticas que impedem a passagem do diagnóstico documental para a verificação empírica:
  1. **Extrapolação frágil em `FP-2`:** utiliza relato do Reclame Aqui relativo a **FGTS via aplicativo** e peça genérica do MPF como indício para filas no `0800` do Seguro-Desemprego, sem explicitar essa limitação probatória;
  2. **Empilhamento de premissas em `FP-3` e ausência de critério discriminante:** concentra fatores distintos (multiplicidade de serviços na URA, restrição horária, profundidade de menus, retenção sem transbordo e eventuais roteiros defensivos de atendimento) sem decompor sub-hipóteses testáveis independentes — em particular, **H3b.1** (árvore de URA acima de 5 níveis ou retenção sem transbordo) e **H3b.2** (hipótese comportamental de repasse genérico ao MTE, que deve ser rigorosamente separada do **teor literal do item 5.3.6.8 `(F)`**, o qual apenas isenta a CAIXA por dados enviados pelo MTE). Tampouco define um **critério discriminante** para testar se as falhas no `0800` derivam sobretudo da esfera MTE/Dataprev (`H3a`) ou da esfera operacional da CAIXA (`H3b`);
  3. **Ausência de desenho de campo e salvaguardas:** a v1 não estrutura protocolo ético/LGPD, plano de amostragem estratificada por esfera de origem nem estratégia de mitigação de recusas institucionais (como alegação de sigilo concorrencial sob o art. 5º, § 1º, do Decreto nº 7.724/2012 e restrição a atos preparatórios do art. 7º, § 3º, da LAI), nem mapeia normativos internos citados na literatura de governo digital (`FP128`/`FP051`) como pendência a verificar.
* **Correção exigida para a v2:** Decompor `FP-3`/`H3b` em sub-hipóteses testáveis (`H3b.1` e `H3b.2`), separar inequivocamente o teor literal do item 5.3.6.8 `(F)` de qualquer hipótese comportamental `(I)`/`(H)`, definir critério discriminante entre `H3a` e `H3b` baseado na origem formal da restrição e incluir seção de Desenho de Campo (protocolo ético/LGPD, amostragem estratificada e mitigação de recusas) além do plano de fechamento das lacunas documentais.

---

## Recomendação Final para a Iteração v2

A v2 deve preservar a estrutura dos cinco eixos, mas **reescrever integralmente os pontos afetados pelos Achados 1 a 9**, apresentando um **Quadro de Rastreabilidade** que responda item a item a cada falha apontada nesta auditoria, depurando os rótulos `(F)` inflados e abstendo-se de preencher lacunas documentais abertas (páginas 19–25 e Anexo V do Contrato nº 07/2026, Anexos A1/A3 do Contrato nº 20/2024, texto consolidado da Res. CODEFAT nº 957/2022, inteiro teor dos Acórdãos TCU nº 1621/2026 e nº 1114/2025, Relatório Final ao CODEFAT e fluxograma/normativos internos da URA) com suposições.
