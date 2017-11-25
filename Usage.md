# Usage

Detailed usage of each function can be found here.

## Data types
### `bmgraph_t`

An abstract data type. A pointer to internal struct `_bmgraph_t`. Declared as `typedef struct _bmgraph_t *bmgraph_t;`

### `vertex_t`

Declared as `typedef uint32_t vertex_t`.

## Functions
### `bmgraph_t mkgraph(uint32_t nv)`
Malloc a _bmgraph_t struct and initialize all fields inside the struct.

#### Return value
On success, pointer to the malloc'd struct (a.k.a `bmgraph_t`) is returned. Otherwise `NULL` would be returned.

### `int mkedge(bmgraph_t g, vertex_t from, vertex_t to)`
Create an edge from vertex `from` to vertex `to`.

#### Return value
On success, 0 is returned.

### `int rmedge(bmgraph_t g, vertex_t from, vertex_t to)`
Remove the edge from vertex `from` to vertex `to`.

#### Return value
On success, 0 is returned.

### `void destroy_graph(bmgraph_t g)`
Free all memory allocated for `g`.