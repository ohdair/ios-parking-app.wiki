Welcome to the ios-parking-app wiki!

### 💡 그라운드 룰
```
1차 완성 기간 (23. 05. 17. ~ 23. 05. 31.)
 --> 설계
 --> 1주차 공공데이터 API 확인
 --> 2주차 데이터 설계 및 관리
 --> 3주차 뷰 생성
2차 리팩터링 예정
```

### 💡 혼자하는 회의
날짜 | 주제 | 회의록
-- | -- | --
23-05-18 | 앱 설정 및 API 신청 | [1차 회의](https://github.com/ohdair/ios-parking-app/wiki/2023-05-18)
23-05-21 | API 통신 | [2차 회의](https://github.com/ohdair/ios-parking-app/wiki/2023-05-21)
23-05-24 | 데이터 변환 | [3차 회의](https://github.com/ohdair/ios-parking-app/wiki/2023-05-24)
23-05-29 | 코어 데이터 트러블 | [4차 회의](https://github.com/ohdair/ios-parking-app/wiki/2023-05-29)
ﾠﾠ| ‣ 추가 리팩터링 |
23-06-07 | 에러 해결 및 구조 재설계 | [5차 회의](https://github.com/ohdair/ios-parking-app/wiki/2023-06-07)


### 💡 버그 리포트

- HTTP의 통신은 보안상 차단 - [이동](https://github.com/ohdair/ios-parking-app/wiki/2023-05-21)

- URL로 변환 과정에서 Encoding된 문자를 Encoding - [이동](https://github.com/ohdair/ios-parking-app/wiki/2023-05-21)

### 💡 개발 문서화


### 💡 커밋 템플릿
```
# <타입>: <제목>
##### 제목은 최대 50 글자까지 한 줄로 입력 ############## -> |

# 본문 작성
######## 본문은 한 줄에 최대 72 글자까지만 입력 ########################### -> |

# --- COMMIT END ---
# <타입> 리스트
#   feat     : 기능 (새로운 기능)
#   fix      : 버그 (버그 수정)
#   refactor : 리팩토링
#   style    : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   docs     : 문서 (문서 추가, 수정, 삭제)
#   test     : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   chore    : 기타 변경사항 (빌드 스크립트 수정 등)
# ------------------
#   제목은 명령문으로
#   제목 끝에 마침표(.) 금지
#   제목과 본문을 한 줄 띄워 분리하기
#   본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
#   본문은 한 줄을 작성하고 . 마침표를 찍어서 분리한다.
# ------------------
```
