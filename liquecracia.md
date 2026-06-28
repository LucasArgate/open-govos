# Camada de Confiança Compartilhada — Liquecracia, Inviabilidade Cognitiva, Entidades Acionáveis e Matriz DSS

> **Status:** Visão de expansão — síntese de brainstorm ([`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md)).
> Esta é a **infraestrutura comum** a todos os protocolos do [GovOS](README.md) (UGP, UHP, UWP, UEP). Conceitos marcados como **hipótese** ou **ponto a confirmar** seguem o [Princípio P2](../principios.md). Mapeamentos a padrões (FHIR `Consent`, gov.br Procuração Eletrônica) são propostos, não normalizados.

---

## 1. O problema: o "Muro de Vidro"

Um sistema de escala continental ancorado em consentimento criptográfico (WebAuthn/Passkeys) corre o risco de **excluir** justamente quem mais precisa: a criança, o idoso com demência, o acidentado em coma. Se a [Lei da Supremacia do Cuidado](../protocolos/leis-imutaveis.md) (L1) diz que a burocracia nunca impede o socorro, **não se pode punir** alguém por não conseguir assinar um termo no gov.br.

A solução tem quatro peças, abaixo. Juntas, elas transformam o gov.br de **repositório de documentos** em **tecido de confiança familiar**.

---

## 2. Inviabilidade Cognitiva (classificação)

Na saúde — e no Estado em geral — a incapacidade de operar uma interface **não é exceção de UX, é rotina**. O protocolo precisa classificar a inviabilidade em **estados** para saber como reagir:

| Estado | Definição | Exemplo | Reação do protocolo |
| --- | --- | --- | --- |
| **Absoluta Permanente** | O cidadão *nunca* assinará digitalmente | Criança de colo; demência avançada; deficiência intelectual severa | Procurador permanente obrigatório (Liquecracia) |
| **Absoluta Temporária** | Tem identidade digital, mas está impedido agora | Trauma grave entubado na UTI | Bypass de emergência (break-glass) + busca na árvore de procuradores |
| **Relativa (fricção tecnológica)** | Lúcido, mas sem destreza/compreensão digital | Idoso diante de um pop-up LGPD ou totem hospitalar | Delegação assistida (procuração de nível administrativo) |

> A classificação é **derivada do histórico** (no UHP, via PRI — Prontuário Regional Integrado) e não rotula a pessoa permanentemente: um estado *temporário* expira.

---

## 3. Liquecracia (delegação fluida / procuração inteligente)

**Liquecracia** (Democracia Líquida aplicada a direitos individuais) significa que **a autoridade sobre dados e decisões de um cidadão é um token fluido** — delegável, revogável e auditável matematicamente. Em vez de exigir presença física para tudo, implementa-se a **Procuração Inteligente**.

### 3.1 Fluxo no ecossistema gov.br + GovOS

1. **Base legal:** o gov.br já possui o módulo de **Procuração Eletrônica** (MGI). O GovOS o **estende** para domínios setoriais (ex.: no UHP, mapeado ao recurso **FHIR `Consent`**).
2. **Delegação:** o titular (ou um agente em posto/CRAS/escola) registra a delegação; o procurador aceita no próprio app gov.br.
3. **Efeito criptográfico:** a partir daí, a **Passkey (WebAuthn) do procurador tem o peso legal da assinatura do titular** — para o escopo concedido.

### 3.2 Liquecracia granular (não é "tudo ou nada")

| Nível | Escopo | Exemplo (saúde) |
| --- | --- | --- |
| **N1 — Administrativo** | Operações de rotina | Retirar remédio na farmácia, agendar consulta |
| **N2 — Informacional** | Leitura de histórico | Ver exames, histórico de doenças |
| **N3 — Decisório** | Atos de consequência | Assinar consentimento de cirurgia em caso de inconsciência |

A delegação é gravada no **Ledger imutável** (L4), com autoria, escopo, validade e trilha de revogação.

### 3.3 Auditando a delegação (antifraude — Sistema 2)

Delegar poder é perigoso (ex.: parentes que retêm benefícios de idosos). O **Sistema 2** roda em background cruzando sinais e **não bloqueia** o direito (para não ferir L1), mas **levanta flag** e aciona presença humana:

> *Hipótese ilustrativa:* o procurador retira mensalmente um medicamento de alto custo, mas o titular não comparece a nenhuma consulta há 6 meses → flag de "Risco de Abuso de Incapaz" → visita domiciliar do assistente social (entidade acionável), sem cortar o medicamento.

### 3.4 Bypass de emergência (break-glass)

Paciente entra inconsciente e sem identificação: o médico aciona o **protocolo quebra-vidro**. Ao identificar o cidadão, o protocolo busca a **árvore de procuradores** no gov.br e envia *push* urgente ao familiar (*"Autoriza o acesso da equipe médica ao prontuário?"*). Tudo registrado para auditoria posterior — coerente com [Soberania do Dado](../principios.md) (P4/L3).

---

## 4. Entidades Acionáveis (a "API do Mundo Real")

Com a ascensão de agentes, a **interface de baixo atrito** deixa de ser uma tela e passa a ser **linguagem natural + agente pessoal**. Para que agentes acionem o mundo físico, o GovOS expõe prestadores públicos e privados como **ferramentas padronizadas** (à semelhança de *tools*/WebMCP) — os **Atuadores** (Actuators).

| Classe | Exemplo de atuador | Gatilho típico |
| --- | --- | --- |
| **Urgência** | Ambulância como API (payload com GPS, tipo sanguíneo, alergias) | Smartwatch detecta queda + perda de consciência → atuação em milissegundos (L1) |
| **Preventivo/Lazer** | Academia parceira, nutricionista | Agente nota necessidade de reabilitação cardiovascular |
| **Logística** | Farmácia popular, motoboy | Receita ativa + estoque + procuração válida |
| **Social** | CRAS, Agente Comunitário, conselho tutelar | Flag de vulnerabilidade (ver §5) |
| **Educacional** | Escola, agente pedagógico | Queda de rendimento / faltas |

> **Onde o ARARA-ZILDA entra:** o Barramento ARARA-ZILDA (Philo Care) é um exemplo de **entidade acionável** regional de saúde — não é o protocolo. Ver [estudo](../estudos/arara-zilda-uhp.md) e [fonte](../fonte/arara-zilda/README.md).

Padrão proposto: qualquer clínica, frota ou academia registra seu **"Agente de Atendimento"** para ser **descoberto e acionado** pelos Agentes Pessoais via Barramento. Detalhes de descoberta/registro são **ponto a confirmar** (provável reuso da **descoberta de serviços** do [USP](../protocolos/usp.md) — Serviceability + catálogo de prestadores).

---

## 5. Matriz DSS (Determinantes Sociais da Saúde)

> *"Não tem como estudar com fome"* — paráfrase atribuída à filosofia de **Zilda Arns**, fundamento do eixo social ([quem é Zilda](../fonte/arara-zilda/quem-e-zilda%20-%20youtube.md)).

A saúde começa na **feira** e na **escola**, não no hospital. A Matriz DSS transforma vulnerabilidade — hoje um dado estático (ex.: CEP) — em **motor dinâmico**, alimentando o **Índice de Prioridade** (`IP = Risco Clínico + Tempo de Espera + Impacto Funcional + Vulnerabilidade Social`) definido no contexto ARARA-ZILDA/UHP.

| Sensor | Sinal | Fonte (ponto a confirmar) | Ação possível |
| --- | --- | --- | --- |
| **A feira (nutrição)** | Perda de benefício, inflação local de alimentos corrói poder de compra | CadÚnico, SIAFI, dados macro | UWP/UHP eleva risco das crianças daquela família |
| **A escola (sentinela)** | Queda de nota + faltas; presença só em dia de merenda proteica | INEP/MEC | UEP intercepta log; aciona CRAS + ACS |
| **Saúde oculta** | Aluno copia errado da lousa, "TDAH" que é miopia | Notas (UEP) × PRI (UHP) | Agenda oftalmologista via Liquecracia (aviso à mãe no gov.br) |
| **Auditoria de eficácia** | Benefício pago (input) vs. vacina em dia, presença > 85%, curva peso/altura (output) | Ledger + e-SUS APS | Se output falha, alerta de "Fricção Social" — **não corta o benefício** |

Princípio invariável: **a máquina audita o propósito do Estado sem punir o beneficiário vulnerável** (herança de L1/L2). Detecção de desvio (ex.: benefício gasto em apostas, detectável via Open Finance — **ponto a confirmar**, sensível à LGPD) aciona **presença social**, não corte automático.

---

## 6. Mapeamento a padrões e leis

| Conceito | Âncora técnica/legal | Status |
| --- | --- | --- |
| Liquecracia | gov.br Procuração Eletrônica (MGI); FHIR R4 `Consent` (no UHP) | Proposto |
| Identidade/assinatura | WebAuthn / FIDO2 (W3C) | Padrão existente |
| Soberania e sigilo | LGPD (Lei nº 13.709/2018), art. 7º e 11; CFM | Aplicável |
| Trilha de delegação | Ledger append-only (BLAKE3), L4 | Proposto |
| Cruzamento de bases sociais | CadÚnico, eSocial, INEP, SIAFI, Open Finance | **A confirmar** (base legal por fluxo) |

---

## 7. Referências

- Brainstorm-fonte: [`gemini-12.07-gov.md`](../meets/transcripts/gemini-12.07-gov.md)
- [GovOS — família de protocolos](README.md) · [Leis Imutáveis](../protocolos/leis-imutaveis.md)
- [Princípios](../principios.md) — P4 (soberania/sigilo), P5 (transparência determinística)
- W3C. WebAuthn Level 2 (FIDO2). <https://www.w3.org/TR/webauthn-2/>
- HL7 FHIR R4 — recurso `Consent`. <https://hl7.org/fhir/R4/consent.html>
- Lei nº 13.709/2018 (LGPD). <http://www.planalto.gov.br>
- Weiser, M. "The Computer for the 21st Century." *Scientific American*, 1991.

---

*Camada de confiança compartilhada — v0.1. Documento vivo.*
