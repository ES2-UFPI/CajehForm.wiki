Os seguintes Padrões de Projeto (Design Patterns) foram utilizados no desenvolvimento do software Cajeh, segue um exemplo do uso de cada padrão de projeto.

## State
State hoisting
function-component don't hold state (as the name implies).

Events are changes in state. Their data needs to be passed to stateful container components parents.

This is called "state hoisting". It's accomplished by passing a callback from a container component to a child component.
```javascript
class NameContainer extends React.Component {
  render() {
    return <Name onChange={newName => alert(newName)} />;
  }
}

const Name = ({ onChange }) => (
  <input onChange={e => onChange(e.target.value)} />
);
```
Name receives an onChange callback from NameContainer and calls on events.

The alert above makes for a terse demo but it's not changing state. Let's change the internal state of NameContainer.

```javascript
class NameContainer extends React.Component {
  constructor() {
    super();
    this.state = { name: "" };
  }
  render() {
    return <Name onChange={newName => this.setState({ name: newName })} />;
  }
}
```

The state is hoisted to the container, by the provided callback, where it's used to update local state. This sets a nice clear boundary and maximizes the re-usability of function component.

This pattern isn't limited to function components. Because function components don't have lifecycle events, you'll use this pattern with component classes as well.

Controlled input is an important pattern to know for use with state hoisting

(It's best to process the event object on the stateful component)

## Proxy

Buttons are everywhere in web apps. And every one of them must have the type attribute set to "button".
```javascript
<button type="button">
```
Writing this attribute hundreds of times is error prone. We can write a higher level component to proxy props to a lower-level button component.
```javascript
const Button = props =>
  <button type="button" {...props}>
```
We can use Button in place of button and ensure that the type attribute is consistently applied everywhere.
```javascript
<Button />
// <button type="button"><button>
```
```javascript
<Button className="CTA">Send Money</Button>
// <button type="button" class="CTA">Send Money</button>
```
