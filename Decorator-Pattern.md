
# 정의

: 객체에 추가적인 요건을 동적으로 첨가하는 패턴. 서브클래스를 만드는 것을 통해 기능을 유연하게 확장할 수 있는 방법을 제공.

예시 : Bevarage 추상 클래스를 상속한 모든 음료  



# 단점

- 모든 서브 클래스에서 cost()메소드를 구현해야 하는 단점이 존재
- 클래스의 개수가 폭발적으로 늘어남.




### 기본 클래스 Beverage의 각 음료에 우유/두유/모카/휘핑크림 등의 포함여부를 나타내는 인스턴스 변수 추가시..
- 각 서브 클래스에서 cost()메소드의 오버라이드는 동일.
- 첨가물 가격의 변경시 기존 코드 수정이 불가피
- 첨가물 종류 추가시 새로운 메소드 추가, 수퍼클래스의 cost()메소드도 변경 불가피. 
- 새로운 서브클래스에서 불필요한 첨가물에 대한 메소드가 상속받게 됨.




# 디자인 원칙 : OCP (Open-Closed Principle)

- 클래스는 확장에 대해서는 열려있어야 하지만, 코드 변경에 대해서는 닫혀있어야 한다.
=> 기존 코드는 건드리지 않은 채로 확장을 통해서 새로운 행동을 간단하게 추가할 수 있어야 함.



# decorator pattern 적용
: 데코레이터의 수퍼클래스는 자신이 장식하고 있는 객체의 수퍼클래스와 같다.
: 한 객체를 여러개의 데코레이터로 감쌀 수 있다.
: 데코레이터는 자신이 장식하고 있는 객체에게 어떤 행동을 위임하는 것 외에 원하는 추가적인 작업을 수행할 수 있다.
: 객체는 언제든지 감쌀 수 있기 때문에 실행중에 필요한 데코레이터를 마음대로 적용할 수 있다.

ex ) 특정 음료 start -> 첨가물로 음료를 “장식"

1. DarkRoast 객체 가져옴
2. Mocha 객체로 장식.
3. Whip 객체로 장식
4. cost() 메소드를 호출. 첨가물의 가격을 계산하는 일은 해당 객체들에게 위임.

- 1) 가장 바깥쪽에 있는 데코레이터인 whip의 cost()호출

- 2) whip에서는 mocha의 cost()메소드를 호출

- 3) mocha에서는 다시 darkRoast의 cost()호출

- 4) darkRoast에서 $0.99 리턴

- 5) 이를 받은 mocha에서 $0.2 ej해서 $1.19를 리턴

- 6) whip에서는 mocha로부터 받은 가격에  $0.1 더해서 최종적으로 $1.29리턴

//
//
//

## UML  요소 설명

**Component** 

- 직접 쓰이거나 데코레이터로 감싸져서 쓰일 수 있음.

**ConcreteComponent**
 
- 새로운 행동을 동적으로 추가함.

**Decorator** 

- 각 데코안에는 Component 객체가 들어있음. 구성요소에 대한 레퍼런스가 들어있는 인스턴스 변수 보유.

- 자신이 장식할 구성요소와 같은 인터페이스 / 추상 클래스를 구현

**ConcreteDecorator** 

- 그 객체가 장식하고 있는 것(Component 객체)을 위한 인스턴스 변수가 있음.

- 새로운 메소드 추가 가능. 

- Component의 상태를 확장가능.


#사용예제
###Step 1

- 우선 Beverage 추상클래스를 만들고, description 인스턴스 변수를 생성합니다. 
- cost()메소드는 서브클래스에서 구현하도록 추상메소드로 선언해줍니다.

	  package design.lecture.lec3.component;
	
	  public abstract class Beverage {
		  String description ="제목 없음";
	
	  	  public String getDescription() {
			  return description;
		  }
		  public abstract double cost();
	  }

###Step 2

- 첨가물을 나타내는 추상 클래스 (Decorator class)를 구현합니다.
- component인 Beverage객체가 들어갈 수 있어야 하므로 Beverage객체를 extends 
- 모든 첨가물 데코레이터에서 getDescription()메소드를 새로 구현하도록 할 계획. 
  (데코레이터 추가시마다 기존 ConcreteComponent에 열거하도록 하기 위해)

		package design.lecture.lec3.decorator;
		
		import design.lecture.lec3.component.Beverage;
		
		public abstract class CondimentDecorator extends Beverage {
			public abstract String getDescription();
		
		}



###Step 3

- Beverage Component를 상속받는 서브클래스 (ConcreteComponent)인  Espresso, HouseBlend, Decaf, DarkRoast를 정의합니다.

**Espresso**

		package design.lecture.lec3.component;
		
		public class Espresso extends Beverage {
			public Espresso(){
				description ="espresso";
			}
		
			@Override
			public double cost() {
				return 1.99;
			}
		}


**House Blend**

		package design.lecture.lec3.component;
		
		public class HouseBlend extends Beverage{
			public HouseBlend(){
				description = "house blend coffee";
			}
			@Override
			public double cost() {
				return 0.89;
			}
		}

**Decaf**

		package design.lecture.lec3.component;
		
		public class Decaf extends Beverage {
			public Decaf() {
				description="decaf coffee";
			}
			@Override
			public double cost() {
		
				return 0.9;
			}
		}

**DarkRoast**

		package design.lecture.lec3.component;
		
		public class DarkRoast extends Beverage {
			public DarkRoast(){
				description = "Dark Roast coffee";
			}
			@Override
			public double cost() {
		
				return 1.0;
			}
		
		}


###Step 4
- Component(Beverage)와 Component 구성요소 (HouseBlend 등), 데코레이터(CondimentDecorator)까지 만들었으므로, 
 이제 ConcreteDecorator 들을 만들어봅니다.
- Mocha, Soy, Whip을 만들도록 합니다.

**Mocha**

		package design.lecture.lec3.decorator;
		
		import design.lecture.lec3.component.Beverage;
		
		public class Mocha extends CondimentDecorator {
			Beverage beverage; //Beverage에 대한 레퍼런스. 감싸는 component를 저장하기 위한 인스턴스.
			public Mocha (Beverage beverage){	//component 설정을 위한 생성자. 
				this.beverage = beverage;
			}
			@Override
			public String getDescription() {
				return beverage.getDescription()+", mocha";
			}
		
			@Override
			public double cost() {
				return 0.20+beverage.cost();
			}
		
		}

**Soy**

		package design.lecture.lec3.decorator;
		
		import design.lecture.lec3.component.Beverage;
		
		public class Soy extends CondimentDecorator {
			Beverage beverage; //Beverage에 대한 레퍼런스. 감싸는 component를 저장하기 위한 인스턴스.
			public Soy (Beverage beverage){	//component 설정을 위한 생성자. 
				this.beverage = beverage;
			}
			@Override
			public String getDescription() {
				return beverage.getDescription()+", soy";
			}
		
			@Override
			public double cost() {
				return .17+beverage.cost();
			}
		}

**Whip**

		package design.lecture.lec3.decorator;
		
		import design.lecture.lec3.component.Beverage;
		
		public class Whip extends CondimentDecorator {
			Beverage beverage; //Beverage에 대한 레퍼런스. 감싸는 component를 저장하기 위한 인스턴스.
			public Whip (Beverage beverage){	//component 설정을 위한 생성자. 
				this.beverage = beverage;
			}
			@Override
			public String getDescription() {
				return beverage.getDescription()+", whip";
			}
		
			@Override
			public double cost() {
				return 0.10+beverage.cost();
			}
		}


**주문 확인을 위한 테스트 코드**

		package design.lecture.lec3.main;
		
		import design.lecture.lec3.component.Beverage;
		import design.lecture.lec3.component.DarkRoast;
		import design.lecture.lec3.component.Espresso;
		import design.lecture.lec3.component.HouseBlend;
		import design.lecture.lec3.decorator.Mocha;
		import design.lecture.lec3.decorator.Soy;
		import design.lecture.lec3.decorator.Whip;
		
		public class StarBuzzCoffee {
		
			public static void main(String[] args) {
		
				Beverage beverage = new Espresso();
				System.out.println(beverage.getDescription()+" $" +beverage.cost());
				
				Beverage beverage2 = new DarkRoast();
				beverage2 = new Mocha(beverage2);
				beverage2 = new Mocha(beverage2);
				beverage2 = new Whip(beverage2);
				System.out.println(beverage2.getDescription()+" $"+beverage2.cost());
				
				Beverage beverage3 = new HouseBlend();
				beverage3 = new Soy(beverage3);
				beverage3 = new Mocha(beverage3);
				beverage3 = new Whip(beverage3);
				System.out.println(beverage3.getDescription() +" $"+beverage3.cost());
						
			}
		}

**결과**

		espresso $1.99

		Dark Roast coffee, mocha, mocha, whip $1.5

		house blend coffee, soy, mocha, whip $1.36

