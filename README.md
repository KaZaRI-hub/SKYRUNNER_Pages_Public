# SKYRUNNER Web

[브라우저에서 플레이](https://kazari-hub.github.io/SKYRUNNER_Pages_Public/)

현재 배포판은 **v1.0.26**입니다. 첫 실행 시 게임 데이터를 내려받습니다.

## 배포 관리

GitHub Pages는 이 저장소의 `main` 브랜치 루트에서 게임을 제공합니다.

- 갱신할 때는 로컬 실행을 검증한 HTML ZIP의 `index.*` 파일을 한 세트로 교체하고 이 문서의 버전을 갱신합니다. 커밋에 새 버전 태그를 붙이고 함께 푸시합니다.
- 복구할 때는 작업 트리가 깨끗한 최신 `main`에서 원하는 태그의 파일을 복원해 새 커밋으로 푸시합니다. 예를 들어 이 버전은 저장소 루트에서 `git restore --source=v1.0.26 --staged --worktree -- .`로 복원합니다. 기존 이력과 태그는 유지합니다.
- 배포 후 위 링크에서 시작 검사, 격납고 진입, 출격을 확인합니다.

[Godot Engine 라이선스](https://godotengine.org/license/) · [엔진과 외부 라이브러리 고지](https://github.com/godotengine/godot/blob/4.5.1-stable/COPYRIGHT.txt)
