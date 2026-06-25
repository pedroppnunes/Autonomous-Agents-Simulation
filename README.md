# Autonomous Agents Simulation Engine (University Project)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![AI](https://img.shields.io/badge/AI-Deep%20Q--Learning%20%7C%20Genetic%20Algorithms-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **University Project**: Autonomous Agents & Multi-Agent Systems course. Designed to explore reinforcement learning and evolutionary computation in grid simulation environments.

## 📌 Executive Summary

This repository contains a modular Python simulation engine developed to evaluate and train **Autonomous Agents** using distinct artificial intelligence strategies, specifically **Deep Q-Networks (DQN)** and **Genetic Algorithms**. 

The simulation engine models complex multi-agent interactions across two primary environments:
1. **Lighthouse Navigation (`Farol`)**: Agents navigate grid environments with dynamic obstacle avoidance to reach target beacons.
2. **Resource Foraging (`Foraging`)**: Agents discover, collect, and return distributed resources to designated base nests under energy and capacity constraints.

---

## 🚀 Key Features & Technical Highlights

- **Multi-Agent Simulation Engine (`SimulationEngine.py`)**: Custom discrete timestep simulation loop handling agent kinematics, sensor raycasting, collision detection, and reward calculation.
- **Pluggable Learning Strategies (`Learning/`)**:
  - **Reinforcement Learning**: Experience replay and neural network policy approximation via Deep Q-Networks (DQN).
  - **Evolutionary Computation**: Population mutation, crossover, and fitness evaluation via Genetic Algorithms.
  - **Fixed / Baseline Agents**: Deterministic greedy and heuristic exploration policies for benchmarking.
- **JSON Declarative Configuration**: Full simulation decoupling where environments, resource distribution, nest coordinates, and agent populations are defined via clean JSON schemas.
- **Automated Experimentation & Analytics**: Built-in statistical aggregating (`run_experiments()`) generating performance plots (`Results/`) and trajectory visualizations (`.gif` exports).

---

## 🛠️ Repository Structure

```text
├── Agents/                 # Agent definitions (LearningAgent, FixedAgent)
├── Environments/           # Grid environment physics and rule enforcement
├── Learning/               # DQN, Genetic Algorithm, and Neural Net implementations
├── Models/                 # Serialized model checkpoints (.pkl) and animated GIFs
├── Objects/                # Simulation entities (Sensors, Actions, Observations)
├── Results/                # Output graphs and experiment aggregating
├── SimulationEngine.py     # Main execution engine and orchestration loop
├── MapCreation.py          # Procedural environment generation utilities
└── Simulador*.json         # Scenario configuration manifests
```

---

## 💻 Quick Start & Usage

Execute the main simulation engine directly from the terminal:

```bash
python SimulationEngine.py
```

### Programmatic Scenario Launch

```python
from SimulationEngine import SimulationEngine

# 1. Initialize environment from configuration manifest
simulator = SimulationEngine().create("SimuladorForaging.json")

if simulator.active:
    # 2. Map pre-trained models to agent indices
    file_map = {
        2: "Models/ForagingEnvironment_agent2_genetic_v1.pkl",
        3: "Models/ForagingEnvironment_agent3_dqn_v1.pkl"
    }
    
    # 3. Load agent networks and execute benchmark runs
    simulator.load_networks_summary(file_map=file_map, agents=[2, 3])
    simulator.run_experiments(num_runs=30, max_steps=750, file_map=file_map)
    
    # 4. Generate visual trajectory GIF
    simulator.save_animation_gif("Models/trajectories.gif", fps=12)
```

---

## 📖 Documentação Original (Português)

# Projeto AA

Um projeto baseado em agentes autónomos com capacidades de aprendizagem (DQN, Genético).  
Trabalhando em dois tipos de ambientes (Farol, Foraging).

## Estrutura

- `Agents/`: Implementação dos Agentes (Fixos, Aprendizagem).
- `Environments/`: Lógica dos Ambientes.
- `Learning/`: Estratégias de Aprendizagem (DQN, Genético, Rede Neuronal, Políticas).
- `Objects/`: Objetos da Simulação (Sensores, Ações, Observações).
- `SimulationEngine.py`: MotorDeSimulação.
- `MapCreation.py`: Criação de Mapas.
- `Models/`: Local dos agentes/redeneuronal treinados em .pk.
- `Results/`: Local com os resultados em .png das múltiplas simulações.

## Configuração (`.json`)

O MotorDeSimulação utiliza ficheiros JSON para definir os Ambientes e Agentes:
* **`environment`**: Tipo (`FarolEnvironment`, `ForagingEnvironment`), dimensões, e objetos.
* **`agents`**: Lista de agentes, os seus tipos (`LearningAgent`, `FixedAgent`), quantidade e definições da estratégia.
* **`simulator`**: Definições globais do tipo `max_steps` e `visualization`.
