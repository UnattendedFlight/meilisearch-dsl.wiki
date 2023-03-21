# MeiliIndex Class Documentation

The MeiliIndex class is a convenient wrapper for interacting with MeiliSearch indexes. It provides an easy-to-use interface for performing common operations, such as adding, updating, and searching documents, as well as managing index settings and attributes.

## Creating a MeiliIndex instance

```python
from meilisearchdsl import MeiliClient
from meilisearchdsl.index import MeiliIndex

client = MeiliClient("http://127.0.0.1:7700", "your_master_key")
index = client.get_index("your_index_name")
# or
index = MeiliIndex("your_index_name", client)
```

***

## Example usage

```python
from meilisearch_dsl import Q, MeiliClient, MeiliIndex

# Then, create a MeiliSearch client and index:
client = MeiliClient(host="http://127.0.0.1:7700", master_key="your_master_key")
index = client.get_index("your_index_name")
# or
index = MeiliIndex("your_index_name", client)


# Adding documents to the index

documents = [
    {"id": 1, "title": "Python for Beginners", "price": 20},
    {"id": 2, "title": "Advanced Python", "price": 30},
    {"id": 3, "title": "Python for Data Science", "price": 40},
    {"id": 4, "title": "C++ for Beginners", "price": 50},
    {"id": 5, "title": "Advanced C++", "price": 60},
    {"id": 6, "title": "C++ for Data Science", "price": 70},
    {"id": 7, "title": "Javascript for Beginners", "price": 80},
    {"id": 8, "title": "Advanced Javascript", "price": 90},
    {"id": 9, "title": "Javascript for Data Science", "price": 100},
    {"id": 10, "title": "Java for Beginners", "price": 110},
    {"id": 11, "title": "Advanced Java", "price": 120},
    {"id": 12, "title": "Java for Data Science", "price": 130},
]
index.add_documents(documents)
```

## Searching the index

```python
# Performing a search without filters

results = index.search("Python")
print(results)

# Performing a search with filters

filtered_query = Q("price", gt=20)
results = index.search("Python", q=filtered_query)
print(results)
```

## Updating documents in the index

```python
document = {"id": 1, "title": "Python for Beginners", "price": 25}
index.update_document(document)
```

## Deleting a document from the index

```python
index.delete_document(1)
```

## Updating index settings

```python
settings = {
    "searchableAttributes": ["title", "price"],
    "displayedAttributes": ["title", "price"],
    "filterableAttributes": ["price"],
}
index.update_settings(settings)
```

With the MeiliIndex class and its methods, you can easily manage your MeiliSearch indexes and perform various operations on documents and settings. This wrapper simplifies the process of working with MeiliSearch in Python, allowing you to focus on the core aspects of your application.


## MeiliIndex methods

`get_index(index_name: str, primary_key: str = None, options: Dict[str, Any] | None = None) -> Index`

* Retrieve an index by name. If the index does not exist, it will be created using the provided primary_key and options.

`update_filterable_attributes(attributes: List[str]) -> TaskInfo`

* Update the filterable attributes of the index. Returns a TaskInfo object.

`update_searchable_attributes(attributes: List[str]) -> TaskInfo`

* Update the searchable attributes of the index. Returns a TaskInfo object.

`update_displayed_attributes(attributes: List[str]) -> TaskInfo`
* Update the displayed attributes of the index. Returns a TaskInfo object.

`update_ranking_rules(rules: List[str]) -> TaskInfo`
* Update the ranking rules of the index. Returns a TaskInfo object.

`get_settings() -> Dict[str, Any]`
* Retrieve the settings of the index.

`update_settings(settings: Dict[str, Any]) -> TaskInfo`
* Update the settings of the index. Returns a TaskInfo object.

`add_documents(documents: List[Dict[str, Any]], primary_key: Optional[str] = None) -> TaskInfo`
* Add a list of documents to the index. Returns a TaskInfo object.

`update_document(document: Dict, primary_key: str | None = None) -> TaskInfo`
* Update a single document in the index. Returns a TaskInfo object.

`delete_document(document_id: str) -> TaskInfo`
* Delete a document from the index by its ID. Returns a TaskInfo object.

`delete_all_documents() -> TaskInfo`
* Delete all documents from the index. Returns a TaskInfo object.

`search(search_string, q: meilisearchdsl.query.Q | None = None, opt_params: Dict[str, Any] | None = None) -> Dict[str, Any]`
* Perform a search on the index using a search string and optional filters (as a Q object) and parameters. Returns a dictionary containing the search results.

## Private methods
`_await_running_task(taskInfo: Dict[str, Any])`
* Waits for a running task to complete, with a default timeout of 10 seconds.

`_call_long_index_method(function, *args, **kwargs)`
* Wrapper for calling index methods that return a TaskInfo object, and then waits for the task to complete using _await_running_task().
