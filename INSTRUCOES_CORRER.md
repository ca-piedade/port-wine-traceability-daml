# Instruções para correr o projeto

O projeto está todo no GitHub: relatório, código DAML, configuração do Canton e diagramas.
Para correres na tua máquina precisas do **DAML SDK 2.10.4** instalado
(o `daml.yaml` do projeto fixa esta versão; o `daml build` descarrega-a automaticamente).

## 1. Obter o projeto

**Primeira vez (clonar):**

```powershell
git clone https://github.com/ca-piedade/port-wine-traceability-daml.git
cd port-wine-traceability-daml
```

**Se já tens a pasta (atualizar):**

```powershell
cd port-wine-traceability-daml
git pull
```

## 2. Verificar que tens o DAML

```powershell
daml version
```

Deve mostrar a versão `2.10.4`. Se disser que `daml` não é reconhecido, falta instalar o SDK.

## 3. Compilar e correr os testes

```powershell
daml build
daml test
```

O `daml test` corre o ciclo de vida completo do lote `PW-2026-0042` (`testFullLifecycle`)
e os cenários de **recall** (`testRecallBlocksTransfer`) e **rejeição**
(`testRejectCertification`). Devem passar todos.

## 4. (Opcional) Arrancar o nó Canton — para as screenshots da Parte 2

```powershell
daml build
bin\canton --config config\canton.conf --bootstrap config\bootstrap.canton
```

Dentro da consola Canton, confirmar a saúde com `health.status` (Evidência 1) e, noutra
janela, correr o script de teste para ver a transação nos logs (Evidência 2).

---

## O que ainda falta (antes da entrega — 9 de julho)

- [ ] **Declaração de uso de IA** — completar a secção 7 (trecho `[A completar pela equipa: ...]`):
      indicar o que modificámos e dar 1-2 exemplos de prompts
- [ ] **Screenshots da Parte 2** (Anexo D): `health.status` + log da transação no Canton
- [ ] **Output dos testes** (Anexo E): colar o resultado de `daml test`
- [ ] **Inserir os diagramas** (Anexos A e B) no relatório final
      (`docs/diagrams/topologia_rede.svg` e `maquina_estados.svg`)
- [ ] Regenerar o `docs/relatorio.pdf` depois de tudo preenchido

## Estrutura do repositório

```
porto-wine-traceability/
├── daml/
│   ├── WineBatch.daml          # contratos (Parte 3)
│   └── Tests/
│       ├── EndToEnd.daml       # ciclo completo PW-2026-0042 (Parte 4)
│       └── Scenarios.daml      # recall + rejeição
├── config/
│   ├── canton.conf             # configuração do nó de consenso (Parte 2)
│   └── bootstrap.canton
├── docs/
│   ├── part1_network.md        # Parte 1
│   ├── part2_consensus.md      # Parte 2
│   ├── relatorio.md            # relatório (fonte)
│   ├── relatorio.pdf           # relatório (PDF)
│   └── diagrams/               # Anexos A e B (SVG)
└── README.md
```
