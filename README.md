# 마리나라 + Copilot 프록시에서 추론 강도가 안 먹힐 때

[marinara-copilot-guide](https://github.com/tlsiddl/marinara-copilot-guide)로 GitHub Copilot을 [Marinara Engine](https://github.com/Pasta-Devs/Marinara-Engine)에 연결했는데, **Reasoning Effort를 바꿔도 달라지지 않는 문제**를 고치는 패치입니다.

비공식 패치이며 GitHub, Marinara Engine, 원본 가이드와 관련이 없습니다.

## 무엇이 달라지나요

- 마리나라의 Reasoning Effort가 Copilot 모델까지 전달됩니다.
- 모델이 생각 내용을 보내주면 마리나라에 표시됩니다. 스트리밍을 켜야 보입니다.
- Copilot이 자동으로 붙이던 코딩용 지시문("100단어 이하로 답하라" 등)이 빠집니다. Copilot의 안전 규칙은 남겨 두었습니다.

## 원인

1. **프록시가 값을 버립니다.** 원본 `index.js`에는 `reasoning_effort`를 읽는 코드가 없어서 항상 모델 기본값으로 동작합니다.
2. **마리나라가 값을 안 보내기도 합니다.** 주소가 `copilot-bridge`나 `127.0.0.1`이면 로컬 모델 서버로 보고, Claude 4.x·Gemini·GPT-5.4 등에서는 추론 강도를 빼고 보냅니다. 점이 들어간 `copilot-bridge.lan`을 쓰면 보냅니다.
3. **Copilot SDK가 오래됐습니다.** 원본에 고정된 버전은 Gemini 4, Grok 4.7, Kimi K3의 추론 단계를 인식하지 못합니다.

## 적용 방법 (Linux + Docker)

원본 가이드대로 설치를 마친 상태에서 시작합니다. 원본 커밋 `fd8df24` 기준입니다.

### 1. 수정한 파일이 있는지 확인

```sh
cd ~/marinara-copilot
git log -1 --format=%h
git status --short
```

첫 줄이 `fd8df24`이고 그 아래에 ` M`으로 시작하는 줄이 없으면 그대로 진행하세요. ` M` 줄이 있다면 직접 고친 파일이 있다는 뜻이니 먼저 백업하세요.

### 2. 패치 적용

`reasoning.patch`를 내려받아 적용합니다.

```sh
curl -fL -o /tmp/reasoning.patch https://raw.githubusercontent.com/mintch0c01117/marinara-copilot-reasoning/main/reasoning.patch
git apply --check /tmp/reasoning.patch && git apply /tmp/reasoning.patch && echo 적용완료
```

`적용완료`가 나오지 않으면 아무것도 바뀌지 않은 것입니다. 억지로 진행하지 마세요.

### 3. 다시 빌드

```sh
docker compose up -d --build && sleep 12 && docker compose ps && docker compose logs --tail 10 copilot-bridge
```

`Up`과 `server running`이 보이면 정상입니다. `.env`와 GitHub 로그인은 건드리지 않습니다.

### 4. 마리나라 주소 변경

Connections → Copilot 계정의 **⋯** → **Edit account**에서 주소를 바꿉니다. **이 단계를 빼먹으면 많은 모델에서 추론 강도가 적용되지 않습니다.**

```
http://copilot-bridge.lan:3001/v1
```

### 5. 확인

`auto`가 아닌 모델을 고르고, Reasoning Effort를 Low와 High로 바꿔 한 번씩 보낸 뒤 로그를 봅니다.

```sh
docker compose logs --tail 30 copilot-bridge | grep -i reasoning
```

```
reasoning model=gemini-4-hydrogen requested=low applied=low
reasoning model=gemini-4-hydrogen requested=high applied=high
```

이 로그에는 대화 내용이 남지 않습니다.

- `requested=(not sent)`: 마리나라가 값을 보내지 않았습니다. 주소와 Reasoning Effort 옆의 전송 스위치를 확인하세요.
- `applied=(model default)`: 그 모델이 추론 조절을 지원하지 않습니다.

## 모델별 동작

| 모델 | 적용되는 단계 | Off를 고르면 |
| --- | --- | --- |
| Gemini 4 | low, medium, high | low |
| Grok 4.7 | low, medium, high, xhigh | low |
| Kimi K3 | low, high, max | low |
| Claude 5 계열 | low ~ max | low |
| GPT-5.6, GPT-6 | low ~ max | 꺼짐 (모델에 따라 low) |
| Claude Haiku 4.5, `auto` | 조절 불가 | 모델 기본값 |

지원하지 않는 단계를 고르면 가장 가까운 단계로 바뀝니다. 실제 목록은 계정과 시점에 따라 다를 수 있습니다.

## 되돌리기

```sh
git apply -R /tmp/reasoning.patch && docker compose up -d --build
```

`/tmp`의 파일이 지워졌다면 2번의 `curl` 명령으로 다시 받으세요. 마리나라 주소는 원래대로 바꿔야 합니다.

## 알아둘 점

- **확인 범위:** 실제 Copilot 계정에서는 Gemini 4 Hydrogen만 로그로 확인했습니다. 나머지 모델은 모의 서버로 전달 여부만 시험했습니다.
- 추론 강도를 높이면 Copilot 크레딧을 더 빨리 쓸 수 있습니다.
- temperature와 최대 토큰 설정은 여전히 Copilot까지 전달되지 않습니다.
- Windows 직접 실행과 Termux 환경은 시험하지 않았습니다.
- GitHub의 약관과 사용량 정책은 각자 확인하세요.
- 이슈에 로그를 올릴 때 `.env` 내용, API 키, GitHub 토큰을 지워 주세요.

## 라이선스와 출처

MIT 라이선스입니다. [tlsiddl/marinara-copilot-guide](https://github.com/tlsiddl/marinara-copilot-guide)의 코드를 수정한 패치이며, 그 원본은 [rezrov/copilot-proxy](https://github.com/rezrov/copilot-proxy)입니다. 원저작권 표시는 `LICENSE`에 있습니다.

원인 분석과 패치 작성에는 Claude의 도움을 받았습니다.
