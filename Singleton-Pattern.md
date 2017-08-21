# 정의
- 특정 클래스에 대해 인스턴스가 하나뿐인 특별한 객체를 만들 수 있게 해 주는 패턴. **프로그램 수행 결과의 일관성을 유지하기 위함**.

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