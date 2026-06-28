# UWP — Universal Welfare Protocol

> **Status:** Expansão Planejada (visão). Síntese do brainstorm [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md).
> Documento de visão. Mecanismos são **hipóteses de projeto** ([Princípio P2](../principios.md)); integrações a bases sociais são **pontos a confirmar**, sensíveis à LGPD.

**Namespace:** `u.welfare` | **Base:** [Open USP](https://github.com/LucasArgate/open-usp) | **Transporte:** [Open UDP](https://github.com/LucasArgate/open-udp) | **Repo alvo:** [`open-uwp`](../open-uwp/)

---

## 1. Resumo

O **UWP** é o **braço operacional da assistência social** do [GovOS](README.md). Ligado ao [UGP](ugp.md), ele rastreia a **vulnerabilidade na "feira"** — o poder de compra real das famílias — e transforma a "Vulnerabilidade Social", hoje um dado estático, num **motor dinâmico** que alimenta os demais protocolos.

A premissa, herdada da filosofia de **Zilda Arns**: *não tem como estudar (ou se curar) com fome*. A saúde e a educação começam antes do hospital e da escola — começam no prato.

---

## 2. Escopo

| Responsabilidade | Fora do escopo |
| --- | --- |
| Sensoriar vulnerabilidade (renda, alimentação, poder de compra) | Executar o benefício (→ [UGP](ugp.md)) |
| Acionar presença social (CRAS, ACS) como entidade acionável | Diagnóstico clínico (→ [UHP](../protocolos/uhp.md)) |
| Alimentar a [Matriz DSS](liquecracia.md) dos demais protocolos | Decisão de corte de benefício (humano + UGP) |
| Detectar "Fricção Doméstica" e escalar para humano | Vigilância punitiva do beneficiário |

---

## 3. Sensores de vulnerabilidade

| Sensor | Sinal observado | Fonte (ponto a confirmar) |
| --- | --- | --- |
| **Poder de compra** | Inflação local de alimentos básicos corrói a "feira" | Dados macroeconômicos regionais |
| **Cadastro social** | Composição familiar, perda/ganho de benefício | CadÚnico |
| **Renda formal** | Perda de emprego (sinal precoce de risco) | eSocial (via [UGP](ugp.md)) |
| **Destino do recurso** | Benefício consumido fora do propósito (ex.: apostas) | Open Finance cruzado com IA — **sensível à LGPD** |

> **Invariante de proteção:** ao detectar desvio, o UWP **não corta o benefício** (para não punir a criança ou o vulnerável) — ele dispara **"Fricção Social/Doméstica"** e envia um **Agente Social presencial**. A máquina audita o **propósito do Estado**, não pune a pobreza. Coerente com L1/L2 das [Leis Imutáveis](../protocolos/leis-imutaveis.md).

---

## 4. Integração com os protocolos irmãos

```mermaid
flowchart LR
  UWP[UWP — vulnerabilidade] -- eleva risco --> UHP[UHP — Índice de Prioridade]
  UWP -- contexto social --> UEP[UEP — gêmeo do aluno]
  UWP -- sinal de gatilho --> UGP[UGP — executa direito]
  UGP -- aciona --> CRAS[(CRAS / ACS<br/>entidade acionável)]
```

- **→ UHP:** se a família perde benefício ou a inflação corrói a feira, o UWP **eleva a pontuação de risco** das crianças no posto de saúde (a fome precede a infecção).
- **→ UEP:** fornece o componente "nutrição/renda" do gêmeo digital do aluno.
- **→ UGP:** sinaliza gatilhos de direito (cesta emergencial, benefício) para execução determinística.

---

## 5. Entidades acionáveis do domínio

- **CRAS** (Centro de Referência de Assistência Social)
- **Agente Comunitário de Saúde** (visita integrada)
- **Conselho Tutelar** (proteção da criança)
- **Programas de benefício** (via UGP)

Ver padrão de [Entidades Acionáveis](liquecracia.md).

---

## 6. Relação com USP/UDP

- Esfera `u.welfare`: execução/auditoria e transporte de dados via [USP](../protocolos/usp.md); entrega física (ex.: cestas, insumos) via [UDP](../protocolos/udp.md); identidade/consentimento via [camada compartilhada](liquecracia.md).

---

## 7. Pontos a confirmar

- Base legal para cruzar CadÚnico, eSocial e Open Finance (LGPD art. 7º/11; finalidade e minimização).
- Limiares de "Fricção Social" — devem ser **determinísticos e auditáveis**, nunca caixa-preta.
- Salvaguarda contra estigmatização territorial (não transformar CEP em sentença).

---

## 8. Referências

- Brainstorm-fonte: [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md)
- [GovOS](README.md) · [Liquecracia / Matriz DSS](liquecracia.md) · [Leis Imutáveis](../protocolos/leis-imutaveis.md)
- [Quem é Zilda Arns](../fonte/arara-zilda/quem-e-zilda%20-%20youtube.md) (fundamento do eixo social)
- Lei nº 13.709/2018 (LGPD).
- [UGP](ugp.md) · [UHP](../protocolos/uhp.md) · [USP](../protocolos/usp.md) · [UDP](../protocolos/udp.md)

---

*UWP v0.1 — visão de expansão. Especificação técnica posterior, herdando a estrutura do UHP.*
