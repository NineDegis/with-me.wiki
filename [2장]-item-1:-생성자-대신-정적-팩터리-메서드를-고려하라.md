### 정적 팩터리 메서드

- 클래스의 인스턴스를 반환하는 static 메서드

  ```java
  /* 매개변수 b의 값에 따라서 호출할 때마다 Boolean 인스턴스를 찍어내는 공장 */
  public static Boolean valueOf(boolean b) {
    return b ? Boolean.TRUE : Boolean.FALSE;
  }
  ```

- `java.util.Collections`를 들여다보면 정적 팩터리 메서드가 천지삐까리다. (i.e. `emptyList`, `unmodifiableSet`, ...)

### 정적 팩터리 메서드의 장점

1. **이름을 가질 수 있다.**
   - 생성자의 이름은 클래스명을 무조건 따라가는 반면, 정적 팩터리 메서드는 쓰임새에 따라, 받는 파라미터에 따라 다른 이름을 부여할 수 있다.
2. **호출될 때마다 인스턴스를 새로 생성하지는 않아도 된다.**
   - 불변클래스를 미리 만들어놓고 재활용할 수 있다.
     - 위의 `Boolean.valueOf(boolean)` 메서드는 `Boolean` 객체를 추가로 생성하지 않고 static 변수인 `TRUE`와 `FALSE`의 주소만 리턴한다.
     - [item 17: 변경 가능성을 최소화하라] 연관
   - 생성 비용이 큰 객체가 자주 요구되는 상황에서 성능 향상을 꾀할 수 있다.
     - [Flyweight pattern] 연관
3. **반환 타입의 하위 타입 객체를 반환할 수 있는 능력이 있다.**
   - API를 만들 때 구현 클래스를 공개하지 않고 객체를 반환할 수 있다.
     - ex) `static Set java.util.Collections.unmodifiableSet(Set s)`
       - `Collections` 내부에는 `private class UnmodifiableSet` 클래스가 정의되어 있음.
       - `unmodifiableSet` 메서드는 `UnmodifiableSet` 클래스를 `Set` 타입으로 반환
       - 반환형은 `Set`이기 때문에 클라이언트는 `UnmodifiableSet` 클래스의 존재조차 모름.
       - 하지만 실제 반환된 객체는 하위 타입인 `UnmodifiableSet`이므로 반환받은 객체는 변환이 불가능.
     - 정적 팩터리 메서드 내부에서 이미 객체를 생성해서 완성본을 리턴하기 때문에 가능한 일.
   - "프로그래머가 API를 사용하기 위해 익혀야 하는 개념의 수와 난이도를 낮췄다."
4. **입력 매개변수에 따라 매번 다른 클래스의 객체를 반환할 수 있다.**
   - 반환 타입의 하위 타입이기만 하면 무엇이 반환되든 상관없다. (`Set`이기만 하면 `UnmodifiableSet`이든 `EmptySet`이든 상관 없다.)
   - 파라미터에 따라 다른 하위타입 객체를 리턴시킬 수 있다.
     - ex) OpenJDK의 EnumSet
       - 원소의 갯수가 64개 이하면 `RegularEnumSet extends EnumSet`을 반환.
       - 원소의 갯수가 65개 이상이면 `JumboEnumSet extends EnumSet`을 반환.
   - 심지어 다음 릴리스 때 지난 릴리스와 다른 하위타입 객체를 리턴해도 문제가 없다.
5. **정적 팩터리 메서드를 작성하는 시점에는 반환할 객체의 클래스가 존재하지 않아도 된다.** (아직 완벽히 이해 못 함.)
   - 서비스 제공자 프레임워크 (i.e. JDBC)
     - 서비스 인터페이스 (service interface)
       - ex) `Connection`
     - 제공자 등록 API (provider registration API)
       - ex) `DriverManager.registerDriver`
     - 서비스 접근 API (service access API)
       - ex) `DriverManager.getConnection`
   - 서비스 제공자 프레임워크를 쓰지 않으면 구현체를 인스턴스로 만들기 위해 리플렉션을 사용해야 한다.
   - 의존성주입 프레임워크는 서비스 제공자 프레임워크의 일종. ([item 5: 자원을 직접 명시하지 말고 의존 객체 주입을 사용하라])
   - 자바6부터 `java.util.ServiceLoader`라는 범용 서비스 제공자 프레임워크 제공. ([item 59: 라이브러리를 익히고 사용하라])
   - [Bridge pattern] 연관.

### 정적 팩터리 메서드의 단점

1. **정적 팩터리 메서드만 제공하면 하위 클래스를 만들 수 없다.**
   - 상속을 위해서는 생성자가 필수기 때문.
   - [item 18: 상속보다는 컴포지션을 사용하라]를 지키도록 유도하기 때문에 장점일 수 있음.
     - 불변 타입([item 17: 변경 가능성을 최소화하라])을 만들기 위해서는 지켜야 하는 제약.
2. **정적 팩터리 메서드는 프로그래머가 찾기 어렵다.**
   - 메서드 이름을 널리 알려진 규약을 따라 지어 문제를 완화할 수 있다.
     - `from`: 매개변수를 하나 받아서 해당 타입의 인스턴스를 반환. 형변환 메서드.
       - ex) `Date d = Date.from(instant)`
     - `of`: 여러 매개변수를 받아서 적합한 타입의 인스턴스를 반환. 집계 메서드.
       - ex) `Set<Rank> faceCards = EnumSet.of(JACK, QUEEN, KING);`
     - `valueOf`: `from`과 `of`의 더 자세한 버전
       - ex) `BigInteger prime = BigInteger.valueOf(Integer.MAX_VALUE);`
     - `instance` or `getInstance`: (매개변수를 받는다면) 매개변수로 명시한 인스턴스를 반환하지만, 같은 인스턴스임을 보장하지는 않는다. <- 뭔 소린지 모르겠음..;;
       - ex) `StackWalker luke = StackWalker.getInstance(options)`
     - `create` or `newInstance`: instance 혹은 getInstance와 같지만, 매번 새로운 인스턴스를 생성해 반환함을 보장한다. <- 얘도 잘 이해 안 감.
       - ex) `Object newArray = Array.newInstance(classObject, arrayLen);`
     - `getType`: `getInstance`와 같으나, 생성한 클래스가 아닌 다른 클래스에 팩터리 메서드를 정의할 때 쓴다. "Type"은 팩터리 메서드가 반환할 객체의 타입이다.
       - ex) `FileStore fs = Files.getFileStore(path);  // FileStore가 아니라 Files에 팩터리 메서드 구현` 
     - `newType`: `newInstance`와 같으나, 생성할 클래스가 아닌 다른 클래스에 팩터리 메서드를 정의할 때 쓴다. "Type"은 팩터리 메서드가 반환할 객체의 타입이다.
       - ex)  `BufferedReader br = Files.newBufferedReader(path);  // BufferedReader가 아니라 Files에 팩터리 메서드 구현` 
     - `type`: `getType`과 `newType`의 간결한 버전
       - ex) `List<Complaint> litany = Collections.list(legacyLitany);`

