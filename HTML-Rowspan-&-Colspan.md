# Rowspan & Colspan

The `rowspan` and `colspan` attributes allow table cells to span multiple rows or columns.

These attributes are commonly used to create complex table layouts and organize related data.

---

## The colspan Attribute

The `colspan` attribute allows a cell to span multiple columns.

### Basic Syntax

```html
<th colspan="2">
    Employee Information
</th>
```

The cell occupies two columns instead of one.

---

## Colspan Example

```html
<table>
    <tr>
        <th colspan="2">
            Employee Information
        </th>
    </tr>

    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>John</td>
        <td>25</td>
    </tr>
</table>
```

### Output

| Employee Information |
|----------------------|
| Name | Age |
| John | 25 |

The header spans both columns.

---

## The rowspan Attribute

The `rowspan` attribute allows a cell to span multiple rows.

### Basic Syntax

```html
<td rowspan="2">
    John
</td>
```

The cell occupies two rows instead of one.

---

## Rowspan Example

```html
<table>
    <tr>
        <td rowspan="2">
            John
        </td>

        <td>Developer</td>
    </tr>

    <tr>
        <td>Designer</td>
    </tr>
</table>
```

### Output

| Name | Position |
|--------|--------|
| John | Developer |
|       | Designer |

The "John" cell spans both rows.

---

## Combining Rowspan and Colspan

Both attributes can be used within the same table.

```html
<table>
    <tr>
        <th colspan="2">
            Employee Information
        </th>
    </tr>

    <tr>
        <td rowspan="2">
            John
        </td>

        <td>Developer</td>
    </tr>

    <tr>
        <td>Designer</td>
    </tr>
</table>
```

This creates a table with cells spanning both rows and columns.

---

## Common Uses

`rowspan` and `colspan` are commonly used for:

- Reports
- Schedules
- Timetables
- Financial statements
- Statistical tables
- Grouped table headers

---

## Best Practices

- Use spanning cells only when they improve readability.
- Keep table structures simple and easy to understand.
- Verify that row and column spans align correctly.
- Use descriptive headers when spanning multiple columns.
- Avoid excessive cell spanning in large tables.

---

## Notes

- `colspan` allows cells to span multiple columns.
- `rowspan` allows cells to span multiple rows.
- Both attributes are commonly applied to `<th>` and `<td>` elements.
- Incorrect span values can create confusing table layouts.

---

## Related Articles

- [[HTML Tables]]
- [[HTML Table Captions]]
