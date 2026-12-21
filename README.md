# GovOS — A Família de Protocolos do Estado como Plataforma

> **Status:** Visão de expansão.
> O **UHP (Saúde)** é o **Módulo 1 de Implantação** (em desenvolvimento documental). **UGP**, **UWP** e **UEP** são **Expansões Planejadas**, registradas aqui como sementes arquitetônicas.
>
> Conforme [Princípios P2](../principios.md) (Escrever para Cientistas), os números e mecanismos descritos são **hipóteses de projeto**, não resultados medidos; mecanismos que dependem de bases de terceiros (CadÚnico, eSocial, INEP, Open Finance) são **pontos a confirmar**.

---

## 1. O que é o GovOS

O **GovOS** não é um produto nem um novo protocolo monolítico: é o **guarda-chuva conceitual** que reconhece que saúde, assistência social e educação são engrenagens do **mesmo cidadão**. Quando um protocolo de saúde tenta resolver fome (a "feira"), evasão escolar ou perda de renda, ele extravasa as fronteiras do domínio da saúde. A resposta arquitetônica é **não inchar o UHP**, e sim criar **protocolos irmãos** que seguem a mesma ideia, sobre a **mesma infraestrutura de confiança**.

> Origem do nome: a transição "Saúde → Estado como Plataforma" é apelidada de **GovOS** ("Sistema Operacional de um País"). Aqui o tratamos como o **eixo de governança/expansão** do ecossistema [Open USP](https://github.com/LucasArgate/open-usp), não como substituto do USP/UDP.

```text
                 GovOS  (Estado como Plataforma — visão)
                   │
   ┌───────────────┼───────────────┬───────────────┐
   ▼               ▼               ▼               ▼
  UGP             UHP             UWP             UEP
Governança       Saúde         Bem-estar       Educação
(raiz/lei)     (Módulo 1)      (social)       (cognição)
   │               │               │               │
   └──────── camada de confiança compartilhada ─────┘
        gov.br + Liquecracia + Ledger imutável + Open UDP
```

---

## 2. A família de protocolos

O GovOS é o **cluster das esferas de domínio público** dentro da [holarquia universal `u.*`](../protocolos/mapa-protocolos.md). Cada protocolo é um **hólon**: um todo autossuficiente (manifest próprio) e, ao mesmo tempo, parte de um organismo maior. As esferas reutilizam o **[Open USP](https://github.com/LucasArgate/open-usp)** (`u.service`) para **descobrir, cotar e reservar serviços** **e transportar dados** (agnóstico), o **[Open UDP](https://github.com/LucasArgate/open-udp)** (`u.delivery`) para **entrega física Last Mile**, e compartilham o **campo comum** (`u.core` — erros, observabilidade, Ledger e **execução/auditoria determinística** — + gov.br + [Liquecracia](liquecracia.md)). As siglas seguem em inglês por mirarem interoperabilidade internacional (coerente com [Princípio P7](../principios.md)).

| Protocolo | Nome | Domínio | Namespace | Repositório aberto (alvo) | Status |
| --- | --- | --- | --- | --- | --- |
| **UGP** | Universal Governance Protocol | Governança — a Constituição como código; executa a lei e benefícios na fonte | `u.gov` | [`open-ugp`](../open-ugp/) | Planejado |
| **UHP** | Universal Health Protocol | Saúde — percepção, priorização e orquestração do cuidado | `u.health` | [`open-uhp`](../open-uhp/) | **Módulo 1 (atual)** |
| **UWP** | Universal Welfare Protocol | Bem-estar/assistência social — vulnerabilidade, "a feira", CadÚnico | `u.welfare` | [`open-uwp`](../open-uwp/) | Planejado |
| **UEP** | Universal Education Protocol | Educação — alunos, professores, merenda, gêmeo digital cognitivo | `u.education` | [`open-uep`](../open-uep/) | Planejado |

> **Por que UGP é "orquestrador".** Entre as esferas de domínio público, o UGP não é mais um setor: ele executa a **máquina de estado da Constituição** (gatilhos de direito → ação determinística) e **orquestra** os demais hólons públicos. Saúde, bem-estar e educação são consumidores e sensores do UGP — pares interdependentes, não súditos.

---

## 3. Camada de confiança compartilhada

O que permite que protocolos distintos operem como **um organismo único** é uma base comum, detalhada em [`liquecracia.md`](liquecracia.md):

| Componente | Papel transversal | Origem |
| --- | --- | --- |
| **Identidade gov.br** | Consentimento criptográfico (WebAuthn/FIDO2) do cidadão, comum a todos os domínios | [Mapa de Sistemas §5](../mapa-de-sistemas.md) |
| **Liquecracia** | Delegação fluida de autoridade (procuração inteligente) — resolve a *última milha do cidadão* | [liquecracia.md](liquecracia.md) |
| **Inviabilidade Cognitiva** | Classificação de quem não pode operar a interface (criança, idoso, trauma) → quem age por ele | [liquecracia.md](liquecracia.md) |
| **Entidades Acionáveis** | "API do mundo real" — ambulâncias, clínicas, academias, CRAS expostos como ferramentas | [liquecracia.md](liquecracia.md) |
| **Matriz DSS** | Determinantes Sociais da Saúde — feira/escola/renda como sensores de risco | [liquecracia.md](liquecracia.md) |
| **Ledger imutável** | Trilha append-only (L4) que audita a conversão de política pública em resultado | [Princípios P5](../principios.md) |
| **Open UDP** | Transporte de estado entre os protocolos | [open-udp](https://github.com/LucasArgate/open-udp) |

As **cinco Leis Imutáveis** (L1–L5) do UHP são **herdadas e generalizadas** pelo GovOS — a Supremacia do Cuidado vira **Supremacia do Direito** (a burocracia nunca impede o exercício de um direito constitucional). Ver [Leis Imutáveis](../protocolos/leis-imutaveis.md).

---

## 4. A simbiose (exemplo de orquestração)

Cenário ilustrativo — a máquina não espera a tragédia (números e gatilhos são **hipóteses ilustrativas**):

```mermaid
sequenceDiagram
  participant UEP as UEP (Educação)
  participant UWP as UWP (Bem-estar)
  participant UGP as UGP (Governança)
  participant UHP as UHP (Saúde)
  UEP->>UWP: João (10a) faltou 3 dias seguidos
  UWP->>UGP: Mãe perdeu emprego formal (sinal eSocial)
  UGP->>UWP: Risco iminente de fome / evasão
  UHP->>UWP: Avó não retirou insulina este mês
  UGP-->>UWP: Libera cesta emergencial (direito → ação)
  UHP-->>UHP: Insulina via entidade acionável (motoboy)
  UEP-->>UEP: Mensagem humanizada à mãe (retorno à aula)
```

Os silos dos Ministérios são quebrados não por integração manual, mas por **protocolos que falam a mesma língua** sobre o mesmo Ledger.

---

## 5. Relação com o que já existe

- **Não substitui** UHP, USP nem UDP. O GovOS **reaproveita** USP (serviços + transporte de dados) e UDP (entrega física Last Mile) e **estende** o padrão do UHP para novos domínios.
- **Não duplica** a aplicação concreta no SUS. A vertente Brasil/SUS do UHP continua em [`docs/protocolos/`](../protocolos/README.md) e a especificação aberta de saúde em [`docs/open-uhp/`](../open-uhp/README.md).
- **Não inventa fatos.** O ARARA-ZILDA (Philo Care) permanece **caso de estudo externo** ([`docs/fonte/arara-zilda/`](../fonte/arara-zilda/README.md)); o GovOS apenas mostra onde seu Barramento se encaixaria como entidade acionável.

---

## 6. Como criar os repositórios (guia)

Cada protocolo planejado tem um **esqueleto de repositório aberto** já pronto neste monorepo de documentação, espelhando o padrão do [`open-uhp`](../open-uhp/):

| Protocolo | Esqueleto local | Repositório GitHub alvo | Namespace |
| --- | --- | --- | --- |
| UGP | [`docs/open-ugp/`](../open-ugp/) | `github.com/LucasArgate/open-ugp` | `u.gov` |
| UWP | [`docs/open-uwp/`](../open-uwp/) | `github.com/LucasArgate/open-uwp` | `u.welfare` |
| UEP | [`docs/open-uep/`](../open-uep/) | `github.com/LucasArgate/open-uep` | `u.education` |

Passos sugeridos para publicar um protocolo (exemplo `open-ugp`):

```bash
# 1. Criar o repositório vazio no GitHub (público, MIT)
gh repo create LucasArgate/open-ugp --public \
  --description "$(cat docs/open-ugp/REPO_DESCRIPTION.md)"

# 2. Inicializar a partir do esqueleto deste monorepo
cp -r docs/open-ugp /tmp/open-ugp && cd /tmp/open-ugp
git init && git add . && git commit -m "chore: bootstrap open-ugp from uhp monorepo"
git remote add origin git@github.com:LucasArgate/open-ugp.git
git push -u origin main
```

> Não execute a publicação por conta própria sem confirmação do mantenedor. Cada esqueleto contém `README.md` (PT/EN), `REPO_DESCRIPTION.md`, `agents.md`, `LICENSE` e `manifest/` (visão geral + abstract). A especificação técnica profunda (contracts/messages/security) é **deliberadamente posterior** — herda a estrutura do UHP quando o domínio amadurecer.

---

## 7. Documentos desta pasta

| Documento | Conteúdo |
| --- | --- |
| [README.md](README.md) | Este índice — a família e a visão GovOS |
| [liquecracia.md](liquecracia.md) | Camada de confiança compartilhada: Liquecracia, Inviabilidade Cognitiva, Entidades Acionáveis, Matriz DSS |
| [ugp.md](ugp.md) | Universal Governance Protocol — a Constituição como código |
| [uwp.md](uwp.md) | Universal Welfare Protocol — assistência social / vulnerabilidade |
| [uep.md](uep.md) | Universal Education Protocol — engenharia cognitiva |
| [evidencias/README.md](evidencias/README.md) | Evidências, referências e alinhamentos institucionais (Níveis A–D, começando por EV-001 G20 Miami 2026) |

---

## 8. Referências

- [Princípios](../principios.md) (P2 fidelidade, P5 transparência determinística, P6 axiomas, P7 identidade linguística)
- [Leis Imutáveis](../protocolos/leis-imutaveis.md)
- [Protocolos UHP/UDP/USP](../protocolos/README.md) · [Mapa de Sistemas](../mapa-de-sistemas.md)
- Ecossistema aberto: [open-usp](https://github.com/LucasArgate/open-usp) · [open-udp](https://github.com/LucasArgate/open-udp) · [open-uhp](../open-uhp/README.md)
- Artigo técnico: [GovOS: por que o Estado como Plataforma precisa de protocolos abertos](https://actiondev.com.br/blog/govos-estado-como-plataforma-protocolos-abertos) ([ActionDev Blog](https://actiondev.com.br/blog))
- Weiser, M. "The Computer for the 21st Century." *Scientific American*, 1991 (computação ubíqua).

---

*GovOS — visão de expansão v0.1. Documento vivo, sujeito a revisão conforme [Princípios](../principios.md).*
