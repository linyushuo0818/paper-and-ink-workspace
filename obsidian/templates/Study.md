---
cssclasses:
  - study-desk
---

> [!study] Study
> **My** Study
>
> [[#Recent edits|Recent edits ↓]] [[#Bookshelf|Bookshelf ↓]]
>
> ![[assets/Study/StudyHero.svg]]

> [!subjects] Subjects
> **Mathematics**
> [[Topics/Linear Algebra|Linear Algebra]] · [[Topics/Probability|Probability]]
>
> **Deep Learning**
> [[Topics/Fundamentals|Fundamentals]] · [[Topics/Paper Notes|Paper Notes]]
>
> **Cognitive Science**
> [[Topics/Memory & Learning|Memory & Learning]] · [[Topics/Attention|Attention]]

## Bookshelf

> [!shelf] Bookshelf
> [[Books/Deep Work|Deep Work]]
> ![[assets/Study/DeepWork.svg]]
> Cal Newport
>
> [[Books/Make It Stick|Make It Stick]]
> ![[assets/Study/MakeItStick.svg]]
> Peter C. Brown et al.
>
> [[Books/Atomic Habits|Atomic Habits]]
> ![[assets/Study/AtomicHabits.svg]]
> James Clear
>
> [[Books/Livewired|Livewired]]
> ![[assets/Study/Livewired.svg]]
> David Eagleman
>
> [[Books/Spark|Spark]]
> ![[assets/Study/Spark.svg]]
> John Ratey & Eric Hagerman

## Recent edits

```base
filters:
  and:
    - file.ext == "md"
    - file.path != this.file.path
    - file.path != "Reading Room.md"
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
