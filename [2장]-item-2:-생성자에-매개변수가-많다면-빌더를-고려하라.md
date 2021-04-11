### 매개변수가 많은 경우 사용할 수 있는 생성 패턴들

- 점층적 생성자 패턴 (telescoping constructor pattern)

- 자바빈즈 패턴 (JavaBeans pattern)
  - setter로 도배
  - 객체 하나를 만들기 위해 메서드를 여러번 호출해야 하고, 객체가 완성되기 전까지는 일관성(consistency)이 무너져, 클래스를 불변([item 17: 변경 가능성을 최소화하라])으로 만들 수 없다.
  
- 빌더 패턴 (builder pattern)

  - 책에 나온 코드

    ```java
    class Main {
      public static void main(String[ ] args) {
        final NutritionFacts nutritionFacts = new NutritionFacts.Builder(100, 3)
          .calories(500)
          .sodium(10)
          .build();
      }
    }
    
    public class NutritionFacts {
      private final int servingSize;
      private final int servings;
      private final int calories;
      private final int fat;
      private final int sodium;
      private final int carbohydrate;
      
      public static class Builder {
        /* necessary data */
        private final int servingSize;
        private final int servings;
      
        /* optional data */
        private int calories = 0;
        private int fat = 0;
        private int sodium = 0;
        private int carbohydrate = 0;
    
        public Builder(int servingSize, int servings) {
          this.servingSize = servingSize;
          this.servings = servings;
        }
    
        public Builder calories(int calories) {
          this.calories = calories;
          return this;
        }
        
        public Builder fat(int fat) {
          this.fat = fat;
          return this;
        }
        
        public Builder sodium(int sodium) {
          this.sodium = sodium;
          return this;
        }
        
        public Builder carbohydrate(int carbohydrate) {
          this.carbohydrate = carbohydrate;
          return this;
        }
        
        public NutritionFacts build() {
          return new NutritionFacts(this);
        }
      }
      
      private NutritionFacts(Builder builder) {
        servingSize = builder.servingSize;
        servings = builder.servings;
        calories = builder.calories;
        fat = builder.fat;
        sodium = builder.sodium;
        carbohydrate = builder.carbohydrate;
      }
    }
    ```

  - Lombok이 자동 생성해주는 빌더 형태로 수정

    ```java
    class Main {
      public static void main(String[ ] args) {
        final NutritionFacts nutritionFacts = NutritionFacts.builder(100, 3)
          .calories(500)
          .sodium(10)
          .build();
      }
    }
    
    public class NutritionFacts {
      private final int servingSize;
      private final int servings;
      private final int calories;
      private final int fat;
      private final int sodium;
      private final int carbohydrate;
      
      public static class Builder {
        /* necessary data */
        private final int servingSize;
        private final int servings;
      
        /* optional data */
        private int calories = 0;
        private int fat = 0;
        private int sodium = 0;
        private int carbohydrate = 0;
    
        private Builder(int servingSize, int servings) { // item 4: 인스턴스화를 막기 위한 private 생성자
          this.servingSize = servingSize;
          this.servings = servings;
        }
    
        public Builder calories(int calories) {
          this.calories = calories;
          return this;
        }
        
        public Builder fat(int fat) {
          this.fat = fat;
          return this;
        }
        
        public Builder sodium(int sodium) {
          this.sodium = sodium;
          return this;
        }
        
        public Builder carbohydrate(int carbohydrate) {
          this.carbohydrate = carbohydrate;
          return this;
        }
        
        public NutritionFacts build() {
            return new NutritionFacts(this);
        }
      }
      
      public static Builder builder(int servingSize, int servings) { // item 1: 정적 팩터리 메서드
        return new Builder(servingSize, servings);
      }
      
      private NutritionFacts(Builder builder) {
        servingSize = builder.servingSize;
        servings = builder.servings;
        calories = builder.calories;
        fat = builder.fat;
        sodium = builder.sodium;
        carbohydrate = builder.carbohydrate;
      }
    }
    ```

### 계층적으로 설계된 클래스에서의 빌더 패턴 적용

- Lombok의 SuperBuilder가 이거인듯?

- 코드 예제

  ```java
  import java.util.EnumSet;
  import java.util.Set;
  import java.util.Objects;
  
  class Main {
    public static void main(String[ ] args) {
      final NyPizza nyPizza = NyPizza.builder(NyPizza.Size.MEDIUM)
          .addTopping(Pizza.Topping.HAM)
          .addTopping(Pizza.Topping.MUSHROOM)
          .build();
    }
  }
  
  public abstract class Pizza {
    public enum Topping { HAM, MUSHROOM, ONION, PEPPER, SAUSAGE }
    final Set<Topping> toppings;
  
    protected abstract static class Builder<T extends Builder<T>> {
      EnumSet<Topping> toppings = EnumSet.noneOf(Topping.class);
  
      public T addTopping(Topping topping) {
        toppings.add(Objects.requireNonNull(topping));
        return self();
      }
  
      abstract Pizza build();
  
      protected abstract T self();
    }
  
    protected Pizza(Builder<?> builder) {
      this.toppings = builder.toppings.clone();
    }
  }
  
  public class NyPizza extends Pizza {
    public enum Size { SMALL, MEDIUM, LARGE }
    private final Size size;
  
    public static class Builder extends Pizza.Builder<Builder> {
      private final Size size;
  
      private Builder(Size size) {
        this.size = size;
      }
  
      @Override
      public NyPizza build() {
        return new NyPizza(this);
      }
  
      @Override
      protected Builder self() {
        return this;
      }
    }
  
    public static Builder builder(Size size) {
      return new Builder(size);
    }
  
    private NyPizza(Builder builder) {
      super(builder);
      this.size = builder.size;
    }
  }
  ```

### 애매할 때

- 매개변수 4개 밑이면 빌더패턴이 특별히 장점이 없고, 괜히 빌더 코드만 장황하게 작성해야 한다.
  - (주 - 하지만 Lombok이 출동한다면 어떨까?)
- (저자 의견) API는 시간이 지날수록 매개변수가 많아지는 경향이 있으므로, 나중에 괜히 빌더패턴 도입해서 생성자 일일이 뜯어고치지 말고 처음부터 빌더 패턴 쓰는 게 낫다.
- 매개변수가 그냥 많아도 빌더패턴이 유리하고, conditional한 매개변수가 많다면 빌더패턴이 특히 더 유리하다.

