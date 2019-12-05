# Exemplo de Teste Unitário Tutorial (Jest e Expo)

We are going to write a simple test for App.js by creating App.test.js. Jest will identify this as a test, and include it in the tests queue. There are other ways to structure your tests, but we will cover that later in this tutorial.
Our test will be the expected state of the <App /> to have 1 child element:
```javascript
import React from 'react';
import renderer from 'react-test-renderer';

import App from './App';

describe('<App />', () => {
  it('has 1 child', () => {
    const tree = renderer.create(<App />).toJSON();
    expect(tree.children.length).toBe(1);
  });
});
```
Now run yarn test or npm run test, if all went well you should see 1 test passed! Read more on expect and conditional matchers.

## Testes Feitos no Aplicativo

first Test
```javascript
import React from 'react';
import renderer from 'react-test-renderer';

import Lobby from './src/Autentication/Lobby'

describe('<Lobby />', () => {
  it('renders correctly', () => {
    const tree = renderer.create(<Lobby />).toJSON();
    expect(tree).toMatchSnapshot();
  });
});
```
O primeiro teste foi feito para verificar se a componente Lobby renderiza corretamente,
caso sim, ocorre um Snapshot, uma forma de salvar o que foi renderizado e validar.

second Test
```javascript
import React from 'react';
import renderer from 'react-test-renderer';

import Publish from './src/Components/Publish'

describe('<Publish />', () => {
it('has 7 child', () => {
    const tree = renderer.create(<Publish />).toJSON();
    expect(tree.children.length).toBe(7);
  });
});
```
O segundo teste foi feito para verificar se a componente Publish renderiza o número correto de filhos (no caso 7),
caso sim, o teste é validado.