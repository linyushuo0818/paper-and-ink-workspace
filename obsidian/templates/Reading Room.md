---
cssclasses: [reading-room]
---

> [!opening] Welcome
> **The Reading Room**
> ![[assets/ReadingRoom/Flight.svg]]

> [!epigraph] Epigraph
> Slow reading, clear notes, and quiet rooms.

> [!catalogue] Directory
> **Courses**
>
> ![[assets/ReadingRoom/Geometry.svg]] **Mathematics**
> [[Topics/Linear Algebra|Linear Algebra]] · [[Topics/Probability|Probability]]
>
> ![[assets/ReadingRoom/Threads.svg]] **Deep Learning**
> [[Topics/Fundamentals|Fundamentals]] · [[Topics/Paper Notes|Paper Notes]]
>
> ![[assets/ReadingRoom/Listening.svg]] **Cognitive Science**
> [[Topics/Memory & Learning|Memory & Learning]] · [[Topics/Attention|Attention]]
>
> **Reading list**
>
> [[Books/Deep Work|Deep Work]]
> Cal Newport
>
> [[Books/Make It Stick|Make It Stick]]
> Peter C. Brown et al.
>
> [[Books/Atomic Habits|Atomic Habits]]
> James Clear
>
> [[Books/Livewired|Livewired]]
> David Eagleman
>
> [[Books/Spark|Spark]]
> John Ratey & Eric Hagerman

## Recent edits

```base
filters:
  and:
    - file.ext == "md"
    - file.path != this.file.path
    - file.path != "Study.md"
    - file.size > 0
formulas:
  note: link(file.path, file.basename)
  modified: file.mtime.format("YYYY-MM-DD")
properties:
  formula.note:
    displayName: Note
  formula.modified:
    displayName: Modified
views:
  - type: table
    name: Recent edits
    order:
      - formula.note
      - formula.modified
    sort:
      - property: file.mtime
        direction: DESC
    limit: 5
    columnSize:
      formula.note: 210
      formula.modified: 110
```
