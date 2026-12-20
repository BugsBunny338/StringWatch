# StringWatch

A watch face for Garmin Fenix that tells the time in Czech words.
Written by hand in Monkey C (Garmin Connect IQ) in February 2018.

![StringWatch on a Fenix 5, Fenix 3 HR and Fenix 3, in the Connect IQ simulator](screenshots/watches.png)

*15:52 and 15:53 in the Connect IQ simulator: "patnáct / padesát dva" is fifteen fifty-two.*

## What it does

- Shows the hour and the minutes as Czech words, the hour in an accent colour (blue on the Fenix 5,
  red on the Fenix 3), right-aligned in large type.
- Follows Czech number grammar: "dvě" for two o'clock but "dva" in the minutes, "nula pět" for :05,
  "dvacet jedna" for 21.
- At midnight it shows "půlnoc (běž spát)": midnight (go to bed).
- Separate layouts for the Fenix 3 (218 px screen) and the Fenix 5.

Supported devices: Fenix 5, Fenix 3 HR, Fenix 3. Built with Connect IQ SDK 2.4.2.

## Run it

- **Simulator:** open the project with the Connect IQ SDK (VS Code + the Monkey C extension) and run it
  for `fenix5`, `fenix3_hr` or `fenix3`.
- **On a watch:** a prebuilt `bin/StringWatch.prg` is included; copy it to `GARMIN/APPS` on the watch.

## Fenix 7

The branch [`sdk7-boilerplate-2024`](../../tree/sdk7-boilerplate-2024) holds the start of a port to
Connect IQ 7 for the Fenix 7. So far it is only the SDK's sample project; the word clock lives here on
`master`.

Inspired by [TextWatch](https://apps.garmin.com/en-US/apps/07acd361-3c18-45f4-9b07-78de4c02539b).
