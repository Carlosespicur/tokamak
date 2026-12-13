# neTriangleMesh

## vertices

```cpp
neV3 * vertices;
```

Pointer to the array of vertices of the terrain mesh.

## vertexCount

```cpp
s32 vertexCount;
```

Number of vertices in the vertex array.

## triangles

```cpp
neTriangle * triangles;
```

Pointer to the array of triangles.

## triangleCount

```cpp
s32 triangleCount;
```

Number of triangles in the traingle array.

Use this class to supply neSimulator with terrain mesh data.

See also [`neTriangle`](triangle.md) and neSimulator::SetTerrainMesh
