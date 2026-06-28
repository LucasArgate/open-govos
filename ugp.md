# UGP — Universal Governance Protocol

> **Status:** Expansão Planejada (visão). Síntese do brainstorm [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md).
> Documento de visão, não especificação fechada. Mecanismos e gatilhos são **hipóteses de projeto** ([Princípio P2](../principios.md)); integrações a bases do Estado são **pontos a confirmar**, sujeitos a base legal específica.

**Namespace:** `u.gov` | **Base:** [Open USP](https://github.com/LucasArgate/open-usp) (`u.service`) | **Transporte:** [Open UDP](https://github.com/LucasArgate/open-udp) (`u.delivery`) | **Repo alvo:** [`open-ugp`](../open-ugp/)

---

## 1. Resumo

O **UGP** é o **protocolo raiz** do [GovOS](README.md): transforma a **Constituição em código executável**. O Brasil tem uma das constituições mais avançadas do mundo, mas sua execução depende de burocracia humana — o que abre espaço para fricção, atraso e uso de direitos como moeda de troca política. O UGP propõe que **direitos com gatilho objetivo** sejam executados como **máquina de estado determinística**, com trilha imutável.

O UGP não substitui o legislativo nem o judiciário: ele **executa o que já é lei** quando as condições são objetivas e verificáveis, e **escala para humanos** (Sistema 3 / Human-in-the-Loop) quando há ambiguidade.

---

## 2. Escopo

| Responsabilidade | Fora do escopo |
| --- | --- |
| Executar direitos de gatilho objetivo (ex.: benefício social ao cruzar limiar de renda) | Interpretar ambiguidade jurídica (→ humano / Sistema 3 / HITL) |
| Orquestrar os protocolos irmãos (UHP, UWP, UEP) | Percepção clínica (→ UHP) ou pedagógica (→ UEP) |
| Manter a trilha imutável de cada ato do Estado (L4) | Substituir legislativo/judiciário |
| Garantir a **Supremacia do Direito** (generalização de L1) | Decisões discricionárias de política pública |

---

## 3. A Constituição como Smart Contract Determinístico

Se a lei diz *"toda criança abaixo da linha da pobreza tem direito à alimentação e assistência"*, isso **não deveria ser um formulário** que a mãe preenche no CRAS — deveria ser **execução automática** quando a condição é objetiva.

```mermaid
flowchart LR
  Sinal[Sinal objetivo<br/>renda cai abaixo do limite] --> Gate{Gatilho<br/>constitucional?}
  Gate -- sim, condições claras --> Exec[Execução determinística<br/>benefício na carteira digital]
  Gate -- ambíguo --> S3[Escala humana<br/>Sistema 3 · HITL]
  Exec --> Ledger[(Ledger imutável L4)]
  S3 --> Ledger
```

- **Fonte da evolução (motor de benefícios):** o UGP cruza, em background, bases do Tesouro, Receita e cartórios (**pontos a confirmar**, com base legal por fluxo). Detectado o gatilho, o contrato aciona o benefício (ex.: Bolsa Família, Auxílio-Gás) **na fonte** — sem fila, sem papel.
- **Antifraude político:** a Constituição é garantida pela matemática, reduzindo o uso de benefícios como barganha eleitoral (coerente com [P1 — Imparcialidade](../principios.md)).

> **Salvaguarda obrigatória:** automação só se aplica a **direitos de condição objetiva e verificável**. Tudo que envolve juízo de valor permanece humano. A automação **expande** acesso a direito; nunca **restringe** sem decisão humana auditável.

---

## 4. Leis herdadas (do UHP para o GovOS)

| Lei | No UGP |
| --- | --- |
| **L1 Supremacia do Cuidado → do Direito** | Burocracia nunca impede o exercício de um direito constitucional |
| **L2 Equidade Algorítmica** | Execução cega a status político/comercial/socioeconômico |
| **L3 Soberania do Dado** | Cidadão dono; consentimento criptográfico ([Liquecracia](liquecracia.md)) |
| **L4 Transparência Determinística** | Todo ato do Estado gera registro append-only |
| **L5 Resiliência Distribuída** | Execução de direito continua offline-first na borda |

Ver [Leis Imutáveis](../protocolos/leis-imutaveis.md).

---

## 5. Papel de orquestrador

O UGP é o **maestro** que conecta sensores e atuadores dos demais protocolos (ver exemplo de simbiose no [GovOS §4](README.md)):

- Recebe sinais do **UWP** (vulnerabilidade), **UEP** (faltas/notas) e **UHP** (saúde).
- Dispara **Entidades Acionáveis** ([liquecracia.md §4](liquecracia.md)) — cesta emergencial, insulina via logística, mensagem humanizada.
- Audita a **conversão de política em resultado** via [Matriz DSS](liquecracia.md).

---

## 6. Relação com USP/UDP e demais protocolos

- **Esfera de serviços:** UGP é um hólon da holarquia universal (`u.gov`), que reutiliza o [USP](../protocolos/usp.md) (`u.service`) para **descobrir, cotar e reservar serviços** governamentais; a execução/auditoria determinística vem do campo comum `u.core`.
- **Transporte:** estado trafega via [UDP](../protocolos/udp.md).
- **Identidade/consentimento:** [camada compartilhada](liquecracia.md) (gov.br + Liquecracia).

---

## 7. Pontos a confirmar (antes de implementação)

- Base legal de cada cruzamento (Tesouro, Receita, eSocial, CadÚnico) — LGPD art. 7º/11.
- Limites do que é "gatilho objetivo" vs. juízo discricionário (parecer jurídico).
- Governança de quem pode registrar uma *skill* de execução de direito.

---

## 8. Referências

- Brainstorm-fonte: [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md)
- [GovOS](README.md) · [Liquecracia / camada compartilhada](liquecracia.md) · [Leis Imutáveis](../protocolos/leis-imutaveis.md)
- Constituição Federal de 1988 (direitos sociais, art. 6º).
- Lei nº 13.709/2018 (LGPD).
- [USP](../protocolos/usp.md) · [UDP](../protocolos/udp.md)

---

*UGP v0.1 — visão de expansão. Especificação técnica posterior, herdando a estrutura do UHP.*
