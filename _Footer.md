## 9.2 문제점
부동한 형태의 기능을 호출하는 프로그램에서 기능을 다른형태로 변경하거나 새로운 기능을 추가하고자 할 때, 기존 클래스의 코드를 수정이 필요함으로 OCP(Open-Closed Principle, 개방폐쇄원칙) 에 위배됨

## 9.3 해결책
공통기능을 실현하는 클래스를 그대로 재사용 할수 있도록 공통기능을 상위 인터페이스로 일반화 하고 통보대상인 객체를 참조하는 것으로 관리

## 9.4 옵서버 패턴
행위패턴의 일종으로 한 객체의 상태 변화에 따라 다른 객체의 상태도 연동되도록 일대다 객체 의존 관계를 구성 하는 패턴
데이터의 변경이 발생했을 경우 상대 클래스나 객체에 의존하지 않으면서 데이터 변경을 통보하고자 할 때 유용하다.

* Observer : 데이터의 변경을 통보 받는 인터페이스 
(Subject에서는 Observer 인터페이스의 update 메서드를 호출함으로써 ConcreteSubject의 데이터 변경을 ConcreteObserver에게 통보한다)
* Subject  : ConcreteObserver 객체를 관리하는 요소
(Observer 인터페이스를 참조해서 ConcreteObserver를 관리하므로 ConcreteObserver의 변화에 독립적일 수 있다.)
* ConcreteSubject: 변경 관리 대상이 되는 데이터가 있는 클래스_통보하는 클래스
(setState 메서드로 자신의 데이터인 subjectState를 변경하고 Subject의 notifyObservers 메서드를 호출해서 ConcreteObserver 객체에 변경을 통보한다.)
* ConcreteObserver: ConcreteSubject의 변경을 통보받는 클래스
(Observer 인터페이스의 update 메서드를 구현함으로써 변경을 통보받고 변경된 데이터는 ConcreteSubject의 getState 메서드를 호출함으로써 변경을 조회한다.)

![](https://i.stack.imgur.com/TeMye.png)

