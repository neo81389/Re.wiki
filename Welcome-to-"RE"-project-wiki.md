# Project: RE
Project to make your old Android smartphone into a SmartSpeaker

집에서 사용하지 않는 안드로이드 스마트폰을 스마트 스피커로 만들기 위한 프로젝트입니다.

# Structure/구조
프로젝트는 안드로이드 스마트폰을 위해 만들어졌으며 최소 SDK버전은 16입니다(14로 낮출계획입니다.)

## Re프로그램의 구상도
![](https://github.com/neo81389/I-m-no-photographer/blob/master/Screen%20Shot%202019-03-26%20at%2020.32.13.png)

Project: RE의 전체 구상도는 위 그림과 같습니다.

Firebase에 서버를 두고 사용자의 스마트폰과 Re앱을 설치한 폰이 연동하게됩니다. 

서버를 사이에 두고 사용자는 스마트폰으로 Re앱의 다양한(알람, wifi, 기기상태 등등)관리가 가능합니다.

다만 Stand-alone하기 바란다면 사용자의 컨트롤용 앱은 필요없습니다. 그에 따른 기능들도 지원가능하지 않을것입니다.


Re앱은 Re가 직접 작동하는 "MainApp"이 있고 MainApp을 사용자가 손대지 않아도 자동으로 업데이트해주고 문제가 생겨 다운이되더라도 다시 회생시키는 "Updater"가 연동되어 작동합니다.

## MainApp 구성
![](https://github.com/neo81389/I-m-no-photographer/blob/master/Screen%20Shot%202019-03-26%20at%2020.32.14.png)
MainActivity에선 일단 TTS와 STT를 관장합니다.

STT로 받아들여온 값중 프로그램을 부르는 이름(유저에 따라 다양하게 선택가능합니다, 다만 현재 프로그램은 "마크"), 즉 "마크"가 포함(contain)되어있으면 "Callname"함수를 부릅니다.

함수 Callname은 받아들여진 값을 가지고 Input.class로 넘겨줍니다.

Input.class에서는 String값으로 저장된 input값을 voiceinput으로 다시 저장해준후, if부터 else까지 가정문을 지나가며 각 가정문이 원하는 단어가 있는지 검사받게됩니다.

예) if(voiceinput.contains("날씨")){}

가정문이 원하는 단어가 포함되어있으면 가정문에 포함된 내용을 실행합니다.

시간과 관련된 질문일 경우if문은 Time.class를 부를 것입니다.

이러한 클래스는 Time을 포함하여 Weather, Search, introducing등의 클래스등이 있습니다(더 추가될 것입니다 [readme](https://github.com/neo81389/Re/blob/master/README.md/)의 "Feature"을 참조하세요)

각 클래스에서 실행해진 값은 실행되고 프로그램이 반환할 대답은 "resultoutput'변수에 저장됩니다.

MainActivity의 callname함수는 TTS를 이용하여 resultoutput값을 스피커로 출력합니다.