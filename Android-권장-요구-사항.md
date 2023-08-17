# 📌 2차 권장 요구사항
### 데모 APK 배포
우리는 PlayStore에 실제로 배포하기 전에 QA를 하거나 여러 사용자에게 테스트를 해봐야 할 필요가 있습니다.
그래서 앱을 실제 게시하기 전에 데모 APK를 배포하여 테스트합니다.
데모 APK를 배포하는 방법으로는 크게 Play Store의 내부테스트를 이용하는 것과 Firebase 베타 테스터 배포가 있습니다.
<br>
저희는 우선 Firebase를 이용했습니다. 모두 데모 APK 배포가 처음이었기에 더 쉽다는 Firebase를 선택했습니다.
APK를 추출하여 Firebase에 올리면 등록된 테스터가 해당 APK를 다운 받는 방식으로, 공유 방식 자체는 슬랙에 APK를 올리는 것과 다르지 않습니다. 테스터를 등록하고 그룹으로 관리하며 메일을 보내 알려준다는 점에서 차이가 있다고 생각합니다.
<br>
하지만 추후 데모 APK 배포 방식을 PlayStore 내부테스트로 변경했습니다.
APK 파일을 직접 다운 받아 설치하는 방식보다 PlayStore에서 바로 설치할 수 있는 점이 장점이라고 생각됐기 때문입니다.
[[당시 진행했던 테스트 링크](https://play.google.com/apps/internaltest/4701303305491959301)](https://play.google.com/apps/internaltest/4701303305491959301)
<br>
그러므로 향후 데모 APK 배포는 PlayStore 내부테스트로 진행하게 될 예정입니다.
<br>
<br>
### 테스트 전략 수립 및 테스트 자동화
저희는 도메인 테스트와 뷰모델 테스트를 고려했지만 시간 상의 문제로 뷰모델 테스트는 진행하지 못했습니다.
그래서 도메인 유닛 테스트만 진행하였습니다.
<br>
github action을 통해 테스트 검사를 자동화 시켰으며 [[yml파일](https://github.com/woowacourse-teams/2023-naaga/blob/dev/.github/workflows/android_ci.yml)](https://github.com/woowacourse-teams/2023-naaga/blob/dev/.github/workflows/android_ci.yml)에 규칙이 작성되어있습니다.
도메인 유닛 테스트뿐만 아니라 ktlint, 빌드 테스트 또한 자동화 시켰습니다.
검사는 각 `feature` 브랜치에서 `develop` 브랜치로 pull request를 생성했을 때 발생합니다.
<br>
이를 통해 ktlint가 맞지 않거나, 빌드가 성공하지 않거나, 유닛 테스트가 성공하지 않으면 `develop` 브랜치에 머지하지 않도록 합니다.
<br>
<br>
# 📌 3차 권장 요구사항
### 🖇️ Firebase 연동
<img width="200" alt="11" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/04da46f4-e209-42c2-8c20-094e31b583df"> <br>
<img width="548" alt="22" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/c1917019-c318-42e7-a175-a54481edb523"> <br>
<img width="600" alt="33" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/b5e83ae4-773f-4a66-b881-ee27037683c4">

### 📈 Firebase Analytics 모니터링 환경 구축
* 커스텀 데이터 로깅을 통해 사용자의 앱 사용 통계 제공 <br><br>
<img width="600" alt="image (3)" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/43930d4f-4f14-4ed2-81ab-e5334fc87c82"> <br>
<img width="600" alt="image (4)" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/6cfdf3d9-0645-4820-bd97-273abf0d689f"> <br>
<img width="600" alt="image (5)" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/2ed281db-f908-41aa-b662-d3f4a1bb86a1">

### 🛠️ Firebase Crashlytics 모니터링 환경 구축
* 앱의 비정상 종료를 목록화해 상황 정보 제공<br>
* 이를 통해 비정상 종료 원인 유추 가능 <br><br>
<img width="600" alt="image (6)" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/59fa4457-ff99-49cc-8d1a-66a7044173dd"> <br>

### 🔖 로그 설계
* 모니터링을 위한 커스텀 데이터 로깅 설계 필요
* 서버 통신 모니터링
> 서버 연결 시 발생할 수 있는 다양한 상황들을 지속적으로 모니터링함으로써 유지보수에 도움을 받음
> 서버 연결 에러 시 해당 에러 LiveData의 observer에 로깅 달기
<img width="600" alt="image (7)" src="https://github.com/woowacourse-teams/2023-naaga/assets/83613106/e97a31c3-b6e8-41eb-b002-37b602fbeac3">

# 📌 4차 권장 요구사항
### 난독화
나아가 안드로이드 팀은 proguard를 통해 난독화를 진행했습니다.
난독화 툴에 대해 찾아본 결과 proguard, dexguard, allatori가 대표적이었습니다.
dexguard와 allatori는 유료이므로 안드로이드 스튜디오에서 무료로 제공하는 proguard를 사용했습니다.
proguard는 식별자를 난독화해줍니다.
<br>
proguard는 [[build.gradle](https://github.com/woowacourse-teams/2023-naaga/blob/49d18001e1f6bb0c563c51043a328772a85ece98/android/app/build.gradle#L30C5-L35C6)](https://github.com/woowacourse-teams/2023-naaga/blob/49d18001e1f6bb0c563c51043a328772a85ece98/android/app/build.gradle#L30C5-L35C6)에서 설정할 수 있으며 저희는 릴리즈 모드에서만 적용되도록 설정했습니다.
```groovy
buildTypes {
    release {
        minifyEnabled true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
    }
}
```
<br>
하지만 난독화를 하면 안 되는 파일들도 존재하는데요, 해당 파일들을 [[proguard-rules.pro](https://github.com/woowacourse-teams/2023-naaga/blob/dev/android/app/proguard-rules.pro)](https://github.com/woowacourse-teams/2023-naaga/blob/dev/android/app/proguard-rules.pro) 파일에서 제외해줍니다.
저희는 외부 라이브러리인 `kakao sdk`, `OkHttp3`, `Retrofit2`, `Glide`에 대해서 처리를 해주었습니다.
<br>
<br>
### 시멘틱 버저닝
저희는 아래와 같은 형식으로 버전을 기록하고 있습니다.
```
Major.Minor.Patch (ex 1.0.0)
```
* 이전 버전과 호환되는 버그 픽스의 경우 Patch를 증가시킵니다.
* 이전 버전과 호환되는 새로운 기능의 경우 Minor를 증가시킵니다. (Patch를 0으로 변경)
* 이전 버전과 호환되지 않는 변경의 경우 Major를 증가시킵니다. (Minor와 Patch를 0으로 변경)
<br>
<br>