# Parte 2 — Mecanismo de Consenso (4 valores)

> Plataforma: **DAML / Canton**. Caso de uso: rastreabilidade do Vinho do Porto DOP
> numa blockchain permissionada. Liga-se à [Parte 1](part1_network.md).

---

## Tarefa 2.1 — Escolha e Justificação do Mecanismo (2 val.)

### 2.1.1 Comparação dos mecanismos de consenso

| Mecanismo | Como funciona | Finalidade | Throughput / Latência | Energia | Adequação a rede permissionada |
|-----------|---------------|------------|------------------------|---------|-------------------------------|
| **PoW** (Proof of Work) | Nós competem a resolver um puzzle criptográfico; o vencedor propõe o bloco | **Probabilística** (espera-se por confirmações; risco de *fork*) | Baixo (ex.: ~7 tx/s no Bitcoin), latência de minutos | **Muito alta** | ❌ Mau — desenhado para redes públicas sem confiança |
| **PoS** (Proof of Stake) | O direito de propor blocos é proporcional à participação (*stake*) | **Probabilística** (alguns híbridos dão quase-finalidade) | Médio, latência de segundos a minutos | Baixa | ❌ Fraco — continua a assumir nós anónimos/abertos |
| **PoA / PBFT / IBFT** (Proof of Authority / Byzantine Fault Tolerant) | Conjunto **conhecido** de validadores autorizados vota; basta maioria (≥2/3) para confirmar | **Imediata / determinística** | Alto (centenas a milhares de tx/s), latência sub-segundo | **Mínima** | ✅ Excelente — pensado para validadores identificados |
| **BFT / CFT** (Corda Notary / **Canton Domain**) | Serviço de ordenação de transações de nível empresarial; tolera falhas bizantinas (BFT) ou apenas *crash* (CFT) | **Imediata / determinística** | Alto, latência baixa | **Mínima** | ✅ Excelente — modelo empresarial com identidades legais |

**Conceitos-chave para a defesa oral:**

- *Finalidade probabilística* (PoW/PoS): uma transação **nunca** é 100 % definitiva — só
  fica *cada vez mais improvável* de ser revertida à medida que se acumulam blocos.
- *Finalidade determinística* (PoA/BFT/CFT): assim que o consenso confirma, a transação
  é **definitiva e irreversível** — não há *forks*. É isto que queremos para certificação
  DOP e rastreabilidade legal.
- *Tolerância a faltas*: **CFT** (Crash-Fault-Tolerant) aguenta nós que "morrem"; **BFT**
  (Byzantine-Fault-Tolerant) aguenta nós **maliciosos** que mentem, desde que < 1/3 dos
  validadores sejam corruptos.

### 2.1.2 O mecanismo do Canton (a nossa plataforma)

O DAML corre sobre o protocolo **Canton**. A rede divide-se em **Participant Nodes**
(um por entidade do consórcio) e um **Synchronization Domain** (o "nó de consenso"),
composto por dois serviços:

- **Sequencer** — recebe e **ordena** todas as mensagens, entregando-as a todos os
  participantes pela mesma ordem (ordem total). É o coração do consenso/ordenação.
- **Mediator** — coordena a fase de confirmação: recolhe as respostas de validação dos
  participantes envolvidos e emite o **veredicto** (aceite/rejeitado) da transação.

O Canton **não usa PoW nem PoS**. O consenso é dado pela ordenação do Sequencer
(configurável como **CFT** — ex.: sequencer com base de dados em alta disponibilidade —
ou **BFT** — cluster de sequenciadores que tolera nós maliciosos) combinada com o
veredicto determinístico do Mediator. Resultado: **finalidade imediata**.

### 2.1.3 Passo-a-passo durante uma Transferência de Custódia

Exemplo: a Sandeman Winery transfere um lote para a LogisTrans (`ProposeTransfer` +
`AcceptTransfer` no nosso contrato `WineBatch`):

1. **Submissão** — o Participant Node da LogisTrans exerce `AcceptTransfer`. O nó
   prepara a transação (arquivar a proposta, criar o novo `WineBatch`) e divide-a em
   *views* (cada parte só vê o que lhe diz respeito — privacidade por sub-transação).
2. **Pedido de confirmação** — o nó envia um *confirmation request* através do
   **Sequencer**, que o **ordena** e o entrega aos participantes envolvidos (LogisTrans,
   Sandeman, e os observers relevantes).
3. **Validação** — cada participante valida a sua *view* contra o modelo DAML (assinaturas,
   `ensure`, regras das choices) e envia uma **confirmation response** ao Mediator.
4. **Veredicto** — o **Mediator** recolhe as respostas; se as autorizações necessárias
   estão presentes dentro do prazo, emite um **veredicto positivo**, que é **sequenciado**.
5. **Commit / Finalidade** — ao receber o veredicto sequenciado, cada participante aplica
   a transação ao seu *ledger* local. A partir deste instante a transferência é
   **definitiva e irreversível** — o lote pertence agora à LogisTrans em todos os nós.

### 2.1.4 Porquê PoA/BFT e não PoW/PoS para este consórcio

1. **Identidades conhecidas e legais** — Quinta, Sandeman, IVDP, etc. são entidades reais
   e autorizadas. Não precisamos de gastar energia (PoW) para evitar *Sybil attacks* num
   ambiente onde já sabemos quem é quem.
2. **Finalidade imediata exigida** — uma certificação DOP ou uma transferência de custódia
   **não pode** ficar "provavelmente confirmada". Tem de ser definitiva no momento — o que
   só PoA/BFT/CFT garante.
3. **Eficiência energética e desempenho** — PoW seria absurdamente caro e lento; um
   consórcio de vinho precisa de débito alto e latência baixa, não de mineração.
4. **Governação** — num consórcio, o IVDP/operador controla quem valida. PoS/PoW assumem
   um conjunto aberto de validadores, incompatível com o controlo regulatório do IVDP.

### 2.1.5 Como o consenso garante a finalidade

A finalidade resulta de dois fatores combinados: (1) o **Sequencer** dá uma **ordem total**
imutável às mensagens — não há duas histórias possíveis, logo não há *forks*; e (2) o
**Mediator** emite um **veredicto determinístico** baseado em regras fixas (as autorizações
do modelo DAML), não numa "corrida" probabilística. Assim que o veredicto positivo é
sequenciado, a transação está **comprometida em todos os nós** e **não pode ser revertida**.
Qualquer alteração futura ao lote (nova transferência, recall) é sempre uma **nova
transação** com o seu próprio consenso — o registo histórico (`history`) nunca é reescrito.

---

## Tarefa 2.2 — Configuração do Nó de Consenso (2 val.)

> Objetivo: arrancar o nó de consenso (Canton Domain) em ambiente de desenvolvimento,
> processar uma transação de teste e documentar a evidência.

### 2.2.1 Ficheiro de configuração

O ficheiro [`../config/canton.conf`](../config/canton.conf) define **um domínio**
(Sequencer + Mediator embebidos) e **um participante**, ambos com armazenamento em
memória (suficiente para desenvolvimento). Resumo:

```hocon
canton {
  participants {
    participant1 {
      storage.type = memory
      ledger-api.port = 5011
      admin-api.port  = 5012
    }
  }
  domains {
    winedomain {
      storage.type = memory
      public-api.port = 5018   # endpoint do Sequencer
      admin-api.port  = 5019
    }
  }
}
```

### 2.2.2 Comandos para arrancar

Com o DAML SDK instalado e o **Canton** descarregado
(https://docs.daml.com/canton/usermanual/installation.html — usar a versão
correspondente ao SDK), na pasta do projeto:

```bash
# 1. Compilar os contratos -> ficheiro .dar
daml build

# 2. Arrancar o Canton (consenso) com a nossa config E o bootstrap de uma vez
bin/canton --config config/canton.conf --bootstrap config/bootstrap.canton
```

> `--config` (ou `-c`) carrega a configuração; `--bootstrap` corre o script de arranque
> automaticamente. Em alternativa, arrancar só com `bin/canton -c config/canton.conf` e
> colar os comandos manualmente na **consola Canton** (ver [`../config/bootstrap.canton`](../config/bootstrap.canton)):

```scala
// Arrancar o domínio (Sequencer + Mediator) e o participante
winedomain.start()
participant1.start()

// Ligar o participante ao domínio de consenso
participant1.domains.connect_local(winedomain)

// Carregar os contratos compilados
participant1.dars.upload("./.daml/dist/porto-wine-traceability-0.1.0.dar")

// Confirmar que está tudo ligado e saudável
health.status
```

> 📸 **Screenshot a incluir no relatório (Evidência 1):** o resultado de `health.status`
> a mostrar `winedomain` e `participant1` como *running/connected*.

### 2.2.3 Transação de teste + evidência nos logs

Para mostrar o consenso a funcionar, criar um `WineBatch` (passo 1 do ciclo de vida):

```bash
# Numa segunda janela, correr o script de teste (que cria o lote PW-2026-0042)
daml script \
  --dar .daml/dist/porto-wine-traceability-0.1.0.dar \
  --script-name Tests.EndToEnd:testFullLifecycle \
  --ledger-host localhost --ledger-port 5011
```

Nos logs do Canton (ou via `participant1.ledger_api.completions`) deve aparecer a
transação processada. **Evidência a documentar no relatório:**

| Campo | Onde aparece | Exemplo |
|-------|--------------|---------|
| **Timestamp** | Log do domínio / *record time* | `2026-07-01T18:24:05.123Z` |
| **Transaction ID / Update ID** | Resposta da Ledger API | `1220a3f8bc9d...` |
| **Estado final** | Contrato ativo no *Active Contract Set* | `WineBatch` com `status = PENDING` |

> 📸 **Screenshot a incluir no relatório (Evidência 2):** o log do Canton com a linha da
> transação confirmada (timestamp + ID), e o contrato `WineBatch` ativo (ex.:
> `participant1.ledger_api.acs.of_all()`).

### 2.2.4 O que acontece se o nó de consenso ficar indisponível

Se o **Canton Domain (Sequencer/Mediator) cair** a meio de uma transferência de custódia:

- A transação **não atinge finalidade** — sem o veredicto sequenciado do Mediator, o
  `AcceptTransfer` **não é comprometido** em nenhum participante. Fica pendente/falha.
- **Não há estado corrompido nem parcial** — o modelo é atómico: ou a transação inteira
  é confirmada, ou nada acontece. O lote permanece com o **dono anterior** até o consenso
  voltar e a transação ser reenviada.
- **Recuperação** — quando o domínio volta, os participantes **reconectam-se**
  automaticamente (`connect_local`/reconnect) e podem reprocessar transações pendentes.
- **Em produção** evita-se este ponto único de falha com **alta disponibilidade**: um
  Sequencer CFT com base de dados replicada, ou um **cluster BFT** de vários
  sequenciadores (tolera a falha/corrupção de uma minoria de nós).

**Conclusão:** a indisponibilidade do consenso afeta a *liveness* (a rede pára de
progredir temporariamente), mas **nunca a *safety*** — nenhum registo errado ou
irreversível é criado.

---

## Mapeamento à grelha de avaliação

| Critério (grelha) | Onde está |
|-------------------|-----------|
| 2.1 Comparação PoW/PoS/PoA/BFT — escolha fundamentada (2,0) | §2.1.1 a §2.1.5 |
| 2.2 Nó de consenso arrancado, transação confirmada nos logs (2,0) | §2.2.1 a §2.2.4 + 2 screenshots |

> ⚠️ **Falta capturar (quando correrem na vossa máquina):** as 2 screenshots
> (`health.status` e o log da transação). O texto e a configuração já estão prontos;
> só é preciso colar as imagens no relatório final.
