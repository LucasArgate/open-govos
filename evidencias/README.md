# Evidências, Referências e Alinhamento Institucional — GovOS & Holarquia `u.*`

> **Propósito:** Diretório vivo de evidências externas, alinhamentos de Estado, convergências técnicas da indústria e validações empíricas/acadêmicas que sustentam a relevância e a arquitetura do **GovOS** (`UGP`, `UHP`, `UWP`, `UEP`) e da base aberta **Open USP** (`u.service`) + **Open UDP** (`u.delivery`).
>
> **Regra de Rigor ([Princípio P2](../README.md) — Escrever para Cientistas):** Cada registro declara explicitamente o seu **Nível de Evidência**. Pronunciamentos de Estado, tendências de indústria e casos externos comprovam **relevância pública e alinhamento de agenda** — jamais substituem **validação empírica medida em campo** (Nível C).

---

## Taxonomia de Evidências

| Nível | Categoria | O que comprova | Exemplos |
| :---: | :--- | :--- | :--- |
| **A** | **Alinhamento de Estado & Geopolítica** | Relevância pública, aderência à agenda nacional/multilateral e legitimidade institucional do problema. | Discursos oficiais em cúpulas (G20, ONU), políticas ministeriais (SUS/OCI), marcos regulatórios e leis. |
| **B** | **Convergência Técnica & Padrões** | Que a arquitetura converge com padrões abertos globais da indústria e não é um silo isolado. | WebMCP (Chrome), MCP, HL7 FHIR, OpenEHR, RFC 8693, FIDO2/gov.br, UCP. |
| **C** | **Evidência Empírica & Campo** | Resultados medidos em produção, pilotos controlados e provas de conceito. | POC UHP (Vale do Rio Doce/Vale do Aço), benchmarks de latência/custo, testes de conflito. |
| **D** | **Validação Acadêmica & Científica** | Rigor teórico, revisão por pares, orientação doutoral e aderência ética. | Pareceres acadêmicos (ex.: FCM/Unicamp), aprovação CEP, literatura de base (Koestler, Kahneman, Ogburn). |

---

## Índice Mestre

| ID | Data | Nível | Título / Evento | Esferas `u.*` Impactadas | Ficha | Status |
| :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| **EV-001** | 2026-12-14 | **A** | Discurso da Presidência do Brasil no G20 (Miami) — *"Crescimento e Desregulamentação"* | `GovOS`, `UGP`, `UHP`, `UWP`, `UEP`, `USP`, `UDP`, `u.core` | [EV-001](EV-001-g20-miami-2026-alinhamento-estado.md) | Catalogada |
| **EV-002** | *A mapear* | **B** | *Reservado: WebMCP (Chrome 149) & transição declarativa para agentes* | `USP`, `UDP` | — | Pendente |
| **EV-003** | *A mapear* | **A** | *Reservado: Convergência SUS 2026 (AgSUS, ATE, Modelo OCI)* | `UHP`, `GovOS` | — | Pendente |
| **EV-004** | *A mapear* | **A/B** | *Reservado: Controle estatal sobre pesos de IA (caso Claude Fable 5, jun/2026)* | `USP`, `GovOS`, `UGP` | — | Pendente |
| **EV-005** | *A mapear* | **A** | *Reservado: Marco Regulatório de IA no Brasil / PBIA & Soberania Digital* | `GovOS`, `UGP`, `USP` | — | Pendente |

---

## Como Adicionar uma Nova Evidência

1. Crie um arquivo seguindo o padrão `EV-XXX-slug-curto.md` nesta pasta.
2. Classifique honestamente o **Nível de Evidência (`A`, `B`, `C` ou `D`)** e explicite o **limite metodológico (P2)**.
3. Sempre priorize a **fonte primária oficial** (diário oficial, discurso oficial, RFC, spec, paper, relatório de piloto) e use recortes de mídia/vídeo apenas como registro complementar.
4. Registre a nova entrada na tabela **Índice Mestre** acima.

### Template (`EV-XXX-slug.md`)

```markdown
# EV-XXX — [Categoria]: [Título curto]

- **Nível de Evidência:** `Nível [A|B|C|D] — [Nome da categoria]`
- **Data:** AAAA-MM-DD
- **Origem / Instituição:** [Órgão, fórum, consórcio, piloto ou periódico]
- **Esferas `u.*` Impactadas:** `GovOS`, `UGP`, `UHP`, `UWP`, `UEP`, `USP`, `UDP`, `u.core`
- **Status:** Catalogada

---

## 1. Fontes
- **Fonte Primária:** [Citação completa + URL]
- **Registro Complementar (opcional):** [Vídeo, reportagem, repositório ou anexo]

## 2. Fato ou Trecho Literal
> "[Citação literal ou dado medido]"

## 3. Matriz de Alinhamento com a Holarquia `u.*`
| Eixo / Evidência | Resposta na Arquitetura `u.*` |
| :--- | :--- |
| ... | ... |

## 4. Limite Metodológico (Princípio P2)
[Explicitar o que esta evidência comprova e o que permanece como hipótese de projeto.]

## 5. Referência Formal (ABNT)
> ...
```
