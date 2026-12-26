# Inventor auto balloon

An iLogic rule that places a balloon next to each part in an Inventor drawing.

![Machine base with 50 balloons](img/after.png)

![Bolted platform with 20 balloons on two isometric views](img/platform.png)

**This is a basic version.** Expect to change it for the assembly you are drawing. It is hard to write strict balloon rules without examples, because every assembly needs its own. If you have a drawing where it works badly, that example helps.

## Use

1. Put the views and the sections on the sheet, with one isometric view. On an assembly, add the parts list too.
2. Add `PlaceBalloons.iLogicVb` as a rule (or external rule) and run it on the drawing.
3. Read the iLogic Log: how many balloons it placed, and which parts still have none.

On an assembly each row of the parts list gets one balloon, also with Frame Generator frames. On one solid with many bodies each body gets one, with the name of the body in it.

## What it does

1. Adds a second isometric view from the opposite side, if there is room.
2. Picks the view for each part: a flat view or a section where you can recognise it, otherwise an isometric.
3. Places the balloon on white paper close to the part, away from dimension text and notes. A new leader never crosses another one.
4. If there is no room, it tries the next view, then a row outside the view.
5. Lists the parts that still have no balloon.

Balloons already on the sheet stay where they are.

## What to change

The settings are constants in the rule. Lengths are in cm.

| Constant | Default | Meaning |
|---|---|---|
| `CLEARLY` | 0.3 | You recognise a part in a view that shows at least 30% of what its best view shows |
| `NEAREST`, `FARTHEST` | 1.0, 3.5 | Leader length, first and last try |
| `BALANCE` | 1.5 | No view takes more than 1.5 times the average number of balloons |
| `GAP` | 0.4 | Space between a view and the balloons outside it |

## Tested

Inventor 2024, December 2026:

| Test | Balloons | Leaders crossing | Balloons touching | Typical leader |
|---|---|---|---|---|
| Machine base, 50 part files | 50 of 50 | 0 | 0 | 10 mm |
| The same base as one solid with 50 bodies | 50 of 50 | 0 | 0 | 10 mm |
| Bolted platform with a Frame Generator frame, 20 items | 20 of 20 | 0 | 0 | 11 mm |
| Rule run again on the same sheet | 0 new | | | |

The leader is measured from the tip to the centre of the balloon. 50 parts took about a minute.

Full output: `test_results.txt`.

## Limits

- Place the first isometric view yourself. If there is none, the rule adds two, and the first follows the model axes, so the machine may lie on its side.
- A part that no view shows gets no balloon. Parts hidden inside need a section, and the rule does not add sections.
- It places balloons on the active sheet only.
- It avoids the text of dimensions, not their lines. Welding symbols and hatching are not checked.
- Detail and cropped views are not tested.
- It does not group balloons for bolts, nuts and washers.

## Changes are welcome

The file is public so you can use it and change it. Open an issue with an example, or send a pull request.

Guide with pictures: [Inventor auto balloon: by rule or by hand](https://steptocut.com/blog/inventor-balloons-assembly-drawing-api/).

The idea comes from [Jelte de Jong's auto balloon rule](https://github.com/hjalte79/InventorAutomationWiki/blob/master/Blog/AutoBalloon.md), which lines the balloons up around one view. The code here is ours.

Written with Claude (AI), tested in Inventor by [StepToCut](https://steptocut.com).

## License

MIT
