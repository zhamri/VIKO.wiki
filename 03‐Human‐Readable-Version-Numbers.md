## Human-Readable Version Numbers
In real projects, we use:
```
v1.0.0
v1.1.0
v1.1.1
v2.0.0

Format:
MAJOR.MINOR.PATCH
```

## MAJOR (1.x.x → 2.0.0)
* Breaking changes
* API changes
* Backwards incompatible

Example:
- Removing a method
- Changing database structure

## MINOR (1.1.0 → 1.2.0)
* New feature added

Example:
- Add a login feature
- Add new API endpoint

## PATCH (1.1.1 → 1.1.2)
* Bug fixes
* Small improvements

Example:
- Fix the null pointer bug
- Fix UI typo

## Real Industry Workflow Example
| Change                | Version |
| --------------------- | ------- |
| Initial release       | v1.0.0  |
| Add login feature     | v1.1.0  |
| Fix login bug         | v1.1.1  |
| Major system redesign | v2.0.0  |


## Where Do We Store the Version Number?
Common places:
- pom.xml (Maven)
- package.json (Node)
- application.properties
- Git tag

## References:
1. https://semver.org/