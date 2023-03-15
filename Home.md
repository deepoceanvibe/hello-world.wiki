## 헬로 월드 !

안녕하세요, 오늘은 마크다운 문법으로 깃허브 페이지를 만들고 깃허브와 이클립스 프로젝트를 연결하는 방법을 배웠습니다.
<br>
<br>

* 먼저, 패키지 우클릭 > team > share project
* 위에 체크표시 후 > create repository
* team > add to index
* team > commit (커밋은 로컬에서 수정한거를 반영하는 것, 밑에 커밋메세지 쓰고 커밋누르면 됨)
* team > push branch 'master' > uri에 깃허브저장소 링크 > 깃허브 id, 토큰번호

* 그 이후에 수정할거 있으면 commit and push 하면 된다



<br>
<br>

> 소스코드

```
public class HelloWorld {
	public static void main(String[] args) {
		System.out.println("Hello World");
	}
}
```