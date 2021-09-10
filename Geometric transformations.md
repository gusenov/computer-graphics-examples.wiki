# [Geometric transformations](https://www.khanacademy.org/computing/pixar/sets/sets1/a/start-here-sets)

Geometric transformations, which are basic functions to manipulate the position, orientation, and size of an object,

All of these items need to be positioned using the mathematical operation of translation, properly sized using the scaling operation and oriented using rotations. These operations are all examples of fundamental geometric transformations.

## Translate

```
x1 = x0 + x
y1 = y0 + y
```

When two or more transformations are combined we call it a composite transformation.

Order doesn't matter when combining two translations.
When order doesn't matter, mathematicians say that the operations are commutative.
When order does matter, mathematicians say the operations are non-commutative.
Translations commute with each other because addition is commutative.

## Scale

To scale the object to twice its initial size, I have to multiply the coordinates of each point in the object by a factor of two.
We can summarize this by saying that the mathematics of scaling is multiplication.

```
x1 = x * x0
y1 = y * y0
```

Order of operations matters when we combine scaling and translation.

The order can matter a lot.
Remember what it's called when the order matters?
Non-commutativity.

Scaling and translation don't commute.
Translation and scaling don't commute.

[Commutative and non-commutative transformations (practice)](https://www.khanacademy.org/computing/pixar/sets/sets1/e/commutative-and-non-commutative-transformations)

## Rotation

Orienting an object generally consists of one or more rotation operations.

The formulas for rotation are a little more complicated, involving ideas from trigonometry.

```
x1 = cos(degrees) * x0 - sin(degrees) * y0
y1 = sin(degrees) * y0 + cos(degrees) * x0
```

# [Mathematics of rotation](https://www.khanacademy.org/computing/pixar/sets/rotation/a/rotation-lesson-brief)

![](geometric-transformations/rotation-by-an-angle.png)

Formula that tells us where every point x, y goes when rotated:

```
x' = x * cos(θ) - y * sin(θ)
y' = x * sin(θ) + y * cos(θ)
```

___

The usual convention is that rotating
by a positive angle is a counterclockwise motion,
and rotating by a negative angle is a clockwise motion.

___

![](geometric-transformations/sin-theta.png)

![](geometric-transformations/cos-theta.png)

___

Proof:

[Geometry of rotation](https://www.khanacademy.org/computing/pixar/sets/rotation/v/sets-8)

![](geometric-transformations/geometry-of-rotation-1.png)

[Completing the proof](https://www.khanacademy.org/computing/pixar/sets/rotation/v/sets-9)
