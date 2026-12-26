# Tool Reference

Complete reference for all 51 built-in tools available in the FreeCAD AI Workbench. These tools are used by the LLM in **Act mode** (with tool calling enabled) to perform FreeCAD operations safely, with each call wrapped in an undo transaction.

Tools are organized into six categories:
- [Modeling Tools](#modeling-tools) -- create and modify 3D geometry
- [Query Tools](#query-tools) -- inspect and measure the model
- [Utility Tools](#utility-tools) -- modify properties, export, execute code, undo
- [Interactive Tools](#interactive-tools) -- select geometry in the viewport
- [Viewport Tools](#viewport-tools) -- camera, screenshots, zoom

## Angles

Every tool reads angles the same way:

- A plain number is in **degrees**: `"end_angle": 90`, `"rotate_angle": 45`.
- `angle_unit: "rad"` switches all plain-number angles in that call to radians.
- A string with its own unit always uses that unit: `"90 deg"`, `"90°"`, `"1.5708 rad"`.
- An angle that can't be read fails the call with a message.

The tools that take angles: `create_sketch` (arcs, `Angle` constraints), `edit_sketch` (the same), `revolve_sketch`, `transform_object`, `duplicate_object`, `polar_pattern`, `multi_transform` (polar steps) and `create_hole` (countersink angle). **This rule applies since v0.36.0-alpha.** In v0.35.0-alpha and earlier there is no `angle_unit`, and arc angles and `Angle` constraint values are radians while all other angles are degrees.

---

## Modeling Tools

### create_body

Create a PartDesign Body. Bodies are containers for parametric features (sketches, pads, pockets, fillets, etc.). You must create a body before using the sketch/pad/pocket workflow.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `label` | string | No | `"Body"` | Display label for the body |

**Example:**
```json
{
  "label": "EnclosureBase"
}
```

**Notes:**
- Always create a body first when using PartDesign features (sketches, pads, pockets, revolutions, lofts, sweeps).
- FreeCAD may assign a different internal Name than the label you request (e.g., `"Body"` instead of `"EnclosureBase"`). Tools handle this by searching both Name and Label.
- For Part primitives (`create_primitive`), a body is not required.

---

### create_primitive

Create a PartDesign primitive feature (Box, Cylinder, Sphere, Cone, or Torus) inside a Body. Without `body_name`, a new Body is created. With `operation="subtractive"` and a `body_name`, the primitive cuts material from that Body.

`label` names the **feature**; `body_label` names the auto-created **Body** (default `Body`). The result text reports both names.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `shape_type` | string | **Yes** | -- | Type of primitive. One of: `box`, `cylinder`, `sphere`, `cone`, `torus` |
| `label` | string | No | Shape type name | Display label for the primitive feature (not the Body) |
| `body_name` | string | No | `""` | Name of an existing Body to add to (auto-creates one if empty) |
| `body_label` | string | No | `Body` | Display label for the auto-created Body (ignored when `body_name` is given) |
| `operation` | string | No | `"additive"` | `additive` (add material) or `subtractive` (cut material) |
| `length` | number | No | `10.0` | Length in mm (box only) |
| `width` | number | No | `10.0` | Width in mm (box only) |
| `height` | number | No | `10.0` | Height in mm (box, cylinder, cone) |
| `radius` | number | No | `5.0` | Radius in mm (cylinder, sphere) or major radius (cone R1, torus R1) |
| `radius2` | number | No | `2.0` | Second radius in mm (cone R2, torus minor radius R2) |
| `x` | number | No | `0.0` | X position in mm |
| `y` | number | No | `0.0` | Y position in mm |
| `z` | number | No | `0.0` | Z position in mm |

**Example -- Box:**
```json
{
  "shape_type": "box",
  "label": "BaseBox",
  "length": 50,
  "width": 30,
  "height": 20
}
```

**Example -- Cone:**
```json
{
  "shape_type": "cone",
  "radius": 10,
  "radius2": 3,
  "height": 25,
  "z": 5
}
```

**Notes:**
- Part primitives are standalone objects. They cannot participate in PartDesign operations (pad, pocket, fillet within a body).
- Use `boolean_operation` to combine Part primitives.
- For parametric modeling with sketches, use `create_body` + `create_sketch` + `pad_sketch` instead.
- Position (x, y, z) sets the Placement.Base of the object.

---

### create_sketch

Create a 2D sketch with geometry (lines, circles, arcs, rectangles, polygons, B-splines) and constraints. Sketches are the foundation of PartDesign workflows -- they define 2D profiles that get extruded, pocketed, revolved, etc.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `plane` | string | No | `"XY"` | Attachment plane. One of: `XY`, `XZ`, `YZ` |
| `body_name` | string | No | `""` | Name of the PartDesign body to add the sketch to |
| `geometries` | array | No | `[]` | List of geometry objects (see below) |
| `constraints` | array | No | `[]` | List of Sketcher constraints (see below) |
| `label` | string | No | `"Sketch"` | Display label for the sketch |
| `offset` | number | No | `0.0` | Moves the sketch along its plane's normal, in mm. Normals: XY +Z, XZ −Y, YZ +X, a face or datum plane its own normal. So `offset=40` places an XY sketch at z=40, an XZ sketch at y=−40 and a YZ sketch at x=40. Before v0.37.0-alpha, XZ and YZ sketches in a body moved within their plane instead, and a sketch without a body ignored `plane` and `offset` (issue [#213](https://github.com/ghbalf/freecad-ai/issues/213)). |
| `support` | string | No | `""` | Object to attach the sketch to: a solid (used with `face`) or a datum/origin plane object referenced by name. Overrides `plane`. If omitted and a planar face/plane is selected in the viewport, that selection is used. |
| `face` | string | No | `""` | Planar sub-element of `support` to sketch on, e.g. `Face6` (find names with `list_faces`). Requires `support`. The face must be planar. The sketch origin is not the face centre: the result reports where it is (see the notes). |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

#### Geometry Types

Each geometry object has a `type` field plus type-specific parameters:

**Line:**
```json
{"type": "line", "x1": 0, "y1": 0, "x2": 50, "y2": 0}
```

**Rectangle** (generates 4 connected lines with coincident, horizontal/vertical, DistanceX, and DistanceY constraints):
```json
{"type": "rectangle", "x": 0, "y": 0, "width": 50, "height": 30}
```
Rectangles also accept `(x1, y1, x2, y2)` corner format, and `length` as an alias for `height`. All dimensional constraints are auto-generated -- do not add DistanceX/DistanceY manually.

**Circle:**
```json
{"type": "circle", "cx": 0, "cy": 0, "radius": 10}
```
Also accepts `"x"` / `"y"` as aliases for `"cx"` / `"cy"`.

**Arc:**
```json
{"type": "arc", "cx": 0, "cy": 0, "radius": 10, "start_angle": 0, "end_angle": 180}
```
Angles are in degrees, counter-clockwise from the +X axis (see [Angles](#angles)); the arc runs from `start_angle` to `end_angle`. Also accepts `"x"` / `"y"` for center coordinates.

Circles and arcs are placed without constraints. Add `Radius` and centre constraints (`first_pos: 3`, see below) only if the sketch must be fully defined.

**Polygon** (closed straight segments through the points, at least 3, with coincident constraints at the corners):
```json
{"type": "polygon", "points": [[0, 0], [40, 0], [40, 20], [10, 30]]}
```

**B-spline** (a smooth curve through the points; `closed: true` makes a periodic closed profile that pads directly, e.g. a cam or an airfoil):
```json
{"type": "bspline", "points": [[60, 0], [0, 80], [-60, 0], [0, -140]], "closed": true}
```
An open B-spline needs at least 2 points, a closed one 3. Both types are available in `create_sketch` and `edit_sketch` since v0.37.0-alpha (issue [#215](https://github.com/ghbalf/freecad-ai/issues/215)); before, only `edit_sketch` had `polygon`.

#### Constraint Format

Each constraint object has a `type` field plus constraint-specific parameters:

```json
{"type": "Distance", "first": 0, "value": 50.0}
```

| Field | Description |
|-------|-------------|
| `type` | Constraint type: `Distance`, `DistanceX`, `DistanceY`, `Radius`, `Angle`, `Horizontal`, `Vertical`, `Coincident`, `Equal`, `Symmetric`, `Tangent`, `Perpendicular`, `Parallel`, `Block` |
| `first` | Index of the first geometry element (0-based) |
| `first_pos` | Point index on first element (1 = start, 2 = end, 3 = center) |
| `second` | Index of the second geometry element (for two-element constraints) |
| `second_pos` | Point index on second element |
| `value` | Numeric value for dimensional constraints: mm for Distance, DistanceX/Y and Radius; degrees for Angle (see [Angles](#angles)) |

**Example -- Full sketch with constraints:**
```json
{
  "plane": "XY",
  "body_name": "Body",
  "geometries": [
    {"type": "rectangle", "x": 0, "y": 0, "width": 80, "height": 60},
    {"type": "circle", "cx": 40, "cy": 30, "radius": 5}
  ],
  "constraints": [
    {"type": "Distance", "first": 0, "value": 80.0}
  ],
  "label": "OuterProfile"
}
```

**Notes:**
- A rectangle generates 4 line geometries (indices 0-3), so subsequent geometries start at index 4.
- Always specify `body_name` when creating sketches for PartDesign workflows.
- The `offset` parameter is critical for pocket operations: placing a sketch at `offset=H` (box height) allows pocketing downward into the solid to create a hollow enclosure with a floor.
- Constraints with no `first` index are silently skipped to prevent segfaults.
- The result ends with the sketch's constraint state from FreeCAD: `Fully constrained.` or `Under-constrained (N DOF remaining)`. If the sketch doesn't solve, it names the cause FreeCAD reports and the constraints concerned, numbered from 0 like `remove_constraints`: `Malformed constraints: …` (a constraint refers to a point its geometry doesn't have), `Conflicting constraints: …`, `Redundant constraints: …`, or `The solver failed`. Before v0.37.0-alpha every one of these was reported as `Over-constrained` (issue [#211](https://github.com/ghbalf/freecad-ai/issues/211)). The result also lists each constraint; `Angle` values are shown in degrees.
- **Point numbers** (`first_pos`, `second_pos`): `1` = start, `2` = end, `3` = centre of a circle, arc or ellipse. Geometry `-1` is the sketch's X axis and `-2` its Y axis; point `1` of `-1` is the sketch origin. To centre circle 0 at x=40: `{"type": "DistanceX", "first": -1, "first_pos": 1, "second": 0, "second_pos": 3, "value": 40}`. A centre constraint without `first_pos: 3` is malformed (issue [#210](https://github.com/ghbalf/freecad-ai/issues/210)).
- Rectangles auto-generate their constraints (Coincident, Horizontal, Vertical, DistanceX, DistanceY). Do not add DistanceX/DistanceY for them. Circles and arcs get no constraints.
- **Where the sketch is:** for anything but a plain XY sketch, the result reports the sketch's origin and its local X/Y axes in global coordinates, for example `Sketch origin (30, 260, -5); local X → (-1, 0, 0), local Y → (0, 0, 1), normal (0, 1, 0)`. A sketch point (u, v) lies at origin + u·X + v·Y. Use it to place geometry on a face. The same values are in `data["placement"]` for every sketch (issue [#214](https://github.com/ghbalf/freecad-ai/issues/214)).
- If explicit constraints duplicate auto-generated ones (same type and geometry references), the explicit constraint overwrites the auto-generated one.
- `support`+`face` attach the sketch to a planar face of an existing object (e.g. `support="Box", face="Face6"`). `support` alone attaches to a datum/origin plane by name. With no `support`, the sketch uses the origin `plane` (XY/XZ/YZ) as before, or the current planar-face selection if one exists.

---

### create_datum_plane

Create a parametric datum plane offset (parallel) from an origin plane, a planar face, or an existing plane — usable as a mid-plane or an offset sketch plane.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `plane` | string | No | `"XY"` | Origin-plane reference: `XY`, `XZ`, or `YZ`. Used when no `support` is given; requires `body_name`. |
| `support` | string | No | `""` | Object to offset from: a solid (used with `face`) or an existing plane object referenced by name. Overrides `plane`. |
| `face` | string | No | `""` | Planar sub-element of `support`, e.g. `Face6` (find names with `list_faces`). Requires `support`. |
| `offset` | number | No | `0.0` | Parallel offset along the reference normal in mm (may be negative). |
| `body_name` | string | No | `""` | Body to create the plane in. Required when using an origin-plane reference. |
| `label` | string | No | `""` | Display label for the datum plane. |

**Notes:**
- Produces a `PartDesign::Plane` — inside a Body when the reference is in one, otherwise standalone. Pass the result name to `create_sketch(support=...)` to sketch on it. Offset is along the reference normal (parallel planes only — no tilt).

---

### create_datum_line

Create a parametric datum line (axis) usable as a `revolve_sketch` rotation axis or a mirror/polar-pattern reference.

Three mutually exclusive modes — supply inputs for exactly one:

| Mode | Inputs required |
|------|----------------|
| Two points | `point1` and `point2` (fixed datum through two 3-D points) |
| Straight edge | `support` + `edge` (attaches parametrically to a straight edge of an object) |
| Origin axis | `axis` + `body_name` (references a Body's X, Y, or Z origin axis) |

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `point1` | array(number) | No | `[]` | First 3-D point `[x, y, z]` for two-points mode. |
| `point2` | array(number) | No | `[]` | Second 3-D point `[x, y, z]` for two-points mode. |
| `support` | string | No | `""` | Object whose edge to attach to (edge mode). |
| `edge` | string | No | `""` | Straight sub-element of `support`, e.g. `Edge3` (find names with `list_edges`). Requires `support`. |
| `axis` | string | No | `""` | Origin axis to reference: `X`, `Y`, or `Z`. Requires `body_name`. |
| `body_name` | string | No | `""` | Body to create the line in. Required for origin-axis mode; optional for two-points mode (places the fixed datum inside the Body); ignored with a warning for edge mode (container is determined by the edge's owning Body). |
| `label` | string | No | `""` | Display label for the datum line. Defaults to `DatumLine`. |

**Notes:**
- Produces a `PartDesign::Line` — inside the relevant Body when one is involved, otherwise standalone. Pass the result name to `revolve_sketch` as a custom axis or use it as a mirror/polar-pattern reference.
- The `edge` must be straight; passing a curved edge (e.g. a cylinder side) returns an error.
- No offset parameter — to create a parallel datum line, use `duplicate_object` on the result with a translate offset.

---

### edit_sketch

Modify an existing sketch: add or remove geometry and constraints in a single call. Supports full replacement via `clear_all` for reliable resize/move/replace operations.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sketch_name` | string | **Yes** | -- | Name of the sketch to edit |
| `clear_all` | boolean | No | `false` | Clear ALL geometry and constraints before adding new ones. The sketch object, attachment plane, and body membership are preserved. |
| `add_geometries` | array | No | `[]` | Geometries to add (same format as `create_sketch`) |
| `remove_geometries` | array | No | `[]` | Geometry indices to remove (0-based) |
| `add_constraints` | array | No | `[]` | Constraints to add (same format as `create_sketch`). Optional `expression` field for binding. |
| `remove_constraints` | array | No | `[]` | Constraint indices to remove (0-based) |
| `label` | string | No | `""` | New label for the sketch |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

**Example -- resize a rectangle and reposition a circle:**
```json
{
  "sketch_name": "MySketch",
  "clear_all": true,
  "add_geometries": [
    {"type": "rectangle", "x": 0, "y": 0, "width": 50, "height": 30},
    {"type": "circle", "cx": 25, "cy": 15, "radius": 5}
  ]
}
```

**Notes:**
- **Best practice:** use `clear_all=true` with complete geometry in `add_geometries` for resize, move, or replace operations. This avoids over-constraint issues.
- Rectangles auto-generate their constraints; do not add DistanceX/DistanceY for them. Circles and arcs get none.
- Incremental editing (`remove_geometries` + `add_geometries` without `clear_all`) is error-prone because a rectangle is 4 line segments (indices 0-3) with 10 constraints, not a single object.
- If explicit constraints duplicate auto-generated ones, the explicit constraint overwrites the auto-generated one.
- The constraint state and the point numbers work as in `create_sketch`: see its notes.

---

### pad_sketch

Pad (extrude) a sketch to create a solid feature. The sketch must be inside a PartDesign Body.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sketch_name` | string | **Yes** | -- | Internal name of the sketch to pad |
| `length` | number | No | `10.0` | Extrusion length in mm |
| `symmetric` | boolean | No | `false` | Pad symmetrically in both directions (Midplane) |
| `label` | string | No | `"Pad"` | Display label for the pad feature |
| `body_name` | string | No | `""` | Explicit body name (use when multiple bodies exist) |

**Example:**
```json
{
  "sketch_name": "Sketch",
  "length": 25,
  "label": "MainPad"
}
```

**Notes:**
- The sketch is automatically hidden after padding.
- If `body_name` is omitted, the tool auto-detects the body containing the sketch.
- For symmetric pads, the total height is `length` (half in each direction).

---

### pocket_sketch

Create a pocket (cut) from a sketch into the body's solid. The tool auto-detects the correct cut direction by trying both directions and keeping the one that removes the most material.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sketch_name` | string | **Yes** | -- | Internal name of the sketch to pocket |
| `length` | number | No | `10.0` | Pocket depth in mm |
| `through_all` | boolean | No | `false` | Cut through the entire body (use only for holes; prefer explicit length for cavities) |
| `label` | string | No | `"Pocket"` | Display label for the pocket feature |
| `body_name` | string | No | `""` | Explicit body name (use when multiple bodies exist) |

**Example -- Hollowing an enclosure:**
```json
{
  "sketch_name": "InnerSketch",
  "length": 38,
  "label": "Cavity"
}
```

**Notes:**
- **Auto-direction detection**: The tool tries both `Reversed=False` and `Reversed=True`, then keeps whichever direction removes more material. This handles sketches at any Z-offset correctly.
- **Enclosure pattern**: For hollowing a box of height H with wall thickness T, place the sketch at `offset=H` (top face) with an inner rectangle at `(T, T)` of size `(L-2T, W-2T)`, then pocket with `length=H-T`. This leaves a floor of thickness T.
- Prefer explicit `length` over `through_all` for cavities to maintain floor thickness.
- The sketch is automatically hidden after pocketing.

---

### create_hole

Drill a PartDesign Hole at the centre of every circle in a sketch, optionally with a countersink or counterbore for screw heads. Only the circles' centres matter, not their size. The result is one editable Hole feature, unlike subtracting cylinders and cones. *Since v0.36.0-alpha.*

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sketch_name` | string | **Yes** | -- | Sketch whose circles mark the hole centres |
| `diameter` | number | **Yes** | -- | Hole diameter in mm |
| `depth` | number | No | `0` | Depth in mm; `0` drills through all |
| `head` | string | No | `"none"` | `none`, `countersink` or `counterbore` |
| `head_diameter` | number | With `head` | `0` | Outer diameter of the countersink or counterbore in mm; must be larger than `diameter` |
| `head_depth` | number | For counterbore | `0` | Counterbore depth in mm |
| `countersink_angle` | number | No | `90` | Countersink angle (90° for metric countersunk screws); see [Angles](#angles) |
| `drill_point` | string | No | `"angled"` | End of a blind hole: `angled` (118°) or `flat` |
| `body_name` | string | No | the sketch's Body | Explicit body name |
| `label` | string | No | `"Hole"` | Display label for the hole feature |
| `angle_unit` | string | No | `"deg"` | `deg` or `rad`, see [Angles](#angles) |

**Example -- two M5 countersunk screw holes through a plate:**
```json
{
  "sketch_name": "ScrewHoles",
  "diameter": 5.5,
  "head": "countersink",
  "head_diameter": 10.4
}
```

**Notes:**
- Put the sketch on the face the holes start from (`create_sketch` with `support` and `face`). Like `pocket_sketch`, the tool tries both directions and keeps the one that removes material, so a sketch on the Body's XY plane under the part also works.
- A sketch without circles, a missing `head_diameter`/`head_depth`, or a head smaller than the hole fails the call and leaves nothing behind.
- The result names the number of holes and their sizes, e.g. `2 holes at the circles of 'ScrewHoles', Ø5.5 through all, countersink Ø10.4 × 90°`.

---

### revolve_sketch

Revolve a sketch around an axis to create a solid of revolution (vases, bottles, wheels, turned parts). Uses PartDesign::Revolution (additive) or PartDesign::Groove (subtractive).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sketch_name` | string | **Yes** | -- | Internal name of the sketch to revolve |
| `axis` | string | No | `"Y"` | Revolution axis: `X`, `Y`, `Z` (origin axes) or `Edge1`, `Edge2`, etc. (sketch edge) |
| `angle` | number | No | `360.0` | Revolution angle in degrees (360 = full revolution) |
| `subtractive` | boolean | No | `false` | If true, use Groove (cut) instead of Revolution (add) |
| `body_name` | string | No | `""` | Explicit body name |
| `label` | string | No | `"Revolution"` / `"Groove"` | Display label for the feature |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

**Example -- Wine glass profile:**
```json
{
  "sketch_name": "GlassProfile",
  "axis": "Y",
  "angle": 360,
  "label": "GlassRevolution"
}
```

**Example -- Using a sketch edge as axis:**
```json
{
  "sketch_name": "Sketch",
  "axis": "Edge1",
  "angle": 180
}
```

**Notes:**
- When using origin axes (X, Y, Z), the tool looks up the axis from the body's Origin features.
- When using sketch edges (Edge1, Edge2, ...), the edge must be a line segment in the sketch that serves as the revolution axis. The profile geometry should be on one side of this edge.
- The sketch is automatically hidden after revolving.

---

### loft_sketches

Loft between two or more sketches to create a smooth transitional solid (tapered shapes, bottles, organic forms). All sketches must be in the same PartDesign Body, placed on different planes or at different offsets.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `section_names` | array of strings | **Yes** | -- | Sketch names to loft between (minimum 2, ordered from start to end) |
| `closed` | boolean | No | `false` | Close the loft loop (connect last section back to first) |
| `ruled` | boolean | No | `false` | Use ruled (flat) surfaces instead of smooth |
| `subtractive` | boolean | No | `false` | If true, cut instead of add |
| `body_name` | string | No | `""` | Explicit body name |
| `label` | string | No | `"Loft"` / `"SubtractiveLoft"` | Display label |

**Example:**
```json
{
  "section_names": ["BottomCircle", "TopSquare"],
  "label": "TaperedTransition"
}
```

**Notes:**
- The first sketch in `section_names` becomes the `Profile`, and the remaining sketches become `Sections`. This matches FreeCAD's internal convention: `Profile = sections[0]`, `Sections = sections[1:]`.
- All section sketches must belong to the same PartDesign Body.
- Create sketches at different Z-offsets using the `offset` parameter of `create_sketch`.
- All section sketches are hidden after lofting.

---

### sweep_sketch

Sweep a profile sketch along a spine path to create a pipe, tube, or complex swept solid. Uses PartDesign::AdditivePipe (additive) or PartDesign::SubtractivePipe (subtractive).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `profile_name` | string | **Yes** | -- | Internal name of the cross-section sketch |
| `spine_name` | string | **Yes** | -- | Internal name of the path sketch (spine) |
| `subtractive` | boolean | No | `false` | If true, cut instead of add |
| `body_name` | string | No | `""` | Explicit body name |
| `label` | string | No | `"Sweep"` / `"SubtractiveSweep"` | Display label |

**Example:**
```json
{
  "profile_name": "CircleProfile",
  "spine_name": "CurvePath",
  "label": "TubeShape"
}
```

**Notes:**
- The profile sketch defines the cross-section shape that gets swept along the spine path.
- Both the profile and spine sketches must be in the same PartDesign Body.
- The profile sketch should be on a plane perpendicular to the spine at its start point.
- Both sketches are hidden after sweeping.

---

### boolean_operation

![Boolean fuse of two overlapping boxes](https://raw.githubusercontent.com/wiki/ghbalf/freecad-ai/images/boolean-fuse.png)

Perform a boolean operation (fuse, cut, or common/intersection) between two objects. When both objects are PartDesign Bodies, it uses a parametric `PartDesign::Boolean` appended inside the first Body — the Body stays top-level in the tree with its full editable feature history. For plain Part objects it uses `Part::Fuse`, `Part::Cut`, or `Part::Common`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | string | **Yes** | -- | Operation type. One of: `fuse`, `cut`, `common` |
| `object1` | string | **Yes** | -- | Internal name of the first object (base for cut) |
| `object2` | string | **Yes** | -- | Internal name of the second object (tool for cut) |
| `label` | string | No | Operation name | Display label for the result |

**Example:**
```json
{
  "operation": "cut",
  "object1": "MainBox",
  "object2": "HoleCylinder",
  "label": "BoxWithHole"
}
```

**Notes:**
- **Between two PartDesign Bodies** (since v0.15.2): a parametric `PartDesign::Boolean` is appended inside the base Body, so the Body remains a top-level, editable object and its sketches/features stay in the tree. Earlier versions used a `Part::Cut`/`Fuse`/`Common`, which claimed the operands as tree children and made the base Body's history appear collapsed and uneditable.
- **To drill a hole or cut a feature into a single existing solid**, prefer `create_hole` for round and screw holes, otherwise `create_primitive` with `operation="subtractive"` (pass `body_name`) or `pocket_sketch` — this appends the feature inside the Body and keeps the model fully parametric, rather than introducing a separate boolean.
- For `cut`: `object1` is the base (kept), `object2` is the tool (subtracted).
- For plain Part objects, the result uses `.Base` and `.Tool` properties (not `.Shape1`/`.Shape2`).
- The original objects remain in the document but are typically hidden.

---

### transform_object

Move and/or rotate an object. By default (`relative=true`) the change is applied **relative to the current placement** — translation adds to the existing position, rotation spins the object in place, and `0` means no change. Set `relative=false` for an **absolute** placement overwrite (omitted values reset to 0). Does not copy — use `duplicate_object` to make a copy.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object to transform |
| `translate_x` | number | No | `0.0` | X translation in mm |
| `translate_y` | number | No | `0.0` | Y translation in mm |
| `translate_z` | number | No | `0.0` | Z translation in mm |
| `rotate_axis_x` | number | No | `0.0` | Rotation axis X component |
| `rotate_axis_y` | number | No | `0.0` | Rotation axis Y component |
| `rotate_axis_z` | number | No | `1.0` | Rotation axis Z component |
| `rotate_angle` | number | No | `0.0` | Rotation angle in degrees |
| `relative` | boolean | No | `true` | Relative mode (default): composes onto current placement. `false` = absolute overwrite. |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

**Example -- Position a lid (relative, translates from wherever it is):**
```json
{
  "object_name": "EnclosureLid",
  "translate_z": 37
}
```

**Example -- Rotate 45 degrees around Z without disturbing the current position:**
```json
{
  "object_name": "Part",
  "rotate_axis_z": 1,
  "rotate_angle": 45
}
```

**Example -- Absolute overwrite (place at a fixed position, reset rotation):**
```json
{
  "object_name": "Part",
  "translate_x": 50,
  "relative": false
}
```

**Notes:**
- In relative mode (default), only the delta you supply is applied. Rotating does **not** reset the position; translating does **not** reset the rotation.
- In absolute mode (`relative=false`) the full Placement is overwritten. Omitted translate/rotate values default to 0, so `relative=false` with only a rotation resets the position to the origin.
- The rotation axis vector does not need to be normalized; FreeCAD normalizes it internally.
- Default rotation axis is Z (0, 0, 1). Change the axis components for rotations around other axes.
- To make an independent copy at an offset, use `duplicate_object` instead.

---

### duplicate_object

Duplicate an object as an **independent, editable copy that preserves its parametric history** (the whole feature tree — e.g. a Body with its sketches and pads). The original is left unchanged. Optional translate/rotate parameters offset the copy relative to the original; all offsets default to 0 (copy lands on top of the original).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object to duplicate |
| `translate_x` | number | No | `0.0` | X offset of the copy in mm |
| `translate_y` | number | No | `0.0` | Y offset of the copy in mm |
| `translate_z` | number | No | `0.0` | Z offset of the copy in mm |
| `rotate_axis_x` | number | No | `0.0` | Rotation axis X component for the copy |
| `rotate_axis_y` | number | No | `0.0` | Rotation axis Y component for the copy |
| `rotate_axis_z` | number | No | `1.0` | Rotation axis Z component for the copy |
| `rotate_angle` | number | No | `0.0` | Rotation angle for the copy in degrees |
| `label` | string | No | `""` | Label for the copy (defaults to `<original>_Copy`) |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

**Example -- Duplicate a datum line offset 10 mm to make a parallel line:**
```json
{
  "object_name": "DatumLine",
  "translate_x": 10,
  "label": "DatumLine_Parallel"
}
```

**Example -- Duplicate a Body (copies the full sketch+pad feature tree):**
```json
{
  "object_name": "Body",
  "translate_x": 60,
  "label": "BodyCopy"
}
```

**Notes:**
- To duplicate a solid, pass its **Body** (not the Pad or individual features). The entire feature tree is copied.
- The copy is independent — editing the original does not affect the copy and vice versa.
- The translate/rotate offset is applied relative to the original's current placement (same convention as `transform_object` relative mode).
- If the object's placement is **attachment-driven** (e.g. a datum attached to an edge), the offset won't stick because FreeCAD recomputes the placement from the attachment. Duplicate a fixed-placement object (such as a two-point datum line) for a reliable parallel copy.
- `label` defaults to `<original label>_Copy` when left empty.

---

### fillet_edges

![Fillet (left) vs chamfer (right)](https://raw.githubusercontent.com/wiki/ghbalf/freecad-ai/images/fillet-vs-chamfer.png)

Apply a fillet (rounded edge) to one or more edges of an object. Works with both PartDesign features (creates PartDesign::Fillet inside the body) and Part objects (creates Part::Fillet). When called with a Body as `object_name`, automatically uses the Body's Tip feature.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object or Body |
| `edges` | array of strings | No | `["Edge1"]` | Edge references or filter keywords |
| `radius` | number | No | `1.0` | Fillet radius in mm |
| `label` | string | No | `"Fillet"` | Display label |

**Filter keywords** for `edges`: `"all"`, `"vertical"`, `"horizontal"`, `"top"`, `"bottom"`, `"front"`, `"back"`, `"left"`, `"right"`, `"circular"`. Filters can be combined (union): `["top", "vertical"]`. Can also mix with explicit names: `["Edge1", "vertical"]`.

**Examples:**
```json
{
  "object_name": "BoxBody",
  "edges": ["all"],
  "radius": 2.0
}
```
```json
{
  "object_name": "Pad",
  "edges": ["vertical"],
  "radius": 1.0,
  "label": "VerticalFillets"
}
```

**Notes:**
- Use `list_edges` to discover available edge names and their labels (vertical, top-front, etc.).
- Edge numbering in FreeCAD is 1-based: `Edge1`, `Edge2`, etc.
- For PartDesign objects, the fillet is added as a new feature inside the body chain.
- If the fillet radius is too large for the geometry, FreeCAD will report an error and the operation will be rolled back.

---

### chamfer_edges

Apply a chamfer (angled edge cut) to one or more edges of an object. Works with both PartDesign and Part objects. Supports the same filter keywords as `fillet_edges`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object or Body |
| `edges` | array of strings | No | `["Edge1"]` | Edge references or filter keywords (same as fillet_edges) |
| `size` | number | No | `1.0` | Chamfer size in mm |
| `label` | string | No | `"Chamfer"` | Display label |

**Example:**
```json
{
  "object_name": "Pad",
  "edges": ["bottom"],
  "size": 1.5,
  "label": "BottomChamfers"
}
```

**Notes:**
- Same edge discovery process as fillets: use `measure` with `measure_type: "edges"` first.
- The chamfer is symmetric (equal distance on both faces meeting at the edge).

---

### shell_object

Hollow out a solid by removing selected faces and applying a wall thickness. Uses PartDesign::Thickness internally. The object must be inside a PartDesign Body.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the solid object to shell |
| `faces` | array of strings | No | -- | Face references to remove, e.g. `["Face1", "Face6"]` |
| `thickness` | number | No | `1.0` | Wall thickness in mm |
| `join` | string | No | `"Arc"` | Join type for corners. One of: `Arc`, `Intersection` |
| `reversed` | boolean | No | `true` | Shell direction: `true` = inward (preserves outer dimensions), `false` = outward |
| `label` | string | No | `""` | Display label for the shell feature |

**Example -- Hollow a box keeping the top face open:**
```json
{
  "object_name": "Pad",
  "faces": ["Face6"],
  "thickness": 2.0,
  "label": "ShellWalls"
}
```

**Notes:**
- The object must be a PartDesign feature inside a Body (not a standalone Part::Feature).
- `reversed=true` (the default) shells inward, preserving the outer dimensions of the solid. Use `false` to grow outward.
- Use the `measure` tool with `measure_type: "edges"` or `get_document_state` to discover face names before shelling.

---

### linear_pattern

Repeat a PartDesign feature in a linear pattern along an axis. The feature must be inside a PartDesign Body.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `feature_name` | string | **Yes** | -- | Internal name of the feature to repeat |
| `direction` | string | No | `"X"` | Pattern direction: `X`, `Y`, `Z` (origin axes) or `Sketch.Edge1` (sketch edge reference) |
| `length` | number | **Yes** | -- | Total span of the pattern in mm |
| `occurrences` | integer | **Yes** | -- | Number of occurrences (including the original) |
| `label` | string | No | `""` | Display label for the pattern |

**Example -- 4 mounting holes along X:**
```json
{
  "feature_name": "MountingHole",
  "direction": "X",
  "length": 60,
  "occurrences": 4,
  "label": "MountingHolePattern"
}
```

**Notes:**
- The feature must be inside a PartDesign Body.
- `occurrences` includes the original feature. So `occurrences: 4` with `length: 60` places copies at 0, 20, 40, and 60mm.
- Supports origin axes (`X`, `Y`, `Z`) or sketch edge references (format: `Sketch.Edge1`).

---

### polar_pattern

Repeat a PartDesign feature in a circular pattern around an axis. The feature must be inside a PartDesign Body.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `feature_name` | string | **Yes** | -- | Internal name of the feature to repeat |
| `axis` | string | No | `"Z"` | Rotation axis: `X`, `Y`, `Z` (origin axes) or `Sketch.Edge1` (sketch edge reference) |
| `angle` | number | No | `360.0` | Total angular span in degrees (360 = full circle) |
| `occurrences` | integer | **Yes** | -- | Number of occurrences (including the original) |
| `label` | string | No | `""` | Display label for the pattern |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

**Example -- 6 bolt holes around Z:**
```json
{
  "feature_name": "BoltHole",
  "axis": "Z",
  "angle": 360,
  "occurrences": 6,
  "label": "BoltCircle"
}
```

**Notes:**
- The feature must be inside a PartDesign Body.
- `occurrences` includes the original. `occurrences: 6` with `angle: 360` places copies every 60 degrees.
- An `angle` less than 360 distributes copies over a partial arc.

---

### mirror_feature

Mirror a PartDesign feature across a plane. The feature must be an additive (Pad, Loft, etc.) or subtractive (Pocket, Groove, etc.) feature inside a Body.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `feature_name` | string | **Yes** | -- | Internal name of the feature to mirror |
| `plane` | string | No | `"YZ"` | Mirror plane: `XY`, `XZ`, `YZ` (origin planes) or `Sketch.N_Axis` (sketch axis) |
| `label` | string | No | `""` | Display label for the mirror |

**Example -- Mirror a boss across YZ plane:**
```json
{
  "feature_name": "MountBoss",
  "plane": "YZ",
  "label": "MirroredBoss"
}
```

**Notes:**
- Only additive/subtractive features can be mirrored. Transformation features (Mirrored, LinearPattern, PolarPattern) cannot be mirrored -- mirror the original feature instead.
- Uses PartDesign::Mirrored internally.

---

### multi_transform

Chain multiple transformation steps (linear pattern, polar pattern, mirror) into a single PartDesign::MultiTransform feature. Accepts one or more source features -- pass related features (e.g., a post and its screw hole) together so they are transformed as a group.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `feature_names` | array of strings | **Yes** | -- | Feature(s) to transform. Order matters: the last feature should be the most recent in the model tree. Pass multiple related features to transform them as a group. |
| `transformations` | array of objects | **Yes** | -- | List of transformation steps (see below) |
| `label` | string | No | `""` | Display label for the MultiTransform |
| `angle_unit` | string | No | `"deg"` | Unit of plain-number angles in this call: `deg` or `rad`. See [Angles](#angles). |

**Transformation step objects:**

| Type | Fields |
|------|--------|
| `linear_pattern` | `direction` (`X`/`Y`/`Z`), `length`, `occurrences` |
| `polar_pattern` | `axis` (`X`/`Y`/`Z`), `angle`, `occurrences` |
| `mirror` | `plane` (`XY`/`XZ`/`YZ`) |

**Example -- Mirror then repeat linearly:**
```json
{
  "feature_names": ["ScrewPost"],
  "transformations": [
    {"type": "mirror", "plane": "YZ"},
    {"type": "linear_pattern", "direction": "Y", "length": 40, "occurrences": 3}
  ],
  "label": "PostArray"
}
```

**Notes:**
- All features must be additive or subtractive features in the same Body. Transformation features cannot be used as input.
- More efficient and cleaner than stacking separate pattern/mirror features.
- The source features are hidden; the MultiTransform feature is visible.

---

### scale_object

Scale an object uniformly or non-uniformly. Works on Part objects (not PartDesign bodies).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object to scale |
| `scale_x` | number | No | `1.0` | X scale factor |
| `scale_y` | number | No | `1.0` | Y scale factor |
| `scale_z` | number | No | `1.0` | Z scale factor |
| `uniform` | number | No | `0.0` | Uniform scale factor (overrides x/y/z if non-zero) |
| `copy` | boolean | No | `false` | Create a scaled copy instead of modifying in-place |
| `label` | string | No | `""` | Label for the copy (only used when `copy=true`) |

**Example -- Scale uniformly to 150%:**
```json
{
  "object_name": "Part",
  "uniform": 1.5
}
```

**Example -- Non-uniform scale with copy:**
```json
{
  "object_name": "Part",
  "scale_x": 2.0,
  "scale_z": 0.5,
  "copy": true,
  "label": "StretchedCopy"
}
```

**Notes:**
- Works on Part objects only, not PartDesign Bodies.
- If `uniform` is non-zero, it overrides the individual `scale_x`/`scale_y`/`scale_z` values.
- Uses `shape.transformGeometry()` internally.

---

### section_object

Create a cross-section of an object: either cut with a plane (XY/XZ/YZ at a given offset) or intersect two shapes.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object to section |
| `tool_object` | string | No | `""` | Second object for shape-vs-shape section (omit for plane section) |
| `plane` | string | No | `"XY"` | Section plane (used when `tool_object` is omitted). One of: `XY`, `XZ`, `YZ` |
| `offset` | number | No | `0.0` | Offset along the plane normal (e.g., z-height for XY plane) |
| `label` | string | No | `""` | Display label for the section |

**Example -- Horizontal cross-section at z=15:**
```json
{
  "object_name": "Pad",
  "plane": "XY",
  "offset": 15,
  "label": "MidSection"
}
```

**Example -- Intersect two shapes:**
```json
{
  "object_name": "Body1",
  "tool_object": "Body2",
  "label": "Intersection"
}
```

**Notes:**
- Two modes: **plane section** (default) cuts the object with an infinite plane; **shape-vs-shape** intersects with another object.
- Returns edge count and bounding box in the result data.

---

### create_wedge

Create a PartDesign wedge (tapered box) inside a Body via loft. The base face is `length x width`, the top face is `top_length x top_width` (centered). Default `top_width=0` creates a classic ramp/wedge shape tapering to a ridge. Compatible with fillet, chamfer, shell, pattern, and mirror.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `length` | number | No | `10.0` | Base length (X dimension) in mm |
| `width` | number | No | `10.0` | Base width (Y dimension) in mm |
| `height` | number | No | `10.0` | Height (Z dimension) in mm |
| `top_length` | number | No | Same as `length` | Top face length (no taper in X if equal to base) |
| `top_width` | number | No | `0` | Top face width (0 = taper to ridge) |
| `label` | string | No | `Wedge` | Display label for the wedge feature (not the Body) |
| `body_name` | string | No | `""` | Name of existing Body to add to (auto-creates if empty) |
| `body_label` | string | No | `Body` | Display label for the auto-created Body (ignored when `body_name` is given) |
| `operation` | string | No | `"additive"` | `additive` (add material) or `subtractive` (cut material) |
| `x` | number | No | `0.0` | X position in mm |
| `y` | number | No | `0.0` | Y position in mm |
| `z` | number | No | `0.0` | Z position in mm |

**Example -- Ramp tapering to a ridge:**
```json
{
  "length": 30,
  "width": 20,
  "height": 15,
  "label": "Ramp"
}
```

**Example -- Truncated pyramid:**
```json
{
  "length": 40,
  "width": 40,
  "height": 25,
  "top_length": 20,
  "top_width": 20,
  "label": "Pyramid"
}
```

**Notes:**
- Internally creates a PartDesign loft between two rectangular sketches (base and top).
- Default `top_width=0` tapers the Y dimension to zero, producing a classic wedge/ramp shape.
- Set `top_length` and `top_width` to smaller values for a truncated pyramid.
- Both construction sketches are auto-hidden after creation.

---

### create_inner_ridge

Add a thin ridge/ledge running around the inside perimeter of a rectangular hollow body. This is designed for snap-fit enclosure lids -- the ridge acts as a catch that the lid's snap tabs hook onto.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `body_name` | string | **Yes** | -- | Name of the PartDesign body to add the ridge to |
| `length` | number | **Yes** | -- | Outer length of the enclosure (L) in mm |
| `width` | number | **Yes** | -- | Outer width of the enclosure (W) in mm |
| `wall_thickness` | number | **Yes** | -- | Wall thickness (T) in mm -- must match the enclosure |
| `ridge_width` | number | No | `0.8` | Inward protrusion from wall in mm. Default is tuned for 3D printing |
| `ridge_height` | number | No | `0.5` | Height along Z in mm. Default is tuned for 3D printing |
| `z_position` | number | **Yes** | -- | Z height where the ridge starts (typically H-2 for a 3mm lip) |
| `label` | string | No | `"Ridge"` | Display label |

**Example:**
```json
{
  "body_name": "EnclosureBase",
  "length": 80,
  "width": 60,
  "wall_thickness": 2,
  "z_position": 38,
  "label": "SnapRidge"
}
```

**Notes:**
- The ridge is created as a ring-shaped pad (outer rectangle minus inner rectangle) at the specified Z position.
- Default dimensions (0.8mm wide, 0.5mm tall) are optimized for FDM 3D printing. Do not override unless the user specifically requests different values.
- The ridge should be placed 1-2mm below the top of the enclosure wall (e.g., `z_position = H - 2` for a 3mm lid lip).

---

### create_snap_tabs

Add snap tabs on the outside of a rectangular lid lip. The tabs catch on an inner ridge (created by `create_inner_ridge`) to hold the lid in place. Places 2 tabs on each long side and 1 on each short side (6 tabs total).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `body_name` | string | **Yes** | -- | Name of the lid body with the lip |
| `length` | number | **Yes** | -- | Outer length of the enclosure (L) in mm |
| `width` | number | **Yes** | -- | Outer width of the enclosure (W) in mm |
| `wall_thickness` | number | **Yes** | -- | Wall thickness (T) in mm -- must match the enclosure |
| `clearance` | number | No | `0.2` | Gap between lip and wall in mm. Use `1.0` for snap-fit |
| `lip_height` | number | No | `3.0` | Height of the lip in mm |
| `tab_width` | number | No | `3.0` | Width of each tab along the wall in mm |
| `tab_height` | number | No | `1.0` | Height of each tab along Z in mm |
| `protrusion` | number | No | `0.5` | How far each tab protrudes outward in mm |
| `label` | string | No | `"SnapTab"` | Display label for the result |

**Example:**
```json
{
  "body_name": "EnclosureLid",
  "length": 80,
  "width": 60,
  "wall_thickness": 2,
  "clearance": 1.0,
  "label": "SnapTabs"
}
```

**Notes:**
- The lid must be built lip-first (lip at body origin, slab on top) and **positioned** with `transform_object` before calling this tool.
- The tool creates a new `Part::Feature` that replaces the visual representation of the body (the body is hidden).
- Protrusion is automatically clamped to `clearance - 0.05mm` to prevent tabs from penetrating the base wall.
- Minimum clearance for snap tabs is approximately 0.5mm. The tool returns an error if clearance is too small.
- Tab placement: 2 tabs evenly spaced on each long side (Y-axis walls), 1 tab centered on each short side (X-axis walls).

---

### create_enclosure_lid

Create a complete snap-fit enclosure lid with correct lip + slab geometry in a single tool call. This eliminates the need for manual arithmetic to compute lip insets and clearances.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `length` | number | **Yes** | -- | Outer length of the enclosure (L) in mm |
| `width` | number | **Yes** | -- | Outer width of the enclosure (W) in mm |
| `wall_thickness` | number | **Yes** | -- | Wall thickness (T) in mm -- must match the base |
| `clearance` | number | No | `1.0` | Gap between lip and cavity wall in mm. Use `1.0` for snap-fit |
| `lip_height` | number | No | `3.0` | How far the lip extends down into the base in mm |
| `label` | string | No | `"EnclosureLid"` | Display label for the lid body |

**Example:**
```json
{
  "length": 80,
  "width": 60,
  "wall_thickness": 2,
  "clearance": 1.0,
  "lip_height": 3,
  "label": "Lid"
}
```

**What it creates:**
1. A new PartDesign Body.
2. A lip pad: rectangle inset by `T + clearance` from each edge, extruded `lip_height` mm.
3. A slab pad: full `length x width` rectangle on top of the lip, extruded `T` mm (wall thickness).

**After calling this tool:**
1. Position the lid with `transform_object` at `translate_z = H - lip_height` (where H is the enclosure height).
2. Add snap tabs with `create_snap_tabs`.

**Notes:**
- The lip is automatically inset by `wall_thickness + clearance` so it fits inside the base cavity.
- The slab sits on top of the lip and covers the full enclosure footprint.
- This tool was created to prevent LLM arithmetic errors when computing lip dimensions manually.

---

### create_assembly

Create an Assembly container and add existing bodies/parts to it. The first part is automatically grounded (fixed reference frame) so the solver has a stable base.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `label` | string | No | `"Assembly"` | Display label for the assembly |
| `part_names` | array | No | `[]` | List of body/part names to include |
| `ground_first` | boolean | No | `true` | Ground the first part as fixed reference |

**Example:**
```json
{
  "label": "MechanismAssembly",
  "part_names": ["BasePlate", "HingeBlock", "Arm"]
}
```

**Notes:**
- Creates an `Assembly::AssemblyObject` with a `JointGroup` for joints.
- The grounded part does not move when joints are solved.
- Returns the assembly name to use with `add_assembly_joint`.

---

### add_assembly_joint

Add a joint between two parts in an assembly. The second part is repositioned by the native FreeCAD solver so its face meets the first part's face.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `assembly_name` | string | **Yes** | -- | Name of the assembly (from `create_assembly`) |
| `part1_name` | string | **Yes** | -- | Name of the reference part |
| `face1` | string | **Yes** | -- | Face on part1 (e.g. `"Face6"`) |
| `part2_name` | string | **Yes** | -- | Name of the part to position |
| `face2` | string | **Yes** | -- | Face on part2 to mate with face1 |
| `joint_type` | string | No | `"Fixed"` | Joint type (see below) |
| `label` | string | No | auto | Display label for the joint |

**Joint types:**

| Type | DOFs | Description | Face selection |
|------|------|-------------|----------------|
| `Fixed` | 0 | Parts locked together | Top + bottom (stacking) or side + side |
| `Revolute` | 1 rotation | Hinge | Side face of mount + end face of arm |
| `Cylindrical` | 1 rotation + 1 translation | Peg-in-hole | Curved face of cylinder + hole face |
| `Slider` | 1 translation | Linear slide | Parallel faces |
| `Ball` | 3 rotations | Ball-and-socket | Spherical faces (see warning) |

**Example -- Fixed joint (stacking):**
```json
{
  "assembly_name": "MyAssembly",
  "part1_name": "BasePlate",
  "face1": "Face6",
  "part2_name": "Pillar",
  "face2": "Face5",
  "joint_type": "Fixed"
}
```

**Example -- Revolute joint (hinge):**
```json
{
  "assembly_name": "MyAssembly",
  "part1_name": "HingeBlock",
  "face1": "Face4",
  "part2_name": "Arm",
  "face2": "Face3",
  "joint_type": "Revolute",
  "label": "HingeJoint"
}
```

**Notes:**
- Always use `list_faces` first to identify the correct face names and normals.
- The rotation axis for Revolute/Cylindrical joints is the face normal. Use side faces (X/Y normal) for horizontal hinges, top/bottom faces (Z normal) for turntables.
- For Revolute joints, connect a **side face** of the mount to an **end face** of the arm so the arm extends outward.

> **⚠️ Ball joint warning:** Ball joints require **spherical geometry** — one part must have an additive sphere (ball) and the other a subtractive sphere (socket). Connecting flat box faces with a Ball joint will not produce correct results. Additionally, the ball-and-socket geometry must be designed with enough clearance to avoid intersections with other features (posts, plates). This is a FreeCAD Assembly workbench requirement, not a limitation of this tool.

---

### add_part_to_assembly

Add an existing part/body to an assembly, optionally at a specific position.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `assembly_name` | string | **Yes** | -- | Name of the assembly |
| `part_name` | string | **Yes** | -- | Name of the part to add |
| `position` | array | No | `null` | Position as `[x, y, z]` in mm |

**Example:**
```json
{
  "assembly_name": "MyAssembly",
  "part_name": "NewPart",
  "position": [50, 0, 0]
}
```

---

## Query Tools

### measure

Measure properties of objects: volume, surface area, bounding box, center-to-center distance between objects, or list all edge names.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `measure_type` | string | **Yes** | -- | What to measure. One of: `volume`, `area`, `bbox`, `distance`, `edges` |
| `target` | string | **Yes** | -- | Internal name of the object to measure |
| `target2` | string | No | `""` | Second object name (required for `distance` measurements) |

**Example -- Get bounding box:**
```json
{
  "measure_type": "bbox",
  "target": "Pad"
}
```
Returns: `Bounding box of 'Pad': X[0.0, 50.0] Y[0.0, 30.0] Z[0.0, 20.0] Size: 50.0 x 30.0 x 20.0mm`

**Example -- List edges (for fillet/chamfer):**
```json
{
  "measure_type": "edges",
  "target": "Pad"
}
```
Returns: `'Pad' has 12 edges: Edge1, Edge2, Edge3, Edge4, Edge5, Edge6, Edge7, Edge8, Edge9, Edge10, Edge11, Edge12`

**Example -- Distance between objects:**
```json
{
  "measure_type": "distance",
  "target": "Box1",
  "target2": "Cylinder1"
}
```
Returns: Distance between bounding box centers of the two objects.

**Measure types:**

| Type | Output | Data Fields |
|------|--------|-------------|
| `volume` | Volume in mm^3 | `volume` |
| `area` | Surface area in mm^2 | `area` |
| `bbox` | Bounding box min/max/size | `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, `zmax`, `size_x`, `size_y`, `size_z` |
| `distance` | Center-to-center distance in mm | `distance` |
| `edges` | Edge count and names | `edge_count`, `edges` (array) |

**Notes:**
- The `edges` measure type is especially useful before calling `fillet_edges` or `chamfer_edges`, so the LLM knows which edge names to reference.
- Distance measurement uses bounding box centers, not closest-point distance.

---

### get_document_state

Get a document's state including all objects, their types, labels, and key properties. By default this is the active document. Name another open document to inspect it without switching to it.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `document` | string | No | the active document | Name or label of an open document |

**Example:**
```json
{
  "document": "MyProject"
}
```

**Notes:**
- Returns a text summary of all objects in the document, including their types (e.g., `Part::Box`, `PartDesign::Body`, `Sketcher::SketchObject`), labels, and key geometric properties.
- The LLM calls this to understand what already exists in the document before making modifications.
- Returns "No document is open, or the document is empty." if no document is active.
- For a document other than the active one, the summary leaves out the active Body and the selection, since both belong to the active document (#152).
- This information is also automatically included in the system prompt with each message, so explicit calls are mainly useful after multi-step operations to verify intermediate state.

---

### list_faces

List all faces of an object with reference names, human-readable labels, center positions, normals, and areas. Optional filter to show only matching faces.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name or label of the object |
| `filter` | string | No | `""` | Filter keyword (e.g. `"top"`, `"cylindrical"`, `"side"`) |

**Example:**
```json
{
  "object_name": "BoxBody",
  "filter": "top"
}
```
Returns:
```
## Faces of 'BoxBody' matching 'top' (1/6 faces)
- **Face6** "top" — center=(25.0, 15.0, 20.0), area=1500.0mm²  normal=(0.00, 0.00, 1.00)
```

**Notes:**
- Face labels: `top`, `bottom`, `front`, `back`, `left`, `right`, `side`, `cylindrical`, `spherical`, `conical`, `toroidal`, `angled`.
- Use before `shell_object` to identify which faces to remove, or before `add_assembly_joint` for joint setup.

---

### list_edges

List all edges of an object with reference names, human-readable labels, midpoint positions, and lengths. Optional filter to show only matching edges.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name or label of the object |
| `filter` | string | No | `""` | Filter keyword (e.g. `"vertical"`, `"top"`, `"circular"`) |

**Example:**
```json
{
  "object_name": "BoxBody",
  "filter": "vertical"
}
```
Returns:
```
## Edges of 'BoxBody' matching 'vertical' (4/12 edges)
- **Edge1** "front-left vertical" — midpoint=(0.0, 0.0, 10.0), length=20.0mm
- **Edge3** "back-left vertical" — midpoint=(0.0, 30.0, 10.0), length=20.0mm
...
```

**Notes:**
- Edge labels: `vertical`, `horizontal-X`, `horizontal-Y`, `horizontal`, `diagonal`, `circular`, `spline`, `elliptical`.
- Position prefixes: `top`, `bottom`, `front`, `back`, `left`, `right`, `interior`.
- Use before `fillet_edges` or `chamfer_edges` to identify edge names. The same filter keywords work in both tools.

---

### list_documents

List all open FreeCAD documents with object counts, active indicator, modified flag, and file path.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| *(none)* | -- | -- | -- | This tool takes no parameters |

**Example:**
```json
{}
```
Returns:
```
## Open Documents (2)
- **Unnamed** (active) * — 5 objects — (unsaved)
- **MyProject** — 12 objects — /home/user/MyProject.FCStd
```

The `*` marks a document with unsaved changes. That flag comes from the *Gui* document (`Gui.getDocument(name).Modified`), not `App.Document`, which has no such property -- reading it there raised an `AttributeError` on every FreeCAD 1.1.x session before v0.21.2-alpha ([#57](https://github.com/ghbalf/freecad-ai/issues/57)). When there is no GUI, the flag falls back to `False`, so **documents never show as modified over the STDIO MCP server**, which runs headless -- see [MCP Integration](MCP-Integration).

---

### switch_document

Switch the active FreeCAD document by name or label. All subsequent tool calls will operate on the new active document.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `document_name` | string | **Yes** | -- | Name or label of the document to activate |

**Example:**
```json
{
  "document_name": "MyProject"
}
```

---

### create_document

Create a new, empty document and make it the active one. Use it when no document is open (for example, an external agent connected to a freshly started FreeCAD) or for a new file. FreeCAD renames a name that is already taken (`Part` → `Part001`); the result reports the actual name.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | No | `Unnamed` | Internal document name (letters, digits, underscore) |
| `label` | string | No | -- | Display label, if it should differ from the name |

**Example:**
```json
{
  "name": "Bracket",
  "label": "Wall bracket v2"
}
```

---

### open_document

Open a `.FCStd` file and make it the active document. If the file is already open, switches to it instead, because FreeCAD refuses to open a file twice.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `path` | string | **Yes** | -- | Path to a `.FCStd` or `.FCBak` file (absolute, or `~` for home); other files are refused |

**Example:**
```json
{
  "path": "~/cad/gear.FCStd"
}
```

---

### save_document

Save a document as a `.FCStd` file. With no `path` it saves in place, which needs a document that has been saved before. With a `path` it does a Save As, adding `.FCStd` when the path has no extension. Like FreeCAD's own Save As, this renames the document's **label** to the file name (the internal name stays). The result reports the new label. To write STEP, STL or other formats, use `export_model`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `document` | string | No | the active document | Name or label of the document |
| `path` | string | No | -- | Where to save (absolute, or `~` for home); omit to save in place |
| `overwrite` | boolean | No | `false` | Replace a different existing file at `path` |

**Example:**
```json
{
  "path": "~/cad/bracket.FCStd"
}
```

**Notes:**
- A path that another open document has loaded is always refused, even with `overwrite`. Close that document first.
- After saving, the document's unsaved-changes flag (the `*` on its tab and in `list_documents`) is cleared. FreeCAD's App-level save leaves it set.

---

### close_document

Close an open document. FreeCAD's own close discards unsaved changes without asking, so this tool refuses when the document has unsaved changes unless `discard_changes` is true. Without a GUI (for example the headless STDIO MCP server) FreeCAD has no way to tell whether a document has changes, so the tool refuses there too unless `discard_changes` is true. The result names the document that is active afterwards.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `document` | string | **Yes** | -- | Name or label of the document to close |
| `discard_changes` | boolean | No | `false` | Close even if unsaved changes would be lost |

**Example:**
```json
{
  "document": "Bracket"
}
```

---

### describe_model

Comprehensive geometry summary of an object in one call: bounding box, volume, face/edge counts, hollow/solid detection, estimated wall thickness, and PartDesign feature list.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name or label of the object |

**Example:**
```json
{
  "object_name": "EnclosureBase"
}
```

---

### use_skill

Load a skill's detailed instructions for a complex task. The model calls this autonomously when the user's request matches a skill (e.g., "create an enclosure"). The skill content (SKILL.md) is returned as the tool result, and the model follows the instructions step by step.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | **Yes** | -- | Skill name (e.g. `enclosure`, `gear`, `fastener-hole`) |
| `args` | string | No | `""` | User's parameters for the skill (e.g. `120x80x60mm, screw lid`) |

**Example:**
```json
{"name": "enclosure", "args": "120x80x60mm, snap-fit lid"}
```

**Notes:**
- The model decides autonomously when to invoke a skill — users don't need to type slash commands.
- The skill's SKILL.md content is returned as the tool result. The model reads it and follows the step-by-step construction guide.
- Users can still invoke skills directly with slash commands (e.g., `/enclosure 120x80x60mm`).
- If a skill has a `handler.py`, it runs the handler instead of returning SKILL.md content.

---

### report_skill_params

Report the parameters used for the current skill execution. Called by the LLM at the end of a skill run so the system can validate the geometry result with `--validate`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `params` | object | Yes | -- | Dict of parameter names and values used (e.g., `{"L": 100, "W": 80, "H": 40}`) |

**Example:**
```json
{"params": {"L": 100, "W": 80, "H": 40, "T": 2, "lid_type": "screw"}}
```

**Notes:**
- This tool is called by the LLM at the end of a skill execution to report what parameter values were used.
- The stored parameters are consumed by the `--validate` flag to check geometry correctness against the skill's `VALIDATION.md` rules.
- Skills should include an instruction in their Critical Rules section telling the LLM to call this tool after completing all construction steps.
- Parameters are stored until consumed by validation or cleared on the next invocation.

---

## Utility Tools

### modify_property

Modify any property on a document object. This is a general-purpose tool for changing object properties that are not covered by other specific tools.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object |
| `property_name` | string | **Yes** | -- | Name of the property to modify |
| `value` | string/number/boolean | **Yes** | -- | New value for the property |

**Example -- Change box height:**
```json
{
  "object_name": "Box",
  "property_name": "Height",
  "value": 30
}
```

**Example -- Hide an object:**
```json
{
  "object_name": "Sketch",
  "property_name": "Visibility",
  "value": false
}
```

**Example -- Change label:**
```json
{
  "object_name": "Body",
  "property_name": "Label",
  "value": "EnclosureBase"
}
```

**Example -- Relative modification (increase by 10%):**
```json
{
  "object_name": "Pad",
  "property_name": "Length",
  "value": "+10%"
}
```

**Notes:**
- The property must exist on the object. Common properties include: `Length`, `Width`, `Height`, `Radius`, `Label`, `Visibility`, `Placement`.
- Supports relative expressions: `"+10%"`, `"-20%"`, `"*1.5"`, `"+5"`, `"-3"`. Reports old→new value.
- Numbers and booleans are passed directly. For complex property types (Placement, Vector), use `execute_code` instead.

---

### create_variable_set

Create an `App::VarSet` with named, typed variables for parametric modeling. Variables appear as editable properties in the Data panel.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `variables` | object | **Yes** | -- | Dict of variable names and values |
| `label` | string | No | `"Variables"` | Display label |

**Example:**
```json
{
  "variables": {"length": 50, "width": 30, "height": 20, "wall": 2},
  "label": "Dimensions"
}
```

**Notes:**
- After creation, pass variable references as dimensions in `create_sketch` (e.g. `width="Dimensions.length"`) and `pad_sketch` (e.g. `length="Dimensions.height"`).
- The user can modify dimensions by selecting the VarSet in the model tree and editing properties in the Data panel.
- Variable types are auto-detected: `float`, `int`, `str`, `bool`.

---

### create_spreadsheet

Create a `Spreadsheet::Sheet` with named cell aliases for parametric modeling. An alternative to `create_variable_set` — variables are stored as named cells editable in the Spreadsheet workbench.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `variables` | object | **Yes** | -- | Dict of variable names and values |
| `label` | string | No | `"Variables"` | Display label |

**Example:**
```json
{
  "variables": {"length": 50, "width": 30, "height": 20},
  "label": "BoxDimensions"
}
```

**Notes:**
- Works identically to `create_variable_set` for expression references (`BoxDimensions.length`).
- Supports formulas in cells (e.g. `=A1*2`) when edited in the Spreadsheet workbench.
- Avoid variable names that look like cell addresses (A1, B2, etc.).

---

### set_expression

Bind an object property to an expression for parametric relationships. Use with `create_variable_set` or `create_spreadsheet` to make models parametric.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object |
| `property_name` | string | **Yes** | -- | Property to bind (e.g. `Length`, `Constraints[3]`) |
| `expression` | string | **Yes** | -- | Expression string (empty to clear) |

**Examples:**
```json
{
  "object_name": "Pad",
  "property_name": "Length",
  "expression": "Variables.height"
}
```
```json
{
  "object_name": "Sketch",
  "property_name": "Constraints[4]",
  "expression": "Variables.width * 2"
}
```

**Notes:**
- Supports indexed properties (`Constraints[N]`) and nested properties (`Placement.Base.x`).
- Preferred approach: pass expression strings directly in `create_sketch` and `pad_sketch` instead of using `set_expression` separately.
- Pass empty string as `expression` to clear the binding.

---

### import_file

Import a file into the active document; the counterpart of `export_model`. The importer is picked by file extension. *Since v0.36.0-alpha.*

| Format | Imported as |
|--------|-------------|
| STEP (`.step`, `.stp`) | solids, keeping the file's names and assembly structure |
| IGES (`.iges`, `.igs`), BREP (`.brep`, `.brp`) | solids (or surfaces, if the file has no solids) |
| STL, OBJ | a mesh, not a solid |
| DXF, SVG | 2D shapes, or one sketch with `mode: "sketch"` |

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `filepath` | string | **Yes** | -- | Path of the file |
| `mode` | string | No | `"shapes"` | For DXF/SVG: `shapes`, or `sketch` for one sketch made from the drawing |
| `body_name` | string | No | `""` | Body to put the sketch in (`mode: "sketch"` only) |
| `plane` | string | No | `"XY"` | Origin plane of the Body for the sketch: `XY`, `XZ` or `YZ` |
| `label` | string | No | `""` | Label for the sketch |

**Example -- a DXF outline as a sketch, ready to pad:**
```json
{
  "filepath": "~/cad/bracket.dxf",
  "mode": "sketch",
  "body_name": "Body"
}
```

**Notes:**
- The result says what arrived and its size, e.g. `2 solids, 1125.66 mm³ (42 x 12 x 10 mm)` or `4 lines, 1 circle (60 x 30 mm)`. Check them against the file: a wrong scale or a missing entity shows here first.
- In the GUI, FreeCAD's DXF importer normally opens an options dialog. The tool switches it off for the import (the `dxfShowDialog` setting) and restores your setting afterwards, so the call never waits for a click.
- The active document stays the same, although FreeCAD's DXF and SVG importers switch to their target.
- A mesh (STL, OBJ) can't take PartDesign features or booleans; import a STEP file instead if there is one.
- Text, dimensions and hatches in a drawing are skipped by FreeCAD's importers.
- To open a `.FCStd` file, use `open_document`.

---

### export_model

Export objects to a file in STL, STEP, or IGES format.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `format` | string | **Yes** | -- | Export format. One of: `stl`, `step`, `iges` |
| `filename` | string | **Yes** | -- | Output file path (absolute or relative to FreeCAD's working directory) |
| `objects` | array of strings | No | All objects with shapes | Object names to export. If omitted, exports all objects that have a Shape. |

**Example -- Export to STL:**
```json
{
  "format": "stl",
  "filename": "/home/user/enclosure_base.stl"
}
```

**Example -- Export specific objects to STEP:**
```json
{
  "format": "step",
  "filename": "/tmp/lid.step",
  "objects": ["EnclosureLid"]
}
```

**Notes:**
- STL export uses `Mesh.export()`, which tessellates the geometry. Good for 3D printing.
- STEP and IGES export use `Part.export()`, which preserves exact geometry. Good for CAD interchange.
- If `objects` is omitted, all objects in the document that have a `Shape` attribute are exported.

---

### execute_code

Run arbitrary Python code in FreeCAD's Python interpreter. This is the fallback tool for operations not covered by structured tools.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `code` | string | **Yes** | -- | Python code to execute |

**Example -- Hide all sketches:**
```json
{
  "code": "import FreeCAD as App\nfor obj in App.ActiveDocument.Objects:\n    if obj.TypeId == 'Sketcher::SketchObject':\n        obj.Visibility = False"
}
```

**Example -- Add a custom property:**
```json
{
  "code": "import FreeCAD as App\nobj = App.ActiveDocument.getObject('Body')\nobj.addProperty('App::PropertyString', 'PartNumber', 'Custom', 'Part number')\nobj.PartNumber = 'ENC-001'"
}
```

**Notes:**
- The code has access to all standard FreeCAD modules: `FreeCAD` (as `App`), `FreeCADGui` (as `Gui`), `Part`, `PartDesign`, `Sketcher`, `Draft`, `Mesh`. This is true of the **live** run; the sandbox pre-check substitutes a fake `FreeCADGui` -- see below.
- **`FreeCADGui` in the sandbox pre-check.** The pre-check runs in a headless console FreeCAD, where importing the real `FreeCADGui` and then anything that pulls in Arch/Draft segfaults the process outright -- there is no display and no `QApplication` event loop. Since v0.21.2-alpha the sandbox therefore installs a *fake* `FreeCADGui` module and never imports the real one. It defines exactly three names:
  - `Gui.ActiveDocument` -- a no-op object that absorbs any attribute chain and any call, so view cosmetics like `Gui.ActiveDocument.ActiveView.viewIsometric()` or `.fitAll()` succeed silently.
  - `Gui.SendMsgToActiveView(...)` and `Gui.updateGui()` -- no-ops.

  **Any other `Gui` attribute raises `AttributeError` in the pre-check** -- including `Gui.Selection` and `Gui.getDocument()`, which the real module provides. Code that reads the selection will fail the pre-check while running fine live. Prefer passing object names explicitly over reading `Gui.Selection`; if you genuinely need it, guard the access (`getattr(Gui, "Selection", None)`) or use [Dangerous mode](Dangerous-Mode), which skips the pre-check entirely.
- Standard output (`print()`) is captured and returned in the tool result.
- Errors (exceptions) are caught and returned as the error field.
- This tool is **not** wrapped in an undo transaction by default. The code itself should manage undo if needed.
- Use this tool as a last resort when no structured tool covers the operation.
- After the code runs, successfully or not, the tools return to the document the code ran in, even when the code opened or created another one. If that is impossible (the code closed it), the result ends with `Active document changed: 'A' → 'B'. The next tools act on 'B'.`

---

### execute_code_headless

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `code` | string | **Yes** | -- | Python code to run |
| `timeout` | integer | No | 600 | Seconds before the process is killed |

Runs Python in a separate FreeCAD console process. Use it instead of
`execute_code` for jobs that take long enough to freeze the GUI (heavy
booleans, batch exports, analyses), or that might crash FreeCAD.

- Works on a **copy** of the active document (unsaved edits included); the
  open document is never changed. To change the model, use `execute_code`.
- Write result files under `WORK_DIR`. Each run has its own folder under
  `<config dir>/headless/`; the last 20 are kept.
- `timeout` (default 600 s) kills the process, and so does the chat's Stop
  button. Some MCP clients give up after about 60 s, so pass a smaller
  timeout for quick jobs.
- `FreeCADGui` is the same stub as in the `execute_code` sandbox pre-check:
  view calls do nothing, and `Gui.Selection` does not exist.

---

### run_fem_analysis

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `analysis` | string | No | "" | Analysis name or label; empty means the only analysis in the document |
| `mesh_size` | string | No | "" | Max element size for the Gmsh mesh, e.g. `"3 mm"`; empty keeps the mesh's setting, or 1/20 of the part size for a new mesh |
| `timeout` | integer | No | 600 | Seconds before the solve is killed |

Solves an existing FEM analysis with CalculiX in a separate FreeCAD
process (FreeCAD stays responsive) and returns max von Mises stress (MPa),
max displacement (mm) and the mesh size and counts.

- Set up the analysis first (with `execute_code` or the FEM workbench):
  material, at least one fixed constraint, a load. The tool adds a
  CalculiX solver if there is none and (re)generates a Gmsh mesh on every
  run, or creates one on the single solid the constraints reference.
- The model is not changed. The results are imported into the analysis as
  `CCX_Results` and `Pipeline_CCX_Results` (colour plot), replacing the
  results of earlier runs.
- The numbers depend on the mesh: a coarse mesh underestimates peak stress.
  Re-run with a smaller `mesh_size` until the result stops changing.
- `ccx` and `gmsh` ship with the FreeCAD AppImage; a custom path set in
  Preferences → FEM is respected. Tested on Linux only.

---

### run_macro

Run an existing FreeCAD macro file and return its console output (`stdout`/`stderr`). Use this when the user already has a macro on disk -- for example, an AI-authored test harness whose results you want to read directly. For inline code you are writing yourself, use [`execute_code`](#execute_code) instead.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `macro` | string | **Yes** | -- | Macro name (normal mode) or file path (Dangerous mode only). |

**Resolution:**

- **Normal mode (default):** `macro` must be a bare **name** with no path separators or `..`. Looked up (in order) as `<name>`, `<name>.FCMacro`, then `<name>.py` inside FreeCAD's macro directory (`App.getUserMacroDir(True)`) and the FreeCAD AI user-tools directory. File paths are **refused** unless the user has enabled [[Dangerous Mode]].
- **Dangerous mode:** `macro` may be a name or any absolute / relative file path, anywhere the user account can read.

**Example -- run a macro called `TestHarness`:**
```json
{
  "macro": "TestHarness"
}
```

**Example -- run a specific file (requires Dangerous mode):**
```json
{
  "macro": "/home/alice/macros/TestHarness.FCMacro"
}
```

**Notes:**
- Runs through the same execution pipeline as `execute_code`: in normal mode it goes through static validation, the headless sandbox pre-check, and the SIGALRM timeout; in Dangerous mode those are bypassed but the undo transaction still wraps the run.
- The captured `stdout` is returned as the tool result, so the LLM can read the macro's log directly without copy/paste from the Report View.
- Returns a clean error rather than crashing on a non-UTF-8 file, an embedded null byte in the name, or a symlink that resolves outside the allowed dirs.
- See [[Dangerous Mode]] for the full risk explanation when running arbitrary file paths.

---

### undo

Undo operations in the active document. Supports undoing by step count or by transaction name.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `steps` | integer | No | `1` | Number of operations to undo |
| `until` | string | No | `""` | Undo back to this named transaction (substring match, overrides `steps`) |

**Examples:**
```json
{"steps": 3}
```
```json
{"until": "Pocket"}
```

**Notes:**
- Each tool call creates a named undo transaction (e.g., "Pad Sketch", "Create Body").
- The `until` parameter does a case-insensitive substring match on transaction names. `"pocket"` matches "Pocket Sketch".
- Returns what was undone, plus remaining undo/redo counts.
- The actual number of undo steps is clamped to the available undo count.

---

### redo

Redo previously undone operations.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `steps` | integer | No | `1` | Number of operations to redo |

**Example:**
```json
{"steps": 1}
```

**Notes:**
- Returns what was redone.
- The redo stack is cleared when new operations are performed after an undo.

---

### undo_history

Show the undo/redo stack with named transactions. Use this to see what can be undone or redone before deciding.

No parameters.

**Example output:**
```
**Undo stack (5):** (most recent first)
  1. Create Snap Tabs
  2. Pad Sketch
  3. Create Sketch
  4. Pocket Sketch
  5. Pad Sketch
**Redo stack (2):**
  1. Create Inner Ridge
  2. Transform Object
```

---

## Interactive Tools

### select_geometry

Ask the user to select geometry (edges, faces, vertices) in the 3D viewport. Opens an interactive selection panel and waits for the user to click on geometry and press Done. Useful when the LLM needs the user to identify specific edges for filleting, faces for shelling, etc.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `prompt` | string | No | `"Select geometry"` | Instruction shown to the user, e.g., `"Select edges to fillet"` |
| `select_type` | string | No | `"any"` | Type of geometry to accept. One of: `any`, `edge`, `face`, `vertex` |
| `max_count` | integer | No | `0` | Maximum number of selections (0 = unlimited) |

**Example -- Ask user to pick edges:**
```json
{
  "prompt": "Select edges to fillet",
  "select_type": "edge"
}
```

**Example -- Ask user to pick a single face:**
```json
{
  "prompt": "Click the face to remove for shelling",
  "select_type": "face",
  "max_count": 1
}
```

**Notes:**
- This is an interactive tool that pauses execution until the user completes the selection (or cancels).
- Returns a list of selections, each containing the object name, sub-element reference (e.g., `"Edge3"`, `"Face1"`), and 3D coordinates.
- If the user cancels, the result contains an empty selections list (still `success: true`).
- The LLM can use the returned sub-element names directly in subsequent tool calls (e.g., passing edge names to `fillet_edges`).

---

## Viewport Tools

### capture_viewport

Save a screenshot of the 3D viewport to a file.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `filepath` | string | **Yes** | -- | Output file path (e.g., `/tmp/screenshot.png`) |
| `width` | integer | No | `800` | Image width in pixels |
| `height` | integer | No | `600` | Image height in pixels |
| `background` | string | No | `"Current"` | Background color. One of: `Current`, `White`, `Black`, `Transparent` |

**Example:**
```json
{
  "filepath": "/tmp/enclosure.png",
  "width": 1024,
  "height": 768,
  "background": "White"
}
```

**Notes:**
- Requires an active document with an active 3D view.
- Supports PNG output. The file extension in `filepath` determines the format.
- Use `set_view` beforehand to control the camera angle.
- The result names the document shown: `Screenshot of 'Gear' saved to /tmp/gear.png`.

---

### set_view

Set the camera to a standard view orientation and optionally adjust zoom and projection mode.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `orientation` | string | **Yes** | -- | Camera orientation. One of: `isometric`, `front`, `back`, `top`, `bottom`, `left`, `right` |
| `fit_all` | boolean | No | `true` | Zoom to fit all objects in view |
| `projection` | string | No | `""` | Projection mode: `Orthographic`, `Perspective`, or `""` (no change) |

**Example -- Isometric view with orthographic projection:**
```json
{
  "orientation": "isometric",
  "projection": "Orthographic"
}
```

**Example -- Top-down view:**
```json
{
  "orientation": "top"
}
```

**Notes:**
- `fit_all=true` (default) automatically zooms to show all objects.
- An empty `projection` string leaves the current projection mode unchanged.
- The result names the document whose view was set: `Set view to front in 'Gear'`.

---

### zoom_object

Zoom the viewport to focus on a specific object.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Name or label of the object to zoom to |

**Example:**
```json
{
  "object_name": "Fillet"
}
```

**Notes:**
- Selects the object, zooms to fit it, then clears the selection.
- Useful after creating a feature to quickly inspect it in the viewport.
- Looks the object up in the visible document, like every other tool, and names it in the result.

---

## Tool Execution Model

All modeling tools (except `execute_code`) are wrapped in FreeCAD undo transactions:

1. `doc.openTransaction(label)` -- begins the transaction.
2. The tool handler runs and modifies the document.
3. `doc.recompute()` -- updates the geometry.
4. `doc.commitTransaction()` -- saves the transaction to the undo stack.

If the handler raises an exception:
1. `doc.abortTransaction()` -- rolls back all changes.
2. `doc.recompute()` -- restores the previous state.
3. The error is returned to the LLM, which can retry or use a different approach.

This ensures that failed operations never leave the document in a broken state.

---

## Object Name Resolution

All tools that accept object names (e.g., `sketch_name`, `body_name`, `object_name`) use a two-step lookup:

1. **Search by internal Name**: `doc.getObject(name)` -- exact match on the FreeCAD internal name.
2. **Fallback to Label**: If not found, iterate all objects and match by `Label`.

This is important because FreeCAD may assign different internal Names than requested. For example, requesting a body named `"EnclosureBase"` may result in an internal name of `"Body"` with a label of `"EnclosureBase"`. The fallback ensures tools work regardless of FreeCAD's naming behavior.

---

## MCP (Model Context Protocol) Tools

In addition to the 56 built-in tools documented above, the workbench can integrate tools from external MCP servers. These appear in the tool registry with a `server__tool` naming convention (double underscore separator).

MCP tools are configured in Settings > MCP Servers and connect lazily on the first Act-mode message. See [Configuration](Configuration) for details.

---

Next: [Configuration](Configuration) | [Getting Started](Getting-Started)
