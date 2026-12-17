# GYUFITTER (규피터)

부산진구·서면 기반 골프채 그립·슬리브 교체 & 샤프트 피팅 공방의 **고객용 접수·예상 공임 페이지**입니다.

- 인스타그램: [@gyufitter](https://instagram.com/gyufitter)
- 페이지 주소(GitHub Pages 활성화 후): <https://jgc891-boop.github.io/gyufitter/>

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체. 외부 라이브러리·폰트 없이 이 파일 하나로 동작합니다. |
| `README.md` | 이 문서. |

## 페이지에서 되는 일

1. 작업 종류 선택 — 그립 교체 / 슬리브 교체 / 샤프트·피팅 상담
2. 클럽 구성 프리셋과 수량 스테퍼 (1~14자루)
3. 그립·부품 준비 여부(직접 지참 / 공방 보유·추천)와 진행 방식(방문 / 픽업 / 택배 왕복)
4. 고객명, 클럽·그립 모델, 희망 일정, 특이사항 입력
5. 예상 공임 자동 계산 (참고 기준)
6. **접수 내용 정리 & 복사하기** → 정리된 문의문을 화면에 보여 주고 클립보드에 복사한 뒤, `인스타 DM(@gyufitter)으로 바로 보내기` 버튼으로 `https://ig.me/m/gyufitter` DM 창을 엽니다.

헤더와 하단에 인스타그램 배지(`@gyufitter` → <https://instagram.com/gyufitter>)가 있습니다.

고객이 입력한 내용은 서버로 전송되지 않습니다. 저장·전송 없이 브라우저 안에서만 처리됩니다.

## 기준 공임 바꾸는 곳

`index.html` 안의 아래 값만 고치면 페이지 전체 금액이 바뀝니다.

```js
var PRICE = {
  grip: 5000,    // 그립 교체: 자루당
  sleeve: 25000  // 슬리브 교체: 건당
};
```

## GitHub Pages 켜기

저장소 **Settings → Pages** 에서

- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)`
- **Save**

주소는 <https://jgc891-boop.github.io/gyufitter/> 입니다.

## 개인정보 원칙

이 저장소는 공개입니다. 전화번호, 자택 주소, 그 밖의 개인정보는 넣지 않습니다. 문의는 페이지에서 복사한 내용을 인스타 DM(@gyufitter)·당근 채팅·문자로 받는 방식입니다.
