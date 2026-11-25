# The Almighty Games List!

Despite the heading, the games list is not a definitive list of games released only in Australia. So, if you have a copy of a game that's not on the list, feel free to add it!

The best way to edit the games list is to download it and open it in whichever spreadsheet editor you prefer. Just make sure you upload it as a CSV when you're finished.

## So how do I use it?

You'll notice all the "No"s in the list. Once you've uploaded a version of a cover, whether it's a raw scan, a cleaned and cropped scan, or any other version, you can change the corresponding "No" to a "Yes", depending on what you've uploaded.

For example, I've uploaded all four files for SLES-55380 (Sonic Unleashed): Raw Scan, Cleaned and Cropped, 2D, and 3D.

I then use Ctrl+F to find the game ID in the list and change every corresponding column to "Yes".

This goes from:

| Name | Game ID | Raw Scans | Cleaned and Cropped | 2D | 3D |
| ---- | ------- | --------- | ------------------- | -- | -- |
| Sonic Unleashed | SLES-55380 | No | No | No | No |

To this:

| Name | Game ID | Raw Scans | Cleaned and Cropped | 2D | 3D |
| ---- | ------- | --------- | ------------------- | -- | -- |
| Sonic Unleashed | SLES-55380 | Yes | Yes | Yes | Yes |

## What if I have a Special Edition?

Great! Add it in the exact same way by finding the game in the list with Ctrl+F and marking whatever you've uploaded as `Yes`.

You may notice that the game ID on the spine of the cover is slightly different. It may include a `-P`, `/P`, or just `P`. Some special editions may not have an additional letter at all.
When adding a special edition, you must use the game ID with `-P` for Platinum editions or `-S` for other special editions at the end of the game ID, including when adding new entries.

## Remember!

- Do not upload only a 2D or 3D cover and mark it as "Yes". All 2D and 3D covers must have both a raw scan and a cleaned and cropped version uploaded first. Otherwise, your pull request will be refused.

- Never update an entry without uploading its accompanying files, unless you're simply fixing a missing entry.

- Never overwrite or use a special edition of a game in place of the original.
