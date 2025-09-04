# Made this file so I could refer to it.

Credit -> [Power Apps Patch Function With Sharepoint](https://rezadorrani.com/index.php/2020/05/04/power-apps-patch-function-with-sharepoint)

_The link above has more information, I only took the things I use frequently_

## Patch / Update Column Values

### Choice

```json
{ "Value": "actual value" }
```

---

### Person

This is the claims statement
_Note You do not need to include everything, but this is the claims statement_
_Sharepoint only expects this statement_

```javascript
'i:0#.f|membership|lowerCaseEmail';
```

```javascript
{
    Claims: Concatenate("i:0#.f|membership|",
        User().Email), // Person's Email
        Department: "",
        DisplayName: "User().FullName,
        Email: User().Email,
        JobTitle: "",
        Picture: ""
}
```

### Lookup Column

```javascript
{
    Value: "val_one", // Lookup column 'value'
    Id: 2 // Id of lookup column
}
```

### Multi Select Choice Column

```javascript
Table(
	{ Value: 'choice 1' },
	{ Value: 'choice 2' } // functions like an array of objects
);
```

### Yes / No

`true or false`
