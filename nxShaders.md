# nxShaders
----

## Functions and procedures

```pascal
procedure MakeFShader2D(text: TStrings);
```
Writes fragment-shader for 2D to text.

```pascal
procedure MakeFShader3D(text: TStrings; bump: boolean);
```
Writes fragment-shader for 3D to text. Optional bump-mapping.

```pascal
procedure MakeVShader2D(text: TStrings);
```
Writes vertex-shader for 2D to text.

```pascal
procedure MakeVShader3D(text: TStrings);
```
Writes vertex-shader for 3D to text.