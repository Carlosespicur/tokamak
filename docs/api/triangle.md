# neTriangle

Holds the information for one triangle for the terrain mesh.

## indices

```cpp
s32 indices[3];
```

Index into the vertex array of the terrain mesh.

## materialID

```cpp
s32 materialID;
```

Material index of this triangle

## flag

```cpp
u32 flag;
```

Always set to neTriangle::NE_TRI_TRIANGLE.

See also [`neTriangleMesh`](triangle-mesh.md).
