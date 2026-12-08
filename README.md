# Git-Test (git-test1)

**Git 명령을 직접 부딪혀 보며 익힌 실습 저장소**입니다. 
텍스트 파일에 "몇 번째 커밋에서 무엇을 바꿨는지"를 한 줄씩 기록해 두고, 브랜치 생성 → 수정 → 병합 → 충돌 해결 → rebase → revert를 순서대로 연습했습니다.

---

## 1. 실습한 것

| 주제 | 내용 |
|---|---|
| 기본 커밋 | 파일 생성·수정 후 `add` / `commit`, 커밋 메시지로 변경 이력 남기기 |
| 브랜치 | `dev`, `hotfix` 브랜치를 만들어 작업 분리 |
| 병합 | `dev` → `main` 병합(`Merge branch 'dev'`) |
| 충돌 해결 | 같은 파일을 `main`과 `dev`에서 각각 수정해 충돌을 만들고 직접 해결 |
| Rebase | `main`에서 `rebase` 후 충돌 해결(`main rebase conflict test`), `hotfix` 브랜치 rebase(`hotfix rebase test`) |
| Revert | 특정 커밋 되돌리기(`Revert "1st commit c.txt"`) |
| `.gitignore` | 추적 제외 파일 설정 테스트 |

---

## 2. 파일별 기록

| 파일 | 기록된 커밋 흐름 |
|---|---|
| `a.txt` | 생성 → 수정 → `main`에서 3번째 수정 → rebase 충돌 테스트 |
| `b.txt` | 생성 → `main` 수정 → `dev` 수정 → `hotfix` rebase 테스트 |
| `d.txt` | 생성 → 로컬 저장소 변경 |

각 파일의 내용이 곧 커밋 이력 노트라, `git log`와 함께 보면 어떤 순서로 작업했는지 확인할 수 있습니다.

---

## 3. 자주 쓴 명령

```bash
# 브랜치 만들고 이동
git switch -c dev

# 병합
git switch main
git merge dev

# rebase (충돌 시 파일 수정 후)
git rebase main
git add a.txt
git rebase --continue

# 커밋 되돌리기
git revert <commit-hash>

# 이력 확인
git log --oneline --graph --all
```

---

## 폴더 구조

```
git-test1/
├─ a.txt            # 브랜치·rebase 충돌 실습 기록
├─ b.txt            # main/dev 수정 충돌 실습 기록
├─ d.txt            # 커밋 기본 실습 기록
├─ package.json     # 테스트용 최소 package.json
└─ .gitignore
```

---

## 참고

- 현재 원격 저장소에는 `main` 브랜치만 남아 있습니다(실습 후 `dev`, `hotfix`는 정리).
- 실습 이력은 `git log --graph`로 확인하는 것이 가장 이해하기 쉽습니다.
