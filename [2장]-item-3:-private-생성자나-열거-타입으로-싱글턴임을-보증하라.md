### 싱글턴 (책에 없는 내용)

- 장점 (사용하는 이유)
  - 메모리 낭비를 방지한다. (한 번 만든 인스턴스를 끝까지 재사용한다.)
  - 다른 인스턴스가 데이터에 접근하기 쉽다. ex) Database Connection Pool
  - 인스턴스가 1개임이 절대적으로 보장된다. (사실 `AccessibleObject.setAccessible` 사용시 private 생성자를 호출할 수 있으므로 완벽히 보장되지는 않는다.)
- 단점 (사용할 때 주의할 사항)
  - 너무 높은 결합도가 생기면 OCP에 위배되고, 테스트하기도 어려워진다.
  - 동기화처리가 없을 경우, 멀티스레드 환경에서 인스턴스가 2개 이상 생성될 수도 있다.

### 싱글턴 레시피 1 - `public static final`

```java
public class Elvis {
  public static final Elvis INSTANCE = new Elvis(); // 걍 전역상수로 하나 선언한다.
  private Elvis() { ... } // 생성자는 private으로만 만든다.
  ...
}
```

- 의도가 명확하고 간결하다.

### 싱글턴 레시피 2 - 정적 팩터리

```java
public class Elvis {
  private static final Elvis INSTANCE = new Elvis(); // private static 상수. 내부에서만 접근 가능하다.
  private Elvis() { .. } // 생성자는 private으로만 만든다.
  public static Elvis getInstance() { return INSTANCE; } // 정적 팩터리 메서드를 통해서만 외부에 Elvis 인스턴스를 준다.
  ...
}
```

- 추후에 잠수함 패치로 Elvis가 싱글톤이 아니게 바꾸더라도 아무 문제가 없다.

- `getInstance`가 제네릭 싱글턴 팩터리가 될 수 있다.

  - 이런 형태가 되지 않을까... // **아래 코드 컴파일되지 않음. 제네릭에 대한 공부가 더 필요함, 충분히 이해했는데도 모르겠으면 item 30 정독해 볼 것.**

    ```java
    import java.lang.StringBuilder;
    
    class Playground {
      public static void main(String[ ] args) {
        final Rapper<Trap> dok2 = Rapper.getInstance();
        final Rapper<BoomBap> eSens = Rapper.getInstance();
        dok2.spitRap();
        eSens.spitRap();
      }
    }
    
    public interface HiphopGenre {
      String getBaseRhythm();
    }
    
    public class Trap implements HiphopGenre {
      @Override
      public String getBaseRhythm() { return "doom doom"; }
    }
    
    public class BoomBap implements HiphopGenre {
      @Override
      public String getBaseRhythm() { return "쿵치타치"; }
    }
    
    public abstract class Rapper<T extends HiphopGenre> {
      private static final Rapper INSTANCE = new Rapper(genre);
      private static final T genre;
      
      private Rapper(T genre) {
          this.genre = genre;
      }
      
      public static <T> Rapper<T> getInstance() {
          return (Rapper<T>) INSTANCE;
      }
    
      protected abstract String getBaseRhythm();
    
      public String spitRap(final String verse) {
        return getBaseRhythm() + " " + verse;
      }
    }
    ```

### 싱글턴 레시피 3 - 열거 타입

```java
public enum Elvis {
  INSTANCE;
  
  ...
}
```

- 대부분 상황에서는 원소 1개짜리 Enum을 만드는게 싱글턴을 만드는 최선의 방법 - 그 어떤 상황에서도 제 2의 인스턴스가 생기는 불상사가 없다.
- Enum은 상속이 불가능하기 때문에 상속이 필요한 상황에서는 사용 불가.
  - 단, 인터페이스의 구현은 가능함.