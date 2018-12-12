# Number of vertices per octant of a sphere (`color_sphere.cpp`)

This number is directly related to the number of vertices of the to-be inflated triangle, and its number of vertices is related to the number of vertices per side with this visual explanation:

![Triangle vertex count](https://github.com/MATF-RG18/RG16-mozaik/blob/master/wiki_files/triangle.png)

For the number of vertices per side n, the bottom side has (obviously) **n** vertices, the line above it has **n - 1** vertices, and so on, and so the number of vertices per triangle is sum of first n natural numbers: **n(n-1)/2**


# Detection of polygons based on line intersections

This is a specialized case of polygon detection, where the polygons must be convex (it is untested whether this algorithm actually works).

![Triangle vertex count](https://github.com/MATF-RG18/RG16-mozaik/blob/master/wiki_files/intersection_strategy.png)

Given the example line segments **a**, **b**, **c**, **d**, **e** and **f**, the search starts at **a**:

1. Search for all intersections between segment **a** and the rest of the segments.
2. For each intersection found, the search resumes in a counter-clockwise (marked red) and clockwise (marked blue) manner (in this example, the search resumes at segments **b** and **c**). Note that not only the first intersection is counted, but rather every intersection with the segment.
3. If the search is counter-clockwise, once the intersections of found-to-be-intersecting segments are found, the search is repeated in the same manner that it started, i.e. if it started clockwise, it stays clockwise (in the example, the search path a-b-d-e-c-a is counter-clockwise).
4. Third step is repeated recursively, until the cycle is found, i.e. if the same segment repeats in a path, or until there are no more segments to recursively process.
5. When the search is exhausted, end.

### Complexity analysis:
Each line segment must test for intersection with every other segment, so it's O(n) to test intersections, where n is the number of segments. The algorithm recursively repeats intersection testing for every segment, so the number of testings is O(n). Therefore, The resulting complexity is O(n * n) = O(n^2).

Since the project is working with 1000 lines at most, the asymptotic number of calculations per added line segment is 1.000.000, which is not critical.

### Comments:

* If the actual cycle exists, it will always be counted two times, since the search is symmetrical.
* This algorithm only works on start-connected line segments, i.e. every segment can be reached by intersections from the starting segment. The relation of intersection is symmetric, thus the sufficient requirement is that there is only one connected component, in the context of the beforementioned relation.
