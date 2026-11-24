# 레퍼런스를 찾는 방법과 적용 예시

## 어떤 자료에서 무엇을 배웠나

| 읽은 자료 | 다음 탐색에서 바꿀 행동 |
| --- | --- |
| 장지훈, 「AI 러닝과 단상」 §1·4·5 | 사용자가 내릴 결정에서 출발한다. 같은 문제를 해결한 사람의 선택 이유·규모·전제를 찾고, 현재 작업을 줄이거나 없앨 방법도 본다. 다음 요청에서 재사용할 판단을 남긴다. [원문](https://blog.whitekiwi.link/ai-러닝과-단상-6a16a57a753b) |
| Claes Wohlin, 소프트웨어 공학 문헌 탐색 연구 | 출발 논문이 인용한 선행 작업과 그 논문을 인용한 후속 작업을 양방향으로 찾는다. 제품 조사에는 이 방식을 응용해 원 제작자와 이후 채택·변형한 팀을 따라간다. [저자의 논문](https://www.wohlin.eu/ease14.pdf) |
| Mike Caulfield, SIFT | 낯선 글 하나를 오래 읽기 전에 작성자가 누구인지 옆에서 확인한다. 중요한 주장은 더 나은 독립 보도를 찾고 최초 발표의 맥락과 대조한다. [저자의 설명](https://hapgood.us/2019/06/19/sift-the-four-moves/) |
| IDEO.org, Analogous Inspiration | 기능 이름을 잠시 내려놓고 사람의 행동을 정의한다. 같은 행동을 잘 지원하는 다른 환경에서 아이디어를 가져온다. [실무 방법 카드](https://www.designkit.org/methods/analogous-inspiration.html) |
| Nielsen Norman Group, Competitive Usability Evaluations | 같은 과업에 대해 여러 제품의 강점·약점·고유 해법을 비교한다. 공개 화면을 검토해 낸 가설은 실제 사용자가 과업을 수행하는 비교 실험으로 확인할 수 있다. [현업 가이드](https://www.nngroup.com/articles/competitive-usability-evaluations/) |

GitHub에서 스타는 관심 있는 프로젝트를 저장하는 행동이다. 영상의 조회수는 도달 규모를 보는 데 쓸 수 있고, 특정 구간에서 시청자가 얼마나 남았는지는 별도의 유지율 지표로 본다. YouTube는 제작자가 비슷한 길이의 최근 영상 10개와 전형적인 유지율을 비교할 수 있다고 설명한다. 타 채널을 조사할 때 제작자가 공개하지 않은 유지율은 추정하지 않는다. [GitHub의 스타 설명](https://docs.github.com/en/get-started/exploring-projects-on-github/saving-repositories-with-stars) · [YouTube의 시청 지속 시간 설명](https://support.google.com/youtube/answer/9314415?hl=en)

## 실전 예시 — CLI 도움말의 예제는 어디에 둘까?

**결정할 일**은 처음 쓰는 사람이 자기 과업에 맞는 명령 하나를 찾아 실행하도록 돕는 것이다. CLI 제작자들의 공개 가이드는 예제를 앞에 두라고 권하며 jq를 예시로 든다. 가이드에 실린 사례 하나로 일반화하기 전에, 작업 방식이 다른 도구에서 같은 질문을 확인했다. [Command Line Interface Guidelines의 Help 절](https://clig.dev/#help)

세 도구는 Homebrew에서 최근 30일간 직접 설치 요청이 수만 건 이상 집계된 후보로 골랐다. 아래 수치는 2026-11-24 조회한 Homebrew API의 최근 30일 `analytics.install_on_request.30d` 중 기본 formula 항목이다. 집계에 포함된 설치 이벤트 수이며 고유 사용자 수나 도움말 만족도를 나타내지 않는다. 표의 배치는 같은 날 로컬 설치본에서 각 도구의 최상위 `--help`를 실행해 관찰했다. 설치 통계는 프로젝트 단위, 출력은 표에 적힌 버전 단위다. [Homebrew 집계 방식](https://docs.brew.sh/Analytics)

| 직접 확인한 대상 | 직접 설치 요청 | 예제를 어디서, 어떤 형태로 만나는가 |
| --- | ---: | --- |
| jq 1.7.1-apple | 54,080 | 기본 필터 설명 직후, 옵션 목록 앞에 JSON 입력·명령·출력을 한 세트로 보여준다. 가이드가 인용한 프로젝트이므로 가이드와 jq를 별개의 지지 근거로 중복 집계하지 않는다. [매뉴얼](https://jqlang.org/manual/v1.7/) · [설치 집계](https://formulae.brew.sh/api/formula/jq.json) |
| GitHub CLI 2.98.0 | 325,335 | 명령 그룹과 플래그를 먼저 보여준다. 뒤쪽 예제 세 줄에서 이슈 생성, 저장소 복제, PR 체크아웃으로 갈라진다. [매뉴얼](https://cli.github.com/manual/gh) · [설치 집계](https://formulae.brew.sh/api/formula/gh.json) |
| ripgrep 15.2.0 | 44,809 | 검색 구문을 먼저 제시한다. 하이픈으로 시작하는 문자열을 찾는 예제는 해당 인수 설명에 바로 붙인다. [제작자의 가이드](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md) · [설치 집계](https://formulae.brew.sh/api/formula/ripgrep.json) |

**여기서 가져갈 판단.** 세 도구 모두 구체적인 명령을 제공하지만 배치는 다르다. 처음 성공할 과업이 하나라면 jq처럼 입력과 예상 출력을 앞에 두는 안을 먼저 시도한다. 과업이 여러 갈래라면 GitHub CLI처럼 원하는 명령을 고르는 구조를, 특정 인수에서 자주 막히면 ripgrep처럼 설명 바로 옆에 예제를 두는 구조를 후보로 삼는다. 공개 출력으로 관찰한 차이에서 도출한 설계 가설이다. 각 팀이 그 배치를 택한 이유와 실제 성공률은 이번 비교에서 확인하지 못했다.

**작게 검증하는 법.** 우리 도구에서 가장 흔한 첫 과업 하나를 골라 같은 명령과 예제를 두 가지 위치에 둔다. 처음 접하는 사용자에게 같은 과업을 주고 외부 검색 없이 첫 유효 결과를 얻은 비율과 걸린 시간을 비교한다. 결과에 따라 기본 배치를 정한다.
