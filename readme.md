# SDN Active-Inference Demo

An AI-driven network routing project that explores the integration of **Active Inference** and **Software-Defined Networking (SDN)** to support adaptive network routing and congestion management.

## 1. Project Overview

This project explores an intelligent network management approach using Active Inference and Software-Defined Networking.

It combines SDN-based network control with AI-driven decision-making to study how network conditions can be monitored and how routing decisions can adapt to changing traffic and congestion conditions.

The project uses Mininet for network topology emulation, Ryu as the SDN controller, and Python-based components for routing logic and visualization.

This is a collaborative academic major project.

## 2. Objectives

- Explore the application of Active Inference in intelligent network routing.
- Implement a Software-Defined Networking environment.
- Monitor network conditions and congestion.
- Study adaptive routing decisions based on changing network conditions.
- Visualize network behaviour and routing information.
- Explore the integration of blockchain-based components for network identity and verification.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Mininet | Network topology emulation |
| Ryu Controller | SDN network control |
| Active Inference | AI-based decision-making |
| NetworkX | Network graph representation |
| NumPy | Numerical computations |
| PyTorch | Machine learning framework |
| Matplotlib | Visualization |
| Flask | Web application framework |
| Blockchain / Cryptography | Identity and verification components |
| Linux | Network emulation environment |

## 4. System Architecture

The project is organized into multiple components that work together.

**1. Network Topology Layer**
- Creates and manages the emulated network topology.
- Uses Mininet to simulate network devices and connections.
- Implemented through `topology.py`.

**2. SDN Controller Layer**
- Uses the Ryu controller to manage network operations.
- Handles network-related events and controller communication.
- Integrates with the Active Inference routing component.

**3. Active Inference Layer**
- Contains the decision-making logic for adaptive routing.
- Studies network conditions to support routing decisions.
- Includes congestion-related components.

**4. Blockchain Layer**
- Contains components related to controller identity and cryptographic verification.

**5. Visualization Layer**
- Provides a visual representation of network behaviour.
- Uses Python-based visualization components.

## 5. Features

- Software-Defined Networking environment.
- Network topology emulation using Mininet.
- Ryu-based SDN controller integration.
- Active Inference-based routing logic.
- Dynamic network and congestion-related components.
- Network visualization.
- Blockchain-related identity and verification components.

## 6. Installation and Execution

### Prerequisites

- Linux environment (Ubuntu recommended).
- Python 3.
- Mininet.
- Ryu SDN Controller.
- Git.

**Step 1: Clone the repository**

```bash
git clone https://github.com/shihab977/SDN-Active-Inference-Major-Project.git
```

**Step 2: Navigate to the project directory**

```bash
cd SDN-Active-Inference-Major-Project
```

**Step 3: Create a virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Step 4: Install Python dependencies**

```bash
pip install -r requirements.txt
```

**Step 5: Start the Mininet topology**

```bash
sudo python3 topology.py
```

**Step 6: Start the Ryu SDN controller**

In a separate terminal:

```bash
ryu-manager active_inference_dynamic.py --observe-links
```

**Step 7: Run the network visualizer**

In another terminal:

```bash
python3 dynamic_visualizer.py
```

*Note: Run the components in the appropriate Linux environment with Mininet and Ryu installed. Dependency installation and execution may require environment-specific configuration.*

---
