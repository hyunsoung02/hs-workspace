# Copilot UI 데모

보안 알림을 검토하는 사람이 **답변의 근거를 확인하고, 내부 케이스 초안을 저장할지 결정하는 과정**을 보여주는 Figma 프로토타입이다. Filigran XTM One의 공개 화면을 UI 참고 자료로 사용했고, 지식 그래프와 초안 승인 화면은 데모 용도로 따로 구성했다. Filigran 공식 제품이나 실제 서비스의 복제본은 아니다.

## 시연 순서

1. **Copilot Chat**에서 샘플 알림에 대한 답변과 근거 요약을 읽는다. 소형 Ask Ariane 화면은 시연 시작점에서 제외했다.
2. 답변 아래 **Knowledge graph**를 눌러 알림, 자산, 과거 케이스, 보고서의 관계를 본다. 오른쪽의 **Asset inventory** 또는 **January review**를 누르면 샘플 기록의 요약과 발췌, 확인할 수 있는 사실과 아직 판단할 수 없는 점이 열린다. **Back to graph → Back to chat**으로 돌아간다.
3. **Review case draft**를 누른다. **Save draft**와 **Decline**을 각각 실행해, 초안 저장과 저장하지 않음의 결과가 구분되는 것을 확인한다.
4. 왼쪽 **Orchestration**에서 **Agentic Flow**를 연다. **Schedule**에서 예상 작업 일정을 보고 **Back to chat**으로 돌아간다.

| 화면 | 답하는 질문 |
| --- | --- |
| Knowledge graph | 이 답변이 어떤 샘플 기록에 근거하는가? |
| Agentic Flow | 어떤 에이전트가 다른 에이전트에 일을 넘기는가? |
| Schedule | 예약된 작업은 언제 실행될 예정인가? |

## 왼쪽 메뉴로 둘러보기

전체 채팅에서 사이드바의 13개 메뉴를 열고, 각 화면 오른쪽 상단의 **Back to chat**으로 돌아올 수 있다. **Chat**은 시작 화면이고, **Orchestration**은 기존 Agentic Flow와 Schedule로 연결된다.

| 영역 | 메뉴 |
| --- | --- |
| 개요·노출 관리 | Home, CTEM |
| 작업 | Work, Tasks, Operations, Presentations, Files |
| 에이전트 제작 | Agent Studio, Knowledge, Prompts, Templates, Skills |
| 연결 관리 | Tools & Integrations |

사이드바의 **Knowledge**는 자료 목록이다. 알림·자산·과거 케이스 사이의 관계는 채팅 답변 아래 **Knowledge graph**에서 확인한다. 각 화면은 수치, 목록, 상세 요약을 샘플 데이터로 보여준다. 하위 화면 사이의 직접 이동은 연결하지 않았으며, 다른 메뉴를 보려면 채팅으로 돌아간다.

## 구현 범위

- 구현: 편집 가능한 Figma 화면, 화면 간 클릭 전환, 샘플 지식 그래프와 근거 기록 2종 열람, 초안 검토·저장·거절 화면, 협업 그래프와 일정 보기.
- 미구현: 실제 알림 수집, 서버 저장, 생성형 모델 호출, 지식 그래프 검색·노드 선택, 실제 외부 원본 열기, 예약 작업 실행, 외부 공유용 웹 프론트 배포.
- 그래프와 승인 상태는 시연용이다. 버튼을 눌러도 실제 케이스가 저장되거나 메시지가 발송되지 않는다.
- 이 공개 저장소에는 작업 기록만 둔다. Figma 원본과 작업용 링크는 공개하지 않는다.

[설계 결정과 검증 기록](worklog.md)

참고: [OpenCTI 안의 XTM One](https://filigran.io/docs/xtm-one/use/in-opencti/) · [XTM One 채팅](https://filigran.io/docs/xtm-one/use/chat/) · [Agentic Flow](https://filigran.io/docs/xtm-one/use/agentic-flow/)
