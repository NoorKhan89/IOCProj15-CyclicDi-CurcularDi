# IOCProj15-CyclicDi-CurcularDi
Based on the provided project structure and source code screenshots, this project demonstrates a classic problem in the Spring Framework: Circular Dependency (or Cyclic Dependency) via Constructor Injection.


[ LAYER 3: Complete Runtime ]
               ▲           │
               │           ▼
    [ LAYER 2: Bean B ] ◄──┼──┐ (Needs A to sit on)
         │                 │  │
         ▼                 │  │
    [ LAYER 1: Bean A ] ───┘  │ (Needs B to sit on)
         ▲                    │
         └────────────────────┘
   =================================
    [ LAYER 0: Ground / IoC Core ]
