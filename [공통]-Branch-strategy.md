![image](https://user-images.githubusercontent.com/68788135/115186573-eea6d800-a11c-11eb-960b-401a6d55d4ea.png)


- `origin` 브랜치에서부터 `Dev-iOS` 와 `Dev-BE` 브랜치를 별도로 생성하여 프로젝트를 진행한다.
- 각 Dev 브랜치에서 작업 브랜치를 Branch Convention에 따라 같이 생성한다.
- 해당 작업을 완료 후 작업 브랜치에서 각 Dev branch로 PR을 보낸다, Reviewer는 자신의 팀원을 선택한다.
- `Dev-BE` 와 `Dev-iOS` 브랜치에 각각 rebase or merge 하면서 진행한다.