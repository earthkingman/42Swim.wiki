### 제목
다른 유저 프로필 조회 API 구현 방식에 따른 속도 테스트
### 이슈에 대한 설명
다른 유저 프로필 조회 API 를 2가지 방식으로 구현했습니다.

https://github.com/earthkingman/NodeJS-React-42StackOverFlow/wiki/%EB%8B%A4%EB%A5%B8-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C

두 방식의 차이는 ji-park님이 위 링크에 자세히 정리해주셨습니다

두 방식의 속도 차이를 측정하기 위해 2가지 데이터를 준비했습니다

<img width="263" alt="스크린샷 2021-12-09 오후 9 05 20" src="https://user-images.githubusercontent.com/67993856/145396643-a380c02e-a8f4-4294-8c23-9ca7ca07ba25.png">

<img width="172" alt="스크린샷 2021-12-09 오후 9 07 27" src="https://user-images.githubusercontent.com/67993856/145396669-0740ed4f-7965-4a16-807a-239d8aae4b53.png">

user 1 은 질문 4000개 답변 2000개 댓글 1만개 고인물입니다.

<img width="251" alt="스크린샷 2021-12-09 오후 9 31 31" src="https://user-images.githubusercontent.com/67993856/145396983-e8d7554d-fe88-40fb-bcf0-321a66174f87.png">

user 2 는 질문 2개 답변 10개 댓글 15개 뉴비입니다.

<img width="262" alt="스크린샷 2021-12-09 오후 9 31 48" src="https://user-images.githubusercontent.com/67993856/145396970-51993c3a-9fd1-4706-8fc6-8b150cba5a1a.png">

유저를 3중 조인한 뒤 length를 계산하는 코드는 A
카운트하는 쿼리를 3번 더 날리는 코드는 B

A-user1

<img width="768" alt="스크린샷 2021-12-09 오후 9 24 23" src="https://user-images.githubusercontent.com/67993856/145397359-cf889f14-e564-4334-958a-20d9ca765b6b.png">

<img width="737" alt="스크린샷 2021-12-09 오후 9 21 48" src="https://user-images.githubusercontent.com/67993856/145397407-b0471344-4862-45ef-a21a-a905473a9fd1.png">

<img width="747" alt="스크린샷 2021-12-09 오후 9 21 58" src="https://user-images.githubusercontent.com/67993856/145397414-bde66299-1146-4970-9a42-8c97a7ed0d01.png">

응답이 늦어 결국 서버가 죽었습니다.

```
async getUserProfile(userId: number) {
		const user = await this.userRepository
			.createQueryBuilder('user')
			.innerJoin('user.question', 'question')
			.innerJoin('user.answer', 'answer')
			.innerJoin('user.comment', 'comment')
			.where('user.id = :userId', { userId })
			.select(['user.id', 'user.nickname', 'user.email', 'user.photo', 'user.liked_count', 'question.id', 'answer.id', 'comment.id'])
			.getOne();

		const userProfile = {
			user: user,
			questionCount: user.question.length,
			answerCount: user.answer.length,
			commentCount: user.comment.length
		};
		return userProfile;
	}
```

select 의 문제인가 싶어 innerjoinandselect 대신 select에 조인한 데이터의 id만 명시해줬습니다만 결과는 같았습니다.

A-user2
20~30ms

<img width="773" alt="스크린샷 2021-12-09 오후 9 22 36" src="https://user-images.githubusercontent.com/67993856/145397855-5322cb82-b73a-428a-ba78-1d45fd6f248f.png">

B-user1
20~30ms

<img width="749" alt="스크린샷 2021-12-09 오후 9 12 37" src="https://user-images.githubusercontent.com/67993856/145397993-ca253e81-8a22-4c4e-b3c4-c09396186288.png">

B-user2
18~25ms

<img width="759" alt="스크린샷 2021-12-09 오후 9 13 01" src="https://user-images.githubusercontent.com/67993856/145398169-4ca6615b-a285-453c-ad1f-d15c3e1c8c9a.png">

예상했던 결과 : 쿼리를 여러번 날리는 B가 더 느릴 것이라 예상

실제 결과 : 많은 데이터에서는 B가 비교 불가능한 수준으로 빨랐고, 적은 데이터에서 또한 B가 빨랐습니다.

결론 : count를 위해서는 select후 length가 아닌 count 연산을 사용하는 것이 필수입니다.

### checkList
### 주의사항
