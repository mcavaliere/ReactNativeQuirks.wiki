
### "Expected a component class, got [object, Object].:

Chances are, you've used a normal HTML tag in your render() method, which React can't translate into a JSX component. Change it to an actual component like `<View>` or `<Text>`.

