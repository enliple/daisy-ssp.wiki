### 이 문서에서는 Daisy Mediation SDK를 Android 애플리케이션과 통합하는 프로세스에 대해 자세히 설명합니다.
***
### [Release Notes](https://github.com/enliple/daisy-ssp/wiki/Release-Notes)

## 1. 시작하기

### 다음은 기본적인 통합 단계입니다.
프로젝트에 SDK 및 종속성을 추가하십시오.
Daisy 등록 페이지에서 앱에 광고 단위를 만듭니다. 

(광고 단위 생성 관련 문의 : daisy6@daisy6.com)


***
[Daisy SDK 다운받기](https://github.com/enliple/daisy-ssp/files/1906060/DaisySDK_Mediation_Sample_0.0.9.17.zip)
***




### 요구 사항 및 종속성
* Android 4.0 (API 버전 14) 이상 *일부 SDK는 더 높은 버전 요구
* Google Play 서비스 10.2.0 이상 권장


### Gradle 통합
프로젝트에 소스로 Daisy Mediation SDK를 포함 시키려면 Daisy Mediation base SDK 를 모듈로 추가하십시오.(_**필수**_)


    repositories { 
                 jcenter() 
    }

    dependencies {
                 compile('com.daisy.mediation.base:Daisy-Mediation-Base:0.9.0.17'){
                 transitive = true
                 exclude group: 'com.google.android.gms'
                 }
    } 


***
 
 
 
## 2. SDK 모듈화

Daisy Mediation SDK 는 타사 네트워크 SDK 및 어댑터를 필요에 따라 추가 할 수 있도록 모듈화 하고 있습니다. 사용하실 모듈을 프로젝트의 build.gradle 에 추가 하십시오.


    Dependensies{
    compile('com.daisy.mediation.base:Daisy-Mediation-Base:0.9.0.17'){ //필수
      transitive = true
      exclude group: 'com.google.android.gms'
    } 

    //google admob – optional 
    compile('com.daisy.admob:Daisy-Mediation-AdMob:0.9.0.5') 
    
    //facebook - optional
    compile('com.daisy.facebook:Daisy-Mediation-FaceBook:0.9.0.5')

    //inmobi - optional
    compile('com.daisy.inmobi:Daisy-Mediation-Inmobi:0.9.0.5')
    compile "com.squareup.picasso:picasso:2.5.2" //inmobi required

    //smaato - optional    
    compile files('libs/SOMAAndroid-7.2.1-release.aar')
    compile('com.daisy.smaato:Daisy-Mediation-Smaato:0.9.0.5')
    

    //mopub - optional    
    compile('com.mopub:mopub-sdk:4.20.0@aar') {
        transitive = true
        exclude module: 'libAvid-mopub'
        exclude module: 'moat-mobile-app-kit'
    }
    compile('com.daisy.mopub:Daisy-Mediation-Mopub:0.9.0.5')

    //cauly - optional
    compile('com.daisy.cauly:Daisy-Mediation-Cauly:0.9.0.5')
    

### 참고
타사 네트워크 SDK 및 어댑터를 추가하는 경우 dex 오류가 발생하면 build.gradle 파일에서 다중 이퀄라이징을 활성화해야 할 수 있습니다.

    defaultConfig { 
           multiDexEnable true 
    } 
inmobi sdk 는 picasso library를 추가적으로 요구합니다. minSdkVersion 15이상 요구합니다.

mopub sdk 는 minSdkVersion 16이상 요구합니다.

smaato sdk 는 sample project 에 app/libs 에 SOMAAndroid-7.2.1-release.aar 를 사용 app의 app/libs 에 복사해서 사용합니다.
              minSdkVersion 16이상 요구합니다.

로컬 파일에서 SDK를 추가하는 데 필요한 app\build.gradle 파일의 예는 다음과 같습니다.

    repositories {
        flatDir {
            dirs 'libs'
        }
  
### 지원 SDK 네트워크
 | 이름 | 네트워크 SDK | SDK 버전 | 지원되는 광고 형식 |
 | :------------ | :-----------: | :-------------------: |-------------------: |
 | Daisy SDK | [Android](http://docs.onemobilesdk.aol.com/android-ad-sdk/index.html) | 0.9.0.17 | 배너, 전면 광고, 엔딩 광고, 인트로 광고, 풀사이즈 광고 |
 | AdMob | [Android](https://developers.google.com/admob/android/sdk)| 0.9.0.5 | 배너, 전면 광고, 엔딩 광고 |
 | Facebook audience network | [Android](https://developers.facebook.com/docs/android)| 0.9.0.5 | 배너, 전면 광고, 엔딩 광고 |
| Inmobi | [Android](https://korea.inmobi.com/)| 0.9.0.5 | 배너, 전면 광고, 엔딩 광고 |
| Mopub | [Android](https://developers.mopub.com/docs/ui/)| 0.9.0.5 | 배너, 전면 광고, 엔딩 광고 |
| Cauly | [Android](https://github.com/cauly/Android-SDK)| 0.9.0.5 | 배너, 전면 광고, 엔딩 광고 |
| Smaato | [Android](https://spx.smaato.com/publisherportal/)| 0.9.0.5 | 배너, 전면 광고, 엔딩 광고 |

최신라이브러리는 [여기](https://bintray.com/daisy6/maven)에서 확인하실 수 있습니다.

[Facebook Audience Network 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Facebook-Audience-Network)

[ADmob 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Admob-by-Google)

***

## 3. SDK Manifest 업데이트
SDK 통합을 완료하려면 AndroidManifest.xml을 업데이트해야합니다.

* <Application> 안에 아래와 같이 지면코드를 추가합니다. 
  (사용하는 지면코드만 선언)
* 사용하지 않는 지면코드는 선언하지 마십시오.

>    <!-- [START] DaisySDK 추가 부분 -->    
    <!-- [START] DaisySDK 추가 부분 -->
    <meta-data
        android:name="com.daisy.mediation.sdk.BannerCode"
        android:value="@string/daisy_banner_code" />
    <meta-data
        android:name="com.daisy.mediation.sdk.DisplayCode"
        android:value="@string/daisy_display_code" />
    <meta-data
        android:name="com.daisy.mediation.sdk.IntroCode"
        android:value="@string/daisy_intro_code" />
    <meta-data
        android:name="com.daisy.mediation.sdk.EndingCode"
        android:value="@string/daisy_ending_code" />
     <meta-data
        android:name="com.daisy.mediation.sdk.FullEndingCode"
        android:value="@string/daisy_full_ending_code" />
     <meta-data
        android:name="com.daisy.mediation.sdk.FullNativeCode"
        android:value="@string/daisy_full_native_code" />
     
    <!-- [START] ABTEST 를 원할 시 협의 후 추가 합니다. optional -->
    <meta-data
        android:name="com.mobon.sdk.MediaCode"
        android:value="YOUR_MEDIA_CODE" />


***

## 4. SDK 테스트
Daisy 및 중재 된 네트워크로 앱을 게시하기 전에 통합이 제대로 작동하는지 테스트해야합니다.

### 통합 검토
* 지원되는 SDK 네트워크  를 검토 하여 인증 된 최신 네트워크 SDK 버전을 사용하고 있는지 확인하십시오.
* 지원되는 SDK 네트워크 를 검토 하여 테스트중인 광고 단위 유형이 광고 네트워크에서 지원되는지 확인하십시오.
* Gradle 에 광고 네트워크 모듈을 선언 하였는지 확인하십시오.
* Android Manifest 에 지면코드가 올바로 선언되었는지 확인하십시오 .
* Android Manifest 에 사용하지 않는 지면코드가 선언 되어 있는지 확인하십시오.
* Daisy 관리 페이지에서 타사 네트워크 정보를 추가 하였는지 확인하십시오.

### 광고 노출이 안될 경우
* 위의 통합 검토를 다시 확인하세요.
* Daisy SDK 의 SetLog(true) 를 선언하여 logcat 을 확인하세요.
* daisy6@daisy6.com 으로 문의 바랍니다.

***
## 5. SDK 실행 방법
Sample Project 의 MainActivity를 참조하세요.

    private DaisySDK mDaisySDK;
    mDaisySDK = new DaisySDK(this);

필요에 따라 log 여부를 선언합니다.

    mDaisySDK.setLog(true);

***

## 6. 배너 광고
배너 광고는 대개 앱 화면의 상단 또는 하단에 표시됩니다. 앱에 코드를 추가하는 데는 몇 줄의 코드 만 필요합니다.

### 선결 요건
앱에 배너 광고를 선언하려면 문서의 시작하기  단계를 따라 Daisy SDK관리 페이지에 계정을 만들고 SDK를 프로젝트에 통합해야합니다.

[Facebook Audience Network 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Facebook-Audience-Network)

[ADmob 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Admob-by-Google)

### 샘플 코드
전체 예제를 보려면 [DaisySDK_Mediation_Sample](https://github.com/enliple/daisy-ssp/files/1757958/DaisySDK_Mediation_Sample.zip) 를 확인하십시오.

* 레이아웃 XML에서 배너 광고를위한 슬롯을 정의하십시오.

>    <!--  -->    
    <com.daisy.mediation.sdk.RectBannerView
        android:id="@+id/rect_banner_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        app:daisy_ad_code="@string/daisy_banner_code"
    />

* Java Code 로 배너 광고 View 생성 방법 입니다.
    
>    <!--  -->    
     //string.xml 에 선언된 banner code 사용시
     RectBannerView rv = new RectBannerView(this,DaisyKey.TYPE_ALL);
     //각 배너별 다른 지면코드 사용시
     RectBannerView rv = new RectBannerView(this,DaisyKey.TYPE_ALL,"지면코드");
      
     LinearLayout layout = (LinearLayout)
     findViewById(R.id.banner_layout);
     layout.addView(rv);

* Banner 의 Listener 를 제공합니다.이벤트를 수신하려면 Listener Interface를 구현해야 합니다. 

      mDaisySDK.setDaisyBannerCallback(new iDaisyBannerCallback() {
         @Override
         public void onLoadedAdInfo(boolean result, String errorstr) {
            if (result) {
                    //광고 로딩 성공
                } else {
                    //광고 로딩 실패
                    switch (errorstr) {
                        case DaisyKey.EMPTY_AD: // 광고 없음
                            break;
                        case DaisyKey.EMPTY_AD_CODE: // 광고코드 미설정

                            break;
                        case DaisyKey.NO_CONNECTION: // 네트워크 오류

                            break;
                        case DaisyKey.INTERNAL_ERROR: // 기타 오류

                            break;
                    }

                }
            }

            @Override
            public void onAdClicked(String adapterName) {
                System.out.println("onAdClicked : " + adapterName);
            }
      }); 

***


## 7. 전면 광고
전면 광고는 전체 화면으로 제공하며 미리 데이터를 로드 하여 대기 시간없이 원하는 이벤트에 바로 표시 됩니다.

### 선결요건
앱에 전면 광고를 선언하려면 문서의 시작하기  단계를 따라 Daisy SDK관리 페이지에 계정을 만들고 SDK를 프로젝트에 통합해야합니다.

[Facebook Audience Network 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Facebook-Audience-Network)

[ADmob 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Admob-by-Google)

### 샘플 코드
전체 예제를 보려면 [DaisySDK_Mediation_Sample](https://github.com/enliple/daisy-ssp/files/1757958/DaisySDK_Mediation_Sample.zip) 를 확인하십시오 .

### 전면광고 호출
>   <!--  -->    
    mDaisySDK.InterstitialLoad();

* 등록된 네트워크들로 동시에 광고 캐싱을 시작합니다.

>   <!--  -->    
    mDaisySDK.InterstitialShow();

* 등록된 네트워크의 순서에 맞춰 캐싱된 광고를 보여줍니다.
* isInterstitialAdLoad() 값이 true 일때 InterstitialShow() 를 호출하세요.

>   <!--  -->    
    mDaisySDK.InterstitialLoadShow();

* 등록된 네트워크의 순서에 맞춰 광고 Load 후 전면광고를 보여줍니다.
* 개별로 순서에 맞춰 load 하므로 몇초의 지연이 있을 수 있습니다.


Interstitial 의 Listener 를 제공합니다.이벤트를 수신하려면 Listener Interface를 구현해야 합니다. 
    
      mDaisySDK.setDaisyInterstitialCallback(new iDaisyInterstitialCallback() {
         @Override
         public void onLoadedAdInfo(boolean result, String errorstr) {
            if (result) {
               //광고 로딩 성공
            } else {
               //광고 없음
               if (errorstr.equals(DaisyKey.EMPTY_AD)) {

               } else {
                    //기타 오류
                    System.out.println("daisy sdk ad loading error : " + errorstr);                    
               }
            }
         }
     });


***

## 8. 엔딩 광고
엔딩 광고는 전체 화면으로 제공하며 미리 데이터를 로드 하여 대기 시간없이 원하는 이벤트에 바로 표시 됩니다.

### 선결 요건
앱에 전면 광고를 선언하려면 문서의 시작하기  단계를 따라 Daisy SDK관리 페이지에 계정을 만들고 SDK를 프로젝트에 통합해야합니다.

[Facebook Audience Network 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Facebook-Audience-Network)

[ADmob 설정 가이드](https://github.com/enliple/daisy-ssp/wiki/Mediation-:-Admob-by-Google)

### 샘플 코드
전체 예제를 보려면 [DaisySDK_Mediation_Sample](https://github.com/enliple/daisy-ssp/files/1757958/DaisySDK_Mediation_Sample.zip) 를 확인하십시오 .

### 엔딩광고 호출
>   <!-- -->
    mDaisySDK.EndingAdLoad();
* 등록된 네트워크들로 동시에 광고 캐싱을 시작합니다.
* 엔딩광고가 뜨는 Activity 의 onCreate()에 호출을 권장합니다.

>   <!-- -->
    mDaisySDK.EndingAdShow();
* 등록된 네트워크의 순서에 맞춰 캐싱된 광고를 보여줍니다.
* isEndingAdLoad() 값이 true 일때 EndingAdShow() 를 호출하세요.

>   <!-- -->
    mDaisySDK.EndingAdLoadShow();
* 등록된 네트워크의 순서에 맞춰 광고 Load 후 엔딩광고를 보여줍니다.
* 개별로 순서에 맞춰 load 하므로 몇초의 지연이 있을 수 있습니다.

Ending 의 Listener 를 제공합니다.이벤트를 수신하려면 Listener Interface를 구현해야 합니다. 

>    <!-- -->
    mDaisySDK.setDaisyEndingCallback(new iDaisyEndingPopupCallback() {
        @Override
        public void onLoadedAdInfo(boolean result, String errorstr) {
            if (result) {
                //광고 로딩 성공
            } else {
                //광고 없음
               if (errorstr.equals(DaisyKey.EMPTY_AD)) {

               } else {
                   //기타 오류
                   System.out.println("daisy sdk ad loading error : " + errorstr);     
                   finish();
               }
           }
        }
        @Override
            public void onClickEvent(DaisyKey.ENDING_KEYCODE event_code) {
                if(event_code == DaisyKey.ENDING_KEYCODE.CLOSE)
                    finish();
            }
    }); 
    
    @Override
    public void onBackPressed() {
        if (mDaisySDK.isEndingAdLoad())
        mDaisySDK.EndingAdShow();
    else
        super.onBackPressed();
    }


***

## 9. 풀사이즈 네이티브 광고
풀사이즈 네이티브 광고는 전체 화면으로 제공하여 LOCKSCREEN 과 같은 원하는 이벤트에 로드 후 표시 됩니다.
풀사이즈 네이티브 광고는 Mediation 이 동작하지 않습니다.(Mobon Ad Only)
### 선결 요건
앱에 풀사이즈 네이티브 광고를 선언하려면 문서의 시작하기  단계를 따라 Daisy SDK관리 페이지에 계정을 만들고 SDK를 프로젝트에 통합해야합니다.

### 샘플 코드
전체 예제를 보려면 [DaisySDK_Mediation_Sample](https://github.com/enliple/daisy-ssp/files/1757958/DaisySDK_Mediation_Sample.zip) 를 확인하십시오 .

* 레이아웃 XML에서 배너 광고를위한 슬롯을 정의하십시오.

>    <!--  -->    
    <com.daisy.mediation.sdk.FullNativeView
        android:id="@+id/full_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:daisy_ad_code="@string/daisy_full_native_code"
    />

* Java Code 로 배너 광고 View 생성 방법 입니다.
    
>    <!--  -->    
     FullNativeView fv = new FullNativeView(this);
     LinearLayout layout = (LinearLayout)
     findViewById(R.id.container_layout);
     layout.addView(fv);

풀사이즈 네이티브 광고 의 Listener 를 제공합니다.이벤트를 수신하려면 Listener Interface를 구현해야 합니다. 

>    <!-- -->
    mDaisySDK.setDaisyFullNativeCallback(new iDaisyFullNativeCallback() {
            @Override
            public void onLoadedAdInfo(boolean result, String errorstr) {
                if (result) {
                    //광고 로딩 성공
                } else {
                    //광고 없음
                    if (errorstr.equals(DaisyKey.EMPTY_AD)) {

                    } else {
                        //기타 오류
                        System.out.println("daisy sdk ad loading error : " + errorstr);                    
                    }
                }
            }
        });   

***

### 10. 광고 JSON DATA
**_* 광고 JSON DATA는 Mediation 이 동작하지 않습니다.(Mobon Ad Only)_**
**_* Daisy 담당자와 협의 후 사용바랍니다._**

***
기존 App 형태에 맞게 layout 구성을 위한 광고 데이터 요청시

>   <!-- -->
    // callback 선언
    mDaisySDK.setDaisyAdCallback(new iDaisyAdCallback() {
       @Override
       public void onFailedDaisyAdInfo(String errorstr, int pDaisyAdFailCode) {
          //광고 데이터 실패
          if(errorstr.equals(DaisyKey.EMPTY_AD))
          {
            //광고 없음
          }else
          System.out.println("daisy sdk ad loading error : " + errorstr);
       }
   
       @Override
       public void onLoadedDaisyAdData(JSONObject objData) {
           //광고 데이터 성공
       }
     });

    // 광고 데이터 요청 
    //발급받은 code type으로 요청
    mDaisySDK.getDaisyAdData(DaisyKey.META_DATA_ENDING_CODE);



Json data 키값 정의
>   <!-- -->
    dsplogo DSP 로고 //optional
    plogo 광고 로고
    pnm 광고 상품 명
    price 광고 상품 가격
    img 광고 이미지
    purl 상품 클릭 시, 이동 URL
    vurl 노출 callback url //optional

* pnm 값이 비었을 경우 price 값도 비어서 넘어갑니다.

***


### 11. SDK A/B TEST
A/B test 를 위해서는 mobon mediacode를 필요로 하며 androidManifest.xml 에 아래와 같이 code를 삽입합니다.
협의 후 사용바랍니다.

    <meta-data
        android:name="com.mobon.sdk.MediaCode"
        android:value="YOUR_MEDIA_CODE" />

A/B test setting 시 daisy 광고와 mobon 광고가 번갈아 가며 노출됩니다.

(문의사항 :  daisy6@daisy6.com )