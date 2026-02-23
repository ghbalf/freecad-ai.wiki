# Tool Reference

Complete reference for all 21 built-in tools available in the FreeCAD AI Workbench. These tools are used by the LLM in **Act mode** (with tool calling enabled) to perform FreeCAD operations safely, with each call wrapped in an undo transaction.

Tools are organized into four categories:
- [Modeling Tools](#modeling-tools) -- create and modify 3D geometry
- [Query Tools](#query-tools) -- inspect and measure the model
- [Utility Tools](#utility-tools) -- modify properties, export, execute code, undo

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

Create a Part primitive shape (Box, Cylinder, Sphere, Cone, or Torus) in the active document. These are standalone Part objects, not PartDesign features.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `shape_type` | string | **Yes** | -- | Type of primitive. One of: `box`, `cylinder`, `sphere`, `cone`, `torus` |
| `label` | string | No | Shape type name | Display label for the object |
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

Create a 2D sketch with geometry (lines, circles, arcs, rectangles) and constraints. Sketches are the foundation of PartDesign workflows -- they define 2D profiles that get extruded, pocketed, revolved, etc.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `plane` | string | No | `"XY"` | Attachment plane. One of: `XY`, `XZ`, `YZ` |
| `body_name` | string | No | `""` | Name of the PartDesign body to add the sketch to |
| `geometries` | array | No | `[]` | List of geometry objects (see below) |
| `constraints` | array | No | `[]` | List of Sketcher constraints (see below) |
| `label` | string | No | `"Sketch"` | Display label for the sketch |
| `offset` | number | No | `0.0` | Offset along the plane normal in mm (e.g., `offset=40` on XY places the sketch at z=40) |

#### Geometry Types

Each geometry object has a `type` field plus type-specific parameters:

**Line:**
```json
{"type": "line", "x1": 0, "y1": 0, "x2": 50, "y2": 0}
```

**Rectangle** (generates 4 connected lines with coincident + horizontal/vertical constraints):
```json
{"type": "rectangle", "x": 0, "y": 0, "width": 50, "height": 30}
```
Rectangles also accept `(x1, y1, x2, y2)` corner format, and `length` as an alias for `height`.

**Circle:**
```json
{"type": "circle", "cx": 0, "cy": 0, "radius": 10}
```
Also accepts `"x"` / `"y"` as aliases for `"cx"` / `"cy"`.

**Arc:**
```json
{"type": "arc", "cx": 0, "cy": 0, "radius": 10, "start_angle": 0, "end_angle": 3.14159}
```
Angles are in radians. Also accepts `"x"` / `"y"` for center coordinates.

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
| `value` | Numeric value (for dimensional constraints like Distance, Radius, Angle) |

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

Perform a boolean operation (fuse, cut, or common/intersection) between two Part objects. Uses Part::Fuse, Part::Cut, or Part::Common.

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
- Boolean operations work with Part objects (primitives, Part features). They do not work directly with PartDesign bodies.
- For `cut`: `object1` is the base (kept), `object2` is the tool (subtracted).
- The underlying Part objects use `.Base` and `.Tool` properties (not `.Shape1`/`.Shape2`).
- The original objects remain in the document but are typically hidden.

---

### transform_object

Move and/or rotate an object by setting its Placement. This replaces the entire Placement (it does not add to the existing placement).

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

**Example -- Position a lid:**
```json
{
  "object_name": "EnclosureLid",
  "translate_z": 37
}
```

**Example -- Rotate 45 degrees around Z:**
```json
{
  "object_name": "Part",
  "rotate_axis_z": 1,
  "rotate_angle": 45
}
```

**Notes:**
- This tool **replaces** the object's Placement entirely. If the object already has a placement, it will be overwritten.
- The rotation axis vector does not need to be normalized; FreeCAD normalizes it internally.
- Default rotation axis is Z (0, 0, 1). Change the axis components for rotations around other axes.

---

### fillet_edges

![Fillet (left) vs chamfer (right)](https://raw.githubusercontent.com/wiki/ghbalf/freecad-ai/images/fillet-vs-chamfer.png)

Apply a fillet (rounded edge) to one or more edges of an object. Works with both PartDesign features (creates PartDesign::Fillet inside the body) and Part objects (creates Part::Fillet).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object (typically the last feature in a PartDesign body, e.g., a Pad or Pocket) |
| `edges` | array of strings | No | `["Edge1"]` | Edge references, e.g., `["Edge1", "Edge4", "Edge8"]` |
| `radius` | number | No | `1.0` | Fillet radius in mm |
| `label` | string | No | `"Fillet"` | Display label |

**Example:**
```json
{
  "object_name": "Pad",
  "edges": ["Edge1", "Edge2", "Edge3", "Edge4"],
  "radius": 2.0,
  "label": "TopFillets"
}
```

**Notes:**
- Use the `measure` tool with `measure_type: "edges"` to discover available edge names on an object before filleting.
- Edge numbering in FreeCAD is 1-based: `Edge1`, `Edge2`, etc.
- For PartDesign objects, the fillet is added as a new feature inside the body chain.
- If the fillet radius is too large for the geometry, FreeCAD will report an error and the operation will be rolled back.

---

### chamfer_edges

Apply a chamfer (angled edge cut) to one or more edges of an object. Works with both PartDesign and Part objects, similar to `fillet_edges`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `object_name` | string | **Yes** | -- | Internal name of the object |
| `edges` | array of strings | No | `["Edge1"]` | Edge references, e.g., `["Edge1", "Edge4"]` |
| `size` | number | No | `1.0` | Chamfer size in mm |
| `label` | string | No | `"Chamfer"` | Display label |

**Example:**
```json
{
  "object_name": "Pad",
  "edges": ["Edge5", "Edge6", "Edge7", "Edge8"],
  "size": 1.5,
  "label": "BottomChamfers"
}
```

**Notes:**
- Same edge discovery process as fillets: use `measure` with `measure_type: "edges"` first.
- The chamfer is symmetric (equal distance on both faces meeting at the edge).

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

Get the current document state including all objects, their types, labels, and key properties. Takes no parameters.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| *(none)* | -- | -- | -- | This tool takes no parameters |

**Example:**
```json
{}
```

**Notes:**
- Returns a text summary of all objects in the active document, including their types (e.g., `Part::Box`, `PartDesign::Body`, `Sketcher::SketchObject`), labels, and key geometric properties.
- The LLM calls this to understand what already exists in the document before making modifications.
- Returns "No document is open, or the document is empty." if no document is active.
- This information is also automatically included in the system prompt with each message, so explicit calls are mainly useful after multi-step operations to verify intermediate state.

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

**Notes:**
- The property must exist on the object. Common properties include: `Length`, `Width`, `Height`, `Radius`, `Label`, `Visibility`, `Placement`.
- Numbers and booleans are passed directly. For complex property types (Placement, Vector), use `execute_code` instead.
- Returns an error if the object or property does not exist.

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
- The code has access to all standard FreeCAD modules: `FreeCAD` (as `App`), `FreeCADGui` (as `Gui`), `Part`, `PartDesign`, `Sketcher`, `Draft`, `Mesh`.
- Standard output (`print()`) is captured and returned in the tool result.
- Errors (exceptions) are caught and returned as the error field.
- This tool is **not** wrapped in an undo transaction by default. The code itself should manage undo if needed.
- Use this tool as a last resort when no structured tool covers the operation.

---

### undo

Undo the last N operations in the active document. Each tool call that modifies geometry creates an undo transaction, so undo steps correspond to tool calls.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `steps` | integer | No | `1` | Number of operations to undo |

**Example:**
```json
{
  "steps": 3
}
```

**Notes:**
- The actual number of undo steps is clamped to the available undo count. If you request 5 steps but only 3 are available, it undoes 3.
- Returns an error if the undo stack is empty.
- After undoing, `doc.recompute()` is called to update the model.
- The LLM uses this when a tool call produces an unexpected result and needs to retry with different parameters.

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

In addition to the 21 built-in tools documented above, the workbench can integrate tools from external MCP servers. These appear in the tool registry with a `server__tool` naming convention (double underscore separator).

MCP tools are configured in Settings > MCP Servers and connect lazily on the first Act-mode message. See [Configuration](Configuration) for details.

---

Next: [Configuration](Configuration) | [Getting Started](Getting-Started)
