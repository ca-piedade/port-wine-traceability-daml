# Parte 1 — Arquitetura de Nós e Rede (5 valores)

> Rascunho. Plataforma: **DAML (Canton)**. Caso de uso: rastreabilidade do Vinho do
> Porto DOP numa blockchain permissionada.

## Tarefa 1.1 — Topologia e tipos de nós (2 val.)

### Nós do consórcio

| Entidade | Papel na cadeia | Tipo de nó (Canton) | Visibilidade |
|----------|-----------------|---------------------|--------------|
| **Quinta do Vale** | Cria o lote; regista vindima + GPS | Participant Node | Os seus próprios contratos (signatory vineyard) |
| **Sandeman Winery** | Produção, envelhecimento, engarrafamento | Participant Node | Lotes à sua custódia (currentOwner) |
| **IVDP** | Emite certificação DOC; regulador | Participant Node (Certifier) | Todos os lotes (observer) — visão parcial |
| **LogisTrans** | Transporte internacional; logs de temperatura | Participant Node | Lotes em trânsito (custódia temporária) |
| **ViniShop Oslo** | Retalhista; disponibiliza verificação QR | Participant Node | Lotes recebidos (observer retailer) |
| **Consumidor Final** | Verifica autenticidade via QR Code | — (acede via retalhista) | Vista pública sanitizada (`ProvenanceSummary`) |
| **Canton Domain** | Ordenação + consenso (Sequencer + Mediator) | Domain Node | Metadados de transação, não os payloads privados |

### Topologia (ASCII — substituir por diagrama draw.io em `docs/diagrams/`)

```
                         ┌─────────────────────────────┐
                         │        CANTON DOMAIN         │
                         │  Sequencer  +  Mediator      │  ← consenso/ordenação
                         └──────────────┬──────────────┘
            ┌───────────────┬───────────┼───────────┬───────────────┐
            │               │           │           │               │
      ┌─────┴─────┐  ┌──────┴────┐ ┌────┴────┐ ┌────┴─────┐  ┌──────┴──────┐
      │  Quinta   │  │ Sandeman  │ │  IVDP   │ │LogisTrans│  │ ViniShop    │
      │ do Vale   │  │  Winery   │ │(certif.)│ │ (distrib)│  │   Oslo      │
      └───────────┘  └───────────┘ └─────────┘ └──────────┘  └──────┬──────┘
                                                                     │ QR
                                                              ┌──────┴──────┐
                                                              │ Consumidor  │
                                                              │ (read-only) │
                                                              └─────────────┘
```

Cada participante corre o seu próprio **Participant Node** e liga-se ao **Canton
Domain**, que faz a ordenação e a finalidade das transações. Não há ligações
ponto-a-ponto diretas a expor dados — a privacidade é por sub-transação (cada nó só
recebe as partes da transação a que tem direito).

### Justificação: permissionada vs. pública

Rede **permissionada** porque (1) **privacidade entre concorrentes** — Quinta e
Sandeman não podem ver os contratos um do outro; (2) **requisitos regulatórios** — o
IVDP precisa de identidades conhecidas e auditáveis, incompatível com pseudonimato
público; (3) **auditabilidade** — todos os participantes têm identidade legal,
essencial para conformidade DOP. Uma rede pública (Ethereum) exporia dados comerciais
e não daria controlo de admissão.

### Onboarding / revogação

Novos participantes são admitidos pelo **operador do Canton Domain** (consórcio,
liderado pelo IVDP) através da emissão de um certificado de identidade do
participante. A revogação de acesso é feita removendo o participante do domínio. O
IVDP, como autoridade reguladora, tem autoridade de aprovação sobre quem entra na rede
do Vinho do Porto.

## Tarefa 1.2 — On-chain vs. Off-chain (1.5 val.)

| Tipo de Dado | On / Off-Chain | Justificação |
|--------------|----------------|--------------|
| `batchId`, GPS, `harvestDate` | **On-chain** | Identidade e proveniência do lote; pequenos e precisam de imutabilidade. |
| Certificado PDF do IVDP | **Off-chain** (IPFS) | Ficheiro grande; só a referência (`ipfsCid`) precisa de estar no ledger. |
| Hash SHA-256 do certificado | **On-chain** (`certificationHash`) | Prova de integridade do PDF; permite verificar que o documento off-chain não foi alterado. |
| Logs de temperatura IoT (raw CSV) | **Off-chain** | Volume elevado de dados; impraticável e caro on-chain. |
| Temperatura min/máx por etapa | **On-chain** (resumo em `Event.details`) | Métrica-chave de qualidade; pequena e relevante para auditoria/recall. |
| Receitas de produção proprietárias | **Off-chain** | Segredo comercial; nunca deve sair do nó da Winery. |
| `bottleQR` + `history` (event log) | **On-chain** | Núcleo da rastreabilidade; tem de ser imutável e verificável pelo consumidor. |

Princípio: **on-chain** = identificadores, hashes, métricas-chave e o log de eventos;
**off-chain** = ficheiros grandes e segredos comerciais, ancorados ao ledger por hash.

## Tarefa 1.3 — Privacidade e Visibilidade (1.5 val.)

Em **DAML/Canton** a visibilidade é controlada por `signatory` e `observer` em cada
contrato, com **privacidade por sub-transação**: um participante só recebe (e
armazena) as partes da transação a que está autorizado.

- **Concorrentes isolados:** o contrato `WineBatch` da Quinta tem `signatory
  currentOwner, vineyard` e `observer ivdp, retailer`. A **Sandeman Winery não é
  signatory nem observer** de um lote que ainda esteja na Quinta, logo o nó da
  Sandeman nunca recebe esse contrato. Só quando há `TransferCustody` é que a Sandeman
  passa a `currentOwner` e, a partir daí, vê o lote. Quintas concorrentes nunca
  partilham observers, portanto não vêem dados uma da outra.
- **Consumidor protegido:** a choice `VerifyProvenance` é `nonconsuming` e devolve um
  `ProvenanceSummary` que expõe apenas `origin`, `harvestDate`, `grapeVariety`,
  `status`, `certificationHash` e os **labels** dos eventos. **Ficam ocultos:** notas
  de fermentação/envelhecimento, temperaturas individuais IoT e informação comercial
  da logística.
