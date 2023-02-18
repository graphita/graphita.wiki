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

# Attributes
Every Graph / Vertex / Edge can store attributes.
## Predefined Attribute
```php
use Graphita\Graphita\Graph;

$graph = new Graph(['name' => 'Euler Graph']);
$vertex1 = $graph->createVertex(1, ['name' => 'Vertex 1']);
$vertex2 = $graph->createVertex(2, ['name' => 'Vertex 2']);
$undirectedEdge = $graph->createUndirectedEdge($vertex1, $vertex2, ['name' => 'Bridge 1']);
$directedEdge = $graph->createDirectedEdge($vertex2, $vertex1, ['name' => 'Bridge 2']);
```
## Get Attribute(s)
```php
use Graphita\Graphita\Graph;

// Set before use
$graph = new Graph(['name' => 'Euler Graph']);
$vertex1 = $graph->createVertex(1, ['name' => 'Vertex 1']);
$vertex2 = $graph->createVertex(2, ['name' => 'Vertex 2']);
$undirectedEdge = $graph->createUndirectedEdge($vertex1, $vertex2, ['name' => 'Bridge 1']);
$directedEdge = $graph->createDirectedEdge($vertex2, $vertex1, ['name' => 'Bridge 2']);

// Get All Attributes
$attributes = $graph->getAttributes(); // ['name' => 'Euler Graph']
$attributes = $vertex1->getAttributes(); // ['name' => 'Vertex 1']
$attributes = $undirectedEdge->getAttributes(); // ['name' => 'Bridge 1']
$attributes = $directedEdge->getAttributes(); // ['name' => 'Bridge 2']

// Get Specific Attribute
$graphName = $graph->getAttribute('name'); // Euler Graph
$vertexName = $vertex1->getAttribute('name'); // Vertex 1
$edgeName = $undirectedEdge->getAttribute('name'); // Bridge 1

// Get Specific Attribute with Default
$graphColor = $graph->getAttribute('color', 'Red'); // Red
$vertexColor = $vertex1->getAttribute('color', 'Green'); // Green
$edgeColor = $undirectedEdge->getAttribute('color', 'Blue'); // Blue
```

## Set / Update Attribute(s)

```php
use Graphita\Graphita\Graph;

// Set before use
$graph = new Graph(['name' => 'Euler Graph']);
$vertex1 = $graph->createVertex(1, ['name' => 'Vertex 1']);
$vertex2 = $graph->createVertex(2, ['name' => 'Vertex 2']);
$undirectedEdge = $graph->createUndirectedEdge($vertex1, $vertex2, ['name' => 'Bridge 1']);
$directedEdge = $graph->createDirectedEdge($vertex2, $vertex1, ['name' => 'Bridge 2']);

// Set / Update Specific Attribute
$graph->setAttribute('name', 'Euler Graph');
$vertex1->setAttribute('name', 'Vertex 1');
$vertex2->setAttribute('name', 'Vertex 2');
$undirectedEdge->setAttribute('destination', 'Kneiphof');
$directedEdge->setAttribute('destination', 'Lomse');

// Set / Update Many Attributes
$graph->setAttributes(['name' => 'Euler Graph', 'year' => 1736]);
$vertex1->setAttributes(['name' => 'Vertex 1', 'color' => 'Red']);
$vertex2->setAttributes(['name' => 'Vertex 2', 'color' => 'Green']);
$undirectedEdge->setAttributes(['name' => 'Bridge 1', 'destination' => 'Kneiphof']);
$directedEdge->setAttributes(['name' => 'Bridge 2', 'destination' => 'Lomse']);

```