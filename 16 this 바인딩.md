# this 바인딩

## this 바인딩

- this가 참조하는 것은 `함수가 호출되는 방식`에 따라 동적으로 바인딩된다.
1. 일반 함수 호출
    - 일반 함수로 호출될 때 this는 전역 객체를 가리킨다.
    - 브라우저에서는 `window`, node.js에서는 `global`을 가리킴
    
    ```jsx
    function showThis() {
      console.log(this);
    }
    showThis(); // window 또는 global
    ```
    
    - **전역 스코프가 아닌 함수 스코프를 가지는데 왜 전역 객체를 가리키는 거지?**
        - **`함수 스코프`와 `this 바인딩`은 서로 다른 개념이다**
        - **`함수 스코프`는 변수의 접근 범위를 결정하는 규칙인 반면, `this 바인딩`은 함수가 어떻게 호출되었는지에 따라 결정되는 `실행 컨텍스트`다.**
        - **함수 내부에서 `변수`를 찾을 때는 `스코프 체인`을 따라 찾게 되지만, `this`는 스코프 체인과 별개로 함수가 어떻게 호출되었는지에 따라 결정된다.**
2. 메서드 호출
    - **객체의 메서드로 호출될 때, this는 `해당 메서드를 소유한 객체`를 가리킨다.**
    
    ```jsx
    const obj = {
      name: '자바스크립트',
      showThis: function() {
        console.log(this.name);
      }
    };
    
    obj.showThis(); // 자바스크립트
    ```
    
3. 생성자 함수 호출
    - **`new` 키워드와 함께 호출되는 생성자 함수에서, this는 새로 생성되는 `인스턴스`를 가리킨다.**
    
    ```jsx
    function Person(name) {
      this.name = name;
    }
    const person = new Person('자바스크립트');
    console.log(person.name); // '자바스크립트'
    ```
    
4. 명시적 바인딩
    - **`call`, `apply`, `bind`와 같은 메서드로 this를 명시적으로 지정**
    
    ```jsx
    function showThis() {
      console.log(this.name);
    }
    showThis(); // undefined
    
    const obj = {
      name: '자바스크립트',
    }
    
    showThis.call(obj); // 자바스크립트
    ```
    
5. 화살표 함수
    
    ```jsx
    // 1. 일반 함수 표현식
    const add = function(a, b) {
        return a + b;
    };
    
    // 2. 화살표 함수
    const add = (a, b) => a + b; // 중괄호와 return 생략 가능!
    ```
    
    ```jsx
    const cat = {
    	name: 'Blue Steele',
    	color: 'grey',
    	breed: 'sctottish fold'.
    	meow() {
    		console.log(`${this.name} says MEOW);
    	}
    }
    
    cat.meow()  // 'Blue Steele says MEOW'
    const meow2 = cat.meow;
    meow2()     // 'says MEOW', 함수 코드만 변수에 저장됨.
    						// 여기서 this는 window를 가리킴
    						// 따라서 window.name = undefined 이므로 'says MEOW'라 출력
    ```
    
    - 화살표 함수는 자신만의 this를 갖지 않는다.
    - 따라서 화살표 함수는 생성자 함수로 사용할 수 없다.
    - 화살표 함수 내의 this는, 화살표 함수가 정의된 시점에서 상위 실행 컨텍스트의 this를 가리킨다.
    
    ```jsx
    const arrowShowThis = () => {
      console.log(this);
    }
    arrowShowThis(); // window 또는 global
    ```
    
    - 위 함수는 전역 스코프에서 정의되었다. 화살표 함수의 상위 실행 컨텍스트는 전역 실행 컨텍스트이므로 this는 전역 객체를 가리킴
    
    ```jsx
    const obj = {
      arrowShowThis: () => {
        console.log(this);
      },
      showThis() {
        console.log(this);
      }
    };
    
    obj.arrowShowThis(); // window 또는 global
    obj.showThis(); // obj
    ```
    
    - 화살표 함수 또한 객체의 메서드로 할당되지만, 객체 리터럴이 평가되는 스코프는 전역 스코프이다. 따라서 `arrowShowThis` 내의 this는 `전역 전체`를 가리킨다.