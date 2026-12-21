# Hardware del Clúster

## Arquitectura

El clúster está compuesto por dos tipos de nodos:

- **Nodo de entrada (Kraken):** punto de acceso al clúster, preparación y envío de tareas. **No ejecuta cargas intensivas.**
- **Nodos de cómputo (Hydra, Scylla, Llaima, etc.):** ejecutan los trabajos y contienen CPU, RAM y GPU compartidos entre usuarios. Algunos nodos son propiedad de IALab y otros de CENIA; cada grupo tiene prioridad en sus propios nodos (ver [Políticas de SLURM](instructions-and-guides/slurm_policies.md)).

![Diagrama de la arquitectura del cluster](img/cluster-architecture.png)

## Nodos de cómputo disponibles

| Nodo | Propiedad | Particiones | Cores | RAM | GPU | GRES (`--gres`) |
|------|-----------|-------------|-------|-----|-----|-----------------|
| Hydra | IALab | `ialab`, `ialab-unlimit`, `general` | 40 | 256 GB | 6× TITAN RTX 24 GB | `gpu:titan_rtx:N` |
| Scylla | IALab | `ialab`, `ialab-unlimit`, `general` | 40 | 256 GB | 4× 1080Ti 11 GB + 3× 2080Ti 11 GB | `gpu:1080_ti:N` / `gpu:2080_ti:N` |
| Yodaxico | IALab | `ialab`, `ialab-unlimit`, `general` | 40 | 192 GB | 8× 1080Ti 11 GB | `gpu:1080_ti:N` |
| Ventress | IALab | `ialab`, `ialab-unlimit`, `general` | 40 | 256 GB | 8× RTX 2080 SUPER 8 GB | `gpu:2080_super:N` |
| Llaima | CENIA | `cenia`, `cenia-unlimit`, `general` | 128 | 962 GB | 8× A40 48 GB | `gpu:a40:N` |
| Antuco | CENIA | `cenia`, `cenia-unlimit`, `general` | 128 | 512 GB | 2× Instinct MI210 64 GB (AMD) | `gpu:mi210:N` |

Las particiones que puedes usar dependen de tu pertenencia (IALab, CENIA u otra); revisa las combinaciones de partición, account y QoS en [Políticas de SLURM](instructions-and-guides/slurm_policies.md).

## Cómo elegir dónde correr

- **Pide un modelo de GPU solo si lo necesitas.** Con `--gres=gpu:N`, Slurm asigna cualquier GPU libre y tu trabajo entra antes. Usa `--gres=gpu:<tipo>:N` (columna GRES) solo cuando tu modelo no cabe en memoria en las GPU de 8 u 11 GB: TITAN RTX (24 GB, Hydra), A40 (48 GB, Llaima) o MI210 (64 GB, Antuco).
- **Antuco usa GPU AMD:** necesita PyTorch con ROCm, no CUDA (ver [Entornos de Python con uv](instructions-and-guides/python_uv.md)).
- **Un trabajo con varias GPU en un nodo** no puede pedir más GPU de las que tiene ese nodo (por ejemplo, máximo 6 en Hydra o 3 RTX 2080 Ti en Scylla).
- Para ver qué está libre ahora, usa `sfree`; para ver los GRES de cada nodo en vivo, `sinfo -N -o "%N %G"`.
