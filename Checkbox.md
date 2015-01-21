# Checkbox

```jsx
var booleanSchema = {
  isValid(val) {
    return _.isBoolean(val);
  },

  getDefault() {
    return false;
  }
};

<Field valueProp='checked' input={<input type='checkbox' />} />
```