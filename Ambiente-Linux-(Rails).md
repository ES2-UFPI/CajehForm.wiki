## Instalando o Ruby
### Utilizando Sistemas de Gerenciamento de Pacotes
* apt (Debian ou Ubuntu)
```
$ sudo apt-get install ruby-full
```
* yum (CentOS, Fedora ou RHEL)
```
$ sudo apt-get install ruby-full
```
* portage (Gentoo)
```
$ sudo emerge dev-lang/ruby
```
* pacman (Arch Linux)
```
$ sudo pacman -S ruby
```

## Instalando Rails
Verifique sua versão do ruby
```
$ ruby -v
```
O Rails requer o Ruby na versão 2.5.0 ou posterior
Para instalar, utilize a Gem do Ruby
```
$ gem install rails
```
Para ver se tudo ocorreu bem, rode o comando
```
$ rails --version
```
