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

Assets/
├── Scripts/
│   ├── Physics/       GolfPhysics.cs, BallPhysics.cs
│   ├── Input/         SwingController.cs, SpinInputUI.cs
│   ├── Course/        HoleData.cs, TourData.cs, Surface.cs
│   ├── Managers/      LevelManager.cs, GameManager.cs, QualityScaler.cs
│   ├── UI/            HUD.cs, ClubSelectorUI.cs, ResultScreen.cs
│   ├── Camera/        CameraFollow.cs
│   └── Core/          GameEvents.cs
├── Data/
│   ├── Clubs/         (6 ScriptableObjects: Driver, Wood3, Iron5, Iron9, Wedge, Putter)
│   ├── Holes/         (27 ScriptableObjects)
│   └── Tours/         (3 ScriptableObjects)
├── Art/
│   ├── Materials/
│   ├── Models/
│   └── Textures/
├── Prefabs/
├── Scenes/            MainMenu.unity, Gameplay.unity
└── GOLF_GAME_SPEC.md  (este arquivo)


### 3.3 Convenções de código

- PascalCase para classes/métodos públicos, `_camelCase` para privados.
- `[SerializeField]` em vez de `public` para campos de inspector.
- Sem `FindObjectOfType` em runtime — usar injeção via inspector ou singleton controlado.
- Comentários em português.
- Nenhum `Debug.Log` em build final (usar `#if UNITY_EDITOR`).

---

## 4. Constantes físicas (NÃO alterar)

MASS   = 0.0459 kg     (bola de golfe real)
RADIUS = 0.02135 m     (42.7 mm de diâmetro)
AREA   = 0.00143 m²    (π r²)
RHO    = 1.225 kg/m³   (ar ao nível do mar)
G      = 9.81 m/s²
Cd     = 0.25          (drag coefficient com dimples)
Cl     = min(1.9·S, 0.33), onde S = ω·r/v



### Superfícies (PhysicsMaterial + Surface.Type)

| Tipo | Bounciness | DynFriction | StaticFriction |
|---|---|---|---|
| Green | 0.10 | 0.85 | 0.90 |
| Fairway | 0.25 | 0.55 | 0.60 |
| Rough | 0.05 | 0.90 | 0.95 |
| Bunker | 0.01 | 0.98 | 0.98 |
| Water | — | — | — (trigger) |

### Tacos (6 ScriptableObjects — valores iniciais)

| Nome | LaunchAngle | PowerMult | SpinMult | Inaccuracy° |
|---|---|---|---|---|
| Driver | 12 | 1.00 | 0.7 | 2.5 |
| Wood3 | 14 | 0.90 | 0.9 | 2.0 |
| Iron5 | 18 | 0.75 | 1.0 | 1.5 |
| Iron9 | 28 | 0.55 | 1.2 | 1.2 |
| Wedge | 45 | 0.40 | 1.6 | 1.0 |
| Putter | 0 | 0.25 | 0.0 | 0.5 |

---

## 5. Física da bola — contrato

Implementação em `BallPhysics.FixedUpdate()`:

1. `rb.useGravity = true` (Unity aplica G).
2. Somar aceleração aero (`GolfPhysics.CalculateAeroAcceleration`) via `AddForce(..., ForceMode.Acceleration)`.
3. Drag do Rigidbody = 0 (drag físico é aplicado pela fórmula).
4. Spin decai: `SpinRate *= Mathf.Pow(0.55f, dt)`.
5. Rotação visual da bola: `transform.Rotate(SpinAxis, SpinRate * Mathf.Rad2Deg * dt, Space.World)`.
6. Ao colidir com superfície: `SpinRate *= 0.5f`.
7. Água: trigger → `rb.isKinematic = true` + `GameEvents.OnWater`.

### Detecção de buraco (regra exata)

Entra no buraco se **as duas condições** forem verdadeiras:
- `rb.velocity.magnitude < 3f`
- Distância horizontal entre bola e centro do trigger < 0.054 m

Tag obrigatória: `"Hole"` no GameObject com trigger.

### Preview de trajetória (obrigatório)

Enquanto o jogador arrasta, `SwingController.UpdatePreview()` simula
com `GolfPhysics.CalculateFullAcceleration` (mesma função da bola real)
usando `previewDt = 0.03f` e `previewSteps = 200`. Desenha com `LineRenderer`.

**Regra dura**: se o preview divergir da trajetória real, é bug crítico.

---

## 6. Controles (portrait, drag-to-shoot)

- **Arrastar para baixo** = potência (maxDragPixels = 400).
- **Arrastar lateral** = mira (±30°).
- **Spin** via mini-joystick de UI (`spinInput: Vector2`) → `SwingController`.
- **Soltar** = tacada.
- **No green** (surface = Green sob a bola): câmera muda para top-down e
  o putter é auto-selecionado.

---

## 7. Performance — metas obrigatórias

Detectadas em boot por `QualityScaler` (3 tiers automáticos):

| Métrica | LOW (tier 0) | MID (tier 1) | HIGH (tier 2) |
|---|---|---|---|
| FPS alvo | 30 | 60 | 60 |
| Draw calls | < 80 | < 100 | < 120 |
| Tris visíveis | < 60k | < 80k | < 120k |
| Texturas terreno | 1k | 1k | 2k |
| Texturas props | 512 | 512 | 1k |
| VRAM | < 200 MB | < 250 MB | < 300 MB |
| Sombras | OFF | hard, 20m | médio, 40m |
| MSAA | 0 | 2 | 2 |
| Render scale | 0.75 | 1.0 | 1.0 |

APK final < 150 MB (meta ideal < 100 MB).

Regras de ouro:
- Nenhuma sombra em tempo real no terreno — só blob shadow na bola.
- Grama instanciada apenas num raio de 8m ao redor da bola (~200 billboards).
- Post-processing: apenas color grading LUT + bloom leve.

---

## 8. Direção de arte — "PGA estilizado"

- Terreno: texturas tileable PBR 1k + normal map sutil.
- Árvores: low-poly + atlas alpha cutout, LOD em 3 níveis.
- Céu: shader procedural (gradiente + nuvens) — sem skybox HD.
- Água: shader fake reflection (cubemap + fresnel + normal scroll).
- Bola: único objeto com PBR completo (dimples em normal map + cubemap).
- Bandeira + taça: modelo detalhado (foco visual).
- Iluminação: 1 directional light, lightmaps baked no terreno.

---

## 9. Sistemas de progressão

- **Estrelas por buraco**: 3 = abaixo do par; 2 = no par; 1 = +1; 0 = pior.
- **Tours**: Amateur → Pro → Elite, cada um 9 buracos.
- **Desbloqueio de tour**: `RequiredStars` no `TourData`.
- **Save**: `PlayerPrefs` com chave `"GolfSave_v1"`, JSON serializado.

---

## 10. Estado atual do projeto

> **O agente DEVE atualizar esta seção ao final de toda tarefa concluída.**

### 10.1 Concluído [STABLE — não reescrever sem perguntar]

- [x] `GolfPhysics.cs` — física aero + Magnus (valores §4)
- [x] `BallPhysics.cs` — bola completa (spin, superfícies, buraco, água)
- [x] `Surface.cs` — enum de superfícies
- [x] `SwingController.cs` — drag-to-shoot + preview de trajetória
- [x] `ClubData.cs` — ScriptableObject de taco
- [x] `GameEvents.cs` — eventos globais
- [x] `QualityScaler.cs` — detecção de tier + configuração
- [x] `HoleData.cs` + `TourData.cs` — estruturas de dados
- [x] `LevelManager.cs` — progressão + save em PlayerPrefs
- [x] `CameraFollow.cs` — câmera básica de seguimento

### 10.2 Em andamento [WIP — pode modificar]

- [ ] Nada no momento.

### 10.3 Pendente (próximas tarefas, em ordem)

- [ ] `SpinInputUI.cs` — mini-joystick de spin
- [ ] `ClubSelectorUI.cs` — troca de taco via UI
- [ ] `HUD.cs` — vento, distância, par, strokes
- [ ] Vento integrado em `BallPhysics` (força extra por buraco)
- [ ] `ResultScreen.cs` — escuta `OnHoleCompleted(int stars)`
- [ ] Blob shadow da bola
- [ ] Modelagem/prefab de buraco (bandeira, taça, green)
- [ ] Céu procedural (shader)
- [ ] Água (shader fake reflection)
- [ ] 27 ScriptableObjects de buracos
- [ ] 3 ScriptableObjects de tours
- [ ] Menu principal
- [ ] Build Android + teste em tier 0

---

## 11. Changelog

> Adicionar entrada em toda mudança significativa. Formato fixo.
> Não remover entradas antigas.


---

## 12. Protocolo do agente

Ao receber uma tarefa:

1. **Ler este arquivo inteiro** (§1 a §12).
2. Identificar em qual seção da §10.3 a tarefa se encaixa.
3. Se a tarefa exige mudar algo em §10.1 (`[STABLE]`), **perguntar antes**.
4. Se a tarefa exige mudar uma constante de §4 ou §5, **perguntar antes**.
5. Implementar.
6. **Atualizar §10** (mover item para `[STABLE]` ou marcar `[WIP]`).
7. **Adicionar entrada no §11** (changelog).
8. Só então responder ao usuário.

Ao responder, sempre informar:
- Qual seção de §10 foi alterada.
- Qual versão do changelog foi criada.
- Qual é o próximo item pendente de §10.3.

**Em caso de dúvida sobre qualquer decisão de design ou arquitetura,
perguntar. Não inferir.**


