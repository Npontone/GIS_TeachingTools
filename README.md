# GEOM 1004 teaching tools

Interactive demonstrations and examples for **GEOM 1004: Maps, Satellites, and the Geospatial Revolution**. Each tool is a single self-contained web page: open it in a browser, project it in lecture, or send students the link.

## Tools

| Tool | What it teaches |
|------|-----------------|
| [Geoid, ellipsoid and datum](geoid-ellipsoid-datum/) | The difference between the geoid, a reference ellipsoid and a datum, and why mixing datums or height systems puts things in the wrong place. |
| [How GNSS finds your position](gnss-positioning/) | How a receiver turns signal travel times into distances and distances into a position, why it needs an extra satellite to correct its clock, and how satellite geometry affects accuracy. |
| [GNSS site conditions and DOP](gnss-site-conditions/) | How buildings and trees block satellites, how that changes DOP and expected accuracy, and why the spot you choose to set up a receiver matters. |

## Using the tools

**Online:** once GitHub Pages is turned on for this repository, every tool is available at
`https://npontone.github.io/GIS_TeachingTools/`.

**Offline:** download or clone the repository and open the tool's `index.html` in any modern browser. No installation or server is needed.

## Adding a tool

1. Create a folder named after the tool, in lowercase with hyphens (for example `map-projections`).
2. Put the page in that folder as `index.html`, with everything it needs alongside it.
3. Add a row to the table above and a card to the list in the top-level `index.html`.

## Licence

Released under the [MIT License](LICENSE). You are welcome to use and adapt these tools in your own teaching.
