# Q Class

The Q class is a utility class for constructing complex queries with various operators, supporting conditions, logical operators (AND, OR), and negation.

## Class Attributes

- OPERATIONS: An enumeration of supported operations (comparison and existence operators).
- op_map: A dictionary that maps the operation enumeration to their string representation.
- negate_map: A dictionary that maps the operation string representation to its negated counterpart.

## Usage

Here's an example of how to use the Q class to construct a query:

```python
query = Q(category="Programming", price__gt=30)
query &= ~Q(registered__eq=True) | Q(tags__in=["Python", "Django", "Flask", "Django Flask"])
query.to_query_string()
# > '(category = Programming AND price > 30) AND ((registered != True) OR (tags IN [Python,Django,Flask,"Django Flask"]))'
```

## Methods

`to_query_string(self) -> str`

- This method converts the Q object into a query string representation. It handles nested conditions and logical operators.

`to_query_list(self, lvl: int=0) -> list`

- This method converts the Q object into a list of conditions. It handles nested conditions and logical operators. The lvl parameter is used to track the nesting level to ensure it does not exceed the [supported limit](https://docs.meilisearch.com/learn/advanced/filtering_and_faceted_search.html#filter-expressions:~:text=Array%20filters%20can%20have%20a%20maximum%20depth%20of%20two%E2%80%94expressions%20with%20three%20or%20more%20levels%20of%20nesting%20will%20throw%20an%20error.). (2)

## Internal Methods and Operators

`__or__(self, other)`

- The __or__ method combines two Q objects with an OR operator.

`__and__(self, other)`

- The __and__ method combines two Q objects with an AND operator.

`__invert__(self)`

- The __invert__ method negates the current Q object's conditions.

`_clean_value(self, val)`

- This internal method is used to clean and format the values of conditions. It handles different data types and escapes special characters when needed.
- Meilisearch filters usually just takes the data unescaped, unless the value is an operator like `and` or `or`. In that case, the value must be escaped with double quotes.
- Filter values with a space in them must be escaped with double quotes.
