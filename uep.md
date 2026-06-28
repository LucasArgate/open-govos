# UEP — Universal Education Protocol

> **Status:** Expansão Planejada (visão). Síntese do brainstorm [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md).
> Documento de visão. Mecanismos são **hipóteses de projeto** ([Princípio P2](../principios.md)); biometria, integrações com INEP/MEC e automação pedagógica são **pontos a confirmar**, sensíveis à LGPD e ao ECA.

**Namespace:** `u.education` | **Base:** [Open USP](https://github.com/LucasArgate/open-usp) | **Transporte:** [Open UDP](https://github.com/LucasArgate/open-udp) | **Repo alvo:** [`open-uep`](../open-uep/)

---

## 1. Resumo

O **UEP** trata a escola como o **maior ambiente de processamento de dados humanos do Estado** e a transforma em **infraestrutura de desenvolvimento cognitivo contínuo** — para **alunos e professores**. Não é um "sistema de notas": é a engenharia cognitiva do [GovOS](README.md), e também a **sentinela social** que cruza educação com saúde ([UHP](../protocolos/uhp.md)) e bem-estar ([UWP](uwp.md)).

O professor sofre o mesmo *burnout* burocrático do médico; o UEP devolve o tempo do professor ao que é humano — tutoria e mentoria — automatizando o que é mecânico.

---

## 2. Escopo

| Responsabilidade | Fora do escopo |
| --- | --- |
| Gêmeo digital cognitivo do aluno (preditivo) | Substituir o professor (papel humano permanece central) |
| Detectar evasão, queda de rendimento, saúde oculta | Diagnóstico clínico (→ [UHP](../protocolos/uhp.md)) |
| Aliviar carga burocrática docente (agentes pedagógicos) | Decisão pedagógica de mérito (humano) |
| Auditoria de merenda (antifraude determinística) | Punição automática de aluno/escola |

---

## 3. Componentes

### 3.1 Gêmeo Digital do Aluno

Perfil preditivo que cruza, com consentimento e proteção reforçada (menores — ECA + LGPD):

- assiduidade e velocidade de aprendizado;
- **nutrição/renda** (via [UWP](uwp.md));
- **histórico clínico** (via [UHP](../protocolos/uhp.md)).

> **Saúde oculta:** uma criança rotulada "TDAH" pode simplesmente **não enxergar a lousa**. O UEP nota a cópia incorreta do quadro, verifica no PRI ([UHP](../protocolos/uhp.md)) que ela nunca passou por oftalmologista e, via [Liquecracia](liquecracia.md), avisa a mãe no gov.br e **agenda o exame** — sem esperar a criança desmaiar.

### 3.2 Agentes Pedagógicos (Teachers' API)

Agentes que leem a ementa e **geram provas, apoiam correção e fazem a chamada** — liberando o professor. Automação de chamada por biometria é **ponto a confirmar** (privacidade de menores, consentimento, proporcionalidade).

### 3.3 Auditoria de Merenda (motor antifraude)

Cruza **presença física real** (S1) com a **requisição de alimentos** da prefeitura. Se a prefeitura pede insumo para 5.000 alunos mas há 3.000 presentes, o **Ledger** ([L4](../protocolos/leis-imutaveis.md)) sinaliza o superfaturamento na hora. *Hipótese de impacto:* economia reinvestida (ex.: bônus docente) — **a confirmar**.

---

## 4. A escola como sentinela social

```mermaid
flowchart LR
  UEP[UEP — faltas + queda de nota] --> UWP[UWP — verifica renda/feira]
  UWP --> UGP[UGP — risco de fome/evasão]
  UEP --> UHP[UHP — saúde oculta no PRI]
  UGP --> Acao[(Ação integrada<br/>CRAS + ACS + agenda)]
```

Queda de nota + faltas não é "preguiça": pode ser **desnutrição, crise doméstica ou problema clínico não diagnosticado**. O UEP intercepta o sinal e aciona presença integrada (ver simbiose no [GovOS §4](README.md)).

---

## 5. Salvaguardas (obrigatórias)

- **Proteção reforçada de menores:** ECA + LGPD (dado de criança/adolescente exige cuidado máximo).
- **Não estigmatizar:** o gêmeo digital apoia intervenção de cuidado, **nunca** ranking punitivo de aluno/escola.
- **Determinismo na auditoria:** o motor antifraude usa regras auditáveis, não inferência opaca.
- **Humano no centro:** decisões pedagógicas de mérito permanecem com o professor.

---

## 6. Relação com USP/UDP

- Esfera `u.education`: execução/auditoria e transporte de dados via [USP](../protocolos/usp.md); entrega física (ex.: merenda, material) via [UDP](../protocolos/udp.md); identidade/consentimento via [camada compartilhada](liquecracia.md).

---

## 7. Pontos a confirmar

- Base legal e proporcionalidade de biometria escolar e cruzamento INEP/MEC × PRI (LGPD, ECA).
- Limites éticos do "gêmeo digital" preditivo de menores.
- Governança de agentes pedagógicos (transparência para professores e famílias).

---

## 8. Referências

- Brainstorm-fonte: [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md)
- [GovOS](README.md) · [Liquecracia / Matriz DSS](liquecracia.md) · [Leis Imutáveis](../protocolos/leis-imutaveis.md)
- Lei nº 8.069/1990 (ECA) · Lei nº 13.709/2018 (LGPD).
- [UWP](uwp.md) · [UHP](../protocolos/uhp.md) · [UGP](ugp.md) · [USP](../protocolos/usp.md) · [UDP](../protocolos/udp.md)

---

*UEP v0.1 — visão de expansão. Especificação técnica posterior, herdando a estrutura do UHP.*
