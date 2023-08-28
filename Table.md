## Exemples
### Tables allow web developers to arrange data into rows and columns.
##### Table : It is used to group together the table head and table body sections. 
```html
  <Table></Table>
```
##### TableHead : This element represents the header section of the table. 
```html
  <Table>
    <TableHead></TableHead>
  </Table>
```
##### TableBody : This element represents the body section of the table. 
```html
  <Table>
    <TableBody></TableBody>
  </Table>
```

##### TableRow : This element represents a single row in the table.
```html
    <TableRow></TableRow>
```

##### TableTitle : This is a custom element representing the column title or label. always stays inside the <TableRow> element.
```html
   <Table>
    <TableHead>
     <TableRow>
       <TableTitle>Cars</TableTitle>
     </TableRow>
    </TableHead>
   </Table>
```

##### TableCell : defines a standard data cell
```html
   <Table>
    <TableBody>
     <TableRow>
       <TableCell>Renault Kwid</TableCell>
     </TableRow>
    </TableBody>
   </Table>
```

##### Basic table 
```html
  <Table>
    <TableRow>
       <TableCell><slot>Linux</slot></TableCell>
       <TableCell><slot>Windows</slot></TableCell>
       <TableCell><slot>macOS</slot></TableCell>
    </TableRow>
  </Table>
```
##### Full Table usage
```html
   <Table>
      <TableHead>
        <TableRow>
          <TableTitle><slot>ID</slot></TableTitle>
          <TableTitle><slot>Name</slot></TableTitle>
          <TableTitle><slot>Country</slot></TableTitle>
        </TableRow>
      </TableHead>
      <TableBody>
        <TableRow>
          <TableCell><slot>1</slot></TableCell>
          <TableCell><slot>Leonardo</slot></TableCell>
          <TableCell><slot>Brazil</slot></TableCell>
        </TableRow>
        <TableRow>
          <TableCell><slot>2</slot></TableCell>
          <TableCell><slot>Maria</slot></TableCell>
          <TableCell><slot>Portugal</slot></TableCell>
        </TableRow>
        <TableRow>
          <TableCell><slot>3</slot></TableCell>
          <TableCell><slot>Francisco</slot></TableCell>
          <TableCell><slot>Germany</slot></TableCell>
        </TableRow>
      </TableBody>
    </Table>
```

## Props
| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
|  |   |   |   |