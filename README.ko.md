# today-git-history

[English](./README.md)

`today-git-history`는 하나의 루트 디렉터리 아래에 있는 여러 Git 저장소를 훑어서, 오늘 내가 무엇을 했는지 요약해 주는 작은 CLI 도구입니다.

활동이 있는 저장소마다 아래 세 가지 신호를 선택적으로 보여줄 수 있습니다.

- 오늘 작성한 커밋
- 현재 워킹 트리에서 오늘 수정된 파일은 `--show-touched-files` 옵션을 줄 때만 표시
- 현재 커밋되지 않은 변경 사항은 `--show-uncommitted` 옵션을 줄 때만 표시

## 요구 사항

- Bash와 Git을 사용할 수 있는 macOS 또는 유사한 환경
- 공통 루트 디렉터리 아래에 있는 로컬 Git 저장소들

현재 구현은 macOS 방식의 `stat -f`를 사용합니다.

## 사용법

```bash
./bin/today-git-history /path/to/your/repos
```

기본 동작은 오늘 작성한 커밋만 보여줍니다.

날짜나 작성자 정보를 직접 지정할 수도 있습니다.

```bash
./bin/today-git-history /path/to/your/repos \
  --date 2026-04-08 \
  --author-email you@example.com \
  --author-name "Your Name"
```

특정 저장소나 디렉터리 하위 전체를 제외하려면 `--exclude` 옵션을 사용하면 됩니다. 여러 번 반복해서 줄 수 있습니다.

```bash
./bin/today-git-history /path/to/your/repos \
  --exclude /path/to/your/repos/work-journal \
  --exclude /path/to/your/repos/archive
```

현재 미커밋 변경 목록 전체를 포함하려면 `--show-uncommitted` 옵션을 추가하면 됩니다.

```bash
./bin/today-git-history /path/to/your/repos --show-uncommitted
```

현재 워킹 트리에서 오늘 수정한 파일 목록을 포함하려면 `--show-touched-files` 옵션을 추가하면 됩니다.

```bash
./bin/today-git-history /path/to/your/repos --show-touched-files
```

## 출력 예시

명령을 실행하면 아래처럼 Markdown에 붙여 넣기 쉬운 형태의 리포트를 출력합니다.

```text
# Git Activity Summary for 2026-04-08
## example-repo [feature/example]
Today commits
- 1234abc Example commit
```

## 참고 사항

- 커밋 작성자 판별은 저장소별 `user.email`을 우선 사용하고, 없으면 전역 `user.email`을 사용합니다.
- 제외 경로는 저장소 루트와 정확히 일치하거나, 해당 디렉터리 아래에 있는 저장소 전체에 적용됩니다.
- 오늘 수정한 파일 판별은 선택한 날짜 기준의 현재 미커밋 파일 수정 시각에 기반합니다.
- 오늘 수정한 파일 목록은 기본적으로 숨겨지며, `--show-touched-files` 옵션을 줄 때만 표시됩니다.
- 전체 미커밋 변경 목록은 기본적으로 숨겨지며, `--show-uncommitted` 옵션을 줄 때만 표시됩니다.
- 눈에 띄는 활동이 없는 저장소는 리포트에서 제외합니다.
