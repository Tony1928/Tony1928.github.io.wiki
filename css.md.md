<style>
table.css3 tbody tr + tr td:nth-child(2) {
    background-color: red;
}
table.css2 tbody tr + tr td + td {
    background-color: tomato;
}
/* overwrite background again */
table.css2 tbody tr + tr td + td + td { 
    background-color: inherit;
}
</style>

<table class="css3">
<thead>
<tr>
  <th>1</th>
  <th>2</th>
  <th>3</th>
</tr>
</thead>
<tbody>
<tr>
  <td>4</td>
  <td>5</td>
  <td>6</td>
</tr>
<tr>
  <td>7</td>
  <td>8</td>
  <td>9</td>
</tr>
</tbody>
</table>

<table class="css2">
<thead>
<tr>
  <th>1</th>
  <th>2</th>
  <th>3</th>
</tr>
</thead>
<tbody>
<tr>
  <td>4</td>
  <td>5</td>
  <td>6</td>
</tr>
<tr>
  <td>7</td>
  <td>8</td>
  <td>9</td>
</tr>
</tbody>
</table>
[css](http://jsfiddle.net/mraLrgp2/)
[stackoverflow](http://stackoverflow.com/questions/26197579/set-background-color-for-specific-cell-in-markdown-table)
