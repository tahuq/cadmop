# cadmop

Clock page CLK2612230055C, published 2026-12-23 00:55 UTC.

cadmop estimates how much paint, primer, and filler a room needs before a decorator walks in with a quote form. It takes the wall lengths, the window and door openings, the ceiling height, and the number of coats planned, then prints a shopping figure with a safety margin that the homeowner can adjust.

## Scope

The tool is written for homeowners and small contractors who measure rooms with a tape and a notebook. It handles rectangular rooms with up to two alcoves, and it treats each opening as a fixed deduction from the total wall area. It does not handle vaulted ceilings, curved walls, or stairwells, and it says so when those shapes are described in the input.

## Describing a room

A room file lists each wall in order, starting from the door and moving clockwise around the space. Each line gives the wall length in meters or feet, the ceiling height, and any openings with their width and height. The format is intentionally plain so that a person can check it against their own sketch before running anything.

An example line reads as a wall length, a height, and then a list of openings separated by semicolons. Openings are named by type, such as window or door, so the tool can apply a different deduction for a door that is painted only on one side.

## Coverage

cadmop converts the wall area into a coverage estimate using the coverage rate printed on the tin. Most interior paints cover about eleven square meters per liter per coat, but the rate drops for textured surfaces and for dark colors that need a second coat. The settings file lets you choose a surface type, and the tool multiplies the base figure by a factor for that type.

Primer is calculated separately. It is needed when the wall is bare plaster, when the color change is large, or when a previous finish is glossy. The tool asks which of these applies, and it adds primer only when you say so.

## Margin

Every result includes a margin, which defaults to ten percent. The margin covers spillage, a missed corner, and the small waste that happens when a roller is loaded too heavily. Decorators with more experience can lower the margin, and first time painters are encouraged to raise it. The final figure is rounded up to the nearest whole tin, because nobody should run out halfway through a wall.

## Output

The report lists the wall areas, the deductions, the net area, the coat count, and the number of liters of paint and primer. It ends with a line that combines the figures into a short shopping list. The output is plain text and fits on a receipt printer if a store still uses one.

## Comparing options

The compare command takes two room files, or one room file with two different surface types, and prints the difference in liters. This is useful when deciding between a matte finish with better coverage and a satin finish that cleans more easily in a kitchen.

## Limits

cadmop does not measure the room for you. A wrong wall length produces a wrong estimate, so measure twice and write the figures down before entering them. The tool does not know the brand of paint, and coverage claims on tins vary. It also cannot predict how many coats a dark color will need on a porous wall, so a sample pot on a test board remains the best guide for that decision.

## Tips for using the output

Use the figure as a starting point for a conversation with a supplier. Many stores will take back unopened tins, but they rarely accept opened ones, so a slightly generous estimate is safer than a tight one. Keep the room file in a folder with the date, so that future redecorations start from accurate numbers rather than from memory.

## Configuration

The settings file holds the default margin, the default coat count, the unit system, and the list of surface types. Changes to the list affect only new reports. Old reports stay as they were printed, because they record the settings in effect at the time.
