##요소 찾기 : DOM query

    - 요소를 선택할 때는 태그이름, 클래스이름, id, name 등을 사용할 수 있음
    - 어떤 요소를 id 선택자로 찾으려면 document.getElementById를 사용
    - 하나의 요소를 class 선택자(태그명.클래스명)로 찾으려면 document.querySelector를 사용, 찾은 요소가 복수여도 하나만 선택

```javascript
      <div>
      <p id="one" class="first">시간은 금이라구 친구</p>
       <p id="two" class="first">별의 영역이 광활하다는 건 놀라운 것이 아니다.</p>
       <p id="three" class="third">어디서도 보지 못했던, 아무도 경험하지 못했던 완전히 새로운 게임</p>
      </div>

      // one
      const one = document.getElementById('one');
      one.style.color = 'red';

      // two
      const two = document.getElementById("two");
      two.style.fontWeight = "bold";

      // three
      const three = document.getElementById("three");
      three.style.backgroundColor = "black";
      three.style.color = "yellow";

```