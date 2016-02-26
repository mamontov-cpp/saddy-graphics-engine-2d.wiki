# Layouts

## What is layouts?

Layouts is a mechanism in Saddy 1.6.0, that allows to orghanize objects in rectangular grids. It allows to apply a basic table cell alignment for each of grid's cell. Also, it supports similar to HTML tables rowspan and colspan properties and nesting.

## Properties of layout cell

* width - a desired width of cell (may be automatic, set in pixels, set in percents to grid width. Default: auto)
* height - a desired height of cell (may be automatic, set in pixels, set in percents to grid height. Default: auto)
* rowspan - amount of rows, occupied by cell
* colspan - amount of columns, occupied by cell
* vertical_align - a vertical align for a cell (top, middle, bottom)
* horizonal_align - a horizontal align for a cell (left, middle, right)
* stacking_type  - how objects are stacked in cell, horizontally or vertically
* list - a list of child objects (those could be a common objects or layouts)
* padding_top - a top padding
* padding_bottom - a bottom padding
* padding_left - a left padding
* padding_right - a right padding
* grid - a link to a parent grid (will not be serialized)

## Properties of grid layout

* area -  a rectangle, which contains a grid
* rows, columns  - amount of rows and columns
* list - a list of cells
* map - a hash map from rows and columns to positions of cells in list
* padding_top - a top padding
* padding_bottom - a bottom padding
* padding_left - a left padding
* padding_right - a right padding
