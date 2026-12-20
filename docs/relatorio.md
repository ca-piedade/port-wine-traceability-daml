# Rastreabilidade do Vinho do Porto com Smart Contracts (DAML / Canton)

**Unidade Curricular:** Blockchain Smart Contracts: Hands-On with DAML and Corda (ISCTE)
**Trabalho:** Caso SC Vinho — blockchain permissionada para rastreabilidade de Vinho do Porto DOP
**Plataforma:** DAML / Canton
**Autores:** Xana e um colega (projeto em par)
**Repositório:** https://github.com/ca-piedade/port-wine-traceability-daml
**Data:** _____ de julho de 2026

---

## Índice

1. Introdução e contexto
2. Parte 1 — Arquitetura de nós e rede
3. Parte 2 — Mecanismo de consenso
4. Parte 3 — Smart contracts
5. Parte 4 — Workflow completo (end-to-end)
6. Reflexão crítica
7. Uso de ferramentas de IA
8. Conclusão
9. Anexos (código, diagramas, screenshots)

---

## 1. Introdução e contexto

O Vinho do Porto com Denominação de Origem Protegida (DOP) percorre uma cadeia de valor longa e fragmentada: nasce numa quinta do Douro, é vinificado e envelhecido numa adega, é certificado pelo Instituto dos Vinhos do Douro e do Porto (IVDP), é transportado em condições controladas para mercados internacionais e chega finalmente ao consumidor que, numa loja em Oslo, quer ter a certeza de que a garrafa que tem na mão é autêntica. Cada passagem de mão envolve uma entidade diferente, com sistemas de informação próprios e, frequentemente, interesses comerciais concorrentes. Esta fragmentação cria duas vulnerabilidades: a falsificação (garrafas que reclamam uma origem ou certificação que não têm) e a opacidade (o consumidor e o regulador não conseguem reconstruir a história real do lote).

O objetivo deste trabalho é modelar essa cadeia como uma **blockchain permissionada** que torna a viagem do lote **imutável, verificável e privada**. Imutável porque cada facto registado (vindima, transferência de custódia, certificação) fica gravado num registo distribuído que não pode ser reescrito; verificável porque o consumidor pode, ao ler um código QR, confirmar a proveniência e a certificação; e privada porque adegas concorrentes nunca veem os dados umas das outras, ainda que partilhem a mesma infraestrutura e o mesmo regulador.

Escolhemos a plataforma **DAML sobre o protocolo Canton**. O DAML é uma linguagem declarativa orientada a contratos, em que a autorização (quem pode fazer o quê) e a privacidade (quem vê o quê) fazem parte da própria definição do contrato, e não de lógica aplicacional adicional. O Canton fornece o consenso e a sincronização entre os nós das várias entidades, garantindo privacidade por sub-transação. Esta combinação é particularmente adequada a um consórcio de entidades identificadas e reguladas, como é o caso do ecossistema do Vinho do Porto.

O modelo central é um contrato `WineBatch` (lote de vinho) que atravessa uma máquina de estados `PENDING → CERTIFIED / REJECTED → RECALLED` e cuja custódia é transferida ao longo da cadeia através de um padrão *propose/accept*. Ao longo do relatório usamos como fio condutor o lote **PW-2026-0042**, desde a sua criação na Quinta do Vale até à verificação pelo consumidor na ViniShop Oslo.

## 2. Parte 1 — Arquitetura de nós e rede

### 2.1 Topologia e tipos de nós

A rede modela um consórcio de seis entidades, cada uma a correr o seu próprio **Participant Node** no Canton, mais o **Canton Domain** que assegura a ordenação e o consenso. Os papéis e a visibilidade de cada nó resumem-se na tabela seguinte.

| Entidade | Papel na cadeia | Tipo de nó (Canton) | Visibilidade |
|----------|-----------------|---------------------|--------------|
| **Quinta do Vale** | Cria o lote; regista vindima + GPS | Participant Node | Os seus próprios contratos (`vineyard`) |
| **Sandeman Winery** | Produção, envelhecimento, engarrafamento | Participant Node | Lotes à sua custódia (`currentOwner`) |
| **IVDP** | Emite certificação DOC; regulador | Participant Node (Certifier) | Todos os lotes (observer) — visão de supervisão |
| **LogisTrans** | Transporte internacional; logs de temperatura | Participant Node | Lotes em trânsito (custódia temporária) |
| **ViniShop Oslo** | Retalhista; disponibiliza a verificação QR | Participant Node | Lotes recebidos (observer `retailer`) |
| **Consumidor Final** | Verifica autenticidade via QR Code | — (acede via retalhista) | Vista pública sanitizada (`ProvenanceSummary`) |
| **Canton Domain** | Ordenação + consenso (Sequencer + Mediator) | Domain Node | Metadados de transação, não os payloads privados |

Cada participante corre o seu próprio nó e liga-se ao Canton Domain, que faz a ordenação e a finalidade das transações. Não há ligações ponto-a-ponto que exponham dados: a privacidade é por sub-transação, ou seja, cada nó recebe apenas as partes da transação a que tem direito. O diagrama de topologia da rede encontra-se no **Anexo A**.

A rede é deliberadamente **permissionada** e não pública. Há três razões. Primeiro, a **privacidade entre concorrentes**: a Quinta e a Sandeman não podem ver os contratos uma da outra, algo impossível de garantir numa rede pública transparente. Segundo, os **requisitos regulatórios**: o IVDP precisa de trabalhar com identidades conhecidas e auditáveis, incompatível com o pseudonimato de uma rede pública. Terceiro, a **auditabilidade**: todos os participantes têm identidade legal, condição essencial para a conformidade DOP. Uma rede pública (por exemplo, Ethereum) exporia dados comerciais sensíveis e não permitiria controlo de admissão.

O **onboarding** de novos participantes é feito pelo operador do Canton Domain — o consórcio, liderado pelo IVDP — através da emissão de um certificado de identidade do participante. A **revogação** de acesso faz-se removendo o participante do domínio. Como autoridade reguladora, o IVDP detém autoridade de aprovação sobre quem entra na rede.

### 2.2 On-chain vs. off-chain

A decisão sobre o que guardar no ledger e o que manter fora dele segue um princípio simples: **on-chain** ficam identificadores, hashes, métricas-chave e o registo de eventos; **off-chain** ficam ficheiros grandes e segredos comerciais, ancorados ao ledger por um hash que garante a sua integridade.

| Tipo de dado | On / Off-chain | Justificação |
|--------------|----------------|--------------|
| `batchId`, GPS, `harvestDate` | **On-chain** | Identidade e proveniência do lote; pequenos e precisam de imutabilidade. |
| Certificado PDF do IVDP | **Off-chain** (IPFS) | Ficheiro grande; só a referência (`ipfsCid`) fica no ledger. |
| Hash SHA-256 do certificado | **On-chain** (`certificationHash`) | Prova de integridade do PDF; permite verificar que o documento off-chain não foi alterado. |
| Logs de temperatura IoT (CSV) | **Off-chain** | Volume elevado de dados; impraticável e caro on-chain. |
| Temperatura min/máx por etapa | **On-chain** (resumo em `Event.details`) | Métrica-chave de qualidade; pequena e relevante para auditoria/recall. |
| Receitas de produção proprietárias | **Off-chain** | Segredo comercial; nunca deve sair do nó da Winery. |
| `bottleQR` + `history` (event log) | **On-chain** | Núcleo da rastreabilidade; tem de ser imutável e verificável pelo consumidor. |

Esta separação espelha-se diretamente no contrato: o campo `certificationHash` guarda o hash on-chain enquanto `ipfsCid` aponta para o PDF completo off-chain, garantindo simultaneamente leveza no ledger e prova de integridade.

### 2.3 Privacidade e visibilidade

Em DAML/Canton a visibilidade é controlada por `signatory` e `observer` em cada contrato, combinada com **privacidade por sub-transação**: um participante só recebe (e armazena) as partes da transação a que está autorizado.

O isolamento entre concorrentes é estrutural. O contrato `WineBatch` tem `signatory currentOwner` e `observer ivdp, retailer`. Uma adega que não seja nem signatory nem observer de um lote nunca recebe esse contrato no seu nó. Enquanto o lote está na Quinta, a Sandeman não o vê; só após um `TransferCustody` (em que a Sandeman passa a `currentOwner`) é que o lote aparece no seu nó. Como quintas concorrentes nunca partilham observers, nunca veem dados umas das outras.

O consumidor está igualmente protegido. A choice `VerifyProvenance` é **não-consumidora** (ler um QR não altera o ledger) e devolve um `ProvenanceSummary` que expõe apenas a origem, a data de vindima, a casta, o estado, o hash de certificação e os *labels* dos eventos. Ficam deliberadamente ocultos as notas de fermentação e envelhecimento, as temperaturas individuais de IoT e a informação comercial da logística.

## 3. Parte 2 — Mecanismo de consenso

### 3.1 Comparação dos mecanismos e justificação da escolha

| Mecanismo | Finalidade | Throughput / Latência | Energia | Adequação a rede permissionada |
|-----------|------------|------------------------|---------|-------------------------------|
| **PoW** | Probabilística (risco de *fork*) | Baixo (~7 tx/s), latência de minutos | Muito alta | Mau — desenhado para redes públicas sem confiança |
| **PoS** | Probabilística | Médio, latência de segundos | Baixa | Fraco — assume nós anónimos/abertos |
| **PoA / PBFT / IBFT** | Imediata / determinística | Alto (centenas a milhares tx/s), sub-segundo | Mínima | Excelente — validadores identificados |
| **BFT / CFT (Canton Domain)** | Imediata / determinística | Alto, latência baixa | Mínima | Excelente — modelo empresarial com identidades legais |

A distinção decisiva é entre **finalidade probabilística** e **finalidade determinística**. Em PoW/PoS, uma transação nunca é 100% definitiva — torna-se apenas cada vez mais improvável de reverter à medida que se acumulam blocos. Em PoA/BFT/CFT, assim que o consenso confirma, a transação é definitiva e irreversível, sem *forks*. Para certificação DOP e rastreabilidade legal, esta finalidade imediata é um requisito, não um luxo. Importa ainda distinguir tolerância a faltas: **CFT** (Crash-Fault-Tolerant) aguenta nós que falham por paragem; **BFT** (Byzantine-Fault-Tolerant) aguenta nós maliciosos que mentem, desde que menos de 1/3 dos validadores sejam corruptos.

Escolhemos o modelo do **Canton** (BFT/CFT) por quatro razões. As **identidades são conhecidas e legais** — Quinta, Sandeman, IVDP, etc. são entidades reais e autorizadas, pelo que não faz sentido gastar energia (PoW) para evitar ataques Sybil num ambiente onde já sabemos quem é quem. A **finalidade imediata é exigida** — uma certificação ou transferência de custódia não pode ficar "provavelmente confirmada". A **eficiência energética e o desempenho** — PoW seria caro e lento; o consórcio precisa de débito alto e latência baixa. E a **governação** — num consórcio, o IVDP/operador controla quem valida, algo incompatível com o conjunto aberto de validadores assumido por PoW/PoS.

### 3.2 O consenso no Canton

O DAML corre sobre o protocolo Canton. A rede divide-se em **Participant Nodes** (um por entidade) e um **Synchronization Domain** (o "nó de consenso"), composto por dois serviços. O **Sequencer** recebe e ordena todas as mensagens, entregando-as a todos os participantes pela mesma ordem total — é o coração do consenso. O **Mediator** coordena a fase de confirmação: recolhe as respostas de validação dos participantes envolvidos e emite o veredicto (aceite/rejeitado) da transação. O Canton não usa PoW nem PoS: o consenso resulta da ordenação do Sequencer (configurável como CFT ou BFT) combinada com o veredicto determinístico do Mediator, do que resulta finalidade imediata.

O percurso de uma **transferência de custódia** (por exemplo, da Sandeman para a LogisTrans) ilustra o processo. O nó da LogisTrans exerce `AcceptTransfer` e prepara a transação, dividindo-a em *views* (cada parte só vê o que lhe diz respeito). Envia um pedido de confirmação através do Sequencer, que o ordena e o entrega aos participantes envolvidos. Cada participante valida a sua *view* contra o modelo DAML (assinaturas, `ensure`, regras das choices) e responde ao Mediator. O Mediator recolhe as respostas e, se as autorizações necessárias estão presentes, emite um veredicto positivo, que é sequenciado. Ao receber o veredicto sequenciado, cada participante aplica a transação ao seu ledger local — e a partir desse instante a transferência é definitiva e irreversível em todos os nós.

A finalidade resulta, assim, de dois fatores combinados: o Sequencer dá uma ordem total imutável às mensagens (não há duas histórias possíveis, logo não há *forks*) e o Mediator emite um veredicto determinístico baseado em regras fixas, não numa corrida probabilística. Qualquer alteração futura ao lote é sempre uma nova transação com o seu próprio consenso — o histórico nunca é reescrito.

### 3.3 Configuração e evidência

O ficheiro `config/canton.conf` define um domínio (Sequencer + Mediator embebidos) e um participante, ambos com armazenamento em memória, suficiente para desenvolvimento. O arranque faz-se compilando os contratos com `daml build` e iniciando o Canton com `bin/canton --config config/canton.conf --bootstrap config/bootstrap.canton`. O script de bootstrap arranca o domínio e o participante, liga o participante ao domínio (`connect_local`), carrega o `.dar` compilado e confirma a saúde do sistema com `health.status`. Em seguida, corre-se o script `Tests.EndToEnd:testFullLifecycle` contra a Ledger API para criar o lote PW-2026-0042 e observar a transação a ser processada nos logs do Canton (timestamp, transaction ID e contrato ativo no Active Contract Set). Para a demonstração incluída neste relatório, a evidência foi recolhida com `daml start`, que arranca o mesmo Canton sandbox e executa automaticamente o script de inicialização (**Anexo D**), sendo complementada pelo output de `daml test` que confirma o processamento das transações (**Anexo E**).

### 3.4 Falha do nó de consenso

Se o Canton Domain cair a meio de uma transferência, a transação não atinge finalidade: sem o veredicto sequenciado do Mediator, o `AcceptTransfer` não é comprometido em nenhum participante. Não há estado corrompido nem parcial, porque o modelo é atómico — ou a transação inteira é confirmada, ou nada acontece; o lote permanece com o dono anterior. Quando o domínio volta, os participantes reconectam-se automaticamente e podem reprocessar transações pendentes. Em produção, este ponto único de falha evita-se com alta disponibilidade: um Sequencer CFT com base de dados replicada, ou um cluster BFT de vários sequenciadores. Em suma, a indisponibilidade do consenso afeta a *liveness* (a rede pára temporariamente de progredir), mas nunca a *safety* — nenhum registo errado ou irreversível é criado.

## 4. Parte 3 — Smart contracts

Todo o modelo está em `daml/WineBatch.daml`. Os excertos de código relevantes encontram-se no **Anexo C**; abaixo descrevemos cada decisão de design e o teste que a valida.

### 4.1 Modelo de dados (`WineBatch`)

O contrato `WineBatch` representa um lote como um facto ativo e imutável no ledger: cada mudança de estado arquiva o contrato antigo e cria um novo (modelo UTXO), de modo que o campo `history` é um registo append-only. Os tipos auxiliares `Origin` (GPS, quinta, região), `Event` (ator, timestamp, ação, detalhes) e `BatchStatus` (`Pending`, `Certified`, `Rejected`, `Recalled`) estruturam os dados. As validações são feitas com `ensure`, que em DAML desempenha o papel do `verify()` da Corda: exige que o `batchId` siga o formato `PW-YYYY-NNNN` e que a casta não seja vazia. A decisão de `signatory`/`observer` é central: o `currentOwner` é signatory (a parte responsável pelo estado atual autoriza-o e a obrigação de assinar acompanha o lote nas transferências), enquanto o IVDP e o retalhista são observers (têm de ver o lote, para supervisão regulatória e cumprimento de encomenda, mas não o podem alterar unilateralmente).

### 4.2 Transferência de custódia (propose/accept)

A transferência usa um padrão **propose/accept**, materializado em duas choices (`ProposeTransfer` no `WineBatch` e `AcceptTransfer`/`RejectTransfer` no `TransferProposal`). A razão é uma regra fundamental do DAML: o signatory de um contrato não pode unilateralmente adicionar uma nova parte como signatory, porque essa nova parte tem de autorizar ficar vinculada. Por isso o dono atual propõe a transferência e o novo dono aceita — é nesse momento que a autoridade do novo dono entra na transação. A proveniência fica ancorada no campo imutável `vineyard` e no log `history`, em vez de tornar a quinta uma co-signatária permanente. Ao aceitar, é criado um novo `WineBatch` com o novo `currentOwner` e um evento `TRANSFER` acrescentado ao histórico. Este fluxo é exercido em todas as transferências do teste `testFullLifecycle`.

### 4.3 Certificação pelo IVDP

A certificação segue três choices. A adega chama `RequestCertification` (que exige estado `Pending` e regista o pedido); o IVDP chama `IssueCertification`, que verifica o estado `Pending`, grava o hash on-chain e o `ipfsCid` off-chain, e transita o estado para `Certified`; em alternativa, o IVDP chama `RejectCertification`, que leva o lote ao estado terminal `Rejected`. Após a certificação, o lote não pode ser recertificado nem revertido a `Pending`. O caminho de rejeição é validado pelo teste `testRejectCertification`, que confirma que um lote rejeitado fica `Rejected` e que uma tentativa posterior de `IssueCertification` falha.

### 4.4 Verificação pelo consumidor

A choice `VerifyProvenance` é não-consumidora e devolve o `ProvenanceSummary` sanitizado descrito na Parte 1. Valida que o QR lido corresponde ao `bottleQR` do lote e expõe apenas os *labels* dos eventos do histórico (`map (\e -> e.action) history`), ocultando os detalhes sensíveis. É exercida no passo 8 de `testFullLifecycle`, que confirma que o consumidor vê o estado `Certified` e o `batchId` correto.

### 4.5 Recall

A choice `RecallBatch`, restrita ao IVDP, só pode ser exercida sobre um lote `Certified` e transita-o para o estado terminal `Recalled`. A partir desse momento, qualquer tentativa de transferência falha, porque `ProposeTransfer` verifica explicitamente que o estado não é `Recalled`. Este comportamento é validado pelo teste `testRecallBlocksTransfer`, que cria e certifica um lote, emite um recall e confirma que a transferência seguinte é rejeitada (`submitMultiMustFail`).

## 5. Parte 4 — Workflow completo (end-to-end)

O script `daml/Tests/EndToEnd.daml` (`testFullLifecycle`) percorre o ciclo de vida completo do lote **PW-2026-0042** em oito passos. (1) A Quinta do Vale cria o lote, que fica `PENDING`. (2) A Quinta transfere a custódia para a Sandeman Winery (propose + accept). (3) A Sandeman regista um evento de produção (fermentação e envelhecimento). (4) A Sandeman pede certificação ao IVDP. (5) O IVDP emite a certificação com hash e CID de IPFS, e o lote passa a `CERTIFIED`. (6) A Sandeman transfere para a LogisTrans em condições controladas (14-16 °C, Lisboa → Oslo). (7) A LogisTrans transfere para a ViniShop Oslo. (8) O consumidor verifica a proveniência via QR (`QR-NFC-88421`), obtendo a vista pública sanitizada com estado `CERTIFIED`. O script termina com asserções que confirmam o estado e o `batchId` finais.

Para além do caminho feliz, os cenários em `daml/Tests/Scenarios.daml` cobrem dois casos críticos: o recall que bloqueia transferências (lote PW-2026-0099) e a rejeição de certificação (lote PW-2026-0100). Todos os testes correm com `daml test`; o respetivo output encontra-se no **Anexo E**. A reprodução completa está documentada no `README.md` do repositório.

## 6. Reflexão crítica

A solução cumpre os objetivos de imutabilidade, autenticidade e privacidade, mas tem limitações que importa reconhecer. Primeiro, os **dados off-chain** (PDF do certificado, logs de IoT) dependem de armazenamento externo fiável: o ledger garante apenas o hash, pelo que a disponibilidade do documento original depende da robustez do IPFS ou do serviço de armazenamento escolhido. Segundo, o **ambiente de desenvolvimento** (Sandbox/Canton local com armazenamento em memória) não reproduz uma rede multi-nó geograficamente distribuída, com a latência e os modos de falha reais que isso acarreta. Terceiro, a **vista do consumidor** depende de o retalhista expor a choice `VerifyProvenance`, o que introduz um pressuposto de confiança no retalhista que merece discussão num cenário de produção. Quarto, a validação de `harvestDate` no passado não pode ser feita em `ensure` (que não lê o relógio do ledger) e tem de ser garantida no script/fluxo de criação.

Quanto à escolha de plataforma, o DAML revelou-se adequado a este caso pelo seu modelo declarativo e pela privacidade nativa por sub-transação, que tornam o isolamento entre concorrentes uma propriedade do contrato e não de código aplicacional. Uma implementação equivalente em Corda assentaria em estados UTXO e *Flows* imperativos para coordenar as várias partes, com a privacidade a ser gerida ao nível da troca ponto-a-ponto de transações; seria viável, mas exigiria mais código de orquestração para obter as mesmas garantias.

## 7. Uso de ferramentas de IA

Em conformidade com as regras da unidade curricular, que permitem e incentivam o uso de IA desde que devidamente declarado, utilizámos o assistente **Claude (Anthropic)** como ferramenta de apoio ao longo do trabalho. Discriminamos abaixo, de forma honesta, em que consistiu esse apoio e qual foi o nosso papel.

**Onde usámos a IA.** (1) *Configuração do ambiente* — seguimos, passo a passo, a orientação do Claude para instalar o Java (JDK 17) e o DAML SDK 2.10.4, criar e ligar o repositório GitHub e resolver erros de instalação no Windows. (2) *Contratos DAML* — o Claude gerou um esqueleto inicial do contrato `WineBatch` e dos tipos auxiliares, que revimos e adaptámos. (3) *Testes* — gerou os scripts `testFullLifecycle`, `testRejectCertification` e `testRecallBlocksTransfer`, que corremos com `daml test`. (4) *Relatório* — apoiou na estrutura e na redação a partir dos nossos documentos de trabalho. (5) *Conceitos* — esclareceu o modelo de consenso do Canton (Sequencer/Mediator, finalidade) e o modelo de autorização do DAML.

**O que compreendemos e validámos.** Um exemplo concreto de interação técnica foi a **transferência de custódia**: a primeira versão do contrato tornava o novo dono `signatory` diretamente, o que o Canton rejeita, porque uma nova parte tem de autorizar ficar vinculada. A partir dessa troca, compreendemos e adotámos o padrão **propose/accept** (`ProposeTransfer` + `AcceptTransfer`), que é a forma idiomática de resolver o problema em DAML. Corremos sempre os testes na nossa máquina para confirmar que tudo compila e passa (Anexo E), e revimos linha a linha o código submetido.

**Exemplos de prompts utilizados:** *"Implementa uma choice `TransferCustody` em DAML controlada pelo `currentOwner` que atualize o dono e acrescente um evento ao histórico"*; *"Estou a ter este erro de autorização no Canton ao transferir custódia — como corrijo?"*; *"Explica a diferença entre finalidade probabilística (PoW/PoS) e determinística (BFT/CFT) para um consórcio."*

Todas as decisões de design descritas neste relatório foram compreendidas por nós e são da nossa responsabilidade; conseguimos explicar qualquer parte do código submetido.

## 8. Conclusão

Construímos um modelo funcional de rastreabilidade do Vinho do Porto DOP numa blockchain permissionada com DAML/Canton. O contrato `WineBatch` e os contratos auxiliares implementam a criação do lote, a transferência de custódia por propose/accept, a certificação e rejeição pelo IVDP, o recall e a verificação sanitizada pelo consumidor, com validações e uma máquina de estados que impede transições inválidas. A arquitetura de rede garante privacidade entre concorrentes e supervisão regulatória, a escolha de consenso (BFT/CFT do Canton) assegura finalidade imediata, e o script end-to-end demonstra o ciclo de vida completo do lote PW-2026-0042, complementado por cenários de recall e rejeição. O resultado cumpre os objetivos de imutabilidade, autenticidade, transparência e auditabilidade. Como evolução futura, destacam-se a integração com armazenamento off-chain de produção, a captura automática de dados de IoT e a exposição da verificação ao consumidor através de uma aplicação móvel ligada ao QR/NFC.

## 9. Anexos

- **Anexo A** — Diagrama de topologia da rede (`docs/diagrams/`).
- **Anexo B** — Diagrama da máquina de estados do `WineBatch`.
- **Anexo C** — Excertos de código (`daml/WineBatch.daml`).
- **Anexo D** — Nó de consenso (Canton sandbox) arrancado via `daml start`: compilação do `.dar`, arranque do Canton, carregamento do pacote (`DAR upload succeeded`) e execução do script de inicialização que cria e processa o lote PW-2026-0042.

![Anexo D — Canton sandbox arrancado e transação inicial processada](screenshots/part2_no_consenso.png)

- **Anexo E** — Output de `daml test`: os três scripts (`testFullLifecycle`, `testRejectCertification`, `testRecallBlocksTransfer`) terminam com `ok`, confirmando o processamento das transações no ledger.

![Anexo E — Output dos testes daml test](screenshots/part2_testes.png)
