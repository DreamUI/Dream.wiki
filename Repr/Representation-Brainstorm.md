Brainstorming some ideas for how we can represent the objects and constraints within our system 

## Objects we might need
- **Point**: A point in 2D space
- **Line**: A line between two points
- **Circle**: A circle with a center point and a radius
- **Polygon**: A polygon with a list of points
- **Rect**: A polygon with 4 points and 4 right angles
- **Curve**: TODO: figure out different types of curves
- **Page**: A page with a list of objects


## Version 0.1: Simplest possible representation

Use JSON annotation

### Every object has
- A type : enum 
- A name : string 
- An id : string

### Page object has
- A list of objects
- Fields:
  - screenWidth : int
  - screenHeight : int
- Bindings:
  - None

### Rect object has
- A list of points

```json
{
  "type": "page",
  "name" : "Main Page",
  "id" : "page1",
  "origin": {
    "type" : "point",
    "x" : 0,
    "y" : 0
  },
  "variables" : {
    "screenWidth" : "$screenWidth",
    "screenHeight" : "$screenHeight",
    "padding" : "200"
  },
  "objects" : [
    {
      
      "type": "object",
      "name" : "Rect 1",
      "id" : "object1",
      "objects": [
        {
          "type" : "point",
          "id" : "point1", 
        },
        {
          "type" : "point",
          "id" : "point2", 
        },
        {
          "type" : "point",
          "id" : "point3", 
        },
        {
          "type" : "point",
          "id" : "point4", 
        },
        {
          "type" : "line",
          "id" : "line1",
          "points" : ["point1", "point2"]
        },
        {
          "type" : "line",
          "id" : "line2",
          "points" : ["point2", "point3"]
        },
        {
          "type" : "line",
          "id" : "line3",
          "points" : ["point3", "point4"]
        },
        {
          "type" : "line",
          "id" : "line4",
          "points" : ["point4", "point1"]
        }
      ],
      "constraints": [
        {
          "type" : "horizontalLine",
          "line" : "line1"
        },
        {
          "type" : "horizontalLine",
          "line" : "line3"
        },
        {
          "type" : "verticalLine",
          "line" : "line2"
        },
        {
          "type" : "verticalLine",
          "line" : "line4"
        },
      ]
    }
  ],
  "constraints" : [
    {
      "type" : "distanceBetweenParallelLines",
      "lines":  ["leftEdge", "line4"],
      "distance" : "padding"
    },
    {
      "type" : "distanceBetweenParallelLines",
      "lines":  ["rightEdge", "line2"],
      "distance" : "padding"
    },
    {
      "type" : "distanceBetweenParallelLines",
      "lines":  ["topEdge", "line1"],
      "distance" : "padding"
    }
  ]

}
```
