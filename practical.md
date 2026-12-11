```mermaid
flowchart LR
A[Application approved] --> B[Decide payment schedule and required information]
B --> C[Inform applicant] --> D{Supplementary information requested?}
D -- yes ---> E[Receive supplementary information]
E --> X{Account number modified?}
D -- no ---> X
X -- yes ---> Y[Accountant approves modification]
Y --> F[Execute payment]
X -- no ---> F
F --> G{Further payment scheduled?}
G -- yes ---> X
G -- no ---> H[Close application]
```
