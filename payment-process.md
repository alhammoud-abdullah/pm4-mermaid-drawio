```mermaid
flowchart LR
A[Application approved] --> B[Decide payment schedule and required information]
B --> C[Inform applicant] --> D{Supplementary information requested?}
D -- yes ---> E[Receive supplementary information]
E --> F[Execute payment]
D -- no ---> F
F --> G{Further payment scheduled?}
G -- yes ---> F
G -- no ---> H[Close application]
```
