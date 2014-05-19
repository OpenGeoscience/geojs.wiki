## `pointFeature` (vgl, d3)
Property | Value type | Default | vgl | d3 | notes
--- | --- | --- | --- | --- | ---
`color` | RGB array with values in between 0 and 1 | `[1,1,1]` | X | X |
`size` | Single element array containing the radius of the circle in pixels | `[5]` | X | X | Propose changing this from an array to a number
`opacity` | Number between 0 and 1 | `1` | X | X |

## `lineFeature` (d3 only)
Property | Value type | Default | vgl | d3 | notes
--- | --- | --- | --- | --- | ---
`color` | RGB array with values in between 0 and 1 | `[1,1,1]` |   | X |
`width` | Single element array containing the stroke width of the line in pixels | `[5]` |   | X | Propose changing this from an array to a number
`opacity` | Number between 0 and 1 | `1` |   | X |
`nodelink` | `True`: curved lines, `False`: straight lines | `False` |  | X | Possibly change to `kind="nodelink"` to support more line styles

## `graphFeature` (d3 only)
Property | Value type | Default | vgl | d3 | notes
--- | --- | --- | --- | --- | ---
`nodes` | [pointFeature](#`pointFeature`) style object | | | X |

