# 정의
- 특정 클래스에 대해 인스턴스가 하나뿐인 특별한 객체를 만들 수 있게 해 주는 패턴. **프로그램 수행 결과의 일관성을 유지하기 위함**.
- 특정 클래스의 인스턴스가 하나만 생성되고, 어디서든지 그 인스턴스에 접근할 수 있도록 하기 위한 패턴.

### 사용 예

 : Thread Pool, cache, 대화상자, 사용자 설정, 레지스트리 설정 처리 객체, 로그 기록용 객체 등 두 개 이상 만들면 프로그램 오작동, 자원낭비가 염려되는 상황에서 사용. 

# 전역변수의 단점

: 전역변수에 객체 대입 시 application 시작시 객체 생성됨. (JVM 등에서는 나중에 생성되기도 함) 
: 그런데 사용 이전에 자원만 많이 차지하는 상황이 발생할 수 있음.

=> 싱글턴 패턴시 필요한 때만 객체 생성함. 

If.. public 클래스로 선언하지 않은 클래스는 ?

- 같은 패키지 안에 있는 클래스에서만 인스턴스를 만들 수 있음. (But, 여전히 2개 이상 만들수 있음)


# 고전적인 싱글턴 패턴 구현법
- 생성자를 **private**으로 선언!

      public class Singleton {
          private static singleton uniqueInstance;
          //etc instance
     
          private Singleton( ){ }
          public static Singleton getInstance( ){ 
                  if(uniqueInstance==null) {
                          uniqueInstance = new Singleton( );
                  }
                  return uniqueInstance;
          }
          //etc method
      }

###초콜릿 공장 예시

	package design.lecture.lec5.chocolateFactory;
	
	public class ChocolateBoiler {
		private boolean empty;
		private boolean boiled;
		
		public ChocolateBoiler() {
			this.empty= true;
			this.boiled=false;
		}
		//보일러가 비어있을때만 재료를 넣음. 
		//원료 가득 채우면 false로 플래그 변
		public void fill() {
			if(isEmpty()){
				this.empty = false;
				this.boiled = false;
			}
		}
		//보일러가 가득 차있고, 다 끓여진 상태에서만 다음단계로 넘어간다.
		//보일러 비우면 다시 플래그 true로 변경 
		public void drain() {
			if(!isEmpty() && isBoiled()) {
				empty = true;
			}
		}
		//보일러가 가득 차있고,아직 끓지 않은 상태에서만 초콜릿과 우유 혼합재료를 끓임
		//재료 다 끓으면 플래그를 true로 변경. 
		public void boil() {
			if(!isEmpty() && !isBoiled()) {
				boiled = true;
			}
		}
		
		public boolean isEmpty() {
			return empty;
		}
		
		public boolean isBoiled() {
			return boiled;
		}
	}

**두 개 이상의 ChocolateBoiler 인스턴스가 따로 돌아가게 되면 예기치 못한 문제가 발생할 수 있다.**
**따라서 다음과 같이 싱글턴 패턴으로 변경한다.**

	package design.lecture.lec5.chocolateFactory;
	
	public class SingletonChocolateBoiler {
		private boolean empty;
		private boolean boiled;
		private static SingletonChocolateBoiler uniqueInstance;
		
		private SingletonChocolateBoiler(){
			this.empty = true;
			this.boiled = false;
		}
		
		public static SingletonChocolateBoiler getInstance(){
			if(uniqueInstance==null){
				uniqueInstance = new SingletonChocolateBoiler();
			}
			return uniqueInstance;
		}
		//이하 동일 
		public void fill() {
			if(isEmpty()){
				this.empty = false;
				this.boiled = false;
			}
		}
	
		public void drain() {
			if(!isEmpty() && isBoiled()) {
				empty = true;
			}
		}
		
		public void boil() {
			if(!isEmpty() && !isBoiled()) {
				boiled = true;
			}
		}
		
		public boolean isEmpty() {
			return empty;
		}
		
		public boolean isBoiled() {
			return boiled;
		}
	}

**But, 고전적인 싱글턴 패턴 코드는 Multi Thread에서 문제를 야기할 수 있다.**

	1번 Thread                         	2번 Thread                 	    uniqueInstance값
     public static SingletonChocolateBoiler 						null				
	   getInstance(){
	
		                               public static SingletonChocolateBoiler 	null
		                                    getInstance(){
     if(uniqueInstance==null){	                               
					       if(uniqueInstance==null){	        null
											  
	uniqueInstance = 			                                        Object1										
		new SingletonChocolateBoiler();			 
	return uniqueInstance;								Object1
	
						uniqueInstance =		        Object2													
                                                        new SingletonChocolateBoiler();
						return uniqueInstance;			Object2


