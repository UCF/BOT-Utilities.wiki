This plugin includes the [shortcodes](https://codex.wordpress.org/shortcode) noted below, which you can add to your post content to display {{what?}} dynamically.

## Navigation

- [[people-list]](#people-list)
- [[charter-list]](#charter-list)

{{Modify this list as needed}}

-----

## `[people-list]`

Returns a list of people.

### Attributes

<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>people_group</td>
            <td>Taxonomy to use.</td>
            <td>null</td>
        </tr>
        <tr>
            <td>category</td>
            <td>Filters the list by category.</td>
            <td>null</td>
        </tr>
        <tr>
            <td>positions</td>
            <td>Displays people positions if true.</td>
            <td>false</td>
        </tr>
        <tr>
            <td>limit</td>
            <td>Used to limit the number of people to display. -1 displays all people.</td>
            <td>-1</td>
        </tr>
    </tbody>
</table>

### Examples

- Displays all Trustees and their positions

  ```html
  [people-list category="trustee" positions="true"]
  ```

-----

## `[charter-list]`

Returns a list of charters.

### Attributes

<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>taxonomy</td>
            <td>Filters the list by people group.</td>
            <td>people_group</td>
        </tr>
        <tr>
            <td>exclude</td>
            <td>Taxonomies to exclude.</td>
            <td>term_exists( 'None', 'people_group' )</td>
        </tr>
    </tbody>
</table>

### Examples

- Lists all charters.

  ```html
  [charter-list]
  ```
