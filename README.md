# 이지램스 베이직 for Claude

한국 임대인과 임대사업자를 위한 월세·임대관리 플러그인입니다. 임차인 월세 납부 관리에 필요한 월별 수납, 미납과 연체료, 계약 만기, 공실을 Claude에서 확인합니다. 임대주택·오피스텔·상가에 사용합니다. 누구나 이지램스 베이직에 가입해 바로 시작하고, 계약을 등록하기 전에는 샘플로 체험할 수 있습니다. 계약을 직접 관리하는 중개사도 사용할 수 있습니다.

[English](#english)

## 할 수 있는 일

| 스킬 | 하는 일 | 이렇게 물어보세요 |
|---|---|---|
| `rental-overview` | 계약 현황, 만료 예정 계약, 공실을 정리합니다. | 90일 안에 끝나는 계약과 빈 호실을 보여 줘. |
| `unpaid-check` | 미납액을 원금과 연체료로 나누고 안내문 초안을 씁니다. | 납기가 지난 미납을 원금과 연체료로 나눠 줘. |
| `monthly-collection` | 월별 청구액, 수납액, 입금액을 비교합니다. | 지난달 청구액과 실제 입금액을 비교해 줘. |

## 시작하기

1. [이지램스 베이직](https://ezrems-basic.pages.dev/?utm_source=claude&utm_medium=directory&utm_campaign=basic_launch) 계정이 필요합니다. 처음이면 [회원가입](https://ezrems-basic.pages.dev/signup?utm_source=claude&utm_medium=directory&utm_campaign=basic_launch)을 먼저 해 주세요. 누구나 가입할 수 있습니다.
   - 카카오나 Google로 가입했다면 베이직에 로그인한 뒤 내 정보의 [비밀번호](https://ezrems-basic.pages.dev/me?tab=password)에서 비밀번호를 먼저 정해 주세요. Claude 연결에는 이메일과 비밀번호가 필요합니다.
2. 플러그인을 추가한 뒤 `ezrems-basic` 서버를 연결하고 베이직 이메일과 비밀번호로 로그인합니다.
3. 처음에는 체험용 샘플 계약만 조회합니다. 직접 등록한 실제 계약도 보려면 로그인 화면에서 실제 계약 조회를 선택합니다.
4. "내 샘플 계약의 임대 현황을 요약해 줘"라고 물어 연결을 확인합니다.

자세한 방법은 [사용 안내](https://mcp-basic.ezrems.com/guide)에 있습니다.

## 데이터 처리

- 이 플러그인은 `https://mcp-basic.ezrems.com/mcp` 한 곳에만 연결합니다. 프로그램 코드는 들어 있지 않습니다.
- Claude가 도구를 호출할 때 검색어, 기간, 자료 구분 같은 조회 조건이 이지램스 베이직 서버로 전달됩니다.
- 조회 결과는 Claude 대화로 전달됩니다. 건물 이름, 호실, 계약 기간, 보증금, 월세, 관리비, 미납액, 연체료, 청구·입금 합계가 포함될 수 있습니다. 임차인 이름, 연락처, 계좌번호는 제공하지 않습니다.
- 직접 등록한 계약만 조회하며, 다른 회원에게 공유받은 계약은 제외합니다.
- 연결이 만료되면 다시 로그인해야 합니다. [연결된 앱 관리](https://mcp-basic.ezrems.com/mcp/connections)에서 언제든지 해제할 수 있습니다.

## 하지 않는 일

계약 등록·변경, 청구 확정, 문자 발송, 결제를 하지 않습니다. 은행 계좌와 연결하지 않으며, 입금은 이지램스 베이직 웹에서 등록한 내역을 기준으로 보여 줍니다.

## 문의

- 지원: support@zeons.co.kr
- [개인정보처리방침](https://ezrems-basic.pages.dev/about/privacy) · [이용약관](https://ezrems-basic.pages.dev/about/terms)

---

## English

Rental property management and rent payment tracking for landlords in Korea. This plugin connects Claude to ezREMS Basic, a service that landlords and real estate agents use to manage leases and rent. It adds three skills:

- **rental-overview** summarizes leases, upcoming expirations and vacant units.
- **unpaid-check** separates overdue principal from late fees and drafts a reminder for you to review.
- **monthly-collection** compares monthly billing, collections and cash received.

**Requirements.** You need an ezREMS Basic account. Anyone can [sign up](https://ezrems-basic.pages.dev/signup?utm_source=claude&utm_medium=directory&utm_campaign=basic_launch). If you signed up with Kakao or Google, sign in to ezREMS Basic and [set a password](https://ezrems-basic.pages.dev/me?tab=password) first. Connect the `ezrems-basic` server and sign in with your email and password. Only sample leases are available until you choose to include your own leases on the sign-in page.

**Data handling.** The plugin connects only to `https://mcp-basic.ezrems.com/mcp` and contains no program code. Tool calls send search terms, periods and dataset choices to ezREMS Basic. Results are returned to your Claude conversation and can include building names, unit numbers, lease dates, deposits, rent, fees, overdue amounts and payment totals. Tenant names, contact details and bank accounts are not returned. You sign in again when a connection expires, and you can remove it at any time.

**Limits.** The plugin is read-only. It does not create or change leases, send messages, process payments or connect to bank accounts. Payment figures come from deposits recorded in ezREMS Basic.

**Support.** support@zeons.co.kr · [Privacy policy](https://ezrems-basic.pages.dev/about/privacy) · [Terms](https://ezrems-basic.pages.dev/about/terms)
