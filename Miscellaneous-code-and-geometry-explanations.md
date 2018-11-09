### Number of vertices per octant of a sphere (`color_sphere.cpp`)

This number is directly related to the number of vertices of the to-be inflated triangle, and its number of vertices is related to the number of vertices per side with this visual explanation:

![Triangle vertex count](https://github.com/MATF-RG18/RG16-mozaik/blob/master/wiki_files/triangle.png)

For the number of vertices per side n, the bottom side has (obviously) **n** vertices, the line above it has **n - 1** vertices, and so on, and so the number of vertices per triangle is sum of first n natural numbers: **n(n-1)/2**


