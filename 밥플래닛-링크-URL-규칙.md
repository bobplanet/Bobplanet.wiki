# 개요
- 밥플래닛 홈페이지나 구글플레이스토어/T스토어 상품상세페이지로의 랜딩URL에 전달되는 GA 패러미터를 정의

# 패러미터 정의
- 밥플래닛 홈페이지 랜딩 URL의 경우 [URL작성도구 by 구글](https://support.google.com/analytics/answer/1033867?hl=ko)을 이용해서 작성해도 무방
- 단, 구글플레이 랜딩 URL의 경우 아래 패러미터들이 통째로 referrer로 넘어가므로 주의

## utm_source
- 목적: 트래픽을 직접 보낸 소스를 정의
- google: 구글. 구글광고 및 구글플레이스토어 등에 사용
- facebook: 페북 페이지 및 페북 광고에 사용
- pnet: 우리들 이야기
- blind: 블라인드
- tstore: T스토어
- frontgate: 식당 정문 포스터
- reargate: 식당 후문 NFC 스티커
- main: 밥플래닛 메인 페이지
- eventpage: 밥플래닛 이벤트 페이지
- conference: PUNCH 발표 등 오프라인 컨퍼런스

## utm_medium
- 목적: 트래픽을 유도하는 매체의 타잎을 정의
- ad: 광고 타잎
- site: 사이트 타잎. http://bobplanet.kr 및 페이스북 페이지 등
- store: 앱스토어 타잎
- offline: 포스터 등 오프라인 venue 타잎

## utm_campaign
- 목적: 특정 프로모션의 식별자. 프로모션 진행할 때마다 추가함.
- launch_201512: 런칭 프로모션
- PartBadge: 메인페이지의 기본 다운로드 캠페인명
> 참고: Google Play 다운로드 버튼만들기를 클릭하면 PartBadge 캠페인으로 자동생성됨 


## utm_content
- 목적: A/B테스트와 같이 기능적으로 동일하나 노출되는 '내용'이 다른 경우 사용

# 샘플 URL
- 페이스북 광고(A type)에 올라간 밥플래닛 홈페이지 랜딩 URL
 - http://bobplanet.kr/?utm_source=facebook&utm_medium=ad&utm_content=Atype&utm_campaign=launch_201512
- P넷에 올라간 밥플래닛 런칭 알림 게시글의 구글플레이스토어 랜딩 URL
 - https://play.google.com/store/apps/details?id=kr.bobplanet.android&referrer=utm_source%3Dpnet%26utm_medium%3Dsite%26utm_campaign%3Dlaunch_201512