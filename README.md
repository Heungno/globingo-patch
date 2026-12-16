# Globingo 원격 문제 패치

Globingo(글로빙고) 앱이 앱 업데이트 없이 문제·이미지·새 문제팩을 내려받는 공개 저장소입니다.
GitHub Pages로 `https://heungno.github.io/globingo-patch/` 에서 제공됩니다.

## 구조

```
manifest.json        지금 배포 중인 패치 목록 (version, quizzes, images, packs + sha256)
quizzes/*.json       기본 6개 카테고리 문제 (countries·flags·capitals·foods·landmarks·people)
packs/index.json     새 문제팩 목록
packs/animals.json   세계 동물 문제팩 20문제
images/...           앱 에셋 경로(assets/images/...) 그대로의 교체·추가 이미지 (있을 때만)
.github/             manifest 자동 버전업 워크플로와 스크립트
```

## 문제·문제팩을 고치는 법

1. `quizzes/`·`images/`·`packs/` 아래 파일을 수정하거나 추가합니다.
   - 새 문제팩은 `packs/index.json`에 항목을 추가하고 `packs/<id>.json`을 만듭니다.
2. `main`에 푸시하면 `.github/workflows/globingo-patch-manifest.yml`이
   `.github/scripts/update_globingo_manifest.py`를 실행해 바뀐 파일의 sha256과
   `version`(+1), `updatedAt`을 `manifest.json`에 자동으로 커밋합니다.
3. GitHub Pages 배포(보통 1분 안) 뒤 앱이 다음 실행 때 새 `version`을 보고 바뀐 파일만 내려받습니다.

앱은 `https://heungno.github.io/globingo-patch/manifest.json` 하나만 확인하며,
네트워크 오류·404·JSON 오류가 나면 내장 문제로 안전하게 동작합니다.
