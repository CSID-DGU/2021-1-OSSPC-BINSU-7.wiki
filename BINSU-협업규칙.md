Welcome to the 2021-1-OSSPC-BINSU-7 wiki!
#<협업 규칙>
1. Commit message
* 제목은 [기능_수정사항] 형식으로 통일
* 기능은 영어로, 첫문자는 대문자로
* 본문은 어떻게 보다 무엇을, 왜에 초점을 맞춰 작성
2. Branch 이름
* Develop branch
: 다음 출시 버전을 개발하는 브랜치. 즉, 모든 기능이 추가되고 버그가
수정되어 배포 가능한 완전한 상태라면 main 브랜치에 merge 함
* Feature branch
: 새로운 기능 개발 및 버그 수정이 필요할 때마다 develop
브랜치로부터 분기함, 로컬 저장소에서 관리, 개발이 완료되면 develop
브랜치로 merge 하여 공유, [feature_기능 요약] 형식으로 통일
3. Merge 규칙
* 자신이 작성한 코드를 merge 하지 않음
* 나머지 두 팀원의 approval 이 있을 시 merge
* 팀원은 Pull Request 에 있는 해당 Issue 를 보고 피드백을 남김
* Merge 되면 단톡방에 공지 후, 최신 버전으로 pull 하기
4. Issue 규칙
* 라벨로 버그나 새로운 기능 표기
* 담당자 배정