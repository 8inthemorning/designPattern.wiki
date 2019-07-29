## 데커레이터 패턴
객체의 결합 을 통해 기능을 동적으로 유연하게 확장 할 수 있게 해주는 패턴

* 기본 기능에 추가할 수 있는 기능의 종류가 많은 경우에 각 추가 기능을 Decorator 클래스로 정의 한 후 필요한 Decorator 객체를 조합함으로써 추가 기능의 조합을 설계 하는 방식
* 기본 기능에 추가할 수 있는 많은 종류의 부가 기능에서 파생되는 다양한 조합을 동적으로 구현할 수 있는 패턴

## 데커레이터 패턴 구조 
![데커레이터구조](https://gmlwjd9405.github.io/images/design-pattern-decorator/decorator-pattern.png)
#### Component
* 기본 기능을 뜻하는 ConcreteComponent와 추가 기능을 뜻하는 Decorator의 공통 기능을 정의
* 클라이언트는 Component를 통해 실제 객체를 사용함

#### ConcreteComponent
* 클라이언트는 Component를 통해 실제 객체를 사용함

#### Decprator
* 많은 수가 존재하는 구체적인 Decorator의 공통 기능을 제공

#### ConcreteDecoratorA, ConcreteDecoratorB
* Decorator의 하위 클래스로 기본 기능에 추가되는 개별적인 기능을 뜻함
* ConcreteDecorator 클래스는 ConcreteComponent 객체에 대한 참조가 필요한데, 이는 Decorator 클래스에서 Component 클래스로의 ‘합성(composition) 관계’를 통해 표현됨

## 예시
![예시](https://gmlwjd9405.github.io/images/design-pattern-decorator/decorator-solution2.png)

* 도로를 표시하는 기본 기능만 필요한 경우 RoadDisplay 객체를 이용한다

* 차선을 표시하는 추가 기능도 필요한 경우 RoadDisplay 객체와 LaneDecorator 객체를 이용한다.

* 이렇게 Decorator 패턴을 이용하면 추가 기능 조합별로 별도의 클래스를 구현하는 대신 각 추가 기능에 해당하는 클래스의 객체를 조합해 추가 기능의 조합을 구현할 수 있게 된다.
