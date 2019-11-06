## Install AiiDA plugin migrator

Before you do the migrations please install the [aiida-plugin-migrator](https://github.com/aiidateam/aiida-plugin-migrator) following the instructions in the corresponding README.

## Prepare a separate git branch and perform automatic migration

1. Enter the app's folder
```
$ cd /path/to/the/app/folder
```

2. Create a new branch called aiida_1.0_migration (or similar):
```
$ git checkout -b  aiida_1.0_migration
```

3. Perform the automatic migration:
```
$ aiida-plugin-migrator.py ./
```

## Manually switch Python kernel

If you try to open a notebook that has not been migrated yet, you will get an error message. AiiDA lab uses Python3, so should do the apps. Therefore, the first thing you need to do is to switch the Python kernel:

1. Open the Jupyter notebook that you want to migrate and click on `Edit App` button

2. Change Python kernel. To achieve that go to the control panel, select `Kernel` -> `Change Kernel` -> `Python 3`

## Fix AiiDA imports

1. At the top of the notebook add the following line that will import quite a number of AiiDA-related classes

```
%aiida
```
Those classes/functions will be imported by `%aiida` automatically, so there is no need to keep their imports:
```
from aiida.orm import load_node
from aiida.orm import Code, Computer
from aiida.orm import QueryBuilder
from aiida.orm import Int, Float, Str, Bool
```

2. Delete the following lines, if present. They are not needed anymore:
```
from aiida import load_dbenv, is_dbenv_loaded
from aiida.backends import settings
if not is_dbenv_loaded():
    load_dbenv(profile=settings.AIIDADB_PROFILE)
```

## Perform some replacements
1. `from aiida.orm.data.structure import StructureData` -> `from aiida.orm import StructureData`
2. `from aiida.orm.calculation.work import WorkCalculation` -> `from aiida.engine import WorkChain`
3. `from aiida.work.workfunction import workfunction` -> `from aiida.engine import workfunction`
4. Access to the node attributes:
```
s = SturctureData()
s.get_attrs()
```
has become:
```
s = SturctureData()
s.attributes
```

## Managing processes
In AiiDA 1.0 to access the process outputs one should use:
```
process.outputs
```
instead of:
```
process.get_outputs_dict()
```

## Managing the work chains
If your app contains work chains, they must also be migrated. Please use [this](https://aiida-core.readthedocs.io/en/latest/concepts/workflows.html) and [this](https://aiida-core.readthedocs.io/en/latest/working/workflows.html) link to consult the current state of the work chains development. The submission of the work chains should be slightly updated. Replace this
```
running = submit(Cp2kCalculation.process(), **inputs_new)
return ToContext(cell_opt=Calc(running))
```
with:
```
running = submit(Cp2kCalculation, **inputs_new)
return ToContext(cell_opt=running)
```

## Changes to the `QueryBuilder`
Be aware that joining entities has been modified in the AiiDA 1.0. Compare the [old](https://aiida-core.readthedocs.io/en/stable/querying/querybuilder/usage.html#joining-entities) and the [new ones](https://aiida.readthedocs.io/projects/aiida-core/en/develop/querying/querybuilder/append.html#joining-entities) and modify it accordingly.

Use `WorkChainNode` to query for work chains, `WorkFunctionNode` to query for work functions and `WorkflowNode` to query for both of them.

Use `CalcJobNode` to query for calculations, `CalcFunctionNode` to query for calculation function and `CalculationNode` to query for both of them.