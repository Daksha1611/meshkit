# meshkit, explained from zero

This document is for someone who has never seen this project. By the end you should be able
to explain every part of it to a professor: what problem it solves, how each algorithm works
(with small worked examples), what every file does, how to read every result image, and what
every technical word in [PITCH.md](PITCH.md) means.

You do not need to read the code first. Read this file from top to bottom once; then use the
[glossary](#13-glossary-every-term-a-to-z) and the [viva section](#14-viva-preparation) as a
reference before the presentation.

**Contents**

1. [The project in one minute](#1-the-project-in-one-minute)
2. [Background: what a 3D model is](#2-background-what-a-3d-model-is)
3. [Background: the maths you need](#3-background-the-maths-you-need)
4. [Background: topology (holes, manifolds, Euler number)](#4-background-topology-holes-manifolds-euler-number)
5. [Part 1: simplification with quadric error metrics](#5-part-1-simplification-with-quadric-error-metrics-qem)
6. [Part 2: the baseline, vertex clustering](#6-part-2-the-baseline-vertex-clustering)
7. [Part 3: measuring how much the shape changed](#7-part-3-measuring-how-much-the-shape-changed)
8. [Part 4: Loop subdivision (making a mesh smooth)](#8-part-4-loop-subdivision-making-a-mesh-smooth)
9. [Part 5: the software renderer (how the images are drawn)](#9-part-5-the-software-renderer-how-the-images-are-drawn)
10. [Part 6: the experiments and how to read every result](#10-part-6-the-experiments-and-how-to-read-every-result)
11. [Part 7: the engineering around it](#11-part-7-the-engineering-around-it)
12. [The problems that came up, in plain words](#12-the-problems-that-came-up-in-plain-words)
13. [Glossary: every term, A to Z](#13-glossary-every-term-a-to-z)
14. [Viva preparation](#14-viva-preparation)

---

## 1. The project in one minute

A 3D model on a computer is a surface made of many small triangles. A laser-scanned statue
or a detailed game character can have hundreds of thousands of them. That is a problem: a
phone, a web browser or a VR headset cannot draw that many triangles fast enough, and the
files are slow to download.

This project builds, from scratch, the standard tool that fixes this:

1. **Simplification.** Take a model and remove most of its triangles while keeping its shape.
   The method is *Quadric Error Metrics* (QEM), published by Garland and Heckbert in 1997. It is
   still the method used inside most 3D software today.
2. **Subdivision.** The opposite direction: take a coarse, blocky model and make it smooth by
   splitting every triangle into four and averaging the corners (*Loop subdivision*, 1987).
3. **Measurement.** A number that says how much the shape changed: the average and the largest
   distance between the old surface and the new one.
4. **Comparison and study.** A simpler competing method (*vertex clustering*) to compare against,
   and an *ablation study*: switch off one part of the algorithm at a time and see what breaks.

The headline result: the Stanford Bunny (a famous scanned model) goes from **69,451 triangles and
2,352 KB** to **1,389 triangles and 41 KB** (2% of the triangles, 98.3% smaller file), and the
surface moves on average by only **0.080% of the model's size**. At the same number of triangles,
the simple competing method is **3.0 to 4.6 times worse**.

Everything is checked by **26 automated tests**, every image and number can be regenerated
with **one script**, and there is an **interactive 3D web page** where you can drag a slider
and watch the bunny lose triangles: <https://daksha1611.github.io/meshkit/>.

---

## 2. Background: what a 3D model is

### 2.1 Vertices, edges, faces

A **mesh** is a surface made of flat polygons. In this project every polygon is a **triangle**.

- A **vertex** (plural *vertices*) is a corner point with a position (x, y, z).
- A **face** is one triangle. It is stored as three vertex *numbers* (indices), not positions.
- An **edge** is a straight line between two vertices that belong to the same triangle.

```
      v2                     Vertices (positions):           Faces (vertex numbers):
      /\                       v0 = (0, 0, 0)                  f0 = (0, 1, 2)
     /  \                      v1 = (1, 0, 0)                  f1 = (1, 3, 2)
    / f0 \                     v2 = (0.5, 1, 0)
  v0------v1                   v3 = (1.5, 1, 0)
     \ f1 /   (f1 is drawn     Edges: 0-1, 1-2, 2-0, 1-3, 3-2
      \  /     beside f0 in    The edge 1-2 is shared by both faces.
       v3      the real mesh)
```

In the code a mesh is always two NumPy arrays: `V` with one row `(x, y, z)` per vertex, and `F`
with one row `(i, j, k)` per triangle. This is exactly the "vertex list + face list" from the
polygon-mesh lecture. Storing indices instead of positions means a vertex shared by six
triangles is stored once; moving it moves all six triangles.

### 2.2 The OBJ file format

The models are stored as **OBJ** files, a simple text format:

```
v 0.0 0.0 0.0        <- a vertex at (0, 0, 0)
v 1.0 0.0 0.0
v 0.5 1.0 0.0
f 1 2 3              <- a face using vertices 1, 2, 3 (OBJ counts from 1!)
```

Some files write faces as `f 1/4/7 2/5/8 3/6/9` (vertex/texture/normal numbers); only the
first number matters here. Some faces have four corners (quads); the loader splits each into
two triangles. All of this is in `mesh/obj_io.py`.

One subtle step: many files store the *same* position twice (for example along a texture seam).
To a program those are two different vertices, so the surface looks cut there, and
simplification would tear it open. The loader therefore **merges vertices with identical
positions** (`merge_duplicate_vertices`).

### 2.3 Normals

The **normal** of a triangle is an arrow perpendicular to it, pointing "outwards". It tells you
which way the triangle faces. It is used for lighting (a face pointing at the lamp is bright),
for hiding the back side of a model, and for detecting triangles that have been turned upside
down. The order of the three corners decides the direction (counter-clockwise when seen from
outside = outward normal).

### 2.4 Level of detail (LOD)

A model far away from the camera covers only a few pixels on screen; drawing tens of thousands of triangles for
it is wasted work. Games and 3D viewers therefore keep several versions of each model, from
detailed to very simple, and switch to a simpler one as the object gets smaller on screen. These
versions are called **levels of detail (LODs)**. Producing them automatically and well is
exactly what simplification is for.

### 2.5 The test models

| Model | What it is | Why it is useful |
|---|---|---|
| Stanford Bunny | a laser scan of a ceramic bunny figurine (Stanford 3D Scanning Repository) | the classic test model; organic, bumpy surface; has 5 small holes in its base because the scanner could not see underneath |
| Spot | a cartoon cow by Keenan Crane | closed, clean surface; has small horns and ears (small features) |
| Fandisk | a machine part from CAD | large flat areas and sharp edges |
| Suzanne | Blender's monkey head | low-poly, good for showing subdivision |
| Icosahedron, cube | built in code | simple shapes where we know the exact answer |

The bunny has 69,451 triangles; its 34,834 vertices are used by faces (the file also lists 1,113
unused ones, see section 12).

---

## 3. Background: the maths you need

Everything here is school-level vector algebra. Vectors are written like `a = (a_x, a_y, a_z)`.

### 3.1 Dot product

`a · b = a_x b_x + a_y b_y + a_z b_z`. It equals `|a| |b| cos θ`, where θ is the angle between
the two vectors. So:
- if both have length 1, `a · b` *is* the cosine of the angle between them;
- `a · b > 0` means they point roughly the same way, `< 0` means roughly opposite ways.

Used for: lighting (angle between normal and light), the fold check (did a normal turn too far?),
distances to planes. In the code: `dot3` in `mesh/mesh.py`.

### 3.2 Cross product

`a × b` is a vector perpendicular to both `a` and `b`. Its length is the area of the
parallelogram spanned by `a` and `b`. For a triangle with corners A, B, C:

- normal direction = `(B − A) × (C − A)`
- triangle area = `|(B − A) × (C − A)| / 2`

### 3.3 Length, unit vector

`|a| = sqrt(a · a)`. A **unit vector** has length 1: `a / |a|`. (`norm3` in the code.)

### 3.4 Planes and the distance to a plane

A plane is all points (x, y, z) with `a x + b y + c z + d = 0`, where `n = (a, b, c)` is the
plane's unit normal. For any point `v`, the value `a v_x + b v_y + c v_z + d` is exactly the
**signed distance** from `v` to the plane (positive on the side the normal points to).

Example: the floor `z = 0` has `n = (0, 0, 1)`, `d = 0`. The point (1, 2, 3) has distance
`0·1 + 0·2 + 1·3 + 0 = 3`. Correct: it is 3 units above the floor.

If a plane passes through a known point `P` (for example a triangle's corner), then
`d = −(n · P)`.

### 3.5 Homogeneous coordinates

Write the point as a 4-vector `v = (x, y, z, 1)` and the plane as `p = (a, b, c, d)`. Then the
distance is just a dot product: `p · v = a x + b y + c z + d`. Adding the extra "1" turns an
"affine" formula (with a `+ d`) into a pure dot product. You met this trick in the
3D-transformations lecture, where it lets translation be written as a matrix.

### 3.6 Matrices, the outer product and quadratic forms

- The **outer product** `p pᵀ` of a 4-vector with itself is a 4×4 matrix whose entry (i, j) is
  `p_i p_j`.
- A **quadratic form** is `vᵀ M v`, a single number. With `M = p pᵀ`:
  `vᵀ (p pᵀ) v = (pᵀ v)(pᵀ v) = (p · v)²` = **the squared distance from v to the plane**.

That one line is the core trick of the whole simplification algorithm.

### 3.7 Determinant, singular matrices, Cramer's rule

For a 3×3 system `A x = b`:
- the **determinant** `det A` (computed by cofactor expansion, as in school) tells you if the
  system has one unique solution: it does when `det A ≠ 0`;
- if `det A = 0` (or very close), the matrix is **singular**: there are infinitely many solutions
  or none, and a computer's answer becomes unreliable;
- **Cramer's rule** solves it: `x_i = det(A with column i replaced by b) / det A`.

The code uses exactly these school formulas (`det3`, `solve3` in `mesh/quadrics.py`), for a reason
explained in section 11.5.

### 3.8 Barycentric coordinates

Any point inside triangle ABC can be written as `u A + v B + w C` with `u + v + w = 1` and all three
≥ 0. `(u, v, w)` are its **barycentric coordinates** (a weighted average of the corners). Used for
random points on a triangle (section 7.2) and for the closest point on a triangle (section 7.3).

### 3.9 Big-O notation

`O(n log n)` means "the running time grows roughly like n·log n when the input size n grows". It
is a little more than linear: doubling the mesh a bit more than doubles the time. `O(n²)` would mean
doubling the mesh makes it 4 times slower.

---

## 4. Background: topology (holes, manifolds, Euler number)

*Topology* is about how a surface is connected, not its exact shape: a coffee mug and a donut both
have one hole through them, so they are the same topologically.

### 4.1 Manifold meshes

A mesh is **manifold** (a "clean" surface) if, everywhere, it looks locally like a flat sheet:
- every edge is shared by exactly **2** triangles (inside the surface) or **1** triangle (on the rim
  of a hole);
- around each vertex, the triangles form one single fan (not two fans touching at a point).

An edge with 3 or 4 triangles, or two cones touching at their tips, is **non-manifold**. Many
algorithms break on such meshes, so the simplifier must never create them.

### 4.2 Boundary edges and holes

An edge used by only one triangle is a **boundary edge**; boundary edges join up into closed loops,
the rims of **holes**. The bunny has 223 boundary edges forming 5 loops: 5 holes in its base. Spot
and Fandisk have none: they are **closed** surfaces.

### 4.3 The Euler characteristic

Count the vertices V, edges E and faces F. The **Euler characteristic** is

> χ = V − E + F

For any connected surface, `χ = 2 − 2g − b`, where `g` is the **genus** (number of "handles",
like the hole in a donut) and `b` is the number of holes (boundary loops).

- A sphere, a cube, Spot the cow: g = 0, b = 0 → χ = 2.
- A donut: g = 1 → χ = 0.
- The bunny: one piece, g = 0, b = 5 holes → χ = 2 − 0 − 5 = **−3**. Check with the real numbers:
  34,834 − 104,288 + 69,451 = −3.

Why it matters: a correct simplification step removes 1 vertex, 3 edges and 2 faces, so χ changes
by −1 + 3 − 2 = 0. If χ ever changes, the step broke the topology (for example pinched the surface).
The tests check that χ stays the same.

---

## 5. Part 1: simplification with quadric error metrics (QEM)

Files: `mesh/quadrics.py` (the error measure), `mesh/simplify.py` (the algorithm).

### 5.1 The basic operation: edge collapse

Simplification removes triangles one step at a time. The step is the **edge collapse**: pick an
edge (a, b), slide both ends together into one new point, and delete the two triangles that
contained that edge.

```
 before                        after collapsing edge a-b into one point m
    c                               c
   / \                              |
  /   \                             |
 a-----b      --->                  m      (the two triangles a-b-c and a-b-d are gone;
  \   /                             |       every other triangle that used a or b
   \ /                              |       now uses m)
    d                               d
```

Each collapse removes 1 vertex, 3 edges and 2 triangles. To go from 69,451 to 1,389 triangles,
about (69,451 − 1,389) / 2 ≈ 34,000 collapses are needed. Two questions decide the quality:

1. **Which edge** do we collapse next? (The one whose collapse changes the shape least.)
2. **Where** do we put the merged point m? (Where it changes the shape least.)

Both need a way to measure "how much does the shape change". That is the quadric error metric.

### 5.2 The error of a point: sum of squared distances to planes

Idea: every vertex of the original mesh sits on the planes of the triangles around it. If we move
the vertex to a new position v, a good measure of the damage is

> error(v) = Σ (distance from v to each of those planes)²

If v stays on all the original planes, the error is 0. The further it moves away, the bigger.

### 5.3 The trick: one 4×4 matrix stores all the planes

From section 3.6, the squared distance to one plane `p` is `vᵀ (p pᵀ) v`. Call `K = p pᵀ` the
**quadric** of that plane. The sum over several planes is

> Σ vᵀ K_i v = vᵀ (Σ K_i) v = vᵀ Q v

So **all the planes around a vertex fit into one 4×4 matrix Q** (the sum of their K's). No matter
how many planes there are, evaluating the error is one small matrix product. This is called a
**quadric error metric** because `vᵀ Q v` is a *quadric* (a quadratic function of x, y, z), the same
kind of equation as the quadric surfaces (spheres, ellipsoids) from the lectures.

**Worked example.** Take the floor plane z = 0: `p = (0, 0, 1, 0)`. Then K has a single 1 at
row 3, column 3 and zeros elsewhere. For v = (1, 2, 3, 1): `vᵀ K v = 3·3 = 9 = 3²`. ✓
Add the wall x = 0: `p = (1, 0, 0, 0)`. Now Q = K_floor + K_wall, and for the same point
`vᵀ Q v = 3² + 1² = 10`: squared distance 9 to the floor plus 1 to the wall.

### 5.4 Why merging is cheap: quadrics add up

When a and b merge into m, the new point should respect the planes of *both* old vertices. Its
quadric is simply

> Q_m = Q_a + Q_b

Just add two 4×4 matrices. After thousands of collapses, a vertex's Q still "remembers" every
original triangle that was merged into it, without storing any list. This additivity is what makes
QEM both fast and good.

### 5.5 Where to put the merged point: the optimal point

Split Q into parts: `A` = its top-left 3×3 block, `b` = the first three entries of its last column,
`c` = the bottom-right entry. For a point v = (x, y, z) the error is

> E(v) = vᵀ A v + 2 b · v + c

This is a bowl-shaped function (like x² in 3D). Its lowest point is where its slope (gradient) is
zero: `2 A v + 2 b = 0`, i.e.

> **A v = −b**, so the best point is v = −A⁻¹ b

That is a 3×3 linear system, solved with Cramer's rule.

**Worked example (why QEM keeps corners).** If the three planes are the floor z = 0, the wall
x = 0 and the wall y = 0, then A is the identity matrix and b = 0, so the best point is
v = (0, 0, 0): exactly the corner where the three planes meet. The algorithm automatically keeps
sharp corners and edges where they belong. That is why the Fandisk machine part keeps its sharp
edges in the results.

**When the solve fails.** If all the planes are parallel (a flat area), A is singular (section
3.7): every point on the plane is equally good and the computer's answer is unreliable. The code
checks `|det A|` against the size of A's entries; if it is too small, it does not solve, and
instead picks the cheapest of three simple candidates: end a, end b, or the midpoint.

**Distance guard.** Even when the solve works, a nearly-singular system can return a point far
away from the edge, which would create a spike sticking out of the model. So the optimal point is
accepted only if it lies within 2 × (edge length) of the edge's midpoint; otherwise the fallback is
used. (Function `optimal_point`, and `optimal_points_batch` which does the same for many edges at
once.)

### 5.6 Two refinements: area weighting and boundary planes

**Area weighting.** Each plane's K is multiplied by its triangle's area. A big triangle then
counts more than a tiny sliver, which makes the error closer to "how much surface moved". Side
effect: a small feature made of many tiny triangles (Spot's horns) becomes cheap to remove. The
ablation study A3 shows this (section 10).

**Boundary planes.** On the rim of a hole, a vertex has triangles on one side only. Sliding it
sideways along the surface changes no plane distance, so nothing stops the hole from growing.
The fix (`add_boundary_quadrics`): for each boundary edge, add an extra plane that contains the
edge and stands **perpendicular** to its triangle, like a wall standing on the rim. Its quadric is
multiplied by a big weight (1000 × edge length²), so moving off the rim becomes expensive. The
ablation study A2 shows what happens without it: the bunny's holes grow.

### 5.7 The greedy loop and the priority queue

The algorithm is **greedy**: at every step, collapse the edge with the smallest error right now.

To find the cheapest edge quickly, all edges sit in a **priority queue**, implemented as a
**binary heap** (Python's `heapq`). A heap always gives you the smallest item in O(log n) time,
and adding an item also costs O(log n). Scanning all ~100,000 edges at every step instead would
make the whole run O(n²), far too slow.

Each heap entry is: `(cost, counter, a, b, version_a, version_b, best_point)`.

- **cost** first, so the heap sorts by cost.
- **counter**: a running number. If two costs are equal, Python compares the next item in the
  tuple; without the counter it would try to compare NumPy arrays and crash ("truth value of an
  array is ambiguous"). The counter also makes ties break in a fixed, repeatable order.

**Lazy deletion.** After a collapse, the costs of all edges around the merged vertex change.
Removing their old entries from the middle of a heap is slow. Instead the code leaves them there
and pushes new entries. Every vertex has a **version number** that goes up by one each time it
moves. When an entry is popped, its stored versions are compared with the current ones; if they
differ (or a vertex is dead), the entry is outdated and simply skipped. That is "lazy deletion".

The main loop (`Simplifier.run`):

```
while there are more triangles than the target:
    pop the cheapest entry (a, b) from the heap
    skip it if a or b is dead, or its versions are outdated
    skip it if the collapse would break topology       (link condition, 5.8)
    skip it if the collapse would flip a triangle      (fold check, 5.9)
    collapse b into a, move a to the best point, Q_a = Q_a + Q_b, version_a += 1
    re-compute the cost of every edge around a and push the new entries
```

Because `run()` can be called again with a smaller target, one simplifier produces the whole LOD
chain: run to 50%, take a snapshot, continue to 20%, snapshot, and so on.

**Complexity: O(n log n).** About n collapses, each pushing a handful of entries (one per neighbour,
roughly 6 on average) into a heap of size O(n), each push/pop costing O(log n).

### 5.8 Safety check 1: the link condition (topology)

Some collapses would make the surface non-manifold. Picture a, b and a third vertex c that is a
neighbour of both, but where a-b-c is *not* a triangle. Collapsing a-b merges edges a-c and b-c into
one edge, which then belongs to 3 or 4 triangles: a **pinch**.

The test: count the vertices that are neighbours of **both** a and b. For a valid collapse there must
be exactly as many as the triangles a and b share (2 inside the surface, 1 on a hole's rim). Any
extra common neighbour means a pinch, and the collapse is rejected. This is called the **link
condition**. It is what keeps the Euler number constant; the tests check it.

### 5.9 Safety check 2: the fold check (geometry)

Moving a vertex can turn a neighbouring triangle **upside down** (it "folds over"), which shows up
as a dark patch in a render. The test (`_causes_fold`): for every triangle that survives the
collapse, compute its normal before and after the move. If the cosine of the angle between them,
`cos = n_old · n_new / (|n_old| |n_new|)`, is below a threshold (0.2, which is about 78°), or the
triangle would become a line (zero area), the collapse is rejected.

This check is **vectorised**: all affected triangles are handled in one NumPy operation instead of a
Python loop, because a vertex of a CAD model can touch 100 or more triangles.

### 5.10 What the simplifier code looks like, file by file

| Piece | Where |
|---|---|
| plane quadric of each face, sum per vertex, boundary walls | `mesh/quadrics.py`: `face_quadrics`, `vertex_quadrics`, `add_boundary_quadrics` |
| determinant, Cramer's rule, cost of a point | `mesh/quadrics.py`: `det3`, `solve3`, `_batch_cost` |
| best point for one edge / many edges | `mesh/quadrics.py`: `optimal_point`, `optimal_points_batch` |
| state, heap, main loop | `mesh/simplify.py`: class `Simplifier`, method `run` |
| link condition, fold check, the collapse itself | `Simplifier._passes_link_condition`, `_causes_fold`, `_collapse` |
| one-call version | `simplify(V, F, ratio=0.02)` |

---

## 6. Part 2: the baseline, vertex clustering

To show QEM is actually good, you compare it with something simpler. The **baseline** is **vertex
clustering** (Rossignac and Borrel, 1993), in `cluster_simplify`:

1. Put a 3D grid of equal cubes over the model (e.g. 20 cubes along the longest side).
2. All vertices inside the same cube are merged into one point: their average.
3. Triangles whose three corners ended up in fewer than three different cubes disappear.

It is very fast and very simple, but **blind to shape**: a flat area and a detailed ear get exactly
the same grid. QEM instead spends its triangles where the shape is complicated.

The comparison is fair: for each grid size, clustering produces some number of triangles k, and QEM
is then asked for exactly k triangles. Result on the bunny: QEM's mean error is 3.0 to 4.6 times
lower at every size from 368 to 14,421 triangles.

---

## 7. Part 3: measuring how much the shape changed

File: `mesh/metrics.py`. You cannot just compare vertex positions, because the simplified mesh has
different vertices. You must compare the **surfaces**.

### 7.1 The idea

1. Scatter 30,000 random points evenly over the **original** surface. For each, find the distance
   to the nearest point of the **simplified** surface. This finds places where shape was **cut away**.
2. Do the same the other way round: 30,000 points on the simplified surface, distance to the
   original. This finds places that **bulge out**.
3. Report the **mean** (typical error) and the **max** (worst spot) of all 60,000 distances.
4. Divide by the length of the original's **bounding-box diagonal** and multiply by 100, so the
   error is a **percentage of the model's size**. This makes models of different sizes comparable:
   "0.08% of the size" means the same on a bunny measured in metres or in millimetres.

The max of the distances in both directions is an estimate of the **Hausdorff distance**, the
standard definition of "the furthest any point of one surface is from the other surface".

### 7.2 Random points spread evenly over a surface

`surface_samples`: first pick a triangle, with probability proportional to its area (so a big
triangle gets more points). Then pick a point inside it with two random numbers u, r2 in [0, 1):

> r1 = sqrt(u),  point = (1 − r1)·A + r1(1 − r2)·B + r1·r2·C

Without the square root the points would bunch up near corner A. A fixed **random seed** makes the
"random" points the same every run, so results are reproducible.

### 7.3 Exact distance from a point to a triangle

The nearest point of a triangle to a point P can be: one of the 3 corners, a point on one of the 3
edges, or a point inside the face. So the space around a triangle splits into **7 regions**, and a
few dot products tell you which region P is in. The code follows the textbook *Real-Time Collision
Detection* (Ericson, 2004, section 5.1.5), done for many points at once
(`closest_point_on_triangles`).

### 7.4 Which triangles to check: two bounds

Checking every point against every triangle would be far too slow (30,000 × 69,451). So:

- **Bound 1:** use a **k-d tree** (a search structure from SciPy that finds nearest neighbours
  quickly) to find the 16 triangles whose **centroids** (centre points) are nearest, and compute the
  exact distance to each. Usually one of them is the right triangle.
- **Bound 2:** scatter 300,000 points on the target surface and take the distance to the nearest
  one.

Both are **upper bounds**: the true distance can only be smaller or equal. So the code takes the
smaller of the two. Why both? Simplifying flat CAD faces produces **long, thin triangles**; their
centroid can be far away even when part of the triangle is right next to P, so bound 1 alone gave a
fake max error of 8.9% on Fandisk (section 12). Bound 2 does not care about triangle shape.

### 7.5 Flipped faces

`flipped_fraction`: for each new triangle, find the original triangle with the nearest centroid and
check if their normals point in opposite directions (dot product < 0). The share of such triangles
is the "flipped faces %" in the ablation tables.

---

## 8. Part 4: Loop subdivision (making a mesh smooth)

File: `mesh/subdivide_loop.py`. Subdivision goes the opposite way from simplification: it adds
triangles to make a coarse shape smooth.

### 8.1 One level of Loop subdivision

**Step 1: a new point on every edge.** For an inside edge (a, b) with opposite corners c and d (the
third corners of the two triangles on that edge):

> edge point = 3/8 (a + b) + 1/8 (c + d)

```
        c
       / \            weights:  a: 3/8   b: 3/8
      /   \                     c: 1/8   d: 1/8
     a--*--b          (*) = new edge point
      \   /
       \ /
        d
```

On a hole's rim (only one triangle) the edge point is simply the midpoint.

**Step 2: move every old vertex** towards the average of its neighbours. A vertex with k neighbours:

> new v = (1 − kβ) · v + β · (sum of neighbours),  with β = 3/16 if k = 3, else β = 3/(8k)

(these are **Warren's weights**). Example: in a regular mesh every vertex has k = 6 neighbours, so
β = 3/48 = 1/16 and the rule is `5/8 · v + 1/16 · each of the 6 neighbours`. A vertex on a hole's
rim uses only its two rim neighbours u and w: `3/4 v + 1/8 (u + w)`.

**Step 3: split every triangle into 4.**

```
        c                      c
       / \                    / \
      /   \                 ca---bc
     /     \      --->      / \ / \
    a-------b              a---ab--b
```

Each level multiplies the triangle count by 4: 20 → 80 → 320 → 1,280 for the icosahedron.

All weights are positive and add up to 1, so every new point is a weighted **average** of old
points. That is why a subdivided cube can never leave its original box (one of the tests).

### 8.2 The connection to B-splines (from the splines lecture)

Look at the rim rule: new vertex = `1/8 u + 3/4 v + 1/8 w`, new edge point = `1/2 (v + w)`. Those are
exactly the refinement rules of a **cubic B-spline curve**. Loop subdivision is the 2D, triangle
version of B-spline refinement: on a regular triangle mesh, repeating it forever converges to a
smooth surface called a **quartic box spline**, a 2D relative of B-splines. Similarly, **Catmull–Clark
subdivision** (1978) works on quads and produces exactly **bicubic B-spline** patches on a regular grid.

### 8.3 Approximating, not interpolating

The old vertices **move** (step 2), so the smooth surface does not pass through the original points.
That is called an **approximating** scheme (as opposed to *interpolating*, which keeps the original
points). Consequence: shapes **shrink** slightly. The cube's corners pull inwards (its x range goes
from 0–1 to 0.06–0.94 after 3 levels), and the simplified bunny gets *further* from the original
when subdivided: its mean error goes from 0.156% (1% bunny) to 0.352% after 2 levels. **Smoother is
not the same as more accurate.**

The icosahedron test checks the opposite effect: its 12 corners lie on a sphere, and after 3 levels
all 642 vertices are almost the same distance from the centre (spread 0.80%), i.e. it became a sphere.

---

## 9. Part 5: the software renderer (how the images are drawn)

File: `render/renderer.py`. Every result picture is drawn by this small renderer, written to follow
the **viewing pipeline** from the course. The library Pillow is only used to fill each 2D triangle
with a colour and to save the PNG.

1. **Modelling transform (rotation).** Centre the model, then rotate it by angles rx, ry, rz (the
   product Rz·Ry·Rx from the 3D-transformations lecture, applied as three plane rotations
   `x' = x cos t − y sin t`, `y' = x sin t + y cos t`).
2. **Projection and window-to-viewport.** Orthographic projection: just drop z. Then scale and shift
   the model's 2D bounding box to fill 88% of the image, and flip y (on screen, y grows downwards).
   If the original model is given as the "frame", every simplified version is placed identically,
   so images can be compared side by side.
3. **Back-face culling.** A triangle whose normal points away from the viewer (normal z < 0) is on
   the back of the model and is skipped. For open models like Suzanne, where you can see inside,
   culling is switched off and back faces are lit as if turned around.
4. **Lighting (flat shading).** One colour per triangle from its normal n:
   - *ambient* part: `0.25 × base colour` (so nothing is pitch black);
   - *diffuse* part: `0.75 × base × (0.75·max(0, n·L) + 0.30·max(0, n·L_fill))`, brighter when the
     face looks at the main light L (and a weaker fill light);
   - *specular* highlight (Blinn–Phong): `0.22 × max(0, n·H)^40`, where H is the "half-vector"
     halfway between the light direction and the view direction. The power 40 makes it a small,
     sharp shine.
   This is **flat shading** (one colour per triangle). Gouraud shading would compute colours at the
   vertices and blend them; Phong shading computes the lighting per pixel.
5. **Hidden surfaces: the painter's algorithm.** Sort triangles by depth and paint the farthest
   first, so nearer ones paint over them, like a painter doing the background first.
6. **Anti-aliasing by supersampling.** Draw the image at twice the size, then shrink it with a
   high-quality filter (Lanczos). Jagged "staircase" edges become smooth.

**Heat map** (`heat_colours`): each vertex gets a colour from blue (low) through yellow to red
(high), on a **log scale** (because the values span many powers of ten), clipped to the 5th–99th
**percentile** so a few extreme values do not make everything else one colour.

---

## 10. Part 6: the experiments and how to read every result

`python run_experiments.py` regenerates every image, table and number. All errors are % of the
original's bounding-box diagonal.

### 10.1 `results/01_bunny_lod/`: one bunny, eight levels

| Kept | Triangles | Vertices | File | Smaller by | Mean error | Max error |
|---|---|---|---|---|---|---|
| 100% | 69,451 | 34,834 | 2,352 KB | | | |
| 50% | 34,726 | 17,461 | 1,128 KB | 52.1% | 0.004% | 0.049% |
| 20% | 13,890 | 7,036 | 431 KB | 81.7% | 0.011% | 0.078% |
| 10% | 6,944 | 3,558 | 214 KB | 90.9% | 0.019% | 0.179% |
| 5% | 3,472 | 1,811 | 105 KB | 95.6% | 0.035% | 0.321% |
| 2% | 1,389 | 757 | 41 KB | 98.3% | 0.080% | 0.675% |
| 1% | 695 | 402 | 21 KB | 99.1% | 0.156% | 1.288% |
| 0.5% | 346 | 203 | 10 KB | 99.6% | 0.300% | 1.911% |

How to read it: the error roughly doubles each time the triangles halve, and the Euler number stays
−3 at every level (topology kept). Images at 5% and below show the triangle edges (wireframe) so you
can see how few triangles are left.

### 10.2 `results/02_more_models/`: Spot and Fandisk

| Model | 20% | 5% | 2% |
|---|---|---|---|
| Spot, mean error | 0.059% | 0.235% | 0.602% |
| Fandisk, mean error | 0.007% | 0.011% | 0.027% |

Fandisk's error stays tiny because it is made of large flat areas and sharp edges: flat areas need
almost no triangles, and QEM keeps the corners (section 5.5).

### 10.3 `results/03_error_heatmap/`: where the algorithm removes first

Each vertex is coloured by the cost of its cheapest edge collapse, exactly the number the priority
queue sorts by. **Blue = cheap to remove (goes first), red = expensive (kept).** Smooth, gently
curved areas tend to be blue; the rims of the bunny's ears and Spot's legs show the most red. The colours are averaged twice with neighbouring
vertices only to make the picture readable.

### 10.4 `results/04_qem_vs_clustering/` and `05_graphs/`

| Triangles | Clustering mean error | QEM mean error | QEM better by |
|---|---|---|---|
| 368 | 0.844% | 0.283% | 3.0× |
| 880 | 0.466% | 0.124% | 3.8× |
| 2,471 | 0.217% | 0.047% | 4.6× |
| 6,219 | 0.095% | 0.021% | 4.5× |
| 14,421 | 0.040% | 0.010% | 3.9× |

The graph `error_vs_triangles.png` plots these two lines (log scales); `file_size.png` shows the
file size of each bunny level.

### 10.5 `results/06_subdivision/`

- Icosahedron, 0 to 3 levels: becomes a sphere (radius spread 1.36%, 0.89%, 0.80%).
- Cube, 0 to 3 levels: corners round off and it shrinks inside its box. It looks lopsided because
  of how the 12-triangle cube is cut: two opposite corners touch 6 edges, the other six touch 4, so
  the averaging pulls them differently.
- Suzanne, 0 to 2 levels: low-poly to smooth.
- Bunny simplified to 1%, then 1 and 2 Loop levels: 695 → 2,780 → 11,120 triangles; mean error
  0.156% → 0.309% → 0.352%. Looks smoother, measures worse (section 8.3).

### 10.6 `results/07_ablations/`: what each part of the algorithm is for

An **ablation study** switches off (or changes) one part at a time, keeping everything else the same,
to prove what that part contributes. Full tables: `results/07_ablations/README.md`.

| Experiment | What changes | What happens | What it teaches |
|---|---|---|---|
| A1 fold check (bunny 1%) | on → off | turned-over faces 0.29% → 2.59%; mean error 0.156% → 0.148% | the fold check protects appearance; the distance measure cannot see a flipped face, which is why the check uses normals |
| A2 boundary planes (bunny 2%, seen from below) | weight 1000 → 0 | the holes in the base grow (rim length 101.2% → 112.6% of the original); max error 0.675% → 4.375% | without the walls on the rims, nothing stops holes from growing |
| A3 area weighting (Spot 2%) | on → off | with it on, the horns vanish; with it off they survive, but mean error 0.602% → 0.743% (max error 5.088% → 4.225%) | area weighting optimises the overall surface at the cost of small features |
| A4 vertex placement (bunny 1%) | optimal / midpoint / endpoint | mean error 0.156% / 0.421% / 0.265% | solving for the best point really matters; the midpoint of an edge on a curved surface lies inside or outside it |
| A5 fold threshold (bunny 1%) | cos limit −1 / 0 / 0.2 / 0.5 | turned-over faces 2.59% / 0.43% / 0.29% / 0.14% | a stricter check costs almost no accuracy |
| A6 Loop levels after simplifying (bunny 1%) | 0 / 1 / 2 / 3 levels | mean error 0.156% / 0.309% / 0.352% / 0.362% | subdivision smooths but moves away from the original |

Note on A1: switching the fold check off slightly *lowers* the mean error. This is reported honestly,
not hidden. The likely reason: the fold check sometimes refuses a collapse that would have been cheap
in distance, and the distance measure does not care which way a triangle faces.

---

## 11. Part 7: the engineering around it

### 11.1 The files

```text
meshkit.py              command-line tool: info, simplify, subdivide, render
run_experiments.py      regenerates results/, results/summary.json and the web page data
mesh/obj_io.py          reading/writing OBJ files, merging duplicate vertices
mesh/mesh.py            edges, boundary, Euler number, normals, areas, dot3/norm3
mesh/quadrics.py        quadric error metrics, det3, Cramer's rule, best point
mesh/simplify.py        the QEM simplifier and the vertex-clustering baseline
mesh/subdivide_loop.py  Loop subdivision
mesh/metrics.py         random surface points, point-to-triangle distance, error measure
render/renderer.py      the software renderer for all images
tests/                  26 automated tests
docs/                   the GitHub Pages website (3D viewer)
results/                every image, CSV table and summary.json
scripts/                model download, PR-description helper, document checker
README.md, PITCH.md     front page; what to say to the professor
DEVLOG.md               diary of every problem met and how it was fixed
```

### 11.2 Which libraries are used, and for what (be precise in the viva)

| Library | Used for | Not used for |
|---|---|---|
| NumPy | arrays and element-wise maths everywhere | |
| SciPy | only `cKDTree` (nearest-neighbour search) inside the error measurement | no mesh algorithms |
| Pillow | filling projected triangles with a colour, saving PNG, resizing | no 3D work |
| Matplotlib | the two graphs, and its bundled DejaVu font for captions | |
| pytest | running the tests | |
| three.js (web page only) | drawing the models in the browser with WebGL | not used by the Python code |

No mesh library (trimesh, Open3D, libigl, MeshLab...) is used anywhere. Loading, simplification,
subdivision, error measurement and rendering are all written in this repository.

### 11.3 The command-line tool

```bash
python meshkit.py info models/stanford-bunny.obj
python meshkit.py simplify models/stanford-bunny.obj -o out/bunny_2.obj --ratio 0.02
python meshkit.py subdivide out/bunny_2.obj -o out/bunny_smooth.obj --levels 2
python meshkit.py render out/bunny_2.obj -o out/bunny_2.png --wire
```

`simplify` prints the triangle counts, the time, the mean/max error and the file sizes.

### 11.4 Tests, CI and image diffs

- **Automated tests** (`python -m pytest -q tests`): 26 small programs that check the code gives
  known-correct answers, for example: Spot keeps Euler number 2 at 50/10/2%; no degenerate or duplicate
  triangles; a flat grid collapses to at most 8 triangles and stays flat; QEM beats clustering; the
  icosahedron becomes round; a mesh compared with itself has zero error; a copy shifted by 1% of
  the diagonal is measured as about 1%.
- **CI (continuous integration)** with **GitHub Actions**: every time code is pushed to GitHub,
  GitHub's computers run all tests on Python 3.10, 3.11 and 3.12 automatically.
- **Results workflow**: when the algorithm code changes, GitHub re-runs all experiments and opens a
  **pull request** (a proposed change) containing the new images. GitHub can show an old and a new
  image side by side, with a slider ("swipe") or overlaid ("onion skin"), so anyone can *see* how
  the output changed. Example: pull request #2 loosens the fold check and shows 25 changed images.

### 11.5 Reproducibility: same results on every computer

Computers store decimal numbers with limited precision (the **IEEE 754** floating-point standard),
so the order of additions matters in the last digit:

> (0.1 + 0.2) + 0.3 = 0.6000000000000001, but 0.1 + (0.2 + 0.3) = 0.6

Some NumPy functions choose a different order, or a different method, depending on which special
fast instructions the processor has (**SIMD**, e.g. **AVX2** or **AVX-512**). GitHub's computers
have different processors from the laptop, so the last digit of some edge costs differed, a
different edge won a near-tie in the priority queue, and the greedy algorithm took a different path.

The fix: everything that decides the collapse order (and the drawing) uses only plain `*`, `+`,
`/` and `sqrt` written out by hand (`dot3`, `norm3`, `det3`, Cramer's `solve3`), because IEEE 754
defines those exactly. The painter's sort was also made **stable** (equal depths keep their
order). Now the results are identical, bit for bit, on an Intel laptop and on GitHub's AMD EPYC
machines with and without AVX-512.

### 11.6 The web page

`docs/` is a website served by **GitHub Pages** (free hosting of a folder of a repository). It uses
**three.js**, a JavaScript library for 3D graphics in the browser through **WebGL** (the browser's
access to the graphics card). It loads the OBJ files with `OBJLoader`, lets you orbit with the mouse
(`OrbitControls`), lights the model with a hemisphere light plus a directional light, and has
controls for the model, the LOD slider, wireframe, flat/smooth shading and auto-rotation. The numbers
on the page are read from `docs/data/manifest.json` and `summary.json`, written by `run_experiments.py`.

---

## 12. The problems that came up, in plain words

These are real; [DEVLOG.md](DEVLOG.md) has the details and numbers. Professors like to hear these,
because they show you understood the work rather than copied it.

1. **Fake errors on a perfect model.** The first idea for measuring distance (check only the 16
   triangles with the nearest centres) reported an 8.9% error on Fandisk, which looks perfect.
   Cause: long thin triangles whose centres are far from the query point. Fix: also use the
   300,000-sample bound and take the smaller one (section 7.4).
2. **Suzanne's Euler number jumped from 1 to 16 after subdividing.** The source file contains the
   same triangle twice, back to back (two of its quads overlap after being split). One edge then had
   4 triangles, and subdivision multiplied the damage. Fix: remove both copies first.
3. **The bunny file lists 1,113 vertices that no triangle uses.** Their collapse cost is infinite,
   which broke the heat map's colour scale. They also slightly changed the clustering baseline,
   which averages every vertex in a cube. Fix: drop unused vertices when loading for experiments.
4. **Different results on GitHub's computers** (section 11.5). Found because the results workflow
   repainted images that could not have changed. Fixed by exact arithmetic and a stable sort.
5. **A speed claim checked.** A code comment claimed vectorising the fold check made it 15× faster;
   measuring showed about 2× (6.6 s vs 3.3 s on Fandisk), so the comment was corrected.
6. **The camera for "view from below"** first showed the top of the bunny: with this renderer's
   rotation convention it needs −90°, not +90°.

---

## 13. Glossary: every term, A to Z

**Ablation study.** Switching off or changing one part of a method at a time to measure what that part
contributes. Here: experiments A1–A6.

**AVX2 / AVX-512.** Sets of special processor instructions that work on several numbers at once
(SIMD). Different processors have different sets, which can change the last digit of some results.

**Anti-aliasing.** Removing jagged "staircase" edges in an image. Here done by supersampling: draw
twice as large, then shrink.

**Approximating vs interpolating subdivision.** Approximating schemes (Loop, Catmull–Clark) move the
original points; interpolating schemes keep them. Approximating ones shrink shapes slightly.

**AR / VR.** Augmented reality (3D objects drawn over a camera view) and virtual reality (headsets).
Both need fast drawing, so fewer triangles help.

**Area-weighted sampling.** Choosing random points on a surface so each triangle gets points in
proportion to its area; the result is evenly spread over the surface.

**Area weighting (of quadrics).** Multiplying each triangle's quadric by its area, so big triangles
count more in the error.

**Barycentric coordinates.** Writing a point of a triangle as a weighted average u·A + v·B + w·C of the
corners with u + v + w = 1.

**Baseline.** A simple, known method you compare against, to show your method is actually better.
Here: vertex clustering.

**B-spline.** A smooth curve (or surface) defined by control points, made of polynomial pieces;
studied in the splines lecture. Cubic B-spline refinement uses the weights 1/8, 3/4, 1/8.

**Back-face culling.** Not drawing triangles that face away from the viewer, since they are hidden.

**Binary heap.** A tree stored in a list that always gives the smallest item first; adding or removing
costs O(log n). Python's `heapq`. Used as the priority queue.

**Blinn–Phong.** A lighting model for shiny highlights using the half-vector H between the light and
the view direction: highlight = (n·H)^shininess.

**Boundary edge.** An edge used by only one triangle; it lies on the rim of a hole.

**Boundary quadric / boundary constraint.** An extra heavy plane standing on each rim edge, so the
simplifier does not let holes grow.

**Bounding box, diagonal.** The smallest box (aligned with the axes) containing the model; its
diagonal's length is used as "the model's size" when giving errors in %.

**Box spline (quartic).** A smooth surface built from polynomial pieces on a triangular grid; the
limit of Loop subdivision on a regular mesh. A 2D relative of B-splines.

**Catmull–Clark subdivision.** A subdivision scheme for quad meshes (1978); on a regular grid it gives
bicubic B-spline surfaces. Used in film animation. A "next step" for this project.

**Centroid.** The centre of a triangle: the average of its three corners.

**CI (continuous integration).** Automatically running the tests on a server every time code is
pushed. Here: GitHub Actions.

**Closed mesh.** A mesh with no holes (no boundary edges), like Spot or Fandisk.

**Colour-aware quadrics.** An extension of QEM (Garland & Heckbert 1998) that also preserves colours
and texture coordinates. Not implemented; listed as future work.

**Cramer's rule.** Solving a linear system with determinants: x_i = det(A with column i replaced by
b) / det(A).

**Cross product.** a × b: a vector perpendicular to a and b; its length is the parallelogram's area.
Gives triangle normals and areas.

**Degenerate triangle.** A triangle with zero area (a repeated corner, or three corners on a line).

**Determinant.** A number computed from a square matrix; zero means the matrix is singular (no unique
solution).

**Distance guard.** Rejecting an "optimal" point that lies more than 2 edge lengths from the edge's
middle, to avoid spikes from unstable solves.

**Dot product.** a·b = sum of products of components = |a||b|cos θ. Measures how aligned two
vectors are.

**Edge collapse.** Merging the two ends of an edge into one vertex; two triangles disappear.

**Euler characteristic (χ).** V − E + F. Equals 2 − 2·genus − holes for a connected surface. If it
changes during simplification, the topology was broken.

**Fan triangulation.** Splitting a polygon with corners 0,1,2,3,... into triangles (0,1,2), (0,2,3), ...

**Flat / Gouraud / Phong shading.** Flat: one colour per triangle (used here). Gouraud: colours
computed at vertices and blended across the triangle. Phong: lighting computed for every pixel
using interpolated normals.

**Floating point (IEEE 754).** How computers store decimal numbers, with limited precision; the order
of operations can change the last digit.

**Fold check / face flip.** Rejecting a collapse if any surrounding triangle's normal would turn too
far (cos of the angle below 0.2) or the triangle would become a line. A flipped triangle faces the
wrong way and shows as a dark patch.

**Genus.** The number of handles of a surface (sphere 0, donut 1).

**GitHub Actions / workflow.** GitHub's system for running scripts (tests, experiments) on its own
computers when something happens in a repository.

**GitHub Pages.** Free website hosting directly from a folder of a GitHub repository; here `docs/`.

**Greedy algorithm.** Always making the choice that looks best right now (cheapest edge), without
looking ahead.

**Hausdorff distance.** The largest distance from any point of one surface to the nearest point of the
other (in both directions). The "max error" here is a sampled estimate of it.

**Heat map.** A picture where colour shows a value (here: blue cheap, red expensive to remove).

**Homogeneous coordinates.** Writing a 3D point as (x, y, z, 1) so that planes and translations become
plain matrix/dot products.

**Image diff (2-up, swipe, onion skin).** GitHub's ways of comparing an old and a new image in a pull
request: side by side, with a sliding divider, or overlaid with adjustable transparency.

**k-d tree (cKDTree).** A data structure that finds the nearest points to a query point quickly
(SciPy). Used only in the error measurement.

**Lazy deletion.** Leaving outdated entries in the heap and skipping them when they come out (checked
with version numbers), instead of deleting them immediately.

**Level of detail (LOD).** Several versions of a model with different triangle counts, swapped
depending on how big the object appears on screen.

**Link condition.** The topology check before an edge collapse: the two vertices may share only as
many neighbours as they share triangles; otherwise the collapse would pinch the surface.

**Loop subdivision.** Charles Loop's 1987 method to smooth a triangle mesh: new edge points
(3/8, 3/8, 1/8, 1/8), move old vertices (Warren's β), split each triangle into 4.

**Manifold / non-manifold.** Manifold: every edge has 1 or 2 triangles and each vertex's triangles form
one fan; a clean surface. Non-manifold: an edge with 3+ triangles, or surfaces touching at a point.

**Mean / max error.** The average and the largest of all sampled surface-to-surface distances, as % of
the bounding-box diagonal.

**Mesh.** A surface made of polygons (here triangles), stored as a vertex list and a face list.

**Normal.** A unit vector perpendicular to a triangle, pointing outwards.

**Numba.** A tool that compiles Python functions to fast machine code. Listed as possible future work
for speed.

**NumPy, vectorisation.** NumPy works on whole arrays at once in fast compiled code ("vectorised")
instead of looping in Python, which is much faster.

**O(n log n).** Running time grows a little faster than the input size; the cost of the simplifier.

**OBJ file.** A plain-text 3D model format with `v` (vertex) and `f` (face) lines.

**Optimal point.** The position minimising the quadric error, found by solving A v = −b.

**Orthographic projection.** Projection that just drops the depth coordinate (no perspective; far
things are not smaller).

**Painter's algorithm.** Drawing triangles from farthest to nearest so near ones cover far ones.

**Percentile.** The value below which a given percentage of the data lies (the 99th percentile is
higher than 99% of the values).

**Priority queue.** A collection that always returns the item with the smallest key first; here the
edge with the smallest cost.

**Profiling.** Measuring where a program spends its time before optimising it.

**Progressive meshes.** Hoppe's 1996 method: store a simplified mesh plus the list of collapses
reversed, so a model can be streamed and refined gradually. Future work.

**Pull request (PR).** A proposed set of changes on GitHub that can be reviewed before being accepted.

**pytest.** The Python tool used to run the 26 tests.

**Quadric / quadric error metric (QEM).** A 4×4 symmetric matrix Q such that vᵀQv is the sum of
squared distances from v to a set of planes. QEM simplification (Garland & Heckbert 1997) uses it
to choose which edge to collapse and where to put the new vertex.

**Random seed.** A starting number for the random generator; the same seed gives the same "random"
numbers, so results are reproducible.

**Raster image / rasterisation.** An image made of a grid of pixels; turning triangles into coloured
pixels is rasterisation (here Pillow fills the triangles).

**Reproducibility.** Getting identical results when the same program runs again, on any machine.

**SIMD.** "Single instruction, multiple data": processor instructions that compute several numbers at
once (AVX2, AVX-512).

**Singular matrix.** A matrix with determinant zero: the linear system has no unique solution (here: all
planes parallel, a flat area).

**Stable sort.** A sort that keeps equal items in their original order. Used for the painter's
algorithm so the image is the same on every machine.

**Subdivision surface.** A smooth surface defined as the limit of repeatedly refining a coarse mesh
(Loop, Catmull–Clark).

**Supersampling.** Rendering at a higher resolution and shrinking, for anti-aliasing. The shrinking
filter here is Lanczos.

**three.js / WebGL.** WebGL lets a web page use the graphics card; three.js is a JavaScript library
that makes WebGL easy (scenes, cameras, lights, loaders).

**Topology.** How a surface is connected (pieces, handles, holes), as opposed to its exact shape.

**Unit vector.** A vector of length 1.

**Vertex clustering.** The baseline simplifier (Rossignac & Borrel 1993): merge all vertices in each
grid cube into their average.

**Version number (per vertex).** A counter increased each time a vertex moves; used to recognise
outdated heap entries.

**Viewing pipeline.** The sequence of steps from 3D model to 2D image: modelling transform, viewing
transform, projection, clipping, window-to-viewport mapping, rasterisation.

**Warren's weights.** The vertex weights β = 3/16 (k = 3) or 3/(8k) used in Loop subdivision.

**Window-to-viewport mapping.** Scaling and shifting coordinates from the "world window" to the pixel
rectangle of the image (and flipping y).

**Wireframe.** Drawing the edges of the triangles, so you can see how many there are.

---

## 14. Viva preparation

### 14.1 Five numbers to remember

1. Bunny: **69,451 → 1,389 triangles** (2%), **2,352 KB → 41 KB**.
2. Mean error at 2%: **0.080%** of the model's size (max 0.675%).
3. QEM vs clustering: **3.0× to 4.6×** lower error at the same triangle count.
4. **26 tests**; topology (Euler number) is kept: bunny **−3** at every level.
5. Simplify to 1% then 2 Loop levels: error **0.156% → 0.352%** (smoother, not closer).

### 14.2 The algorithm in 30 seconds (say this out loud)

"Every triangle defines a plane. For each vertex I add up the planes around it into one 4×4 matrix,
the quadric, so that vᵀQv is the sum of squared distances from a point v to those planes. For each
edge I solve a 3×3 system to find the point where merging the two ends costs the least, and I put all
edges in a priority queue by that cost. Then I repeatedly collapse the cheapest edge, add the two
quadrics, and re-cost the edges around the new vertex, skipping collapses that would break the
topology or flip a triangle."

### 14.3 Questions you may get (and short answers)

1. **Why can quadrics be added?** vᵀQ₁v + vᵀQ₂v = vᵀ(Q₁+Q₂)v: a sum of squared distances to two sets
   of planes is the quadric of the summed matrix.
2. **Why squared distance and not distance?** Squared distance is a smooth quadratic function, so its
   minimum is found by solving a linear system; plain distance has a square root and absolute values.
3. **Why edge collapse instead of removing a vertex?** It is simple and local, needs no re-filling of
   a hole, and lets us choose a new position for the merged vertex.
4. **Why a priority queue?** To get the cheapest edge in O(log n) instead of scanning all edges, which
   would make the algorithm O(n²).
5. **What is lazy deletion?** Old heap entries are not removed; each carries the version numbers of
   its vertices, and outdated ones are skipped when popped.
6. **What does the link condition prevent?** Pinches: merging two vertices that share an extra
   neighbour would join two edges into one with 3+ triangles (non-manifold).
7. **What happens without the fold check?** At bunny 1%, turned-over faces go from 0.29% to 2.59%,
   though the distance error does not rise, because distance ignores which way a face points.
8. **What if A cannot be inverted?** In flat areas all planes are parallel and A is singular; I fall
   back to the cheapest of the two endpoints and the midpoint. A distance guard also rejects far-away
   solutions.
9. **Why are the bunny's holes kept?** Extra planes along each hole's rim, perpendicular to the
   surface and weighted by 1000; without them the holes grow (ablation A2).
10. **Why do Spot's horns disappear?** They are many tiny triangles; with area weighting their planes
    count very little, so collapsing them is cheap (ablation A3).
11. **How do you measure the error?** 30,000 random points on each surface, exact distance to the
    other surface (nearest of 16 candidate triangles, or of 300,000 samples, whichever is smaller),
    both directions, mean and max, as % of the bounding-box diagonal.
12. **What is the Hausdorff distance?** The largest distance from a point of one surface to the other
    surface, in either direction; my "max error" estimates it.
13. **What does the Euler characteristic tell you? Why is the bunny −3?** χ = V − E + F = 2 − 2g − b.
    The bunny is one piece with no handles and 5 holes: 2 − 0 − 5 = −3.
14. **What is Loop subdivision?** New edge points 3/8, 3/8, 1/8, 1/8; old vertices moved towards
    their neighbours with Warren's β; every triangle split into four.
15. **How does it relate to B-splines?** Its boundary rule is the cubic B-spline rule (1/8, 3/4, 1/8);
    on a regular mesh the limit surface is a quartic box spline. Catmull–Clark gives bicubic B-splines.
16. **Loop vs Catmull–Clark?** Loop works on triangles, Catmull–Clark on quads; both approximate (move
    the original points).
17. **Why does subdivision increase the error?** It is approximating: it moves the vertices that QEM
    placed on the surface, and convex parts shrink.
18. **What is the complexity?** O(n log n): about n collapses, each with a few heap operations of
    O(log n).
19. **Which libraries did you use?** NumPy for arrays, SciPy only for the k-d tree in the error
    measure, Pillow to fill triangles and save PNGs, Matplotlib for graphs, pytest for tests, three.js
    for the web viewer. No mesh library.
20. **What did you add beyond implementing the paper?** Error measurement in both directions, a fair
    baseline comparison, six ablations, 26 tests, a viewer, and CI that shows image diffs and
    reproduces results exactly on different processors.
21. **What are the limitations?** Small features vanish first; Loop shrinks shapes; pure Python is slow
    (tens of seconds for the bunny); colours and textures are not preserved.
22. **What would you do next?** Catmull–Clark subdivision, progressive meshes (Hoppe 1996),
    colour-aware quadrics (1998), and a faster port (C++ or Numba).

### 14.4 How the course topics appear in the project

| Lecture topic | Where it appears |
|---|---|
| Polygon meshes (vertex, edge, face lists) | the whole project works on vertex and face arrays |
| Quadric surfaces | the error measure vᵀQv is a quadric |
| Splines, B-splines | Loop subdivision's rules are B-spline refinement rules |
| 2D/3D transformations, homogeneous coordinates | rotations in the renderer; planes as 4-vectors |
| Viewing pipeline, window-to-viewport | the renderer's projection and fitting to the image |
| Lighting (ambient, diffuse, specular) | the renderer's colour formula |
| Flat / Gouraud / Phong shading | flat shading in the images; flat/smooth switch in the web viewer |
| Back-face culling, painter's algorithm | how every image is drawn |
| Raster displays, polygon fill, anti-aliasing | triangles filled into a pixel grid at 2× and filtered down |

### 14.5 Running the demo

```bash
cd meshkit && source .venv/bin/activate
python meshkit.py simplify models/stanford-bunny.obj -o out/b.obj --ratio 0.02   # about half a minute
python -m pytest -q tests                                                        # 26 passed
```

Then open the web page, drag the LOD slider on the bunny, switch on wireframe, and show the
heat map, the QEM-vs-clustering image and one ablation image (A1 or A2).

### 14.6 Things to say honestly

- QEM is not my invention; I implemented and studied it (Garland & Heckbert 1997).
- Pillow fills the 2D triangles; my code does everything before that (transform, projection,
  culling, lighting, sorting).
- Timings depend on the machine; the errors and triangle counts do not.
