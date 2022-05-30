


# Zulia Admin
The `zuliaadmin` command supports managing indexes and index aliases in the cluster as well as other function not included in querying or backups/exporting.

All zuliaadmin options can use the following options
```
--port=<port>   Zulia Port
--routing       Use smart routing to route request to the correct node
                        (do not use with ssh port forwarding)
--server, --address=<address>
```

## Cluster Nodes

### Display Cluster Nodes
```bash
zuliaadmin displayNodes
```

### Display Active Cluster Nodes
```bash
zuliaadmin displayNodes --activeOnly
```


## Index Management

### Display Indexes
```bash
zuliaadmin displayIndexes
# add node location as well in addition to the index name
zuliaadmin displayIndexes --detailed
```

### Display Doc Count for Index(es)
```bash
bash zuliaadmin docCount --index someIndex
bash zuliaadmin docCount --index "some*"
bash zuliaadmin docCount --index someIndex --index someIndex2
bash zuliaadmin docCount --indexes someIndex,someIndex2
```

### Clear Index (Remove documents without deleting the index)
```bash
bash zuliaadmin clearIndex --index someIndex
bash zuliaadmin clearIndex --index "some*"
bash zuliaadmin clearIndex --index someIndex --index someIndex2
bash zuliaadmin clearIndex --indexes someIndex,someIndex2
```

### Delete Index (Remove documents without deleting the index)
```bash
bash zuliaadmin deleteIndex --index someIndex
bash zuliaadmin deleteIndex --index "some*"
bash zuliaadmin deleteIndex --index someIndex --index someIndex2
bash zuliaadmin deleteIndex --indexes someIndex,someIndex2

# Also delete associated files
bash zuliaadmin deleteIndex --index someIndex --deleteAssociated
```

### Optimize Index (Merge index to a single segment, only recommended for a not frequently changing index)
```bash
bash zuliaadmin optimizeIndex --index someIndex
bash zuliaadmin optimizeIndex --index "some*"
bash zuliaadmin optimizeIndex --index someIndex --index someIndex2
bash zuliaadmin optimizeIndex --indexes someIndex,someIndex2
```

### Reindex (In place reindex of content)
```bash
bash zuliaadmin reindex --index someIndex
bash zuliaadmin reindex --index "some*"
bash zuliaadmin reindex --index someIndex --index someIndex2
bash zuliaadmin reindex --indexes someIndex,someIndex2
```

## Index Alias Management

### Create index alias
```bash
# create an index to allow searching index news2020 by the name news
zuliadmin createAlias --alias news --index news2022
```

### Delete index alias
```bash
zuliaadmin deleteAlias --alias someAlias
zuliaadmin deleteAlias --alias someAlias --alias someAlias2
zuliaadmin deleteAlias --alias "some*"
```

### Display index aliases
```bash
zuliaadmin displayAliases
```

### Export index aliases
```bash
zuliaadmin exportAliases -f=myIndexAliases.json --alias myAlias
zuliaadmin exportAliases -f=myIndexAliases.json --alias myAlias,myAlias2
zuliaadmin exportAliases -f=myIndexAliases.json --alias "*"
```

### Import index aliases (expects format of export index aliases)
```bash
zuliaadmin importAliases -f=myIndexAliases.json
```

