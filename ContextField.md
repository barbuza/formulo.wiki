# ContextField

```jsx
var ContextField = React.createClass({

  contextTypes: {
    formContext: React.PropTypes.object
  },

  render() {
    var props = Object.assign({}, this.props, {
      input: this.props.children,
      formContext: this.context.formContext
    });
    return <Field {...props} />;
  }

});

var Form = React.createClass({

  mixins: [FormMixin],

  childContextTypes: {
    formContext: React.PropTypes.object
  },

  getChildContext() {
    return {
      formContext: this.getFormContext()
    };
  },

  getSchema() {
    return schema.Mapping({
      foo: schema.Scalar()
    });
  },

  render() {
    return (
      <div>
        <ContextField keyPath={['foo']}>
          <input />
        </ContextField>
      </div>
    )
  }

});
```