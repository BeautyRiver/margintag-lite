# 마진태그 Lite

온라인 쇼핑몰의 할인, 묶음 판매, 광고비를 비교하는 한국어 마진 계산기입니다. 회원 가입 없이 단일 상품을 계산할 수 있습니다. HTML, CSS, JavaScript로 동작합니다.

**[무료 마진 계산기 열기](https://beautyriver.github.io/margintag-lite/)** · [오프라인용 무료 파일 받기](https://github.com/BeautyRiver/margintag-lite/releases/latest/download/MarginTag-Lite.zip)

![마진태그 무료 할인 마진 계산기](docs/og.png)

## 20% 할인하면 얼마나 더 팔아야 할까요?

개당 25,000원인 상품의 원가가 9,000원이고 수수료가 10%라고 가정합니다. 주문마다 배송비 3,000원, 포장비 500원, 광고비 2,000원이 듭니다.

| 행사 | 결제액 | 주문당 공헌이익 | 마진율 | 정상가 100건과 같은 이익 |
| --- | ---: | ---: | ---: | ---: |
| 정상가 | 25,000원 | 8,000원 | 32% | 100건 |
| 20% 할인 | 20,000원 | 3,500원 | 17.5% | 229건 |
| 1+1 | 25,000원 | −1,000원 | −4% | 달성 불가 |

할인율을 조절하고 **행사 비교**에서 같은 주문 비용으로 계산한 결과를 확인하세요. 1+1은 상품 두 개를 한 상자에 보내며 광고비와 배송비는 한 번 반영합니다.

- [목표 마진율로 최대 할인율 계산하기](https://beautyriver.github.io/margintag-lite/discount.html)
- [1+1과 한 개 반값 판매 비교하기](https://beautyriver.github.io/margintag-lite/one-plus-one.html)
- [손익분기 ROAS와 광고비 한도 계산하기](https://beautyriver.github.io/margintag-lite/roas.html)

## 실행과 검산

압축 파일을 풀고 `index.html`을 브라우저에서 엽니다. 별도 설치나 서버가 필요 없습니다. 저장한 조건은 현재 브라우저 저장소에 남으며 환경에 따라 파일 이동이나 데이터 삭제 시 사라질 수 있습니다. 계산기에 입력한 정보는 외부 서버로 전송하지 않습니다.

판매자 부담 할인 후의 상품 매출에서 수수료, 매입비, 배송비, 광고비와 기타 변동비를 뺍니다. 세금과 고정비는 별도이며 실제 수수료율과 부과 방식은 입점처의 정산서를 확인하세요. 예시의 목표 마진율 15%에서 최대 할인율은 22.66%입니다. 22.67%를 입력하면 목표에 미달합니다.

<a id="versions"></a>
## 버전 안내

Lite는 단건 계산과 행사 비교를 무료로 제공합니다. 여러 상품의 원가표를 한꺼번에 확인해야 하는 분을 위해 CSV 일괄 검사와 적자 필터를 갖춘 별도 오프라인판 마진태그 Pro도 준비하고 있습니다. 예정가는 1회 9,900원이며 현재 주문은 받지 않습니다.

[릴리스 목록](https://github.com/BeautyRiver/margintag-lite/releases)에서 무료판 업데이트를 확인하세요. GitHub에 로그인한 경우 **Watch → Custom → Releases**를 선택해 새 버전 소식을 받을 수 있습니다. [기능 제안과 오류 제보](https://github.com/BeautyRiver/margintag-lite/issues)에는 실제 원가표나 연락처를 올리지 마세요.
