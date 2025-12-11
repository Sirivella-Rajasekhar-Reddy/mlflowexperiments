# ML Flow Experiments

https://dagshub.com/Sirivella-Rajasekhar-Reddy/mlflowexperiments.mlflow

import dagshub
dagshub.init(repo_owner='Sirivella-Rajasekhar-Reddy', repo_name='mlflowexperiments', mlflow=True)

import mlflow
with mlflow.start_run():
  mlflow.log_param('parameter name', 'value')
  mlflow.log_metric('metric name', 1)