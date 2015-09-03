# 리포지토리(repository, 저장소) : 애플리케이션 개발 각 과정에서 발생한 정보들을 보관해 둔 데이터베이스

# git <command> --help : 해당 명령어 메뉴얼 보기

git init : 리포지토리 초기화
-> ~/.git 생성

git status : 리포지토리 상태 변화 확인
-> 리포지토리의 현재 상태 출력

# tough <file> : 파일 생성

# 스테이지 영역 : 리포지토리에서 관리되기 전 임시 영역
(index 라고도 함.)

git add <file> : 스테이지 영역에 파일 등록
-> commit 대기
(git rm --cached <file> -> 해당 파일 unstage)

git commit -m "commit message" : 리포지토리 변경 내용을 기록
-> 해당 작업 이력을 리포지토리 변경 내역에 기록

git commit : 에디터를 이용하여 commit message작성
-> 해당 작업 이력을 리포지토리 변경 내역에 기록
(에디터 설정 : git config --global core.editor "\"C:Windows\notepad.exe\"")
[example]
# Please enter the commit message for your changes.
# Lines starting with '*' will be ignored, and an empty message aborts the commit.
# --------------------------------------------------------------------------------
# 1st line : sum up the change in a line
# 2nd line : blank
# 3rd line : go into detail
# .....

git log : commit 확인
-> commit된 로그(commit message 포함) 확인

git log --pretty=short : commit 확인
-> 각 commit message는 첫 번째 줄만 출력됨.

git log <file> : commit 확인
-> 해당 파일(or 폴더) 관련 로그만 표시

git log -p : commit 확인
-> commit에서 변경된 내용을 확인
(-p 옵션 다음에 파일/폴더명 사용 가능)

git diff : Working Copy의 변경사항 확인
-> + 기호가 붙은 부분이 추가된 줄, 제거된 줄이 있다면 - 기호가 붙음.

# HEAD : 현재 작업하고 있는 최신 commit을 참조하는 포인터

git diff HEAD : 마지막 commit 이후의 변경사항 확인
-> + 기호가 붙은 부분이 추가된 줄, 제거된 줄이 있다면 - 기호가 붙음.

# 브랜치 : 각가의 작업을 병행할 때 사용. master 브랜치는 git에서 기본적으로 생성.

git branch : 브랜치 보기
-> master 브랜치를 포함한 브랜치 리스트 출력
(*<branch> : 현재 브랜치)

git branch <branch>: 브랜치 생성
-> 브랜치 생성

git checkout <branch> : 브랜치 이동
-> <branch>가 현재 브랜치가 됨.
(브랜치 이동 후 git add, commit하면 현재 브랜치로 가지치기가 됨.)

git checkout - : 브랜치 이동
-> 한 단계 전의 브랜치로 돌아감.

git checkout -b <branch> : 브랜치 생성 및 이동
-> 브랜치 생성 및 이동 (<branch>가 현재 브랜치가 됨.)


# 토픽 브랜치 : 하나의 주제(기능)에만 집중하는 브랜치
(다른 주제와 관련된 작업은 하지 않는다.)

# 통합 브랜치 : 브랜치로 나누어지고, 브랜치를 통합하는 공간
(일반적으로 master 브랜치를 사용)

# conflict : 두 브랜치를 어떻게 통합해야 할지 git이 판단할 수 없는 경우에 발생.
(충돌이 발생한 <file>을 에디터로 열어 충돌 내용을 확인하고 문제를 해결한 후 add <file>, commit 수행)

[Example](conflict 예)
.........
<<<<<<< HEAD
   내 작업
=======
   다른 사람 작업
>>>>>>> <branch>
.........


git merge --no-ff <branch> : 현재 브랜치로 <branch>를 통합
-> conflict or merged
(--no-ff : megrge commit을 작성하여 기록을 명확히 남김.)

git log --graph : 브랜치를 시각적으로 확인

# 해시 : 수행된 모든 commit들은 각 commit 단계별로 유일한 Key 값(해시)으로 관리된다.

git reflog : 현재 리포지토리에서 수행된 모든 commit 로그 확인
-> 해시를 포함한 모든 로그 정보를 출력
(git log -g : git reflog 보다 조금 더 자세한 결과 출력)

# q : log 빠져나가기.

git reset --hard <hash> : 해당 해시의 commit 단계 상태로 복원
-> 해당 해시의 commit 단계로 HEAD, 스테이지, 브랜치 상태가 복원 됨.
(git reflog => "<hash> HEAD@{0}: reset: moving to <hash>")

git commit --amend : commit message 수정
-> 에디터를 이용하여 직전에 작성했던 commit message를 수정하고 저장한다.
(에디터 종료 후 git log 명령을 통해 수정 내용을 확인 한다.)

git commit -am "commit message" : add <file> + commit -m "commit message"
-> 변경된 내용이 commit 됨.
(해당 파일이 tracked 상태 일때 사용 가능 함.)

git rebase -i HEAD~[n] : 어느 시점부터 HEAD까지의 commit 들을 재배치 하거나 제거 한다.
-> Git은 수정하려는 커밋 목록이 첨부된 스크립트를 텍스트 편집기로 열어준다.
(log list는 top-down인 반면 commit list는 bottom-up 정렬된다.)
[example] (git rebase -i HEAD~3)
pick <hash> <commit message>
pick <hash> <commit message>
pick <hash> <commit message>

# Rebase bfb5c84..ba7f0e4 onto bfb5c84
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#  x, exec = run command (the rest of the line) using shell
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out

git rebase --continue : rebase 계속 진행

# 원격 리포지토리(github)와 연동하기
- GitHub 가입(user_name, password)
- GitHub 로그인, 리포지토리 생성(repository_name)
- 로컬 리포지토리 생성
- 원격리포지토리 등록

git remote add <remote_name> <remote_URL> : 원격 리포지토리 등록
-> 로컬 리포지토리가 원격 지포지토리로 등록됨.
(<remote_name>이 <remote_URL>을 가리키게 됨.) 

[exmple](<remote_URL> : GitHub)
- http
https://github.com/<user_name>/<repository_name>.git
- ssh
git@github.com:<user_name>/<repository_name>.git

[example](git remote -v)
origin  https://github.com/<user_name>/<repository_name>.git (fetch)
origin  https://github.com/<user_name>/<repository_name>.git (push)
(<remote_name> : origin)

git push -u <remote_name> <branch> : 원격 리포지토리로 전송
-> 원격 리포지토리에 로컬 리포지토리 <branch> 내용이 전송됨.

[example]
$ git checkout -b test_branch
$ git push -u origin test_branch

git clone (<remote_URL> : 원격 리포지토리 가져오기
-> 원격 리포지토리가 로컬 리포지토리로 복사됨.

git branch -a : 브랜치 보기
-> 로컬 리포지토리 브랜치 리스트를 포함한 원격 리포지토리 브랜치 리스트 출력

git checkout -b <branch> <remote_name>/<branch> : 원격 리포지토리의 브랜치를 기반으로 로컬 브랜치 작성
-> 원격 리포지토리의 브랜치를 기반으로 로컬 브랜치 작성
(로컬 리포지토리에서 commit 한 후 원결 리포지토리에 push 한다.)

git checkout -b <branch> <start-point> : 브랜치 생성 및 이동
-> 브랜치 생성 및 이동 (<branch>가 현재 브랜치가 됨.)
(The new branch head will point to this commit. It may be given as a branch name, a commit-id, or a tag. If this option is omitted, the current HEAD will be used instead.)

git pull <remote_name> <branch> : 최신 원격 리포지토리 가져오기
-> 원격 리포지토리의 <branch>가 로컬 리포지토리의 현재 브랜치에 업데이트 됨.

# 원격 리포지토리를 이용한 협업
- pull
- 작업, add+commit
- pull (최신 원결 리포지토리 확인)
- push
(co-work 할때 push 전에 반드시 pull 실행 할것.)

# Pull Request
- GitHub 에서 원하는 리포지토리 검색
- 해당 리포지토리 페이지에서 Fork 실행
- 원격 리포지토리 clone
- 로컬 리포지토리에 토픽 브랜치 작성
- 토픽 브랜치에서 작업, commit
- 원격 브랜치 작성
- GitHub 에서 해당 브랜치로 이동
- Pull Request 실행
(해당 리포지토리에 쓰기 권한이 있는 경우 fork 리포지토리 대신 새로 브랜치를 만들어 Full Request 할 수 있음.)

# 리포지토리 관리
When working with other people's repositories,
there are a few basic Git commands to remember: [clone], [fetch], [merge], [pull].
These commands are very useful when interacting with a remote repository.
[clone] and [fetch] download remote code from a repository's remote URL to your local computer,
[merge] is used to merge different people's work together with yours,
and [pull] is a combination of [fetch] and [merge].

[Example]([fetch] and [merge])
$ git clone https://github.com/<user_name>/<repository_name>.git
$ git remote add <remote_name> https://github.com/<user_name>/<repository_name>.git
$ git fetch <remote_name>
$ git merge <remote_name>/master

[Example](리포지토리별 config 수정)
$ git config user.name "user_name"
$ git config user.email "email"

Git관련 참고 사이트
#############################################################
Pro Git : http://git-scm.com/book/ko
(Scott Chacon : http://github.com/schacon)

LearnGitBranching : http://pcottle.github.io/learnGitBranching
(한국어 버전 : http://learnbranch.urigit.com)

tryGit : http://try.github.io
#############################################################

Repository 파일 List에서  파일을 클릭하면
Raw, Blame, History 메뉴를 볼수 있다.
- Raw -> 해당 파일의 데이터를 웹 브라우저로 표시함.
- Blame -> 파일과 관련된 정보를 확인 할 수 있음.
- History -> 파일의 변경 내역을 확인 할 수 있음.

키보드 단축키 : GitHub 접속 후 [shift]+[/]
-> 단축키 목록 표시

URL에 해시를 사용하여 파일 내용 해당 줄을 선택 한다.
(해시 : #L줄번호)

Repository 파일 List 창에서 키보드 't'를 눌러 레포지토리  내부의 파일 탐색.

# GFM : GitHub Flavored Markdown
(Syntax Highligh, 그림 첨부 등 다양한 요소 삽입 가능)

Issue : 소트프웨어 개발 관련 버그 또는 논의 등의 추척, 관리에 사용.
(Issue와 댓글은 GFM 형식으로 작성함.)
- 소프트웨서에서 버그를 발견해서 보고하려는 경우
- 리포지토리의 관리자에게 상담 또는 문의를 하는 경우
- 이후에 만들 기능을 적어 두는 경우

# Issue 관리 : Label, Milestone
(CONTRIBUTING.md 파일을 활용하여 공헌 규칙을 알릴 수 있음.)

# 공헌 규칙 : Issue 작성방법, Pull Request를 보낼 때의 규칙과 부탁, 라이선스 관련 등

오픈소스 BTS(Bug Tracking System)
- Redmine(http://www.redmine.org/)
- Trac(http://trac.edgewall.org/)
- Bugzilla(http:///www.bugzilla.org)

레포지토리 창에서 URL을 이용하여 레포지토리의 변경 내역을 확인 한다.
(github.com/user/repo/compare/{range})
- 브랜치 사이의 변경 내역 확인
  ({range} : master...my-branch)
- 특정한 기간(day, week, month, year) 전부터의 변경 내역 확인
  ({range} : master@{숫자.day.ago}...master)
- 지정한 날부터의 변경 내역 확인 
  ({range} : master@{yyyy-mm-dd}...master)

commit 메시지에 Issue번호(형식 : #숫자) 사용하여 commit과 Issue 관리에 활용.
(commit 메시지를 통해 Issue 자동 Close 가능함.)

Issue에 소스 코드를 넣어 주면 Pull Request로 변환된다.

Pull Request : 자신이 변겨한 코드를 상대방의 리포지토리에 넣고 싶을 때 사용하는 기능
(Pull Request 목록 : https://github.com/<user_name>/<repository_name>/pulls)

# GitHub 이모티콘 자동 완성 기능 : 댓글 등의 입력 시 ':'(콜론 또는 ":알파벳")입력하여 기능 실행

Pull Request 목록에서 특정 Pull Request를 클릭하면 상세화면이 표시된다.
("#숫자 opened ... by ..." : https://github.com/<user_name>/<repository_name>/pull/숫자)
- Coversation 탭 : 해당 Pull Request에 관련된 댓글과 commit 이력을 확인
  (인용하고 싶은 말을 선택하고 키보드 'r'을 눌러 복사-붙여넣기 가능.)
- Commits 탭 : 해당 Pull Request에 관련된 commit 목록 확인
  (각 Commit의 해시를 클릭하면 해당 Commit에 대한 코드로 이동.)
- Files changed 탭 :해당 Pull Request에 관련된 파일의 작성 또는 변경 사항 확인
  (변경된 줄의 줄번호에 + 기호 클릭하여 해당 줄에 댓글 작성 가능.)

diff 또는 patch 파일 형식으로 Pull Request를 다룰때 URL :
- https://github.com/<user_name>/<repository_name>/pull/숫자.diff
- https://github.com/<user_name>/<repository_name>/pull/숫자.patch

Pull Request 받은 다음 Jenkins이용 자동 테스트?