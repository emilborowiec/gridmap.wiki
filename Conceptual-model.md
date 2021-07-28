### GridMap

- Width
- Height
- Features
- Cells
- AdjacencyGraph

### Feature

- Type
- Geometry
- AdjacencyGraph
- Properties

### Cell

- X
- Y
- Features

```puml
@startdot
digraph Model {
  GridMap -> Feature;
  GridMap -> Cell;
  GridMap -> AdjacencyGraph;
  AdjacencyGraph -> Cell;
  Feature -> Property;
  Feature -> GridGeometry;
  GridGeometry -> AdjacencyGraph;
  Cell -> Feature
}
@enddot
```