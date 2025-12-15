### Pattern 1: Cross Product (Orientation & Turning)

**How to Identify:**
- **Input:** Coordinates of points.
- **Goal:** Determine if three points `(p, q, r)` turn **Clockwise**, **Counter-Clockwise**, or are **Collinear**.
- **Signal:** "Convex Hull," "Check if points form a line," "Point relative to vector."
- **Logic:** The Cross Product of vectors `pq` and `qr` tells you the turn direction.
    - Result $> 0$: Left Turn (Counter-Clockwise).
    - Result $< 0$: Right Turn (Clockwise).
    - Result $= 0$: Collinear.

**Pseudocode Structure:**

```
def cross_product(o, a, b):
    # Vector OA = (a.x - o.x, a.y - o.y)
    # Vector OB = (b.x - o.x, b.y - o.y)
    # CP = (x1 * y2) - (x2 * y1)
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

def get_orientation(p, q, r):
    val = cross_product(p, q, r)
    if val == 0: return "Collinear"
    return "Clockwise" if val < 0 else "Counter-Clockwise"
```

**Explanation of Questions:**
- **Erect the Fence (Convex Hull):** Use logic above to find the boundary that encloses all points (Monotone Chain algorithm).
- **Check If It Is a Straight Line:** Check if slopes (or cross products) of all segments are equal (or zero).

---

### Pattern 2: Line Sweep (Geometric Intersections)

**How to Identify:**
- **Input:** Rectangles or Lines.
- **Goal:** Calculate **Total Area** covered, or find intersections.
- **Signal:** "Rectangle Area II," "The Skyline Problem."
- **Logic:** Instead of a 2D grid (too slow), imagine a vertical line sweeping across the plane from Left to Right. Stop at "Events" (Start of a rectangle, End of a rectangle) and calculate the active height.

**Pseudocode Structure (Rectangle Area Example):**

```
def rectangleArea(rectangles):
    events = []
    for x1, y1, x2, y2 in rectangles:
        # Event: (x-coord, type (+1 start / -1 end), y-bottom, y-top)
        events.append((x1, 1, y1, y2))
        events.append((x2, -1, y1, y2))
    
    events.sort() # Process Left to Right
    
    total_area = 0
    active_y_intervals = [] # List to track vertical coverage
    prev_x = events[0][0]
    
    for x, type, y1, y2 in events:
        # Calculate width traversed since last event
        width = x - prev_x
        
        # Calculate covered height (merge intervals logic)
        height = calculate_covered_height(active_y_intervals)
        total_area += width * height
        
        # Update state
        if type == 1:
            active_y_intervals.append((y1, y2))
        else:
            active_y_intervals.remove((y1, y2))
        prev_x = x
            
    return total_area
```

**Explanation of Questions:**
- **Rectangle Area II:** Calculate total area of union of rectangles. Uses Line Sweep + Coordinate Compression (or Segment Tree).
- **The Skyline Problem:** Sweep line tracks the "Max Height" currently active. (Uses a Heap/TreeMap to store active building heights).

---

### Pattern 3: Point in Polygon (Ray Casting)

**How to Identify:**
- **Input:** A Polygon (list of vertices) and a Test Point.
- **Goal:** Determine if the point is **Inside** or **Outside**.
- **Signal:** "Point in Polygon."
- **Logic:** Draw a horizontal ray from the point to infinity. Count how many times it intersects the polygon's edges.
    - **Odd** intersections $\to$ Inside.
    - **Even** intersections $\to$ Outside.

**Pseudocode Structure:**

```
def isInside(polygon, point):
    x, y = point
    n = len(polygon)
    inside = False
    
    p1x, p1y = polygon[0]
    for i in range(n + 1):
        p2x, p2y = polygon[i % n]
        
        # Check if ray crosses the edge
        if min(p1y, p2y) < y <= max(p1y, p2y):
             if x <= max(p1x, p2x):
                # Calculate x-intersection of edge with ray
                x_inters = (y - p1y) * (p2x - p1x) / (p2y - p1y) + p1x
                if p1x == p2x or x <= x_inters:
                    inside = not inside
                    
        p1x, p1y = p2x, p2y
        
    return inside
```

**Explanation of Questions:**
- **Point in Polygon:** Standard implementation.
- **Valid Boomerang:** Check if 3 points are distinct and not collinear (Area of triangle != 0).
---
