0. Before you do the migrations please install [aiida-plugin-migrator](https://github.com/aiidateam/aiida-plugin-migrator) following the instructions in the corresponding README.

WARNING: make sure you use python3.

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

4. Open the Jupyter notebook that you want to migrate (note: you will probably get an error message) and click on `Edit App` button

4. At the top of the notebook add the following line that will import most of the AiiDA-related classes

```
%aiida
```

5. Then delete the following lines, if present:
```
from aiida import load_dbenv, is_dbenv_loaded
from aiida.backends import settings
if not is_dbenv_loaded():
    load_dbenv(profile=settings.AIIDADB_PROFILE)
```
Those things will be imported by `%aiida` automatically, so no need to keep them
```
from aiida.orm import load_node
from aiida.orm import Code, Computer
from aiida.orm import QueryBuilder
from aiida.orm import Int, Float, Str, Bool
```

6. Replace:
```
from aiida.orm.data.structure import StructureData
```
with
```
from aiida.orm import StructureData
```


```
from aiida.orm.calculation.work import WorkCalculation

```
with
```
from aiida.engine import WorkChain
```

```
from aiida.work.workfunction import workfunction
```
with
```
from aiida.engine import workfunction
```
```
s = SturctureData()
s.get_attrs()
```
with
```
s = SturctureData()
s.attributes
```




7. The workflow submission should now be updated as follows:

```
running = submit(Cp2kCalculation.process(), **inputs_new)
return ToContext(cell_opt=Calc(running))
```
replaced with:
```
running = submit(Cp2kCalculation, **inputs_new)
return ToContext(cell_opt=running)
```

8. Changes to the `QueryBuilder`.
Be aware that joining entities has been modified in the AiiDA 1.0. Compare the [old](https://aiida-core.readthedocs.io/en/stable/querying/querybuilder/usage.html#joining-entities) and the [new ones](https://aiida.readthedocs.io/projects/aiida-core/en/develop/querying/querybuilder/append.html#joining-entities) and modify it accordingly.

Use `WorkChainNode` to query for work chains, `WorkFunctionNode` to query for work functions and `WorkflowNode` to query for both of them.

Use `CalcJobNode` to query for calculations, `CalcFunctionNode` to query for calculation function and `CalculationNode` to query for both of them.