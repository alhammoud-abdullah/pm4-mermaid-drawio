```mermaid
flowchart TD
A[Application approved] --> B[Decide payment schedule and required information]
B --> C[Inform applicant] --> D{supplementary information requested}
D --> yes --> E[Recieve supplementary information]
E --> F[Execute payment]
D --> no --> F
F --> {Further payment Schedule?}
G --> yes --> F
G --> no -- H[close applicatio]
```
