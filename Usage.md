# Basic Usage
## Create Graph
```php
use Graphita\Graphita\Graph;

$graph = new Graph();
```

## Create Vertex
```php
use Graphita\Graphita\Graph;

$graph = new Graph();
$vertex1 = $graph->createVertex(1); // Each Vertex must have Unique Id
```

## Create Undirect Edge
```php
use Graphita\Graphita\Graph;

$graph = new Graph();
$vertex1 = $graph->createVertex(1);
$vertex2 = $graph->createVertex(2);
$undirectedEdge = $graph->createUndirectedEdge($vertex1, $vertex2);
```

## Create Direct Edge
```php
use Graphita\Graphita\Graph;

$graph = new Graph();
$vertex1 = $graph->createVertex(1);
$vertex2 = $graph->createVertex(2);
$directedEdge = $graph->createDirectedEdge($vertex1, $vertex2);
```