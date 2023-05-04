`div` mean is division (분할, 구분, 경계선).

div 태그 없이 사용하게 되면, 가로로 죽~ 나열 되지만 div 태그로 감싸게 되면 세로로 나열됨

```
<!DOCTYPE html>
<html lang="ko">
  <head>
    <title>Home - My first website.</title>
  </head>
  <body>
    <form>
      <div>
        <label for="website">Website</label>
      </div>
      <div>
        <input id="website" type="url" placeholder="URL" required />
      </div>
      <div>
        <input type="submit" value="Go!" />
      </div>
    </form>
  </body>
</html>

```