Welcome to the Sylvanas wiki!

1. Ionic 안드로이드로 실행하기
  * sudo ionic run --device --target:(device ID) android

1. Ionic App Icon 추가하기
  * /resources/Icon.png 파일 추가
  * sudo ionic resources --icon

1. Ionic App Splash Image 추가하기
  * /resources/Splash.png 파일 추가
  * sudo ionic resources --splash
  * 최대 사이즈 2208x1242

1. 남에꺼 포크 안따고 바로 작업하려면
  * Clone in Desktop 버튼으로 누르면 바로 받아올 수 있음

1. Crosswalk (http://blog.ionic.io/crosswalk-comes-to-ionic/)
  * sudo ionic browser add crosswalk

1. Android Release Build 를 위한 Keychine 생성
  * http://forum.ionicframework.com/t/ionic-toturial-for-building-a-release-apk/15758
  * 엇,, 이거 왜 빌드파일은 생성되고 RUN이 안되지..

1. Atom 에서 Key Binding 추가
'.editor':
  'cmd-alt-l': 'editor:auto-indent'

1. INSTALL_PARSE_FAILED_INCONSISTENT_CERTIFICATES
  * 현재 Device에 설치되어 있는 앱과 충돌나서 발생하는 문제, 삭제후 재실행

1. xCode Archive 할때 Uncategorized Error 나는것
  * 이거 ios 빌드할 때 폴더 권한이 자꾸 없어져서 그런거임
  * $ sudo chown -R userid .

1. ipa파일 배포할 수 있는 사이트
  * Xcode->Product->Archive->Export
  * http://www.diawi.com/