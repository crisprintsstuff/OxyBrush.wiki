# Recipe Box

The **Recipe Box** is a library of reusable sculpted details: an eye, a scar, a horn, a row of scales, a set of wrinkles. You sculpt a detail once, save it as a **recipe**, and drag it onto any model whenever you need it again, in this project or any other.

What makes it different from copying geometry is that a recipe doesn't store the shape. It stores **how the detail was sculpted**: every stroke's brush, settings and path. When you drop it on a model, OxyBrush sculpts those strokes again on that surface. So it works on any model, whatever its size, triangle count or layout, and the strokes stay editable afterwards.

---

## Before you start: turn on Living strokes

Recipes are built from **Living strokes**, which keeps each stroke editable after you make it.

* Turn it on in **Preferences > General > Living strokes: keep strokes editable**, or with **Turn on Living strokes** in the Strokes window (**Layers > Strokes…** in the right panel).
* Only strokes made while it's on can go into a recipe. Strokes made before turning it on aren't listed.

> [!NOTE]
> Some strokes can't go into a recipe because they don't keep a record of what was drawn: strokes made with **dynamic detail** on, **Curve Move**, and whole-piece tools such as **Deform** and the transform gizmo. Freehand, Line, Stamp and Curve strokes all work.

---

## Opening the Recipe Box

The Recipe Box is a pull-out drawer on the edge of the brush shelf, marked **RECIPES**.

* Click the **RECIPES** handle, or drag it out into the viewport, to open the drawer. Click it again, or drag it back, to close it.
* **View > Recipe Box** shows or hides the drawer and its handle.

Each recipe is shown as a slot with a thumbnail. The menu at the top of the drawer filters by category (**All recipes** shows everything).

---

## Making a recipe

1. **Sculpt the detail** on any model, with Living strokes on. Mirror X/Y/Z can stay on; a recipe keeps one side (see [Mirrored pairs](#mirrored-pairs) for how to place both).
2. **Open the Strokes window** (**Layers > Strokes…**) and select the strokes that make up the detail. Shift+click or Ctrl+click selects several. If the strokes are already in a group, you can save the whole group instead.
3. Choose **Save as recipe…** and give it a name and a category.

The recipe appears in the drawer straight away, with a thumbnail. It's saved in your Recipe Box library, not in the project, so every project can use it.

> [!TIP]
> Sculpt a detail on a simple, fairly flat area (a plane or the side of a sphere) at a size you'd normally use. A recipe is placed relative to where its first stroke starts, so starting the detail where you think of its "centre" makes it easier to place later.

---

## Placing a recipe

1. **Drag a recipe slot onto the model** and let go where the detail should start (where its first stroke began when you sculpted it).
2. Choose:
   * **Place one**: a single copy where you dropped it.
   * **Mirror pair**: a copy on each side of the piece's mirror plane. The axis comes from the Mirror X/Y/Z buttons.
3. The detail is sculpted into the model as a **group of strokes** in the Strokes window. Placing it is one undo step.

### Dropping on the mirror plane

If you drop a recipe on the mirror plane itself (for example a nose ridge, or a pattern down the middle of a back), OxyBrush asks what you mean:

| Choice | What it does |
|---|---|
| **One centered copy** | Moves the detail sideways so its middle sits on the plane, and places it once. It can cross the plane. |
| **Mirror, halves match** | Moves the detail to one side so its edge touches the plane, then mirrors it as a linked pair. The two halves meet on the plane, each the mirror image of the other. |
| **Cancel** (or Esc) | Nothing is placed. |

---

## Adjusting a placed recipe

A placed recipe is a group in the Strokes window, named after the recipe. Its **…** menu has everything you can do with it.

### Move on surface

**Move on surface** moves, turns and scales the detail after it's placed:

1. Choose **Move on surface** from the group's **…** menu.
2. **Click on the model** where the detail should go.
3. Set **Twist** and **Size** in the Move window, and click **Apply** to keep it there. **Cancel** or Esc leaves it where it was.

The whole move is one undo step. The detail is sculpted again at its new place; strokes you made after placing it stay as they were.

### Editing its strokes

Every stroke in a placed recipe stays a normal living stroke:

* **Edit…** changes a stroke's brush, Raise or Carve, size, strength, falloff, alpha or spacing, and sculpts it again.
* **Edit path** shows the stroke's path as a curve on the model: drag points to reshape it, click to add a point, Alt+click to remove one.
* The group's **strength** slider fades the whole detail, from 0% (hidden) up to 150% (exaggerated). The eye button hides or shows it.
* **Delete** takes it off the surface. Undo brings it back.

### Mirrored pairs

A recipe placed as a **Mirror pair** (or with **Mirror, halves match**) is **linked**:

* **Edit…**, **Edit path** and **Move on surface** change both sides at once, in one undo step. You can start the change on either side.
* **Fade** and **delete** change only the side you pick, so you can make one side subtler or remove it.
* **Unlink** in the **…** menu stops changing both sides together. Nothing on the model moves. Undo links them again.

---

## Updating the library from a placed recipe

Changes you make to a placed recipe stay on that model. They only reach the Recipe Box when you choose to send them:

* **Save back to Recipe Box…** replaces the recipe in the box with the version on the model. It asks first. For a mirrored pair, the side that was placed from the box is the one saved. Fades aren't saved; the recipe keeps full strength.
* **Save as new recipe…** adds the version on the model as a new recipe, under a new name, and leaves the original as it was.

Recipes already placed on other models never change when the library does.

---

## Organizing the Recipe Box

**Click a recipe slot** for its options:

* **Name** and **Category**: rename it or move it to another category, then **Save name and category**.
* **Move earlier** / **Move later**: change its place in the drawer.
* **Variations**: the other recipes in the same category. Click one to place it, or drag it in the row to reorder it.
* **Delete recipe…**: remove it from the box (it asks first). Recipes already placed on a model stay there.

Categories are just names you type. Use them to keep related recipes together, for example *Eyes*, *Creatures*, *Scars* or *Hard surface*.

---

## Sharing recipes

Each recipe is one file, `<name>.oxydetail`, with a PNG thumbnail beside it, in your Recipe Box library folder:

| System | Library folder |
|---|---|
| **Windows** | `%LOCALAPPDATA%\OxyBrush\parts` |
| **macOS** | `~/Library/Application Support/oxybrush/parts` |
| **Linux** | `~/.local/share/oxybrush/parts` |
| **Linux (Flatpak)** | `~/.var/app/io.github.crisprintsstuff.OxyBrush/data/oxybrush/parts` |

To share a recipe, send someone its `.oxydetail` file. They put it in their own library folder, and it appears in the drawer the next time OxyBrush starts. The file holds only the strokes you drew and any alpha they used; it contains no part of the model you sculpted on.

> [!NOTE]
> Recipes are local files. OxyBrush never uploads or downloads them.

---

## How it works

For the curious, and for anyone deciding whether a detail will transfer well.

* **A recipe is a list of strokes.** Each stroke keeps its brush settings, its path (points along the surface with their pressure) and its alpha. Points are stored relative to the start of the first stroke and in units of the detail's size, so the recipe has no fixed position or scale.
* **Placing projects the path onto the new surface.** Each point is laid onto the target model, first straight along the surface normal at the drop point, then to the nearest point of the surface if that misses. The strokes are then sculpted in order, exactly as if you had drawn them there.
* **Mirrored pairs** keep a recipe for each side: the mirror side is the reflection of the placed side, sculpted with symmetry off so nothing is doubled.
* **Projects save placed recipes** with the model, so moving, editing and linking still work after you reopen the file.

### Good to know

* **Details that wrap far round a curved surface** (a band all the way round an arm) are projected, not walked along the surface, so they can stretch on the far side. Details that cover a patch of surface transfer best.
* **Strokes made after a placed recipe** keep their own change when you move or edit the recipe; they aren't sculpted again.
* **Remeshing, subdivision level changes and dynamic detail** bake the stroke list into the surface. The detail stays, but it's no longer a placed recipe you can move or edit. Place recipes after the model's topology is settled, or save them back first.

---

See also: [Sculpting & Brushes](Sculpting-&-Brushes) · [Subdivision Levels](Subdivision-Levels) · [Masking & Face Groups](Masking-&-Face-Groups)
