## Instalando o Ruby
### Utilizando Homebrew
No OS X Yosemite e Mavericks, o Ruby 2.0 já está incluso. O OS X Mountain Lion, Lion e Snow Leopard vêm com o Ruby 1.8.7.
Muitas pessoas no macOS usam o Homebrew como gerenciador de pacotes. É muito fácil de obter uma versão mais nova do Ruby usando o Homebrew:
```
$ brew install ruby
```
Este comando deve instalar a versão mais recente do Ruby.

## Instalando Rails
Verifique sua versão do ruby
```
$ ruby -v
```
O Rails requer o Ruby na versão 2.5.0 ou posterior
Para instalar, utilize a Gem do Ruby
```
$ gem install rails --no-document
```
Para ver se tudo ocorreu bem, rode o comando
```
$ rails --version
```
