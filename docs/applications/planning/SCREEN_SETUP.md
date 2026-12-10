# 화면 앱 제작 준비

Apple Silicon 맥과 macOS 13 이상, 뿌리 통합 설치판을 사용합니다. 소스에서 화면 앱을 빌드할 때는 Xcode 또는 Command Line Tools의 Swift 컴파일러가 필요합니다.

## 개발터에서
실습 파일을 열고 화면 앱 제작 기능으로 실행 파일을 만듭니다. 생성할 앱 이름과 새 출력 위치를 지정합니다.

## 터미널에서
설치 위치가 다음과 같다면 아래처럼 실행합니다. 설치 위치가 다르면 경로를 실제 위치에 맞게 바꿉니다.

~~~sh
PPURI="$HOME/Applications/PPURI Suite 0.1.0-preview.2/뿌리 개발터.app/Contents/MacOS/ppuri"
"$PPURI" emit-app "11-greeting-app.ppuri"
"$PPURI" app "11-greeting-app.ppuri" "$HOME/Desktop/뿌리인사앱.app"
open "$HOME/Desktop/뿌리인사앱.app"
~~~

첫 명령은 Swift 화면 소스를 생성하고, 두 번째 명령은 앱을 빌드합니다. 명령은 예제 파일이 있는 폴더에서 실행하세요. 기존 앱과 겹치지 않는 출력 이름을 사용하세요.

화면 프로그램에 일반 콘솔용 check 또는 run을 적용하지 않습니다. 창을 여는 것과 버튼 및 입력에 대한 동작 검증은 별도의 단계입니다.
