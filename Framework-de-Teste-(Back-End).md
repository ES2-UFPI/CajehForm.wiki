# Framework de Teste

Um teste de código consiste na qualidade daquele código. É necessário para verificação e validação do produto final e provém uma automação/otimização do trabalho dos desenvolvedores.
Para os testes de Back-End utilizaremos o [RSpec](https://github.com/rspec/rspec-rails)

## Instalação no projeto
Adicone `rspec-rails` para ambos os :development e :test grupos da Gemfile da aplicação:

```ruby
group :development, :test do
  gem 'rspec-rails', '~> 4.0'
end
```
Depois, rode os seguintes comandos no seu diretório do projeto
```shell
$ bundle install

$ rails generate rspec:install
      create  .rspec
      create  spec
      create  spec/spec_helper.rb
      create  spec/rails_helper.rb
```

## Exemplo
Teste de model de Publication como exemplo
```ruby
RSpec.describe Publication, type: :model do
  context "with valid attributes" do
    subject do
      described_class.new(
        title: "Testing a publication",
        content: "Content to test a Publication. Lets see if this works.",
        user: create(:user)
      )
    end
    it "is valid" do
      expect(subject).to be_valid
    end
  end
end
```

## Para rodar os testes
`bundle exec rspec`

