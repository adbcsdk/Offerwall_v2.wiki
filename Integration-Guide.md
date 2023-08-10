<pre>SDK 최신버전은 2.9.1 입니다.</pre>

# 2023.08.07 Target sdk version 33 지원

<pre>targetsdkversion 을 33 이상을 지원할 수 있도록 업데이트 되었습니다.
매체에서 targetsdkversion 을 33 이상으로 설정하는 경우 파일 접근 권한을 요청하지 않는 문제를 수정하였습니다.</pre>

# 2023.06.29 오퍼월 Fragment 기능 추가

<pre>오퍼월 화면을 Fragment 로 제공하는 기능이 추가되었습니다.
서비스 중인 앱에 자연스러운 UI 로 오퍼월 서비스를 이용하실 수 있습니다.</pre>

# 2023.03.17 뉴스피드 적립 기능 추가

<pre>SDK 2.0 버전 부터 뉴스피드 적립기능이 추가되었습니다.</pre>

# 2023.01.19 설치된 어플리케이션 수집에 대한 모니터링 강화에 대한 안내

<pre>최근 구글의 설치된 어플리케이션 수집에 대한 모니터링 강화로 인해 설치형 광고가 제거된 그린피 SDK 1.9 버전이 배포되었습니다.
설치된 어플리케이션 수집에 대한 대응이 어려운 경우 1.9 버전의 SDK 를 사용해주시고, 대응이 완료 된 경우 기존의 1.8 버전을 사용해주세요.</pre>


# build.gradle 설정

build.gradle 파일에 아래의 내용을 추가합니다.

(Project script)
<pre><code>allprojects {
    repositories {
        ...
        maven {
            url "https://nexus.adbc.io/repository/GreenpOfferwall/"
        }
    }
}</code></pre>

(Module script)
<pre><code>dependencies {
    ...
    // adid 사용을 위해 필요
    implementation 'com.google.android.gms:play-services-ads-identifier:17.0.0'
    // UI 구성을 위해 필요
    implementation 'androidx.appcompat:appcompat:1.3.0'
    implementation 'com.google.android.material:material:1.4.0'

    implementation 'com.adbc.sdk.greenp.v2:greenp_v2:2.6@aar'
}</code></pre>

<br><br>

# AndroidManifest.xml 설정
개인 식별과 리워드 적립을 위해 아래의 권한이 필요합니다. 권한 설정이 되지 않는 경우
SDK를 사용할 수 없습니다.

<pre><code>&lt;uses-permission android:name="android.permission.INTERNET"/&gt;
&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/&gt;
&lt;uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/&gt;
&lt;uses-permission android:name="com.google.android.gms.permission.AD_ID"/&gt;</code></pre>

<br><br>

# Proguard 설정

<pre>-keep class com.adbc.sdk.greenp.v2.** { *; }
-dontwarn com.adbc.sdk.greenp.v2.**</pre>

<br><br>

# 오퍼월 테마 색상 변경

<pre>color.xml 파일 내에 아래와 같은 값을 추가하여 원하는 컬러코드로 변경하시면 됩니다.
&lt;color name="greenp_theme_color"&gt;#008577&lt;/color&gt;
테마 색상은 텍스트, 버튼 등의 컬러로 기본 오렌지(EC5E00)컬러 입니다.</pre>

<br><br>

# SDK 사용법

### SDK 초기화

리워드 오퍼월을 표시하고자 하는 Activity 에서 SDK 를 초기화합니다.

<pre>/**
* @params
*   - Context context
*   - String appCode ( 발급받은 매체 코드 )
*   - String userId ( 유저 구분을 위한 ID 값 - 매체 임의 생성 )
*   - OnAdbcRewardListener initListener
* */
AdbcReward.init(Context context, String appCode, String userId, OnAdbcRewardListener listener);</pre>

※ 유저 구분값 생성 규칙
1. 각각의 유저별 고유한 값을 이용해야 합니다.
2. 개인정보 및 ADID는 사용할 수 없습니다. ( 암호화 후 사용 가능 )
3. 한글, 특수문자, 공백은 반드시 URL 인코딩 후 사용하셔야 합니다.

### OnAdbcRewardListener 결과 값

SDK 초기화 시 결과 값을 listener 로 전달합니다.

<pre>/**
* @params
*   - boolean result
*   - String msg( 초기화 실패 시 에러 메시지 )
*   - offerwallBuilder offerwallBuilder( 오퍼월 Activity 호출을 위한 builder 객체 )
* */
public void onResult(boolean result, String msg, OfferwallBuilder offerwallBuilder){ ... }</pre>

### OfferwallBuilder

SDK 초기화가 완료되면 OfferwallBuilder 객체를 반환합니다.

<pre>//오퍼월 상단 타이틀 영역 text ( 미입력 시 '무료 충전소' )
OfferwallBuilder.setTitle(String title);

//광고 참여에 대한 postback 전송 시 전달될 리퍼러 값 ( 매체 개별적 사용 용도의 값 )
OfferwallBuilder.setReferrer(String referrer);

//오퍼월 호출
OfferwallBuilder.showOfferwall(Activity activity);

//오퍼월 호출 ( 오퍼월 내 뉴스피드 적립 기능 제외하고자 하는 경우 호출 )
OfferwallBuilder.showOfferwallWithoutNewsFeed(Activity activity);

//오퍼월 Fragment 호출 ( OnRequestFragmentListener 를 통해 오퍼월 Fragment를 반환합니다. )
OfferwallBuilder.requestOfferwallFragment(Activity activity, boolean useNewsfeed, OnRequestFragmentListener listener);</pre>