# ⚠️ Deprecated

This package (`WebSharper.ThreeJs.TransformControls`) is **no longer maintained**. The
three.js addon controls are now part of the main
[`WebSharper.ThreeJs`](https://github.com/dotnet-websharper/threejs) package,
which targets three.js 0.187+ and binds `TransformControls` alongside `OrbitControls`,
`MapControls`, `TrackballControls`, `FlyControls`, `FirstPersonControls`,
`PointerLockControls`, `ArcballControls`, `DragControls` and
`TransformControls`.

This repository targeted the r67-era binding (the global `THREE` object and the
`WebSharper.ThreeJs.THREE` namespace), which no longer exists, so the package
does not compile against current `WebSharper.ThreeJs` releases. Use
`WebSharper.ThreeJs` instead:

```bash
dotnet add package WebSharper.ThreeJs
```

The repository is archived and kept for historical reference.
