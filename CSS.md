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