Operator Precedence actually matters in Funky2, So this is the list.

Lower numbers are grouped more tightly than higher numbers, despite convention.

Anything not listed that may be subjected to an Operator precedence is considered to have a precedence of `-1`, with an Associativity of Right to Left. This includes Indexing, and Calls.

| Precedence | Operator Name          | MetaMethod Name | Associativity | Operators     |
|------------|------------------------|-----------------|---------------|---------------|
| 4          | Unary Plus             | `unp`           | Right To Left | `+ ...`       |
| 4          | Unary Minus            | `unm`           | Right To Left | `- ...`       |
| 4          | Logical Not            | `not`           | Right To Left | `! ...`       |
| 4          | Length                 | `len`           | Right To Left | `# ...`       |
| 4          | Bitwise Not            | `bitnot`        | Right To Left | `~ ...`       |
| 5          | Exponential            | `pow`           | Right To Left | `... ^ ...`   |
| 6          | Multiplication         | `mult`          | Left To Right | `... * ...`   |
| 6          | Division               | `div`           | Left To Right | `... / ...`   |
| 6          | Integral Division      | `intdiv`        | Left To Right | `... // ...`  |
| 6          | Remainder              | `mod`           | Left To Right | `... % ...`   |
| 7          | Addition               | `add`           | Left To Right | `... + ...`   |
| 7          | Subtraction            | `sub`           | Left To Right | `... - ...`   |
| 8          | Concatenation          | `concat`        | Left To Right | `... .. ...`  |
| 9          | Left Bitshift          | `bitshiftl`     | Left To Right | `... << ...`  |
| 9          | Right Bitshift         | `bitshiftr`     | Left To Right | `... >> ...`  |
| 10         | Less Than              | `lt`            | Left To Right | `... < ...`   |
| 10         | Less Than or Equal     | `le`            | Left To Right | `... <= ...`  |
| 10         | Greater Than           | `gt`            | Left To Right | `... > ...`   |
| 10         | Greather Than or Equal | `ge`            | Left To Right | `... >= ...`  |
| 11         | Equal                  | `eq`            | Left To Right | `... == ...`  |
| 11         | Not Equal              | `ne`            | Left To Right | `... != ...`  |
| 12         | Bitwise And            | `bitand`        | Left To Right | `... & ...`   |
| 13         | Bitwise Xor            | `bitxor`        | Left To Right | `... ~ ...`   |
| 14         | Bitwise Or             | `bitor`         | Left To Right | `... \| ...`  |
| 15         | Logical And            | `and`           | Left To Right | `... and ...` |
| 15         | Logical And            | `and`           | Left To Right | `... && ...`  |
| 16         | Logical Or             | `or`            | Left To Right | `... or ...`  |
| 16         | Logical Or             | `or`            | Left To Right | `... \|\| ...`|
| 17         | Logical Not            | `not`           | Right To Left | `not ...`     |