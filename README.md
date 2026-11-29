# Golfe-punta-cana
Jogo de Golfe mobile Android 3D vertical 

# GOLF GAME — Especificação Mestre (Fonte da Verdade)

> **Instrução ao agente**: leia este arquivo inteiro antes de qualquer ação.
> Ele prevalece sobre mensagens antigas do chat. Se algo no chat conflitar
> com este documento, PERGUNTE antes de implementar. Nunca reescreva
> arquivos já marcados como `[STABLE]` sem pedir confirmação.

---

## 1. Visão do produto

Jogo de golfe 3D para **Android em orientação vertical (portrait)**.
Visual **"PGA estilizado"** (não fotorrealista). Física realista.
Alvo: rodar liso em aparelhos de entrada (Snapdragon 4xx, Helio G35)
e parecer "caro" nos mid/high.

- Plataforma: Android (portrait), iOS depois.
- Monetização: gratuito, rewarded ads + tacos desbloqueáveis (pós-launch).
- Escopo de lançamento: 3 tours × 9 buracos = 27 buracos.
- Modelo de jogo: single-player com progressão por estrelas.

---

## 2. Stack oficial (NÃO alterar sem aprovação)

| Item | Escolha |
|---|---|
| Engine | Unity 2023 LTS |
| Pipeline | URP (Universal Render Pipeline) |
| Linguagem | C# (padrão Unity 2023) |
| Física da bola | **Custom** (não Rigidbody puro) — ver §5 |
| Dados de nível | ScriptableObjects |
| UI | Canvas + TextMeshPro (não UI Toolkit nesta versão) |
| Save | PlayerPrefs + JSON (não usar SQLite nesta versão) |
| Backend | Nenhum no MVP. Firebase só pós-launch. |
| Assets | Unity Asset Store (packs low-poly e PBR 1k) |

**Proibido** (decidido, não reabrir): fotorealismo, planar reflection,
LODs de grama no campo inteiro, sombras em tempo real no terreno,
DOF, motion blur, múltiplos shaders customizados.

---

## 3. Arquitetura de código

### 3.1 Princípios

- **ScriptableObjects** para dados (tacos, buracos, tours) — zero hardcode.
- **GameEvents** estático para comunicação entre sistemas desacoplados.
- **Física centralizada** em `GolfPhysics` estático — a bola e o preview
  usam exatamente a mesma função (obrigatório, senão divergem).
- **Um script = uma responsabilidade**. Sem "God objects".
- **Toda física em `FixedUpdate`**, todo input em `Update`.

### 3.2 Estrutura de pastas (obrigatória)


### 3.3 Convenções de código

- PascalCase para classes/métodos públicos, `_camelCase` para privados.
- `[SerializeField]` em vez de `public` para campos de inspector.
- Sem `FindObjectOfType` em runtime — usar injeção via inspector ou singleton controlado.
- Comentários em português.
- Nenhum `Debug.Log` em build final (usar `#if UNITY_EDITOR`).

---

## 4. Constantes físicas (NÃO alterar)


