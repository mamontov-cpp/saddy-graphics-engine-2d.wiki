# Layouts

## What is layouts?

Layouts is a mechanism in Saddy 1.6.0, that allows to orghanize objects in rectangular grids. It allows to apply a basic table cell alignment for each of grid's cell. Also, it supports similar to HTML tables rowspan and colspan properties and nesting.

## Properties of layout cell

* width - a desired width of cell (may be automatic, set in pixels, set in percents to grid width. Default: auto)
* min_width - a desired minimal width of cell (may be automatic, set in pixels, set in percents to grid width. Default: auto)
* max_width -a desired maximal width of cell (may be automatic, set in pixels, set in percents to grid width. Default: auto)
* height - a desired height of cell (may be automatic, set in pixels, set in percents to grid height. Default: auto)
* min_height - a desired minimal height of cell (may be automatic, set in pixels, set in percents to grid height. Default: auto)
* max_height - a desired maximal height of cell (may be automatic, set in pixels, set in percents to grid height. Default: auto)
* rowspan - amount of rows, occupied by cell
* colspan - amount of columns, occupied by cell
* vertical_align - a vertical align for a cell (top, middle, bottom)
* horizonal_align - a horizontal align for a cell (left, middle, right)
* list - a list of child objects (those could be a common objects or layouts)
* grid - a link to a parent grid (will not be serialized).

## Properties of grid layout

* width - automatic or set in pixels
* height - automatic or set in pixels
* x, y - a position of top left corner of grid
* rows, columns  - amount of rows and columns
* list - a list of cells
* positions - a links to positions of cells.
