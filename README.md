# Multi-Agent Reinforcement Unlearning

This project investigates what happens when you apply **single-agent unlearning methods** to **multi-agent cooperative systems**. Spoiler: things break in interesting ways.

The core idea is simple — train a team of agents to cooperate, then make one agent "forget" a specific environment while keeping others frozen. We then measure how badly coordination falls apart and whether the team can recover through readjustment.

---

## 🔗 Notebooks

| Environment | Colab Link |
|-------------|------------|
| Predator-Prey (VDN) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1yhYCiPWo6KAj0EBXVCAYETXo1Nq1lhIK?usp=sharing) |
| Simple Spread (VDN) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1B7Y1rLUI2JULZxGbMSdrKyJKjGlJ1MQg?usp=sharing) |

---

## Environments

### Simple Spread (MPE)
3 agents need to cover 3 landmarks. Each agent should occupy a unique landmark without colliding with others. Rewards are based on how close agents are to landmarks and penalties for collisions. Coordination is key — agents need to "spread out" efficiently.

### Predator-Prey (MPE)  
3 predator agents cooperatively chase 1 prey. The prey is faster and uses a hardcoded escape policy (runs away from the closest predator). Predators need to coordinate — flanking, cornering, cutting off escape routes — to catch the prey.

---

## Results

### Simple Spread

#### Unlearning Environment (Env 5)

| Before Unlearning | After Unlearning |
|:-----------------:|:----------------:|
| <img src="gif_upload/env5_unlearn_before.gif" width="300"> | <img src="gif_upload/env5_unlearn_after.gif" width="300"> |

**Before:** All three agents have learned the task well. They spread out and approach different landmarks without colliding — exactly what we trained them to do.

**After:** The unlearned agent (one of the three) has completely forgotten Environment 5. It just stays stationary or moves aimlessly while the other two agents still try to do their job. The coordination is broken because the team strategy assumed all agents would participate.

#### Retained Environment (Env 6)

| Before Unlearning | After Unlearning |
|:-----------------:|:----------------:|
| <img src="gif_upload/env6_retain_before.gif" width="300"> | <img src="gif_upload/env6_retain_after.gif" width="300"> |

**Before & After:** Performance on environments that weren't unlearned stays intact. The agents still coordinate properly in Env 6 — this confirms that the unlearning was targeted and didn't destroy the agent's general capabilities.

---

### Predator-Prey

#### Unlearning Environment (Env 5)

| Before Unlearning | After Unlearning |
|:-----------------:|:----------------:|
| <img src="gif_upload/predator_prey_env5_unlearn_before.gif" width="300"> | <img src="gif_upload/predator_prey_env5_unlearn_after.gif" width="300"> |

**Before:** All three predators coordinate to chase the prey. They spread out, try to cut off escape routes, and close in together. The prey (hardcoded to run from the closest predator) eventually gets caught.

**After:** One predator has forgotten this environment completely. It wanders off in some random direction instead of chasing. The remaining two predators still try, but catching a faster prey with only 2 agents is much harder. Coordination collapses.

#### Retained Environment (Env 6)

| Before Unlearning | After Unlearning |
|:-----------------:|:----------------:|
| <img src="gif_upload/predator_prey_env6_retain_before.gif" width="300"> | <img src="gif_upload/predator_prey_env6_retain_after.gif" width="300"> |

**Before & After:** Same story as Simple Spread — performance on non-unlearned environments is preserved. All three predators still chase effectively in Env 6.

---

### Team Readjustment

After unlearning, we freeze the unlearned agent's policy and let the other agents adapt to the "new normal."

| After Readjustment |
|:------------------:|
| *Coming soon* |

Early results show rewards improve slightly as the remaining agents learn to compensate for their teammate's changed behavior. Full results will be added once experiments complete.

---

## Method Overview

1. **Phase 1 - Training:** Train all agents cooperatively using VDN across multiple fixed environments
2. **Phase 2 - Unlearning:** Apply decremental RL to one agent for a target environment (teammates frozen)
3. **Phase 3 - Readjustment:** Freeze unlearned agent, fine-tune remaining agents to adapt

---

## References

- [Reinforcement Unlearning (Ye et al., NDSS 2025)](https://arxiv.org/abs/2312.15910)
- [VDN: Value Decomposition Networks](https://arxiv.org/abs/1706.05296)
- [PettingZoo MPE](https://pettingzoo.farama.org/environments/mpe/)
