The experiment handler is designed to provide helper functions for handling experiments


```
from mlflow_wrapper.experiment_handler import ExperimentHandler

exp_handler: ExperimentHandler = ExperimentHandler()
```

This example will connect to your local mlflow instance listening on 127.0.0.1:5000.  
However, the constructor provides option for either a mlflow client (that is already setup properly) 
or another url to connect to. Providing a client will always override the provided URL.


### Create an experiment

Creates a new experiment with the given name. Raises an exception if the experiment already exists.

```
id: str = create_experiment(self, name: str) 
```


### Get experiment by name
Experiments can be queried by name. This function is natively supported by Mlflow. 
However, if an experiment does not exist, it just returns None. 
This function however, accepts a setting to create an experiment if it does not exist on the fly.  

```
experiment_id: str = exp_handler.get_experiment_by_name("Your experiment name", create_experiment=True)
```

