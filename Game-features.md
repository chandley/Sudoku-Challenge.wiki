The heroku board has cells. Each cell belongs to a row, column and box. The numbers 1 to 9 must occur once in each row, column and box.

The game can be solved by having an engine that keeps track of the order in which cells have been played. The engine choooses a valid choice for a cell (probably the cell with the fewest available choices). If it reaches a point where no choices are available, it goes back to the previous play, marks the choice as bad, and chooses another available choice. This looks like a recursive algorithm, so should be quite simple to write!

The board knows which plays are valid. The board knows which order the plays have been made in. The board knows which choices have been tried and rejected.