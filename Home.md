Welcome to the ios-parking-app wiki!

추가 공부를 해야 하는 부분:
1. App Delegate, SenceDelegate의 다른 점은? - main 스토리보드 지웠으면서 rootViewController 설정
2. URLSessionDataTask 중간에 중지하도록 하는 것에 대해서

트러블 슈팅!
1. API와 통신하는 과정에서 검색을 하기엔 미흡하기에 데이터를 받아서 활용을 해야될 거 같다
 - 동작 : 주차장 옵션(공영, 노상, 무료 등)을 검색하는 데 좋을 수 있으나 사용자 입장에서 생각을 해보면 주로 현재 위치 기반 혹은 어떤 지역 근처의 주차장을 알기 원하리라 생각됩니다
 - 이유 : API에서 검색을 하는 경우에는 정확한 주차장 이름 혹은 위/경도가 정확해야 검색 결과를 보여줌. 또한 위/경도가 없는 데이터도 있음
> 데이터는 [문서](https://www.mois.go.kr/frt/bbs/type001/commonSelectBoardArticle.do?bbsId=BBSMSTR_000000000016&nttId=46683#none)를 통하여 정보를 제공