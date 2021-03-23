# 웹 자판기

## 미션 요구사항
 - Server 환경 구성
    - Express 를 설치하고 로컬서버환경을 구성한다.
    - 웹 배포환경을 찾아서 시도한다.
 - JavaScript
    - Webpack, babel을 직접 구성한다.
    - ES Modules 활용
    - 여러가지 객체를 나눠서 개발한다.
    - View 객체와 Model(state를 변경시키는 역할의)을 구분해서 개발한다.
    - 비동기에서 Promise패턴을 적극 활용한다.
  - 금요일 데모 😀
     - 어떤 협력과정을 거치며 팀으로 미션을 수행했는지
     - 동작데모

### 코드 요구사항
- [x] ‘지갑화면'에서 동전을 누르면 진행화면에 금액이 표시된다. 지갑화면에서 동전 갯수와 총액도 같이 변경된다.
- [x] 투입된 금액이 충족되면 구매할 수 있는 상품의 상품이름 색상이 다른 색으로 변한다.
- [x] 상품을 선택하면 2초 뒤에 상품이 배출된다. 
- [x] 돈 투입후 5초 동안 입력이 없으면 투입된 금액은 반환되고, 지갑에 다시 돈이 채워진다. 
- [x] 5초 안에 상품을 선택하면 상품이 나오고, 투입금액을 추가로 넣으면 다시 5초동안 기다린다.
- [x] 상품은 재고가 존재한다. 몇개가 남았는지는 자판기 내부에서 관리되야 한다. 상품이 없을때는 상품선택이 안된다.
- [x] 모든 이벤트는 메시지창 화면에 표시돼야 한다.

### 구성
- 상품화면
  - ProductModel, ProductView
- 진행화면
  - ProgressModel, ProgressView
- 지갑화면
  - WalletModel, WalletView

### 기능
- ProductModel
  - 각 상품의 재고, 가격등의 상태값 저장
    - app.js의 productData 객체에서 보관
  - 상품 선택 이벤트 발생시 재고상태 변경
    - sell()
    - progress으로 가격 정보 전달 기능 추가 필요
  - Progress에서 잔액 변경시
    - inputMoneyEvent() -> 현재 잔액으로 구입가능한 리스트 view로 notify() 
- ProductView
  - 상품 선택 이벤트
    - selectProduct()
  - 구매 가능 상품 표시
    - addHighlight()
- ModelProgress
  - 5초 카운트
    - 지나면 돈뱉고 돈넣을때마다 5초 초기화, 혹은 반환버튼 클릭
    - returnMoney()
  - 지갑에서 받은 돈 저장
    - inputMoney() 
  - 상품 선택시 가격만큼 차감
    - deductMoney()
  - 투입될때마다 자신이 가지고 있는 돈 ModelProduct에 전달
- ViewProgress
  - 모든 이벤트는 메시지창 화면에 표시돼야 한다.
     - 지갑에서의 돈 입력
     - 상품 선택 및 출력
     - ModelProgress에서의 반환
  - 돈 입출력시 마다 새로 ModelProgress의 money state확인해서 새로 렌더링
- ModelWallet
   - [{id:5000, count:2},{id:10000, count:1}]
   - 버튼 클릭시 --count
   - 반환시 ++count
- ViewWallet
   - 지갑에서의 돈 입출력 이벤트 발생시마다 Model에서 객체리스트를 전달받아 렌더링
      - 단위별 카운트, 총금액 reduce