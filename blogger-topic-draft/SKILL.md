---
name: blogger-topic-draft
description: 주제를 받아 자료 조사, 글 초안, 이미지 카드, Blogger 임시저장까지 진행한다. Blogger(블로그스팟)에 올릴 글을 써달라고 할 때 사용.
---

# Blogger 주제 글 초안

## 필요한 것
- Claude in Chrome 확장, Blogger에 로그인된 Chrome
- 작업하는 동안 PC가 켜져 있을 것

## 시작할 때 확인
주제, 대상 블로그, 라벨(카테고리), 글 하단에 넣을 안내 문구와 링크.
이미 알려준 것은 다시 묻지 않는다.

## 원칙
- 게시, 발행, 업데이트 버튼은 누르지 않는다. 사용자가 직접 누른다.
- 확인하지 못한 사실은 쓰지 않거나 "확인하지 못했다"고 밝힌다.
- 접근이 막힌 사이트는 우회하지 않는다. 필요하면 사용자에게 내용을 붙여달라고 한다.

## 순서
### 1. 자료 조사
주최 측, 기관의 공식 안내를 먼저 보고 언론 기사로 보충한다.
한국 독자용 글은 한국 자료를 우선한다. 날짜, 가격, 주소는 출처를 남긴다.

### 2. 초안
제목, 도입, 소제목별 본문, 확인할 점, 하단 안내 순서.
장소를 소개하는 글은 주소, 공식 안내 링크, 지도를 함께 넣는다.

### 3. 이미지
사진 우선순위: 사용자가 준 사진 → 공공누리 제1유형 → 위키미디어 공용.
- 사진마다 이용 조건과 저작자를 확인하고 카드와 글에 출처를 적는다.
- 다른 장소, 다른 시기의 사진이면 그렇게 표시한다.
- 맞는 사진이 없으면 먼저 알린다.
카드는 1280x720, 사진 위에 어두운 그라데이션을 깔고 글자를 얹는다.

### 4. Blogger에 넣기
- 본문: 작성 화면의 편집 영역에서 `execCommand('insertHTML', ...)`
- 지도: `https://maps.google.com/maps?q=<주소>&hl=ko&z=15&output=embed` iframe
- 이미지: 업로드 창은 자동 조작이 안 될 수 있다.
  canvas로 카드를 만들고 편집 영역에 paste 이벤트를 보낸다.

```js
// d = 편집 iframe의 document, w = window. 커서를 넣을 위치에 둔 뒤 실행
const blob = await new Promise(r => canvas.toBlob(r, 'image/jpeg', 0.88));
const dt = new w.DataTransfer();
dt.items.add(new w.File([blob], 'card.jpg', { type: 'image/jpeg' }));
d.body.dispatchEvent(new w.ClipboardEvent('paste',
  { clipboardData: dt, bubbles: true, cancelable: true }));
```

이미지 주소가 googleusercontent로 바뀔 때까지 기다린 뒤 다음 장을 넣는다.

### 5. 확인
- 임시저장 글은 새로고침해서 이미지와 본문이 남았는지 본다.
- 이미 게시된 글은 자동 저장이 되지 않는다. 새로고침하지 말고,
  화면을 열어둔 채 사용자에게 업데이트를 눌러달라고 한다.

## 주의
Blogger 화면이 바뀌면 이미지 넣는 방식이 동작하지 않을 수 있다.
