Os seguintes Padrões de Projeto (Design Patterns) foram utilizados no desenvolvimento do software Cajeh, segue um exemplo do uso de cada padrão de projeto.
Exemplos Gerais primeiro(com explicação), Depois o padrão sendo usado no Aplicativo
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

## Padrão de Projeto State utilizado no Aplicativo

```javascript
<FlatList
        data={this.state.publications}
        extraData={this.state.publications}
        keyExtractor={(item, index) => 'key' + index}
        renderItem={ ({ item }) => 
 {  
    var title = item.title.split('<title>')
     var category = title[1].split('<category>')
     var saves = category[1].split('<saves>')
     var comments = saves[1].split('<comments>')
     console.log(category[0])
   if(this.state.lobby == 0){
    return(
        <Publish  
              key={item.key}
              collaboratorImage="https://facebook.github.io/react-native/docs/assets/favicon.png"
              redirect = {this.props.navigation.navigate}
              publishId = {item.id}
              theUser = {this.props.navigation.getParam('nick')}
              collaboratorName={title[0]}
              publishCategory={category[0]}
              publishSaves={saves[0]}
              publishComments= {comments[0]}
              publishTimeAgo={0}
              publishContent = {item.content}
            />
            )
   }else{
    if ( category[0] == this.state.catSelect || category[0] == 'Full Stack') {
      return(
        <Publish  
              key={item.key}
              collaboratorImage="https://facebook.github.io/react-native/docs/assets/favicon.png"
              redirect = {this.props.navigation.navigate}
              publishId = {item.id}
              theUser = {this.props.navigation.getParam('nick')}
              collaboratorName={title[0]}
              publishCategory={category[0]}
              publishSaves={saves[0]}
              publishComments= {comments[0]}
              publishTimeAgo={0}
              publishContent = {item.content}
            />
            )
          }
   }
 }
}
      />
```
```javascript
changeCat = (category) => {
    Axios.get('http://cajeh-api.herokuapp.com/publications').
    then(response => this.setState({
      catSelect: category,
      lobby:1,
      publications: [...response.data]
    }))
      }
```
O primeiro código apresenta o Consumo do State, estando vinculada à componente Flatlist, a qual renderiza todas as publicações. caso state.lobby == 0, a Flatlist renderiza todas as componentes.

Caso a função changeCat (segundo código )seja chamada, nota-se que 3 estados são atualizados, entre eles state.lobby que agora é 1.

Nota-se também que ocorre uma requisição que atualiaza todas as publicações em : publications: [...response.data].
Com a alteração do State, ocorre a alteração na Componente FlatList, que agora renderiza apenas as publicações de determinada Categoria (escolhida em catSelect: category).

No primeiro código tambèm vêmos o uso do Padrão de Projeto Proxy, o qual determina um Objeto Real, e Objetos Imagens. *Publish* no caso, é o Objeto Real que recebe parâmetros dinâmicos para representar diferentes Objetos Imagem. -> Explicação abaixo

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
