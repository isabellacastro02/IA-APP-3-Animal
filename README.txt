Isabella Castro 


1- O que foi implementado

Eu implementei dois arquivos principais no projeto, o FurColor.java (enum) e o Cat.java (classe).
O objetivo foi praticar a criação de enums, herança, sobrescrita e sobrecarga de métodos em Java.


2- Enum FurColor

O enum FurColor foi criado seguindo o modelo do enum TrainingLevel. 

Ele possui dois atributos privados e finais:
  -code (int)
  -displayName (String)

Sete constantes representando as cores:
  -BLACK
  -WHITE
  -ORANGE_TABBY
  -GRAY
  -BROWN
  -CALICO
  -SPOTTED

Também implementei:
 - Construtor do enum
 - Métodos getters (getCode e getDisplayName)
 - Método estático fromCode(int code)

O método fromCode percorre todas as constantes do enum e retorna a cor correspondente ao código informado. Caso o código não exista, uma IllegalArgumentException é lançada.


3- Classe Cat

A classe Cat foi criada herdando da classe abstrata Animal. 

Ela possui os seguintes atributos:
 - lives
 - furColor
 - isIndoor
 - favoriteFood
 - purringFrequency
 - isNeutered

No construtor, utilizei super() para inicializar os atributos herdados.

As decisões tomadas foram:
  -A velocidade do gato foi definida como 30 km/h
  -Se isIndoor for true, o habitat é DOMESTIC e isWild é false
  -Se isIndoor for false, o habitat é WILD_FOREST e isWild é true
  -O número inicial de vidas foi definido como 7


4- Métodos implementados

Foram sobrescritos (override):
  -makeSound()
  -sleep()
  -displayInfo()

Foram sobrecarregados (overload):
  -move(int distance, int speed)
  -move(int distance, String target)

Também implementei:
  -purr()
  -loseLife()
  -Getters para todos os atributos


5- Testes realizados

Eu criei um objeto Cat no arquivo Main.java e realizei testes executando os métodos da classe.

Os testes incluíram:
  -Verificação da exibição dos dados com displayInfo()
  -Teste dos métodos makeSound(), sleep() e purr()
  -Teste dos métodos move() com sobrecarga
  -Verificação da diminuição das vidas com loseLife()
  -Garantia de que as vidas não ficam negativas
  -Teste do método FurColor.fromCode() com os códigos 1 e 7, retornando corretamente Black e Spotted


6- Conclusão

Com essa atividade, consegui praticar conceitos importantes como herança, enums, encapsulamento, sobrescrita e sobrecarga de métodos, construtores getters.
