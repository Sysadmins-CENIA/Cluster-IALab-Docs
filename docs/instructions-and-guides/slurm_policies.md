# Políticas de SLURM

Debido a la diversidad de cargas de trabajo existentes en el clúster, se ha definido una política de uso de recursos que establece las condiciones bajo las cuales los usuarios pueden ejecutar sus trabajos.

La política busca distribuir los recursos de manera equilibrada entre los usuarios, priorizando los trabajos de corta duración y menor consumo de recursos, al mismo tiempo que considera el uso histórico de cada usuario para evitar una utilización desproporcionada de los recursos disponibles.

A continuación, se describen las particiones, colas de trabajo (QoS) y mecanismos de priorización utilizados por Slurm.

## Particiones

Las particiones son la forma en que se agrupan los nodos del clúster de acuerdo con sus características y capacidades. Cada partición define un conjunto de nodos sobre los cuales pueden ejecutarse los trabajos asociados a ella.

En el clúster se han definido las siguientes particiones:

| **Partición**   | **Nodos**                                         | **Accounts permitidos** | **QoS permitidos**          |
| --------------- | ------------------------------------------------- | ----------------------- | --------------------------- |
| `ialab`         | hydra, scylla, ventress, yodaxico                 | `ialab`                 | `regular-ialab`             |
| `ialab-unlimit` | hydra, scylla, ventress, yodaxico                 | `ialab`                 | `debug-ialab`, `long-ialab` |
| `cenia`         | antuco, llaima                                    | `cenia`                 | `regular-cenia`             |
| `cenia-unlimit` | antuco, llaima                                    | `cenia`                 | `debug-cenia`, `long-cenia` |
| `general`       | antuco, hydra, llaima, scylla, ventress, yodaxico | `default-account`       | `regular-all`               |

Los nodos hydra, scylla, ventress y yodaxico son propiedad de IALab, y los nodos antuco y llaima son propiedad de CENIA. Los usuarios de cada entidad tienen acceso preferente a sus propios nodos. Esto no impide usar nodos de otra propiedad si hay recursos disponibles y no hay usuarios de esa entidad esperando cómputo; sin embargo, si un usuario IALab está usando un nodo CENIA y llega un trabajo de un usuario CENIA, Slurm dará prioridad al trabajo del usuario CENIA y re-encolará el otro trabajo.

Las particiones `ialab`, `cenia` y `general` poseen límites de recursos definidos para controlar la cantidad de CPU y memoria que puede utilizar un trabajo en función de las GPUs solicitadas.

Las particiones `ialab-unlimit` y `cenia-unlimit` están destinadas a trabajos que requieren una mayor cantidad de recursos y, por lo tanto, no poseen los mismos límites máximos de CPU y memoria establecidos en sus respectivas particiones limitadas.

En todas las particiones se reservan 4 CPU y 24 GB de memoria de cada nodo para el sistema.

### Relación entre GPUs, CPU y memoria

En las particiones con límites definidos, la cantidad de GPUs solicitadas por un trabajo determina también la cantidad de CPU y memoria que este podrá utilizar de acuerdo con la configuración de la partición.

| **Partición**        | **Memoria por GPU** | **CPU por GPU** | **Máx. memoria por nodo** | **Máx. CPU por nodo** |
| -------------------- | ------------------- | --------------- | ------------------------- | --------------------- |
| `ialab`, `general`   | 20 GB               | 4               | 80 GB                     | 16                    |
| `cenia`              | 111 GB              | 15              | 444 GB                    | 60                    |

Por ejemplo, en `ialab`, donde se establecen 4 CPU y 20 GB de memoria por GPU, un trabajo que solicite 2 GPUs podrá disponer de hasta 8 CPU y 40 GB de memoria, siempre respetando los límites máximos definidos para el nodo.

Por este motivo, la cantidad de GPUs solicitadas por un trabajo no debe considerarse únicamente como un límite de aceleradores, ya que también afecta la cantidad de CPU y memoria que puede utilizar.

## Colas de trabajo (QoS)

Las colas de trabajo son el mecanismo utilizado por Slurm para clasificar y gestionar los trabajos enviados al clúster de acuerdo con distintas políticas de ejecución. Estas se implementan mediante **Quality of Service (QoS)**, que permiten establecer diferentes condiciones y restricciones para los trabajos asociados a cada cola.

Cada QoS define parámetros como el tiempo máximo de ejecución, la cantidad de recursos que puede utilizar un trabajo, la cantidad de trabajos que un usuario puede ejecutar simultáneamente y la prioridad asociada a la cola.

En el clúster se han definido las siguientes colas de trabajo:

| **QoS**         | **Límite<br>de tiempo** | **Máx. GPUs<br>por job** | **Máx. jobs<br>simultáneos** | **Máx.<br>submits** | **Particiones** | **Prioridad** | **Preemptable por**  |
| --------------- | ----------------------- | ------------------------ | ---------------------------- | ------------------- | --------------- | ------------- | -------------------- |
| `debug-ialab`   | 1 hora                  | Sin límite               | 1                            | 4                   | `ialab-unlimit` | Alta          | Ninguna              |
| `regular-ialab` | 24 horas                | 4                        | 4                            | 32                  | `ialab`         | Media         | Ninguna              |
| `long-ialab`    | 120 horas               | Sin límite               | 1                            | 4                   | `ialab-unlimit` | Media         | `debug-ialab`        |
| `debug-cenia`   | 1 hora                  | Sin límite               | 1                            | 4                   | `cenia-unlimit` | Alta          | Ninguna              |
| `regular-cenia` | 24 horas                | 4                        | 4                            | 32                  | `cenia`         | Media         | Ninguna              |
| `long-cenia`    | 120 horas               | Sin límite               | 1                            | 4                   | `cenia-unlimit` | Media         | `debug-cenia`        |
| `regular-all`   | 24 horas                | 4                        | 4                            | 16                  | `general`       | Baja          | Todas las anteriores |
| `reserved`      | Configurable            | Sin límite               | Sin límite                   | Configurable        | Cualquiera      | Alta          | Ninguna              |

**NOTA:** Las colas de trabajo `long-ialab`, `long-cenia` y `regular-all` son **preempteables**. Esto significa que los jobs de `long-ialab` pueden ser puestos en pausa únicamente por jobs de `debug-ialab`, los de `long-cenia` únicamente por jobs de `debug-cenia`, y los de `regular-all` por jobs de cualquiera de las demás colas. Esta pausa hace `REQUEUE` de los jobs, lo que significa que empezarán de 0, por lo que es importante que puedan programar sus jobs con checkpoints para evitar perder progreso. Sin embargo, los jobs que corran en estas colas tienen una protección de 2 horas antes de poder ser elegibles de preemption, la cual se vuelve a aplicar cada vez que un job re-encolado vuelve a ejecutarse.

**NOTA:** La cola de trabajo `reserved` no está asignada por defecto a ningún usuario ni account. Esta se utiliza en casos donde se requiera reservar uno o más nodos completos mediante las [Reservations](https://slurm.schedmd.com/reservations.html) de Slurm, y su acceso es gestionado por el equipo de administración según las necesidades de los usuarios.

### Uso de nodos de otra entidad (sobrecupo)

Cada entidad tiene acceso preferente a sus propios nodos, pero cuando hay recursos libres en los nodos de otra entidad puedes usarlos "en sobrecupo". A cambio, tu trabajo puede ser desalojado (re-encolado) si llega un usuario de la entidad dueña.

| **Tu afiliación** | **Nodos propios**<br>(uso preferente) | **Nodos en sobrecupo**<br>(si están libres) | **Partición / Account / QoS para sobrecupo**  | **¿Pueden desalojarte?** |
| ----------------- | ------------------------------------- | ------------------------------------------- | --------------------------------------------- | ------------------------ |
| IALab             | hydra, scylla, ventress, yodaxico     | antuco, llaima                              | `general` / `default-account` / `regular-all` | Sí, cualquier trabajo de otra QoS (tras 2 h de protección) |
| CENIA             | antuco, llaima                        | hydra, scylla, ventress, yodaxico           | `general` / `default-account` / `regular-all` | Sí, cualquier trabajo de otra QoS (tras 2 h de protección) |
| Otra afiliación   | —                                     | Todos                                       | `general` / `default-account` / `regular-all` | Sí, cualquier trabajo de otra QoS (tras 2 h de protección) |

**Ejemplo:** eres de IALab y los nodos IALab están llenos, pero `llaima` tiene GPUs libres. Envías tu trabajo con `--partition=general --qos=regular-all` y empieza a correr en `llaima`. Tres horas después, un usuario CENIA envía un trabajo con `regular-cenia`: Slurm re-encola el tuyo, que volverá a empezar desde 0 cuando haya espacio.

!!! tip "Usa checkpoints"
    Como un trabajo en sobrecupo puede reiniciarse desde 0, guarda checkpoints periódicos para no perder progreso.

## Accounts

En Slurm, los accounts permiten asociar los trabajos a una cuenta determinada para efectos de administración, seguimiento y aplicación de políticas de uso de recursos.

En el clúster, cada usuario pertenece a un account según su afiliación, y este debe ser especificado al momento de enviar los trabajos:

| **Afiliación**            | **Account**       |
| ------------------------- | ----------------- |
| IALab                     | `ialab`           |
| CENIA                     | `cenia`           |
| Ninguna de las anteriores | `default-account` |

**NOTA: Además, todos los usuarios están vinculados a `default-account`, que es el único account aceptado en la partición `general`. Para usar `general` (por ejemplo, en sobrecupo) debes indicar `--account=default-account`, aunque seas de IALab o CENIA.**

Para trabajos enviados mediante scripts, se debe indicar el account utilizando la directiva `#SBATCH`:

```bash
#SBATCH --account=ialab
```

En el caso de utilizar `srun` directamente, se debe especificar mediante el parámetro correspondiente:

```bash
srun --account=ialab ...
```

Reemplaza `ialab` por `cenia` o `default-account` según corresponda. Se recomienda incorporar esta configuración en todos los trabajos para asegurar que Slurm pueda asociarlos correctamente al account correspondiente.

## Priorización de trabajos

La priorización de los trabajos se realiza mediante el **[Multifactor Priority Plugin](https://slurm.schedmd.com/priority_multifactor.html)** de Slurm. Este mecanismo calcula una prioridad para cada trabajo utilizando distintos factores, los cuales determinan qué trabajos tienen mayor probabilidad de ser seleccionados para su ejecución cuando los recursos se encuentran disponibles.

La prioridad no depende de un único criterio. Slurm combina diferentes factores para determinar la prioridad final de cada trabajo.

Los factores considerados dentro de la política definida para el clúster son:

* **Age Factor**: considera el tiempo que el trabajo lleva esperando en la cola. Mientras más tiempo permanece en estado `PENDING`, mayor es su aporte a la prioridad.
* **Job Size Factor**: considera la cantidad de recursos solicitados por el trabajo. En esta política se favorece a los trabajos que solicitan menos recursos.
* **Fair-Share Factor**: considera el uso histórico de recursos del usuario. Mientras más recursos ha consumido respecto de los demás usuarios, menor es este factor.
* **QoS Factor**: corresponde a la prioridad asociada a la cola de trabajo (QoS) seleccionada para ejecutar el trabajo.

Los pesos definidos inicialmente para estos factores son:

| **Factor** | **Peso**  | **Peso relativo aproximado** |
| ---------- | --------- | ---------------------------- |
| Age        | 1.000     | 0,09 %                       |
| Job Size   | 10.000    | 0,90 %                       |
| Fair-Share | 100.000   | 9,00 %                       |
| QoS        | 1.000.000 | 90,01 %                      |

La prioridad final se obtiene conceptualmente mediante la combinación de estos factores:

```text
Job_Priority =
    (1000 * Age_Factor)
  + (10000 * Job_Size_Factor)
  + (100000 * FairShare_Factor)
  + (1000000 * QOS_Factor)
```

Los valores utilizados por cada factor son calculados internamente por Slurm y pueden variar según las características y el historial de utilización de cada trabajo y usuario.

### Factor de edad (Age Factor)

El factor de edad considera el tiempo que un trabajo permanece en estado `PENDING` desde el momento en que fue enviado. A medida que aumenta el tiempo de espera, también aumenta su contribución al cálculo de prioridad.

En esta política, el factor de edad posee una influencia relativamente baja frente a los demás factores. Su objetivo es evitar que un trabajo permanezca indefinidamente en espera, pero sin desplazar de forma significativa a trabajos pertenecientes a colas con una prioridad superior.

Se establece inicialmente un peso de:

```text
PriorityWeightAge = 1000
```

El factor comenzará a aumentar la prioridad del trabajo cuando este lleve más de 1 día en estado `PENDING`.

### Factor de tamaño del job (Job Size Factor)

El factor de tamaño considera la cantidad de recursos solicitados por un trabajo.

En la política definida para el clúster, se busca otorgar una mayor prioridad relativa a los trabajos que requieren una menor cantidad de recursos.

Esto permite favorecer la ejecución de trabajos pequeños, particularmente aquellos asociados a las colas `debug-ialab` y `debug-cenia`. De esta forma, trabajos que requieren pocos recursos pueden entrar y finalizar rápidamente sin tener que esperar necesariamente a que exista suficiente capacidad disponible para trabajos de mayor tamaño.

Este factor posee un peso de:

```text
PriorityWeightJobSize = 10000
```

Por lo tanto, entre trabajos con características similares, aquellos que requieran una menor cantidad de recursos podrán obtener una prioridad relativa superior.

### Factor de Fair-Share

El factor de Fair-Share permite considerar el uso histórico de recursos realizado por los usuarios al determinar la prioridad de sus trabajos.

A medida que un usuario utiliza una mayor cantidad de recursos respecto de los demás usuarios, su factor de Fair-Share disminuye y, por lo tanto, sus nuevos trabajos pueden recibir una menor prioridad.

El objetivo de este mecanismo es distribuir de manera más equitativa los recursos del clúster, evitando que un usuario que haya utilizado una cantidad considerable de recursos tenga una ventaja permanente sobre aquellos que han tenido un menor nivel de utilización.

Este factor posee un peso de:

```text
PriorityWeightFairshare = 100000
```

Por lo tanto, el uso histórico de recursos tendrá una influencia considerable en la prioridad de los trabajos.

Un usuario que utilice recursos de manera intensiva durante un período determinado verá reducida progresivamente la prioridad asociada al Fair-Share de sus trabajos posteriores.

### Recuperación de prioridad mediante Half-Life Decay

Para evitar que el historial de utilización afecte permanentemente la prioridad de un usuario, Slurm utiliza el mecanismo **Half-Life Decay**.

Este mecanismo permite reducir progresivamente la influencia del uso histórico sobre el Fair-Share.

La configuración considerada para esta política establece un período de recuperación de 7 días.

Por ejemplo, si el uso considerado para un usuario corresponde a 1.000 horas de GPU y posteriormente deja de utilizar recursos, su influencia histórica se reducirá progresivamente:

```text
Semana 1: 1000 horas
Semana 2:  500 horas
Semana 3:  250 horas
Semana 4:  125 horas
...
```

Esto no significa que se elimine completamente el historial cada siete días. En cambio, la influencia del uso acumulado se reduce a la mitad durante cada período de Half-Life.

De esta manera, un usuario que haya utilizado muchos recursos podrá recuperar progresivamente su prioridad si posteriormente reduce su consumo.

### Actualización del cálculo de prioridad

El período de Half-Life y la frecuencia con la que Slurm recalcula la prioridad son mecanismos diferentes.

El **Half-Life Decay** determina cuánto tarda en reducirse la influencia del uso histórico, mientras que `PriorityCalcPeriod` determina cada cuánto tiempo se realizan los cálculos relacionados con la prioridad.

Para esta política se considera:

```text
PriorityCalcPeriod = 5 minutos
```

Por lo tanto, los factores que determinan la prioridad pueden ser recalculados periódicamente. Como consecuencia, la prioridad de un trabajo que se encuentra actualmente en estado `PENDING` puede cambiar mientras permanece en la cola.

### Factor de cola de trabajo (QoS Factor)

El factor de QoS corresponde al valor de prioridad asociado a la cola de trabajo seleccionada para ejecutar un trabajo.

Cada QoS posee una prioridad determinada de acuerdo con las necesidades que busca cubrir dentro de la política del clúster.

En esta política:

* `debug-ialab`, `debug-cenia` y `reserved` poseen una prioridad alta.
* `regular-ialab`, `regular-cenia`, `long-ialab` y `long-cenia` poseen una prioridad media.
* `regular-all` posee una prioridad baja.

Por este motivo, los usuarios deben seleccionar la cola que mejor se adapte a las características de su trabajo.

La elección de una QoS determina tanto las restricciones de ejecución del trabajo como su prioridad relativa frente a otros trabajos que se encuentren esperando recursos.

El peso definido para este factor es:

```text
PriorityWeightQOS = 1000000
```

Debido a su elevado peso, la QoS seleccionada constituye actualmente el factor con mayor influencia sobre la prioridad final de un trabajo.

## Solicitud de recursos computacionales adicionales

En caso de requerir una cantidad de recursos superior a los límites establecidos para las colas o particiones disponibles, se deberá consultar el procedimiento correspondiente para la [Solicitud de Recursos Adicionales](../additional_resources.md).

La administración del clúster revisará la solicitud de acuerdo con las necesidades del trabajo y la disponibilidad de recursos, de ser aceptada, la reserva se asignará mediante las [Reservations](https://slurm.schedmd.com/reservations.html) de Slurm y se enviarán los pasos para ocupar la reserva de recursos. Puedes consultar las reservas vigentes y durante cuánto tiempo estarán reservados los nodos con `scontrol show reservation`.
