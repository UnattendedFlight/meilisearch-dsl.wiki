# MeiliClient Class

The MeiliClient class is a wrapper around the MeiliSearch Client class. It simplifies the process of managing indexes and interacting with the MeiliSearch server.

## Class Attributes

- `client`: A MeiliSearch Client instance.
- `config`: A dictionary containing the configuration for the MeiliSearch client.
- `indexes`: A dictionary containing the MeiliIndex instances.

## Usage

Here's an example of how to use the MeiliClient class:

```python
from meilisearchdsl import MeiliClient
client = MeiliClient(host="http://127.0.0.1:7700", master_key="my_master_key")

# Get an index
my_index = client.get_index("my_index")

# Perform operations on the index, e.g., add documents
my_index.add_documents([
    {"id": 1, "title": "Hello, world!"},
    {"id": 2, "title": "Second document"},
    {"id": 3, "title": "Second document", "description": "A description"},
])

# Get health status of the MeiliSearch server
health = client.get_health()
print(health)
# > {'status': 'available'}

# Get server statistics
stats = client.get_stats()
print(stats)
# > {
#   "databaseSize": 348733440,
#   "lastUpdate": "2023-03-21T10:40:53.927780291Z",
#   "indexes": {
#       "my_index": {
#           "numberOfDocuments": 3,
#           "isIndexing": False,
#           "fieldDistribution": {
#               "id": 2,
#               "title": 2,
#               "description": 1
#           }
#       },
#       "my_index2": {
#           ...
#       },
#       ...
#   }
# }

# Get server version information
version = client.get_version()
print(version)
# > {
#   "commitSha": "572608c121d960cdf48c2c289a6dfd3dc834873a",
#   "commitDate": "2023-02-23T13:52:56+00:00",
#   "pkgVersion": "1.0.2"
# }
```

## Methods

`get_client(self) -> Client`

- This method returns the MeiliSearch Client instance. If not already connected, it will create a new connection using the provided configuration.

`get_index(self, index_name: str) -> meilisearchdsl.index.MeiliIndex`

- This method returns the MeiliIndex instance for the given index_name. If the index is not found in the indexes dictionary, it will create a new MeiliIndex instance.

`delete_index(self, index_name: str)`

- This method deletes the index with the given index_name. If the index is found in the indexes dictionary, it will also remove it from the dictionary.

`get_indexes(self) -> list`

- This method returns a list of all indexes in the MeiliSearch server.

`get_health(self) -> dict`

- This method returns the health status of the MeiliSearch server as a dictionary.

`get_stats(self) -> dict`

- This method returns various statistics about the MeiliSearch server as a dictionary.

`get_version(self) -> dict`

- This method returns the version information of the MeiliSearch server as a dictionary.
