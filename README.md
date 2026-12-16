# TRIP · Bluefy 목적지 전송

아이폰 Bluefy에서 [목적지 전송 화면](https://dvmpak.github.io/trip-bluefy/)을 엽니다. 방문 로그인과 API 키가 필요 없습니다.

전체 Plus Code 또는 GPS 좌표를 입력하거나, 짧은 Plus Code + 국내 지역명을 붙여넣어 Photon / OpenStreetMap으로 지역을 조회합니다. 위치 확인 후 BLE 연결 → ESP32로 전송 순서로 사용합니다. 지역 조회에는 인터넷이 필요하며 모호한 결과는 지도에서 확인해야 합니다.

이 저장소는 정적 목적지 입력 화면만 포함합니다. ESP32에는 호환 BLE 펌웨어가 별도로 필요하며 실제 iPhone/ESP32 무선 전송은 아직 검증하지 않았습니다. 설정 탭에서 기기의 와이파이 목록(우선순위 순서)과 신호등 정보 API 키도 저장할 수 있습니다. 키와 비밀번호는 기기로만 보내고 브라우저에는 남기지 않습니다.

지역 검색: [Photon](https://github.com/komoot/photon), 지도 데이터: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). 공개 Photon 서비스는 개인용 드문 조회에 사용하며 가용성은 보장되지 않습니다.
