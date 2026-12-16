# FinQuest 국내 주식·채권 MCP (Korean Stocks & DART MCP Server)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-finquest-kr-finquest-mcp-6e23ce3e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-finquest-kr-finquest-mcp-6e23ce3e)

**실적이 왜 변했는지, 회사가 공시에 직접 쓴 문장으로 답하는 한국 주식 MCP 서버.**
API 키·설치·로그인 없이 주소 하나로 Claude·ChatGPT·Claude Code·Cursor 에 연결합니다.

```
https://mcp.finquest.space/public/mcp
```

[안내 페이지](https://mcp.finquest.space/) · [데모 영상 2분 27초](https://mcp.finquest.space/demo) · [웹 서비스](https://finquest.space/) · [Glama](https://glama.ai/mcp/connectors/space.finquest/finquest) · 공식 MCP 레지스트리 `space.finquest/finquest`

English summary is [at the bottom](#english).

## 무엇이 다른가

한국 주식 MCP 서버는 여럿 있습니다. 대부분은 OpenDART API 를 그대로 불러 주거나 시세를 가져옵니다. FinQuest 는 공시를 **미리 읽고 정리해 둔 데이터**를 줍니다.

- **회사가 밝힌 실적 변동 이유** — "영업이익이 왜 늘었어?"에 AI 의 추측이 아니라 회사가 정기보고서에 쓴 문장을 그대로 인용하고, 출처 번호와 DART 링크를 붙입니다.
- **정리된 공시 약 9만 건** — 2016년 이후 사업·반기·분기보고서를 표준 양식으로 정리했습니다. 부문·제품·지역별 매출과 영업이익, 생산능력·가동률·시설투자·연구개발비를 분기 시계열로 봅니다 (부문 합계 검증 통과율 99.5%).
- **전 종목 문장 검색** — 'HBM', '판가 인상', '가동률 하락'을 실적 변동 이유로 든 회사를 찾습니다.
- **키 필요 없음** — OpenDART 인증키 발급, 로컬 설치, 회원가입이 필요 없습니다. 주소만 넣으면 됩니다.
- **주가·회사채까지** — 금융위원회 공공데이터의 일별 주가·지수, 장내 회사채, 국고채·회사채 금리 곡선.

대상은 코스피·코스닥 상장사 약 2,650곳입니다. 무료입니다.

## 연결

| 클라이언트 | 방법 |
|---|---|
| Claude (웹·데스크톱·모바일) | 설정 → 커넥터 → 사용자 지정 커넥터 추가 → 위 주소 |
| ChatGPT (Plus 이상) | 설정 → 앱·커넥터 → 고급 → 개발자 모드 → 커넥터 만들기 → 위 주소, 인증 "없음" |
| Claude Code | `claude mcp add --transport http finquest-dart https://mcp.finquest.space/public/mcp` |
| Cursor·기타 | [`examples/mcp.json`](examples/mcp.json) 내용을 설정 파일에 넣기 |

전송 방식은 Streamable HTTP, 인증은 없습니다. 호출 한도가 더 넉넉한 스탠다드판(Google 로그인)은 `https://mcp.finquest.space/standard/mcp` 입니다.

## 실제 답 예시

질문: **"삼성전자 최근 분기 영업이익이 왜 늘었는지 회사 공시 문장으로 알려줘"**

`earnings` 도구가 돌려주는 내용의 일부입니다 (2026년 3분기 분기보고서, 2026-11-16 제출, 2026-12-10 조회).

| 부문 | 매출 YoY | 영업이익 YoY |
|---|---:|---:|
| DS | +344.2% | +1423.8% |
| DX | +7.6% | 적자전환 |
| SDC | -1.3% | +282.6% |
| Harman | +9.5% | +44.4% |

회사가 보고서에 쓴 문장:

> "부문별로는 전년 동기 대비 DX 부문이 6.3% 증가, DS 부문이 313.8% 증가, SDC는 9% 증가하였으며, Harman은 13.6% 증가하였습니다." [S78] II. 사업의 내용 > 4. 매출 및 수주상황

> "선단 노드는 경쟁사의 공급난 및 가격 인상이 당사의 신규 진입 기회로 작용하고 있으며, 2나노 2세대 모바일 제품 양산 시작 및 4나노 HBM B-die 제품 공급 확대 등 견조한 수요를 중심으로 매출 성장 중입니다." [S79] II. 사업의 내용 > 7. 기타 참고사항

질문: **"최근 보고서에서 '판가 인상'을 실적 증가 이유로 든 회사들 찾아줘"**

`search_filings` 도구 결과의 일부입니다 (87건 중).

- **롯데케미칼** 2025 사업보고서, 정밀화학사업부 — "영업이익은 ECH 판가 인상, 반도체 관련 수요 증가, 수출 지역 다변화 및 고부가가치 제품 판매 비중 확대 등 전반적인 수익성 개선에 따라 744억원을 달성하였습니다."
- **HD현대** 2025 사업보고서, 건설장비 — "건설장비 부문은 매출 11조 9,684억원을 기록하였으며, 판가인상 등의 영향으로 영업이익은 5,352억원이 발생하였습니다."

## 이렇게 물어보세요

- SK하이닉스 최근 분기 영업이익이 왜 늘었는지 회사 공시 문장으로 알려줘
- 현대차 지역별 매출 추이를 최근 8분기로 보여줘
- 최근 보고서에서 '가동률 하락'을 이유로 든 회사들 찾아줘
- PER 10배 이하이면서 최근 분기 영업이익이 30% 넘게 늘어난 회사
- 현대자동차에 납품하는 회사와 매출 비중
- AA 등급 이상, 잔존 3년 이하 회사채 중 수익률 높은 순으로

## 도구 (32개)

| 묶음 | 도구 |
|---|---|
| 종목 | `search` `company` `compare` `rank` `screen` |
| 실적·공시 정리 | `earnings` `earnings_season` `financials` `filing` `search_filings` |
| 사업 내용 | `business_trend` `breakdown` `business_rank` `business_search` |
| 시장·주가 | `market` `sectors` `price` `price_events` `technicals` `valuation` |
| 수시공시·지분·위험 | `disclosures` `disclosure_impact` `stake_changes` `risk_check` `governance` |
| 주주환원·일정 | `shareholders` `calendar` |
| 채권 | `bonds` `bond` `bond_curve` `bond_calendar` |
| 기타 | `paper_view` |

도구별 설명은 [`docs/tools.md`](docs/tools.md) 에 있습니다. 서버의 `tools/list` 응답에서 그대로 만든 목록입니다.

## 데이터와 한계

- 출처: 금융감독원 전자공시(DART·OpenDART), 금융위원회 공공데이터.
- 매일 새로 제출된 보고서를 정리합니다. 최신 분기는 보고서 제출(분기 끝 약 45일 뒤) 뒤에 반영됩니다.
- 주가는 일별 종가이고 다음 영업일에 반영됩니다.
- **없는 것**: 장중 실시간 시세, 외국인·기관 수급, 증권사 목표가·컨센서스, 해외·비상장 기업.

공시를 정리한 참고 정보이며 매매를 권하거나 주가를 예측하지 않습니다. 중요한 숫자는 DART 원문으로 확인하세요.

## 이 저장소

서버는 호스팅으로 운영하며 이 저장소에는 연결 방법, 도구 문서, 설정 예시가 있습니다. 서버 코드는 들어 있지 않습니다. 오류 제보와 추가했으면 하는 데이터는 [Issues](../../issues) 에 남겨 주세요. 문의: master@finquest.space

---

## English

**FinQuest** is a hosted, no-API-key MCP server for Korean listed companies (KOSPI/KOSDAQ, ~2,650 firms).

It answers *why* earnings changed with management's own sentences, quoted from DART periodic reports with source references. Behind it are ~90,000 normalized periodic reports (2016–): segment, product and region revenue time series, capacity and utilization, capex and R&D. It also covers financial statements, dividends and buybacks, material disclosures, 5% holder and insider trades, daily prices, listed corporate bonds and yield curves.

- Endpoint: `https://mcp.finquest.space/public/mcp` (Streamable HTTP, no auth)
- Claude Code: `claude mcp add --transport http finquest-dart https://mcp.finquest.space/public/mcp`
- 32 tools, listed in [`docs/tools.md`](docs/tools.md) (descriptions are in Korean)
- Not included: intraday quotes, foreign/institutional flows, analyst consensus, overseas or unlisted companies
- Free. Reference information only, not investment advice.

Contact: master@finquest.space
