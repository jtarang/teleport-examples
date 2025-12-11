# Enroll Postgres to Teleport


## Requirements

- Linux Machine
  - This will run the Teleport Agent and proxy database commands/queries

- Postgres Database
  - The ability to configure the database and install certificates


## Login to the Cluster 
```
tsh login --proxy=https://<EXAMPLE-CLUSTER-DOMAIN>.teleport.sh --user=<user-email>@<example>.com
```

## Create the Agent Join Token
```
tctl tokens add --type=db --ttl 5m
```


## Generate the Certificates
```
tctl auth sign --format=db --host=postgres_ssl --out=server --ttl=1h
```
