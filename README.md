# Mh Slide Pro 위젯 2.0

Slide Pro 슬라이드쇼를 위젯으로 만든 자료입니다.

| 항목 | 내용 |
| --- | --- |
| 종류 | 위젯 (Rhymix 2.x) |
| 버전 | 2.0 (2025-02-04) |
| 설치 경로 | `/widgets/mh_slide_pro` |
| 자료실 | https://moonhouse.co.kr/xemy/578187 |
| 적용 예 | https://moonhouse.co.kr/zbxe |
| 저작자 | 80san (문하우스) |

## 주요 기능

1. Slide Pro 슬라이드 추가 기능을 위젯으로 만들었습니다.
2. Auto Slide를 지원합니다.
3. 슬라이드 아래에 타이틀 / 썸네일 / 네비게이션을 지원합니다.
4. 배경 이미지와 각 Box별 색상을 지정할 수 있습니다.
5. Box 안의 타이틀 / 내용 / 썸네일의 각종 옵션을 지정할 수 있습니다.

**V2.0 변경 사항**

- PHP 8 이상 적용
- CSS 수정 및 보안 보강

![Mh Slide Pro](https://github.com/user-attachments/assets/c9eb27e3-cd2b-4a2a-bd9d-76781f9b0602)

## 요구 사항

- 라이믹스 2.x, **PHP 8 이상**
- 대상 게시판에 글과 썸네일이 있어야 이미지가 나옵니다.

## 설치

1. 압축을 풀어 `mh_slide_pro` 폴더를 `/widgets/mh_slide_pro` 에 업로드합니다.
2. 관리자 > 위젯에서 **Mh Slide Pro** 위젯을 생성합니다.
3. 설정에서 대상 모듈(게시판), 목록 수, Auto Slide 간격, Box 갯수, 배경 이미지·색상, 표시 항목(타이틀·내용·썸네일), 네비게이션을 지정합니다.
4. 위젯 코드를 레이아웃이나 페이지에 붙여 넣습니다.
5. 관리자 > 캐시파일 재생성.

## 구성 파일

```
mh_slide_pro/
├─ conf/info.xml            # 위젯 설정
├─ mh_slide_pro.class.php   # 목록 조회
├─ queries/
└─ skins/default/           # list.html, style.html, css, js, img
```

## 주의 사항

- 이 위젯은 XE 시절의 **Slide Pro 플러그인**을 바탕으로 만들었습니다. Slide Pro 플러그인을 함께 설치할 필요는 없습니다.
- Auto Slide 간격을 너무 짧게 두면 글을 읽을 수 없습니다. 3~5초를 권합니다.
- Box별 색상은 밝은 배경의 이미지와 어두운 배경의 이미지에서 다르게 보입니다. 이미지를 먼저 정하고 색을 맞추세요.
- 썸네일이 없는 글은 이미지 자리가 비어 나옵니다. 게시판 썸네일 설정을 확인하세요.
- 같은 페이지에 슬라이드 위젯을 두 개 이상 넣으면 스크립트가 서로 영향을 줄 수 있습니다. 한 페이지에 하나만 두는 편이 안전합니다.
