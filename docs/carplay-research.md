# CarPlay에서 관찰한 범위

기존 Mac 실험에서 카카오내비를 실행하고 CarPlay Simulator 환경의 RouteGuidanceUpdate 및 Maneuver 기록을 확인했습니다. 실차 연결 시 수집한 iPhone 로그만으로는 스팅어 AVN이 같은 안내를 받았는지 확정하지 못했습니다.

재현할 때는 경로 시작, 다음 회전, 재탐색, 취소를 같은 순서로 비교합니다. 스마트폰 이벤트, 수신 측 관찰, 최종 표시를 다른 열에 기록합니다. 관측할 수 없는 값은 미확인으로 둡니다. Android Auto에는 별도 검증이 필요합니다.
