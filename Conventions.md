This page includes some naming conventions to be used in the Sierra-Pywr work.

### Folder structure
For IFRs, for example:
`\data\Stanislaus River\Management\BAU\IFRs`

### File names
File names generally should be `[resource_name]_[variable_name]_[unit][timestep].csv` (excluding brackets) where:
* resource and variable names match what is in OpenAgua (to be consistent / compatible)
* resource and variable names have underscores (no spaces or special characters)
* unit is basic (e.g., `cms` for `cubic meters per second`)
* `timestep` is optional, and should be prepended with an underscore. e.g., `_monthly` (alternatively we might put these in a separate folder).