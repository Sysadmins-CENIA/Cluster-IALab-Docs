# Entornos de Python con uv

[uv](https://docs.astral.sh/uv/) es un gestor de paquetes y entornos de Python. Reemplaza a `pip` y `venv`, es mucho más rápido y **ocupa menos espacio de tu cuota**: cada paquete se guarda una sola vez en tu caché (`~/.cache/uv`) y tus entornos lo enlazan en vez de copiarlo. Si tienes tres entornos con PyTorch, PyTorch ocupa espacio una sola vez.

`uv` ya está instalado en Kraken y en todos los nodos de cómputo, no necesitas instalarlo. Puedes comprobarlo con:

```bash
uv --version
```

Tus entornos y la caché de `uv` viven en tu **home**, que es el mismo en todos los nodos. Por eso, un entorno que creas en Kraken funciona en cualquier nodo de cómputo.

!!! note "pip y venv siguen funcionando"
    No necesitas migrar nada de lo que ya tienes. `uv` es una alternativa que puedes empezar a usar en tus próximos proyectos.

## Opción 1: igual que con pip, pero más rápido

Si ya trabajas con `venv` y `pip`, solo antepón `uv` a los comandos que conoces:

| Antes (pip + venv)                    | Con uv                                   |
|---------------------------------------|------------------------------------------|
| `python -m venv ~/envs/miproy`        | `uv venv ~/envs/miproy --python 3.12`    |
| `source ~/envs/miproy/bin/activate`   | `source ~/envs/miproy/bin/activate`      |
| `pip install numpy pandas`            | `uv pip install numpy pandas`            |
| `pip install -r requirements.txt`     | `uv pip install -r requirements.txt`     |
| `pip freeze > requirements.txt`       | `uv pip freeze > requirements.txt`       |

Si la versión de Python que pides no está disponible, `uv` la descarga automáticamente a tu home (unos 100 MB por versión).

## Opción 2 (recomendada): proyecto con dependencias fijadas

```bash
uv init miproyecto --python 3.12     # crea la carpeta y su pyproject.toml
cd miproyecto
uv add torch numpy                   # agrega dependencias y genera uv.lock
uv run python train.py               # corre dentro del entorno (.venv) del proyecto
```

El archivo `uv.lock` fija las versiones exactas de todas tus dependencias. Súbelo a git junto con tu código: cualquier compañero (o cualquier nodo) reproduce exactamente el mismo entorno con `uv sync`.

## PyTorch con GPU: NVIDIA (CUDA) y AMD (ROCm)

El clúster tiene GPUs de **dos fabricantes**, y PyTorch se instala distinto para cada uno:

| Fabricante | Tecnología | Nodos (GPU) |
|------------|------------|-------------|
| NVIDIA     | CUDA       | ventress (RTX 2080 SUPER), scylla (GTX 1080 Ti y RTX 2080 Ti), hydra (TITAN RTX), yodaxico (GTX 1080 Ti), llaima (A40) |
| AMD        | ROCm       | antuco (Instinct MI210) |

!!! warning "Un entorno de PyTorch sirve para un solo fabricante"
    Un entorno instalado para CUDA no usa las GPUs de antuco, y uno instalado para ROCm no usa las GPUs NVIDIA. Si trabajas en ambos tipos de nodo, crea **un entorno para cada uno** (por ejemplo `~/envs/miproy-cuda` y `~/envs/miproy-rocm`).

Indica siempre el backend de forma explícita con `--torch-backend`. Así no necesitas estar en un nodo con GPU para instalar (puedes hacerlo desde Kraken) y el entorno funciona en todos los nodos de ese fabricante:

```bash
# NVIDIA: cu126 funciona en todas las GPUs NVIDIA del clúster, incluidas las GTX 1080 Ti
uv venv ~/envs/miproy-cuda --python 3.12
source ~/envs/miproy-cuda/bin/activate
uv pip install torch torchvision --torch-backend=cu126

# AMD (antuco): ROCm 7.2, la versión instalada en el nodo
uv venv ~/envs/miproy-rocm --python 3.12
source ~/envs/miproy-rocm/bin/activate
uv pip install torch torchvision --torch-backend=rocm7.2
```

!!! note "¿Por qué no `--torch-backend=auto`?"
    `auto` detecta el driver del nodo donde instalas, no la GPU donde vas a correr. En los nodos con GTX 1080 Ti (scylla, yodaxico) elige CUDA 13, que **ya no soporta esas GPUs**, y el entorno falla al usarlas. `cu126` es compatible con todas las GPUs NVIDIA del clúster.

PyTorch con ROCm usa la misma API que con CUDA: en tu código sigues escribiendo `torch.cuda.is_available()` y `device="cuda"`, y funciona sobre la GPU AMD.

### Proyectos (`uv add`) con PyTorch para NVIDIA

`--torch-backend` solo existe en `uv pip`. En un proyecto (opción 2), indica en tu `pyproject.toml` de dónde sacar PyTorch:

```toml
[[tool.uv.index]]
name = "pytorch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cu126" }]
torchvision = [{ index = "pytorch-cu126" }]
```

Después agrega las dependencias como siempre: `uv add torch torchvision`.

Para antuco (ROCm) usa la opción 1 (`uv venv` + `uv pip install --torch-backend=rocm7.2`): los paquetes de PyTorch para ROCm solo se publican para Linux y `uv lock` no logra resolverlos en un proyecto.

### Usar la GPU AMD de antuco

En antuco, antes de ejecutar tu código, quita la variable `CUDA_VISIBLE_DEVICES`. SLURM la deja vacía en ese nodo y PyTorch con ROCm la interpreta como "ninguna GPU disponible" (`torch.cuda.is_available()` devuelve `False`):

```bash
unset CUDA_VISIBLE_DEVICES
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
# True AMD Instinct MI210
```

Inclúyelo también en tus scripts de `sbatch` para antuco (ver ejemplo más abajo).

## Usar uv en un trabajo de SLURM

Prepara el entorno **antes** de enviar el trabajo (en Kraken o en una sesión `srun --pty`). En el script solo lo ejecutas:

```bash
#!/bin/bash
#SBATCH --job-name=entrenamiento       # Nombre del trabajo
#SBATCH --partition=ialab         # Partición: varía según tu pertenencia (ialab, cenia o general)
#SBATCH --account=ialab           # Account: varía según tu pertenencia (ialab, cenia o default-account)
#SBATCH --qos=regular-ialab       # QoS: varía según tu pertenencia (ej. regular-ialab, regular-cenia o regular-all)
#SBATCH --gres=gpu:1                   # 1 GPU
#SBATCH --comment="Entrenamiento del modelo X"  # Breve descripción del experimento
#SBATCH --output=slurm/logs/%x_%j.log  # Log (%x=nombre del trabajo, %j=ID del trabajo)

cd ~/miproyecto
uv run --frozen python train.py        # usa exactamente lo que está en uv.lock
```

!!! note "Partición, account y QoS según tu pertenencia"
    Los valores de `--partition`, `--account` y `--qos` de este ejemplo varían según tu pertenencia (IALab, CENIA u otra). Revisa cuáles te corresponden en [Políticas de SLURM](slurm_policies.md).

`--frozen` evita que `uv` vuelva a resolver dependencias dentro del trabajo: usa exactamente las versiones de `uv.lock`.

Si usas la opción 1, activa el entorno como siempre dentro del script:

```bash
source ~/envs/miproy/bin/activate
python train.py
```

Ejemplo para la GPU AMD de antuco, con el entorno de ROCm:

```bash
#!/bin/bash
#SBATCH --job-name=entrenamiento-rocm  # Nombre del trabajo
#SBATCH --partition=cenia         # Partición: varía según tu pertenencia (ialab, cenia o general) — aquí, nodos CENIA (antuco)
#SBATCH --account=cenia           # Account: varía según tu pertenencia (ialab, cenia o default-account)
#SBATCH --qos=regular-cenia       # QoS: varía según tu pertenencia (ej. regular-ialab, regular-cenia o regular-all)
#SBATCH --nodelist=antuco              # Nodo con GPU AMD
#SBATCH --gres=gpu:mi210:1             # 1 GPU AMD Instinct MI210
#SBATCH --comment="Entrenamiento del modelo X en ROCm"  # Breve descripción del experimento
#SBATCH --output=slurm/logs/%x_%j.log  # Log (%x=nombre del trabajo, %j=ID del trabajo)

unset CUDA_VISIBLE_DEVICES             # necesario en antuco (ver arriba)
source ~/envs/miproy-rocm/bin/activate
python train.py
```

!!! note "Partición, account y QoS según tu pertenencia"
    Los valores de `--partition`, `--account` y `--qos` de este ejemplo varían según tu pertenencia (IALab, CENIA u otra). Revisa cuáles te corresponden en [Políticas de SLURM](slurm_policies.md).

## Cuidar tu cuota

La caché de `uv` vive en tu home y cuenta para tu cuota de 50 GB. Revisa tu uso con `cluster-quota` (ver [Almacenamiento](../storage.md)) y libera espacio cuando lo necesites:

```bash
du -sh ~/.cache/uv   # cuánto ocupa tu caché
uv cache prune       # borra lo que ningún entorno usa (seguro, hazlo seguido)
uv cache clean       # vacía la caché completa (tus entornos se rearman con uv sync)
```

Para borrar un entorno que ya no usas, elimina su carpeta: `rm -rf ~/envs/miproy` o la carpeta `.venv` del proyecto.

## Errores comunes

- **`ModuleNotFoundError` en el trabajo**: ejecutaste `python` sin activar el entorno. Usa `uv run python ...` o activa el entorno en el script.
- **`Disk quota exceeded`**: ejecuta `uv cache prune`; si no basta, `uv cache clean` y borra entornos que ya no uses.
- **`torch.cuda.is_available()` devuelve `False` en antuco**: falta `unset CUDA_VISIBLE_DEVICES`, o el entorno se instaló para CUDA en vez de ROCm (revisa con `python -c "import torch; print(torch.__version__)"`: debe terminar en `+rocm7.2`).
- **`no kernel image is available for execution on the device` en una GTX 1080 Ti**: el entorno se instaló con CUDA 13 (por ejemplo con `--torch-backend=auto`). Reinstala con `uv pip install torch torchvision --torch-backend=cu126`.
- **`Waiting to acquire lock`**: otro proceso tuyo está usando la caché (por ejemplo, otro trabajo instalando paquetes). Es normal: `uv` espera a que termine y continúa.
