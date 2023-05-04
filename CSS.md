# CSS's do

- pointing to some tag of html and it's called `selector`
    - this tag color should be green!
    - this tag font size should be 25px!


- Flexbox
    - Flexbox는 자식 tag가 아닌 부모 tag에게 선언하면 된다. (ex, <body> tag)
    - 주축(main axis)과 교차축(cross axis)가 있는데, 주축은 가로를 의미하고 교차축은 세로를 의미한다(기본값).
        - justify-content는 주축이고, align-items는 교차축을 의미한다(각 축의 가로세 로가 바뀔 수 있음).
        ```
        body {
              margin: 20px;
              display: flex;
              justify-content: space-evenly;
              align-items: center; 
              height: 100vh;
            }
        ```
            
            - 주축과 보조축을 서로 바꾸려면 아래와 같이 flex-direction을 설정해주면 됨 (기본값으로 row임)
            - `flex-direction: column;`
    - 위 코드처럼, body에 hight값이 없다면, 높이를 선언해주지 않았기 때문에 box와 body의 높이가 동일해서 움직임이 없다
    - 100vh에서 vh라는 단위는 현재 보여지고 있는 화면의 최고 높이를 의미한다 (maximum hight)