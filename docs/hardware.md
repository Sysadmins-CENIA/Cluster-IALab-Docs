# Hardware del Clúster

## Arquitectura

El clúster está compuesto por dos tipos de nodos:

- **Nodo de entrada (Kraken):** punto de acceso al clúster, preparación y envío de tareas. **No ejecuta cargas intensivas.**
- **Nodos de cómputo (Hydra, Scylla, Llaima, etc.):** ejecutan los trabajos y contienen CPU, RAM y GPU compartidos entre usuarios. Algunos nodos son propiedad de IALab y otros de CENIA; cada grupo tiene prioridad en sus propios nodos (ver [Políticas de SLURM](instructions-and-guides/slurm_policies.md)).

![Diagrama de la arquitectura del cluster](img/cluster-architecture.png)

## Nodos de cómputo disponibles

| Nodo | Propiedad | Cores | RAM | GPU |
|------|-----------|-------|-----|-----|
| Hydra | IALab | 40 | 256 GB | 6× TITAN 24 GB |
| Scylla | IALab | 40 | 256 GB | 4× 1080 Ti 11 GB + 3× 2080 Ti 11 GB |
| Yodaxico | IALab | 40 | 192 GB | 8× 1080 Ti 11 GB |
| Ventress | IALab | 40 | 256 GB | 8× 2080 SUPER 8 GB |
| Llaima | CENIA | 128 | 962 GB | 8× A40 48 GB |
| Antuco | CENIA | 128 | 512 GB | 2× Instinct MI210 64 GB (AMD) |
