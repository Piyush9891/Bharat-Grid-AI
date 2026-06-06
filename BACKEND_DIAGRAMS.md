# Bharat-Grid AI - Backend Diagrams & Visualizations

## 🏗️ System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER LAYER                                   │
│  ┌──────────────────┐              ┌──────────────────┐            │
│  │  Web Browser     │              │  Terminal/Console│            │
│  │  (Dashboard)     │              │  (Console Mode)  │            │
│  └────────┬─────────┘              └────────┬─────────┘            │
└───────────┼──────────────────────────────────┼──────────────────────┘
            │                                  │
            ▼                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      PRESENTATION LAYER                              │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Streamlit Server (Port 8501)                     │  │
│  │  • Auto-refresh mechanism                                     │  │
│  │  • Session state management                                   │  │
│  │  • Real-time rendering                                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      APPLICATION LAYER                               │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                   Main Orchestrator (main.py)                 │  │
│  │  • Component coordination                                     │  │
│  │  • Lifecycle management                                       │  │
│  │  • Data flow control                                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
└───────────┬───────────────────┬───────────────────┬─────────────────┘
            │                   │                   │
            ▼                   ▼                   ▼
┌───────────────────┐ ┌───────────────────┐ ┌───────────────────┐
│  Data Simulator   │ │ Distribution      │ │  RAG Engine       │
│  (simulator.py)   │ │ Engine            │ │  (rag_engine.py)  │
│                   │ │ (pathway_         │ │                   │
│ • Node data gen   │ │  pipeline.py)     │ │ • Rule loading    │
│ • Weather sim     │ │                   │ │ • Explanation gen │
│ • Battery sim     │ │ • Priority logic  │ │ • Template format │
│ • 1 Hz frequency  │ │ • Emergency mode  │ │                   │
└───────────────────┘ │ • Allocation      │ └───────────────────┘
                      └───────────────────┘
```

---

## 🔄 Data Flow Diagram

```
START
  │
  ▼
┌─────────────────────────────────────────┐
│  1. DATA GENERATION (Every 1 second)    │
│  ┌─────────────────────────────────┐   │
│  │ DataSimulator.generate_node_data│   │
│  │                                 │   │
│  │ For each of 8 nodes:            │   │
│  │  • Generate weather             │   │
│  │  • Calculate supply/demand      │   │
│  │  • Update battery               │   │
│  │  • Create NodeData object       │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  2. AGGREGATION                         │
│  ┌─────────────────────────────────┐   │
│  │ Main Loop Processing            │   │
│  │                                 │   │
│  │ total_supply = Σ(solar.supply) │   │
│  │ total_demand = Σ(consumer.demand)│  │
│  │ consumers = filter(demand > 0)  │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  3. DISTRIBUTION DECISION               │
│  ┌─────────────────────────────────┐   │
│  │ compute_distribution()          │   │
│  │                                 │   │
│  │ IF supply >= demand:            │   │
│  │   → Allocate to all             │   │
│  │ ELIF supply < hospital_demand:  │   │
│  │   → Emergency mode              │   │
│  │ ELSE:                           │   │
│  │   → Priority allocation         │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  4. AI EXPLANATION                      │
│  ┌─────────────────────────────────┐   │
│  │ RAGEngine.explain_decision()    │   │
│  │                                 │   │
│  │ • Analyze decision context      │   │
│  │ • Match relevant rules          │   │
│  │ • Generate explanation text     │   │
│  │ • Format with emojis            │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  5. VISUALIZATION                       │
│  ┌─────────────────────────────────┐   │
│  │ Dashboard Rendering             │   │
│  │                                 │   │
│  │ • Update history buffers        │   │
│  │ • Render Plotly graph           │   │
│  │ • Display node status           │   │
│  │ • Show AI explanation           │   │
│  │ • Trigger st.rerun()            │   │
│  └─────────────────────────────────┘   │
└──────────────┬──────────────────────────┘
               │
               ▼
           REPEAT (1 Hz)
```

---

## 🧠 Distribution Algorithm Flowchart

```
                    START
                      │
                      ▼
            ┌─────────────────┐
            │ Get supply,     │
            │ demand, nodes   │
            └────────┬────────┘
                     │
                     ▼
            ┌─────────────────┐
            │ Separate nodes  │
            │ by priority:    │
            │ • Hospitals     │
            │ • Pumps         │
            │ • Homes         │
            └────────┬────────┘
                     │
                     ▼
            ┌─────────────────┐
            │ Calculate       │
            │ hospital_demand │
            └────────┬────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │ supply >= demand?     │
         └───────┬───────────────┘
                 │
        ┌────────┴────────┐
        │                 │
       YES               NO
        │                 │
        ▼                 ▼
┌──────────────┐  ┌──────────────────┐
│ CASE 1:      │  │ supply <         │
│ Surplus      │  │ hospital_demand? │
│              │  └────────┬─────────┘
│ Allocate     │           │
│ full demand  │  ┌────────┴────────┐
│ to all nodes │  │                 │
└──────────────┘ YES               NO
                  │                 │
                  ▼                 ▼
         ┌──────────────┐  ┌──────────────┐
         │ CASE 2:      │  │ CASE 3:      │
         │ Emergency    │  │ Shortage     │
         │              │  │              │
         │ • Set flag   │  │ Priority     │
         │ • Hospital   │  │ allocation:  │
         │   gets all   │  │ 1. Hospital  │
         │ • Disconnect │  │ 2. Pumps     │
         │   others     │  │ 3. Homes     │
         └──────────────┘  └──────────────┘
                  │                 │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Create          │
                  │ Distribution    │
                  │ Decision object │
                  └────────┬────────┘
                           │
                           ▼
                         END
```

---

## 💾 Data Structure Relationships

```
┌─────────────────────────────────────────────────────────┐
│                    NodeData                              │
│  ┌───────────────────────────────────────────────────┐ │
│  │ node_id: str                                      │ │
│  │ node_type: NodeType (Enum)                        │ │
│  │ supply_kw: float                                  │ │
│  │ demand_kw: float                                  │ │
│  │ battery_level: float                              │ │
│  │ weather: str                                      │ │
│  │ timestamp: int                                    │ │
│  └───────────────────────────────────────────────────┘ │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ Used by
                       ▼
┌─────────────────────────────────────────────────────────┐
│              DistributionDecision                        │
│  ┌───────────────────────────────────────────────────┐ │
│  │ timestamp: int                                    │ │
│  │ total_supply: float                               │ │
│  │ total_demand: float                               │ │
│  │ allocations: List[NodeAllocation] ────────┐      │ │
│  │ emergency_mode: bool                      │      │ │
│  │ explanation: str                          │      │ │
│  └───────────────────────────────────────────┼──────┘ │
└────────────────────────────────────────────────┼────────┘
                                                 │
                                                 │
                       ┌─────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                 NodeAllocation                           │
│  ┌───────────────────────────────────────────────────┐ │
│  │ node_id: str                                      │ │
│  │ node_type: NodeType                               │ │
│  │ priority: Priority (Enum)                         │ │
│  │ requested_kw: float                               │ │
│  │ allocated_kw: float                               │ │
│  │ is_connected: bool                                │ │
│  └───────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## 🔄 State Management Diagram

```
┌─────────────────────────────────────────────────────────┐
│              Streamlit Session State                     │
│  ┌───────────────────────────────────────────────────┐ │
│  │ st.session_state                                  │ │
│  │  ├─ simulator: DataSimulator                      │ │
│  │  ├─ rag_engine: RAGEngine                         │ │
│  │  ├─ dashboard_state: DashboardState               │ │
│  │  ├─ cycle_num: int                                │ │
│  │  └─ data_generator: Iterator                      │ │
│  └───────────────────────────────────────────────────┘ │
└──────────────────────┬──────────────────────────────────┘
                       │
                       │ Contains
                       ▼
┌─────────────────────────────────────────────────────────┐
│                 DashboardState                           │
│  ┌───────────────────────────────────────────────────┐ │
│  │ supply_history: deque(maxlen=60)                  │ │
│  │ demand_history: deque(maxlen=60)                  │ │
│  │ timestamp_history: deque(maxlen=60)               │ │
│  │ latest_decision: DistributionDecision             │ │
│  │ explanation_log: deque(maxlen=10)                 │ │
│  └───────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘

Circular Buffer (deque):
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
│ 1 │ 2 │ 3 │...│ 58│ 59│ 60│   │   │   │
└───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘
                         ▲
                         │
                    New data pushes
                    old data out
```

---

## ⚡ Performance Timeline

```
Time: 0ms ──────────────────────────────────────────────> 1000ms
      │                                                      │
      ▼                                                      ▼
      START                                              NEXT CYCLE
      │
      ├─ Data Generation (1-2ms)
      │  └─ 8 nodes × random values
      │
      ├─ Aggregation (0.1ms)
      │  └─ Sum supply/demand
      │
      ├─ Distribution (1-2ms)
      │  └─ Priority algorithm
      │
      ├─ Explanation (1-2ms)
      │  └─ Template generation
      │
      ├─ Visualization (3-5ms)
      │  └─ Plotly rendering
      │
      └─ Sleep (990ms)
         └─ Wait for next cycle

Total Processing: <10ms
Idle Time: ~990ms
Update Frequency: 1 Hz (1 second)
```

---

## 🎯 Priority Allocation Visualization

```
Supply: 45 kW | Demand: 62 kW | Shortage: -17 kW

Priority Queue:
┌─────────────────────────────────────────────────────┐
│ CRITICAL (Priority 1)                                │
│ ┌─────────────────────────────────────────────────┐ │
│ │ HOSPITAL_1: 25 kW ✓ ALLOCATED (25 kW)          │ │
│ └─────────────────────────────────────────────────┘ │
│ Remaining: 45 - 25 = 20 kW                          │
└─────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│ MEDIUM (Priority 2)                                  │
│ ┌─────────────────────────────────────────────────┐ │
│ │ PUMP_1: 10 kW ✓ ALLOCATED (10 kW)              │ │
│ │ PUMP_2: 12 kW ✓ PARTIAL (10 kW)                │ │
│ └─────────────────────────────────────────────────┘ │
│ Remaining: 20 - 20 = 0 kW                           │
└─────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│ LOW (Priority 3)                                     │
│ ┌─────────────────────────────────────────────────┐ │
│ │ HOME_1: 5 kW ✗ DISCONNECTED (0 kW)             │ │
│ │ HOME_2: 4 kW ✗ DISCONNECTED (0 kW)             │ │
│ │ HOME_3: 6 kW ✗ DISCONNECTED (0 kW)             │ │
│ └─────────────────────────────────────────────────┘ │
│ Remaining: 0 kW (insufficient supply)               │
└─────────────────────────────────────────────────────┘
```

---

## 🚨 Emergency Mode State Machine

```
                    NORMAL MODE
                         │
                         │ supply >= hospital_demand
                         │
         ┌───────────────┴───────────────┐
         │                               │
         │                               │
    supply drops                    supply OK
         │                               │
         ▼                               │
┌─────────────────┐                      │
│ Check Condition │                      │
│ supply <        │                      │
│ hospital_demand?│                      │
└────────┬────────┘                      │
         │                               │
        YES                              │
         │                               │
         ▼                               │
┌─────────────────┐                      │
│ EMERGENCY MODE  │                      │
│                 │                      │
│ • Set flag=true │                      │
│ • Hospital only │                      │
│ • Disconnect all│                      │
└────────┬────────┘                      │
         │                               │
         │ supply increases              │
         │                               │
         ▼                               │
┌─────────────────┐                      │
│ Check Recovery  │                      │
│ supply >=       │                      │
│ hospital_demand?│                      │
└────────┬────────┘                      │
         │                               │
        YES                              │
         │                               │
         └───────────────────────────────┘
                         │
                         ▼
                  NORMAL MODE
```

---

## 📊 Memory Layout

```
Heap Memory (~50MB total):

┌─────────────────────────────────────────┐
│ Python Runtime & Libraries (30MB)       │
├─────────────────────────────────────────┤
│ Streamlit Server (10MB)                 │
├─────────────────────────────────────────┤
│ Application Data (10MB):                │
│  ├─ Node Data (8 × 200 bytes)          │
│  ├─ History Buffers (60 × 3 × 8 bytes) │
│  ├─ Decision Objects (1KB)              │
│  ├─ Explanation Strings (2KB)           │
│  └─ Plotly Graph Data (5MB)             │
└─────────────────────────────────────────┘

Stack Memory (~1MB):
- Function call stack
- Local variables
- Return addresses
```

---

## 🔧 Module Dependencies

```
main.py
  ├─ imports simulator.py
  │    └─ uses: dataclasses, enum, random, time
  │
  ├─ imports pathway_pipeline.py
  │    └─ imports simulator.py (for data models)
  │
  ├─ imports rag_engine.py
  │    └─ imports simulator.py (for DistributionDecision)
  │
  └─ imports dashboard.py
       ├─ imports streamlit
       ├─ imports plotly
       └─ imports simulator.py (for data models)

External Dependencies:
├─ streamlit (dashboard framework)
├─ plotly (visualization)
├─ pytest (testing)
├─ hypothesis (property testing)
├─ pandas (data handling)
└─ numpy (numerical operations)
```

---

## 🎨 Dashboard Component Tree

```
Streamlit App
│
├─ Page Config
│  ├─ Title: "Bharat-Grid AI"
│  ├─ Icon: 🌞
│  └─ Layout: wide
│
├─ Header Section
│  └─ Main Title + Subtitle
│
├─ Emergency Alert (conditional)
│  └─ Red banner if emergency_mode=true
│
├─ Supply vs Demand Graph
│  ├─ Plotly Figure
│  │  ├─ Supply Trace (green)
│  │  └─ Demand Trace (red)
│  └─ 60-second rolling window
│
├─ Grid Status Metrics
│  ├─ Column 1: Total Supply
│  ├─ Column 2: Total Demand
│  └─ Column 3: Balance
│
├─ Node Status Section
│  ├─ Column 1: Active Nodes
│  │  └─ List with green checkmarks
│  └─ Column 2: Disconnected Nodes
│     └─ List with red X marks
│
└─ AI Explanation Log
   └─ Expandable text area
      └─ Latest explanation with formatting
```

---

These diagrams provide a complete visual understanding of the Bharat-Grid AI backend architecture! 🚀
