# docker_logging
## How to setup logging on Docker using EFK (Elasticsearch, Fluentd and Kibana) ##

The Elasticsearch, Kibana and APM version used in the docker-compose file is version 8.18.0.

Once the containers in the stack are up and running fine, make sure you create the kibana_system user account to enable Kibana access to Elasticsearch by running the script below and following the instructions:
```
docker exec -it elasticsearch bin/elasticsearch-reset-password -u kibana_system --interactive
```

Indices created are now created under Data Streams. The indices would be hidden because of a fullstop in front of the index.
If the name of an index is docker-logs-* (based on the efk_stack/fluentd/conf/fluent.conf config file):

The Daily Data Stream name would look like this: docker-logs-2026.07.02

Daily index created would look like this: .ds-docker-logs-2026.07.02-2026.07.02-000001

Deleting an index using ILM also deletes the Data Stream that the index is created in.

Newer Elasticsearch versions already have default Index Templates that automatically filters out Data Streams and Indices that start with "logs", "otel" and manages them, we won't create our indices starting with these words. Applying our own policy on the Data Streams and Indices won't work because they are managed by another policy.
Hence we used the word "docker-logs" so that the Dat Streams and indices created won't be automatically managed by any default Index Templates.

#### Create a policy (where min_age is the highest age for a log/index):
```
PUT _ilm/policy/deleteOldIndices
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {}
      },
      "delete": {
        "min_age": "5d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

#### Assign new policy to existing docker-logs-* indices:
```
PUT docker-logs-*/_settings
{
  "index.lifecycle.name": "deleteOldIndices"
}
```

#### Create template for docker-logs-* indices:
```
PUT _index_template/docker-logs-template
{
  "index_patterns": ["docker-logs-*"],
  "data_stream": {},
  "priority": 500,
  "template": {
    "settings": {
      "index.lifecycle.name": "deleteOldIndices"
    }
  }
}
```
