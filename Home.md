# Primeiro projeto exemplo de TDD da disciplina de Teste de Software


Ciclo de um projeto: entender (wiki), planejar(wiki e código-fonte), construir (código-fonte) e validar (executar código-fonte).


## Entender

[[images/analise.jpeg]]


## Planejar

**Triangulo [nome] ponto_a ponto_b ponto_c**

Considerando os 3 pontos do triângulo, é possível verificar calculando a determinante conforme http://brasilescola.uol.com.br/matematica/condicao-alinhamento-tres-pontos-utilizando-determinantes.htm

__Estratégia botton-up de TDD__
- [X] Criar o teste da classe Triangulo.js método construtor
- [ ] Criar o teste do WebService para ligar a UI

**Triangulo [nome] ponto_a linha_a angulo_b linha_b angulo_c linha_c**

__Estratégia top-down de TDD__
- [ ] Criar o teste do WebService para ligar a UI
- [ ] Criar o teste da classe TrianguloHelper.js método converter dados em pontos


## Construir

**Triangulo [nome] ponto_a ponto_b ponto_c**

- [X] Criar o teste da classe Triangulo.js método construtor
- [ ] Criar o teste do WebService para ligar a UI

**Triangulo [nome] ponto_a linha_a angulo_b linha_b angulo_c linha_c**

- [ ] Criar o teste do WebService para ligar a UI
- [ ] Criar o teste da classe TrianguloHelper.js método converter dados em pontos


## Validar


# Ferramentas de software

- **Documentação**
  - Github + Wiki em Markdown [sintaxe](https://en.support.wordpress.com/markdown-quick-reference/ "sintaxe")
- **Linguagem**
  - Javascript com [Node.js](https://nodejs.org) versão 7.2.1
- **Gerenciador de pacotes**
  - NPM versão 3.10.9 (instalado junto ao node.js)
- **Frameworks de testes**
  - [Mocha](https://mochajs.org/) versão 3 ``npm install mocha --save``
  - [Should](https://shouldjs.github.io) versão 11 ``npm install should --save``
  - [JSmockito](http://jsmockito.org)
- **Editor de código-fonte** e/ou **IDE**
  - [Atom](https://atom.io)
  - [Eclipse](https://www.eclipse.org)
  - [Netbeans](http://netbeans.org)
  - [IntelliJ IDEA](https://www.jetbrains.com/idea/)
