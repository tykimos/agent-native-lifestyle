<div align="center">

# 🌿 ANL — Agent‑Native Lifestyle

### **[ANA](https://github.com/tykimos/agent-native-agent)**로 만든 실제 라이프스타일 — 말하는 것으로 키우는 앱들.

[![Engine: ANA](https://img.shields.io/badge/engine-ANA-CC785C?style=for-the-badge)](https://github.com/tykimos/agent-native-agent)
[![Stars](https://img.shields.io/github/stars/tykimos/agent-native-lifestyle?style=for-the-badge&logo=github&color=CC785C)](https://github.com/tykimos/agent-native-lifestyle/stargazers)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-1f6feb?style=for-the-badge)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/add%20your%20case-welcome-22c55e?style=for-the-badge)](#contribute-a-case)

[English](README.md) · **한국어**

![ANL — real lifestyles built with ANA](docs/assets/hero.gif)

</div>

---

## ANL이란?

**ANA**는 *엔진* — agent‑native **agent**입니다. **ANL**은 *결과물* — agent‑native **lifestyle**입니다.

> **ANA는 Agent‑Native Lifestyle을 위한 에이전트입니다.**
> 앱은 **[ANA →](https://github.com/tykimos/agent-native-agent)**로 만들고, 라이프스타일은 여기에 모읍니다.

당신은 실시간 대시보드를 **보면서(watch)**, 앱의 런타임인 코딩 에이전트와 **대화합니다(converse)**. 변경을 요청하면 에이전트가 앱을 다시 씁니다 — 배포 없이, 모든 기기가 동기화된 채로. 이 저장소는 **구체적인 사례들의 갤러리**입니다: ANA가 당신을 대신해 보고, 판단하고, 행동할 수 있었기에 바뀐 실제 루틴들입니다.

---

## 사례 목록(Case Index)

| 사례 | 라이프스타일 변화 | ANA가 하는 일 |
|---|---|---|
| [**Work Secretary**](cases/work-secretary/) | 흩어진 6개 채널 → 말하는 것으로 운영하는 하나의 보드 | 메일 · Slack · KakaoTalk · 결재 · 캘린더 · SMS를 지켜보고, 답장 초안을 작성하며, 액션을 제안하고, 모든 기기를 동기화 |
| [**Weekly Family Planner**](cases/weekly-planner/) | 셀을 두드리는 대신 말하는 것으로 키우는 공유 일정 | 시간 × 요일 × 가족 그리드를 유지 — "민준 목요일 저녁 7시 영어"라고 말하면 → 제안하고 → 승인하면 → 그리드에 반영·동기화 |
| [**Autonomous Scientist**](cases/autonomous-scientist/) | 당신이 지켜보는 콘솔에서 ML 대회가 스스로 돌아감 | Competition · Task · Research · Trend를 추적 — 에이전트가 학습·제출하고 점수를 타임라인에 반영 |

더 많은 사례가 추가될 예정입니다. **[당신의 사례를 추가하세요 →](#contribute-a-case)**

---

## 사례 형식(The Case Format)

모든 사례는 동일한 여섯 가지 질문에 답하므로, 라이프스타일 변화를 서로 비교할 수 있습니다:

- **Lifestyle Shift** — 일상 또는 업무 루틴에서 무엇이 바뀌었는가
- **ANA** — 어떤 agent‑native agent를 만들었는가
- **Watch** — 대시보드가 한눈에 무엇을 보여주는가
- **Converse** — 사용자가 에이전트에게 무엇을 요청하는가
- **Agentic Loop** — 에이전트가 시간이 지나며 무엇을 판단·실행·개선하는가
- **Result** — 무엇이 더 쉬워지고, 빨라지고, 새롭게 가능해졌는가

템플릿: [`cases/_TEMPLATE.md`](cases/_TEMPLATE.md).

---

## 사례 기여하기(Contribute a case)

ANA로 무언가를 만드셨나요? 그것이 만들어낸 라이프스타일을 보여주세요:

1. [`cases/_TEMPLATE.md`](cases/_TEMPLATE.md)를 `cases/<your-case>/README.md`로 복사합니다.
2. 여섯 개 섹션을 채웁니다. 스크린샷이나 짧은 GIF가 있으면 더욱 와닿습니다.
3. PR을 엽니다. 위의 **사례 목록(Case Index)**에 행을 추가합니다.

ANA가 처음이신가요? 엔진부터 시작하세요 → **[github.com/tykimos/agent-native-agent](https://github.com/tykimos/agent-native-agent)**.

---

## 라이선스(License)

[AGPL-3.0](LICENSE) © [tykimos](https://github.com/tykimos) · 주식회사 인공지능팩토리

자유롭게 사용·수정·셀프호스팅할 수 있습니다. 다만 수정본을 네트워크 서비스로 제공하면 AGPL 제13조에 따라 소스를 공개해야 합니다. 비공개 제품이나 호스팅 서비스로 쓰시려면 **[상용 라이선스](COMMERCIAL.ko.md)**를 문의해 주세요.
