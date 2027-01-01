# Parkour Alpine 1.7

- 입력 예시는 `world/input/parkour-alpine-51784-v1.7.zip`이다. 장면 설정은 `scenes/parkour-alpine.json`을 쓴다.
- 문맥 키 작업본은 `world/output/alpine-context-keys/`에 있다. `resourcepack/assets/worldtranslation/lang/`의 en_us와 ko_kr, `translation_units.jsonl`, `direct.jsonl`, `qa.json`을 확인한다. `Parkour-Alpine-1.7-context-ko_kr-preview.zip`은 이관 미리보기다.
- 기존 번역은 `world/output/parkour-alpine-51784-v1.7-context/`의 언어 파일과 `direct.ko_kr.jsonl`을 참조한다. 키 체계가 다르므로 기존 ZIP을 새 월드와 임의로 섞지 않는다.
- 키 이관은 source, raw, context를 함께 대조한다. 같은 키의 여러 위치에 번역 후보가 충돌하면 자동 확정하지 않는다. boatrace 같은 장면, title·subtitle 구분, 표지판 면·줄 순서를 유지한다. 좌표는 내부 확인에만 쓴다.
- 재추출 시 새 출력 폴더에서 실행한다. 예시 명령은 저장소 루트 기준이다.

```sh
python main.py -w world/input/parkour-alpine-51784-v1.7.zip --scenes scenes/parkour-alpine.json -o world/output/alpine-review-new
```

기본 say 추출은 검토 기록만 만든다. 언어 파일과 직접 수정 대상을 구분해 남은 영어와 비교 조건을 확인한다.
