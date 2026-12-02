```mermaid
flowchart LR
A[Application approved] --> B[Decide payment schedule and required information]
B --> C[Inform applicant] --> D{supplementary information requested?}
D -- yes ---> E[Receive Supplementary information]
E --> F[Execute payment]
D -- no ---> F
F --> G{Further payment scheduled?}
G -- yes ---> F
G -- no ---> H[Close application]
```
