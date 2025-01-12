### TODO

- [ ] 위키 개선하기
  - [x] 위키에 일자별 작업 문서 정리하기
  - [x] 일자별 작업 문서 등록 자동화하기
    -  사이드바 혹은 캘린더뷰에 등록하게 자동화하기
  - [ ] 사이드바에 기술 포스트 & 작업 문서 정리하기
- [ ] 기존 포스트 정리하기
  - [ ] JPA Audit 포스트 분리하기
  - [ ] API 명세서 내용 개선하기
    - API 호출 시 실패했을 때 책임을 명확하게 나눠야 한다
      - HTTP 프로토콜 연결에 실패했는지?
      - 서버 내부의 문제 때문에 작업이 실패했는지?
      - 제약 사항을 따르지 못해 작업이 실패했는지?
- [ ] 새로운 포스트 작성하기



# 작업 내용

## Github Wiki 개선하기

### Github Wiki 이전에 대한 고민

문서를 어떻게 관리해야 하는지 고민이 있었다. 위키에 기술 문서를 올리고는 있었는데, typora로 작성한 문서와 마크다운 형식이 맞지 않은지 문단 간격이 너무 좁아졌다. 그래서 아래와 같은 방법을 생각했다.

- **문서를 `docs/` 폴더로 이관하기:** Github Page로 호스팅하면 편하고, 로컬로 클론해서 손쉽게 작업할 수 있다. 
  - 하지만, 저장소에 코드와 문서가 섞이게 되고, 호스팅을 위한 기술이 `docs/` 폴더에 올라가는게 싫었다.
- **외부 라이브러리 사용하기:** Gitbook 등을 사용해 `docs/` 폴더에 있는 문서들을 손쉽게 호스팅하려고 했다.
  - GItBook에서 OpenAPI Json 파일을 읽어 API 명세를 자동으로 통합화할 수 있다고 한다.
  - 하지만, OpenAPI Json 파일을 읽을 수는 있어도 블록 당 API 엔드포인트 하나밖에 표현하지 못한다.
  - 또, 문서 확인을 위해 외부 사이트에 들어가야 한다. 학습 및 포폴용 프로젝트임을 감안한다면, 보는 사람 입장에서 불편하다고 생각한다.



그러므로, **기존 Github Wiki를 그대로 사용하기로 했다.**

- 찾아보니까, Wiki는 내 레파지토리의 하위 레포로 동작한다. `~.wiki.git` 으로 클론해 로컬에서 사용할 수 있다. typora에서 이미지 업로드가 힘들었었는데, `img/` 폴더 등으로 바로 올릴 수 있는게 장점이다.
- 마크다운 렌더링이 제대로 안된다는 것은 내가 마크다운 문법을 잘 모르는 것이다. 간격에 대한 부분을 잘 찾와봐서 해결해보자.



### 위키에 일자별 작업 문서 정리하기

![image-20250112115502677](assets/image-20250112115502677.png)

먼저 사이드바에 기술 포스트를 정리해보자. typora로 이미지를 정리하기 위해  `./assets` 경로로 복사하게끔 만들어 놨다. 이제 Github에 붙여 넣지 않아도 간편하게 이미지를 삽입할 수 있다.



이전의 작업 문서들을 모두 `works/` 폴더로 이동하자. 이제 어떻게 이 문서를 보여줄 것인가 한번 생각해보자.

1. **위키 홈페이지에 캘린더 뷰로 만들기:** 확인하기에 좋겠지만 만들기에 너무 시간이 오래 걸리고 복잡하다. 
2. **사이드바에 올리기**: 기술 문서와 작업 문서가 섞이게 되고, 사용자가 보기 힘들다.



```html
<h1> 🦷 Test1 </h1>
    <ul>
        <li><a href="https://github.com/rbgus2002/be-was/wiki/test"> 🦗 테스트1</a> </li>
        <li><a href="https://github.com/rbgus2002/be-was/wiki/test"> 🍺 테스트2</a> </li>
        <li><a href="https://github.com/rbgus2002/be-was/wiki/test"> 🪖 테스트3</a> </li>
        <li><a href="https://github.com/rbgus2002/be-was/wiki/test"> 🐜 테스트4</a> </li>
        <li><a href="https://github.com/rbgus2002/be-was/wiki/test"> 🌚 테스트5</a> </li>
        <li><a href="https://github.com/rbgus2002/be-was/wiki/test"> 🌊 테스트6</a> </li>
    </ul>

<h1> 🤡 Test2 </h1>
    <details>
        <summary>
            🤖 토글~
        </summary>
        <ul>
            <li><a href="https://lucas.codesquad.kr/main/">토글 tmp</a></li>
        </ul>
    </details>
```

그러므로 사이드바에 올리되, 사용자가 보기 좋게 계층적 구조로 처리해야 한다. 사이드바를 꾸미기 위해서 `_Sidebar.md` 파일에 HTML 혹은 마크다운을 올려야 한다.



> https://dmansp.tistory.com/70



```html
<h2>작업 목록</h2>
<details>
    <summary><b>2025년 01월</b></summary>
    <ul>
        <li><a href="works/250112">[250112] Github Wiki 정리하기</a></li>
    </ul>
</details>
```

일단 샘플로 위와 같이 작성해서 PUSH 해보자.



![image-20250112122047175](assets/image-20250112122047175.png)

잘 지정되지 않는다. 아마 상대 경로를 사용하지 못하는 것이다.



```markdown
<h2>작업 목록</h2>
<details>
<summary><b>2025년 01월</b></summary>
<div markdown="1">
- [[(250112) Github Wiki 정리하기|works/250112]]
</div>
</details>
```



![image-20250112122546279](assets/image-20250112122546279.png)

MediaWiki 문법으로 `[[nameofwikipage|Link Text]]` 를 사용할 수 있다고 한다. 이를 위해선 HTML 태그 안에 마크다운 문법을 사용해야 하는데, `<div markdown="1">` 을 사용할 수 있다.

- 위와 같이 작성했는데, 일단 로컬에서는 잘 안된다.



> https://velog.io/@shyuuuuni/Github-Wiki-%EC%BB%A4%EC%8A%A4%ED%85%80-%ED%95%98%EA%B8%B0



![image-20250112123117545](assets/image-20250112123117545.png)

아, 확인해 보니 하위 폴더를 wiki에서 인식할 수 없다는 것을 알았다. 그냥 `src="250112"` 를 지정하니 정상 작동했다. 이제 다시 `works/` 폴더에 옮긴 후 정상 작동하는지 확인했다.

- 추후 자동화를 위해서 `works/` 하위 폴더에 있는 문서는 별도 탭으로 분류한다던지 하는 식으로 활용 가능하다.



![image-20250112123801612](assets/image-20250112123801612.png)

잘 이동되기는 하는데, 이미지 상대 경로가 깨진다. 그러므로 루트 디렉토리로 다시 이동해야 한다. 이름을 사용해 자동화를 지정할 수 있는지 확인해보자.

- 역시 경로 문제가 맞았다. 루트 디렉토리로 옮기니 정상 작동한다.



### 일자별 작업 문서 등록 자동화하기



![image-20250112124912741](assets/image-20250112124912741.png)



이를 어떻게 구현할 수 있을까? 먼저 Github Wiki도 Actions를 지정할 수 있는지부터 알아야 할 것이다. 다행이도 메인 레파지토리에서 `gollum` 이라는 이벤트를 캡처할 수 있다.



> https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#gollum



이렇게 수동으로 올리면 귀찮고, 귀찮으면 올려놓고 안하게 되니 자동화를 해야한다. (나라는 사람이 그렇다) 기술 문서는 수동으로 작성하면 될 것 같고, 작업 문서는 매일 올리니 이것만 자동화하자.



먼저 요구 사항을 산출해보자

- 작업 문서는 `yymmdd` 이름을 기준으로 `yyyy년 mm월` 그룹 하위에 속해야 한다.
- 작업 문서의 이름을 별도로 지정할 수 있어야 한다. `works/yymmdd/name`  등으로 계층 구조로 나눌 수 있다.



즉, 요구 사항을 정리해 본 것은 아래와 같다.

- 구분자(/) 를 기반으로 이름의 계층 구조를 검사할 수 있어야 한다.

- 계층 구조를 기반으로 HTML 태그를 알맞게 생성할 수 있어야 한다.



```json
{
    "works": [
        {
            "src": "250112_Github-Wiki-개선-&-자동화하기",
            "name": "[250112] Github Wiki 개선 & 자동화하기"
        },
        {
            "src": "250110_AOP-대상을-인터페이스로-얻기,-생성자에-AOP-적용하기",
            "name": "[250110] AOP 대상을 인터페이스로 얻기, 생성자에 AOP 적용하기"
        }
    ],
}
```

샘플 구조를 작성해 봤다.

- 계층 구조를 표현하는데 `/` 는 URL과 충돌할 것 같아서 `_` 로 변경하였다.
- works 의 `date` 필드는 다른 객체의 `order` 와 용도가 같아 통합했다. `yymmdd` 형식만 맞으면 정수로 비교해 큰 숫자를 아래로 정렬할 수 있다.



자동화 코드는 자바스크립트로 작성하는 것이 낫다. 자바는 환경 실행하는데도 오래 걸리고, JS가 HTML 만들기에도 최적화된 구조이다.



![image-20250112131714823](assets/image-20250112131714823.png)

JS 코드를 실행할 때 CLI 매개 변수로 스캔할 폴더를 지정한다. 이는 `process-argv` 로 가져올 수 있다. 콘솔을 찍어 보니 3번째 인수를 캡쳐하면 된다.



```js
const path = process.argv[2];

if (path == undefined || path == '') {
  throw new Error('경로를 지정하지 않았습니다.');
}
```

위와 같이 path를 받고, 없으면 에외 처리하도록 구성했다.



> https://chashtag.tistory.com/entry/Nodejs-Command-Line-%EC%8B%9C%EC%9E%91-%EC%8B%9C-%EC%9D%B8%EC%9E%90-%EC%A0%84%EB%8B%AC%ED%95%98%EA%B8%B0-Arguments
>
> https://velog.io/@hannabananah/JavaScript-Node.js-%EC%A6%89%EC%8B%9C-%EC%A2%85%EB%A3%8C%ED%95%98%EA%B8%B0



```javascript
function parseFileName(fileName) {
  
  const tokens = fileName.split('_');

  // 형식에 맞지 않은 파일은 null을 반환한다.
  if (tokens == undefined || tokens.length != 2) {
    return null;
  }

  const date = parseInt(tokens[0]);

  // yymmdd 형식이 아닌 경우 null을 반환한다.
  if (date == NaN) {
    return null;
  }

  const name = `[${tokens[0]}] ${tokens[1].replace('-', '')}`;

  return { 'date': date, 'name': name };
}

```



이제 JS에서 파일 목록을 읽어 치환하는 함수를 개발해보자. 먼저 계층 구조는 고려하지 않고 맨 첫번째만 파싱하는 함수를 구현하였다.

- 문자를 숫자로 변환하기 위해 `parseInt` 를 사용했다.  `Number` 는 소수점 뒤도 변환하고, 문자가 섞인 경우 `NaN` 을 반환하기 때문이다. 그러므로 변환 후 `NaN` 인지 검사했다.

  > https://velog.io/@lifefm_j/JavaScript-%EB%AC%B8%EC%9E%90%EC%97%B4%EC%9D%84-%EC%88%AB%EC%9E%90%EB%A1%9C-%EB%B3%80%ED%99%98%ED%95%98%EA%B8%B0-Number%EC%99%80-parseInt%EC%9D%98-%EC%B0%A8%EC%9D%B4

- `date` 필드는 향후 정렬 기준으로 사용할 것이다.



```javascript
(async function () {

  fs.readdir(path, function(err, files) {

    if (err != undefined) {
      throw err;
    }

    for (const fileName of files) {
      console.log(parseFileName(fileName));
    }

  });

})();
```



배열 값에 접근하기 위해 `for of`문을 사용했다. `for..in` 문은 객체의 속성에 접근하기 때문에, 배열은 `index` 를 반환한다. 



> https://velog.io/@reasonz/2022.04.10-%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EB%B0%98%EB%B3%B5%EB%AC%B8-for-for-in-for-of-forEach-while%EB%AC%B8



```javascript
function parseFileName(fileName) {
  
  ...
  
  const date = parseInt(tokens[0]);

  // yymmdd 형식이 아닌 경우 null을 반환한다.
  if (isNaN(date)) {
    return null;
  }

  const name = `[${tokens[0]}] ${tokens[1].replace('-', '')}`;

  return { 'src': fileName, 'date': date, 'name': name };
}

```

![image-20250112140436825](assets/image-20250112140436825.png)

`NaN` 값은  `==` 으로 비교할 수 없다. JS에서 모든 객체는  `Object` 타입인데, `NaN` 끼리는 동등성을 보장하지 않기 때문이다. 그러므로 `isNaN()` 을 사용했다.



> https://realzzu.tistory.com/125



```js
100 === 100        // true
100 === '100'      // false
1 === true         // false
true === 'true'    // false
null === undefined // false

NaN === NaN        // false
```

JS에서 `==` 는 타입이 달라도 자동 변환된다. 타입까지 비교하려면 `===` 으로 수행해야 한다. 

> https://tmdrnr96.tistory.com/27



```js
const fsp = require('fs').promises;

(async function () {

  const sourcePath = process.argv[2];
  const destPath = process.argv[3];
  
  if (sourcePath === undefined || sourcePath === '') {
    throw new Error('원본 디렉토리 경로를 지정하지 않았습니다.');
  }

  if (destPath === undefined || destPath === '') {
    throw new Error('대상 파일을 지정하지 않았습니다.');
  }

  const sourceFiles = await fsp.readdir(sourcePath)
  .catch((e) => { throw e; });

  const parsedFiles = sourceFiles
  .map(parseFileName)
  .filter((e) => e)
  .sort((a, b) => a.date - b.date);

  console.log(parsedFiles);

  const destFile = await fsp.readFile(destPath);


})();
```

비동기 함수를 편하게 호출하기 위해 `fs-promises` 를 사용했다. 위 코드로 변경했는데 **`fs.promise` 가 `undefined` 가 되는 문제가 발생**했다. **이는 Node 버전이 최신이 아니라서 발생한 것**이다. `nvm install node` 로 최신 버전으로 업데이트하니 정상 작동했다.



> https://www.freecodecamp.org/korean/news/how-to-update-node-and-npm-to-the-latest-version/



![image-20250112143355982](assets/image-20250112143355982.png)

JS로 작업하기에 `Sidebar.md` 파일을  `Sidebar.html` 으로 변경하는게 편할 것이다. 먼저 `html` 로 변경하고 정상 작동하는지 확인해보자. 그 결과, **HTML 형식은 지원하지 않는 것으로 파악**되었다. 





아무튼, `document.body.innerHTML` 을 사용해야 하는데, `nodeJS`는 서버측 환경이라 `DOM` 에 접근할 수 없다. 그러므로 이를 지원하는 외부 라이브러리를 사용해야 한다. 



```html
<div id="works">
<h2>작업 목록</h2>
<details>
<summary><b>2025년 01월</b></summary>
<ul>
<li><a href="250112">[250112] Github Wiki 정리하기</a></li>
<li><a href="250110">[250110] AOP 대상을 인터페이스로 얻기, 생성자에 AOP 적용하기</a></li>
</ul>
</details>
</div>
```

CI/CD 환경에서 의존성 관리하고 불러오는게 복잡하다. 어차피 구조도 간단하니, **직접 HTML 구조를 파싱**하기로 했다. 이를 위해 작업 목록 섹션을 `<div id="works"></div>` 로 묶고, 이를 대체하기로 했다.



![image-20250112152007010](assets/image-20250112152007010.png)

생성된 HTML을 확인한 결과, `.md` 확장자가 붙은 것을 파악했다. `wiki` 에서는 파일 이름 확장자를 경로로 사용하지 않으니 이를 제거해야 한다.



```javascript
const fsp = require('fs').promises;
const path = require('path');

function parseFile(filePath) {

  const fileName = path.parse(filePath).name;
  ...
}
```

위와 같이 `path` 모듈을 사용해 파일 이름만 추출했다.



```javascript
/**
 * 주어진 문서에서 작업 목록을 대체합니다.
 * @param {Document} document - jsdom의 Document 객체
 * @param {Array} parsedFiles - 파싱된 파일 정보 배열
 */
function replaceWorkList(document, parsedFiles) {
  let div = document.getElementById('work-list') || document.createElement('div'); 
  div.id = 'work-list'; 

  div.innerHTML = '';

  const header = document.createElement('h2');
  header.textContent = '작업 목록'; 

  div.appendChild(header); 

  const ul = document.createElement('ul');
  div.appendChild(ul);

  // 파싱된 파일 목록을 li 요소로 추가
  for (const file of parsedFiles) {
    const li = document.createElement('li');
    const a = document.createElement('a');

    a.href = file.src; // 링크 설정
    a.textContent = file.name; // 링크 텍스트 설정

    li.appendChild(a);
    ul.appendChild(li); 
  }
}
```

자, 이제 기존 `<div id="work-list>"`를 찾아 변경해 보자. `jsDOM` 을 사용해 웹 브라우저의 DOM API를 이용할 것이다. 

- 기존 `work-list` 를 가진  `div` 있는지 확인하고, 없으면 대체한다. 
- 파일 내용에 맞춰 리스트 태그 `<li>` 을 만들어 추가한다.



![image-20250112160510119](assets/image-20250112160510119.png)

작업 완료. 제대로 반영되었다.



![image-20250112161341163](assets/image-20250112161341163.png)

이제 작업 스크립트를 `pkg` 로 만들어보자. pkg는 zeit에서 만든  Node.js 바이너리 컴파일러로, 애플리케이션을 하나의 js 바이너리 파일로 컴파일해준다. 먼저 `pkg` 를 개발 의존성으로 등록한다.



```json
{
  "scripts": {
    "build": "pkg . --targets node16-linux-arm64,node16-macos-arm64"
  },
  "bin": {
    "app": "./parse-wiki-docs.js"
  },
  "devDependencies": {
    "pkg": "^5.8.1"
  }
}
```

pkg를 사용하기 위해  `package.json` 를 수정한다.

- pkg를 사용하기 위해서는  `node16` 버전을 맞춰줘야 정상 작동한다. 그 후 `macos` 및 `linux` 버전을 생성한다.
- `bin.app` 으로 시작 스크립트를 지정해야 한다.



> https://blog.outsider.ne.kr/1379



```json
{
    "main": "parse-wiki-docs.js",
    "output": "parse-wiki-docs.blob",
    "disableExperimentalSEAWarning": true,
    "useSnapshot": false,
    "useCodeCache": false
}
```

아, 다시 보니까 `node.js` 가 단일 실행 가능 애플리케이션을 만들 수 있다는 것을 알았다. 먼저 `blob` 을 생성해야 하는데, 이는 따로 `JSON` 파일을 생성해야 한다.

- 실행 환경이 다르므로, `useSnapshot` 및 `useCodeCache` 를 모두 `false` 로 설정해야 한다. 이 기능들은 다른 플랫폼에서 실행 시 캐시된 파일을 읽게 하는데, 이 때 플랫폼 충돌이 날 수 있다.



해보니까 바이너리 파일을 서명 및 검증해야 해서 복잡하다. 그냥 `pkg` 사용하자.



### 배포 스크립트 작성



```yaml
name: Deploy API Documentation

on: gollum

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          repository: ${{ github.repository }}.wiki
      
      - run: ls -l
```

먼저 GIthub Wiki 파일 목록을 가져와보자.

- Wiki는 레포의 하위 `.wiki` 별도 레포이다. 그러므로 위와 같이 접근할 수 있다.
- `secrets.GITHUB_TOKEN` 은 하위 Wiki 레파지토리에 관해 읽기/쓰기 권한을 가지고 있다.



![image-20250112164936025](assets/image-20250112164936025.png)

정상 작동했다. 이제 개발한 소스 코드를 실행해보자.

- 앞서 말했지만, `Github WIki` 는 독립적인 하위 레파지토리다. 그러므로 실행 가능파일을 올릴 수 있다. 
- 바이너리 파일로 구운게 약  `60MiB` 인데, 이걸 어떻게 올릴까 고민중이다.



차라리 별도 레파지토리로 코드를 분리하고, 지속적으로 업데이트 해보자.

- `github-wiki-sidebar-generator` 라는 레파지토리를 만들었다.
- 이제 워크플로우에서 `git clone` 후 환경을 설정한다.



![image-20250112185503091](assets/image-20250112185503091.png)

정상 실행되었다. 



```yaml
name: Generate github wiki sidebar

on: gollum

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          repository: ${{ github.repository }}.wiki
      
      - uses: actions/setup-node@v4

      - name: List documents
        run: ls -al
      
      - name: Clone sidebar generator
        run: git clone https://github.com/takeny1998/github-wiki-sidebar-generator.git
      
      - name: Get dependency
        working-directory: ./github-wiki-sidebar-generator
        run: npm install

      - name: Generate sidebar file
        working-directory: ./github-wiki-sidebar-generator
        run: npm run start ../ ../_Sidebar.md
      
      - name: Print generated files
        run: cat _Sidebar.md

      - name: Commit and push changes
        env:
          USERNAME: github-actions[bot]
          EMAIL: github-actions[bot]@users.noreply.github.com
        run: |
          git config user.name '${{ env.USERNAME }}'
          git config user.email '${{ env.EMAIL }}'
          
          git diff --quiet || (git add ./_Sidebar.md && git commit -m "Update Sidebar")
          git push

```

위와 같이 배포 스크립트를 작성했다.

- 이렇게 배포 스크립트를 레파지토리로 분리해 놓으니, 배포 스크립트 Commit하고 Return만 하면 되서 편하다.



![image-20250112194434740](assets/image-20250112194434740.png)

정상 반영되었다!



### 파일이 변경될 때만 Commit 하기

```bash
$ git diff --quiet || (git add ./_Sidebar.md && git commit -m "Updated Sidebar")
```

파일이 변경될 때만 PUSH를 수행하기 위해  위 명령어를 사용할 수 있다.



> https://github.com/simonw/til/blob/main/github-actions/commit-if-file-changed.md



  
