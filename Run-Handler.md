# Run Handler



The run handler is designed to extend to already existing mlflow api with convenience functions.
Like the experiment handler, the constructor supports parameters for an already created client or an
url to connect to a mlflow server instance.

```
from mlflow_wrapper.run_handler import RunHandler

run_handler: RunHandler = RunHandler()
```

### Get Run by Id
This function is included for completeness. Mlflows api offers this function as well.

```
get_run_by_id(self, experiment_id: str, run_id: str) -> Optional[Run]:

run:Run = run_handler.get_run_by_id(expiremnt_id, run_id)

```

Returns a run if found, else returns None

### Get Run Id By Name

Returns the run id for a run with the given name.  
As multiple runs can have the same names, the first run with this name will be returned.  
If the parent run id is provided, only a run that matches the name inside the parent run will be returned.


```
run_id: str = get_run_id_by_name(self, experiment_id: str, run_name: str, parent_run_id: str = None)

```


### Get Run by Name

Returns a run by name. Similar to other functions this returns only the first occurrence of the run with the name.
If a parent run id is provided, only children runs will be checked and if found returned

```
run: Run = run_handler.get_run_by_name(self, experiment_id: str, run_name: str, parent_run_id: str = None)
```


### Get parent and child run
Returns a list of runs, containing both parent run and all related child runs.
If no run is found, returns an empty list

```
runs: List = run_handler.get_run_and_child_runs(self, experiment_id: str, run_name: str) -> List:
```

### Delete parent and child runs

Mlflow allows to delete runs. However, if the parent run is deleted, the children runs are not deleted.
This function offers the ability to delete all runs for a given parent run.

```
run_handler.delete_runs_and_child_runs(self, experiment_id: str, run_name: str)
```


### Download artifacts

Mlflow allows to download artifacts. However, this can be sometimes tedious when a lot of files should be downloaded.
The function can download all artifacts by either one run or a list of runs.

```
run_handler.download_artifacts(self, save_path: Union[Path, str], run: Run = None, runs: [] = None,
                           mlflow_folder: str = None)
```

