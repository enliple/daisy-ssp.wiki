# 이 문서에서는 Daisy Mediation SDK를 Android 애플리케이션과 통합하는 프로세스에 대해 자세히 설명합니다.
***

## 시작하기
### 다음은 기본적인 통합 단계입니다.
프로젝트에 SDK 및 종속성을 추가하십시오.
Daisy 등록 페이지에서 앱에 광고 단위를 만듭니다. 

(광고 단위 생성 관련 문의 : daisy6@daisy6.com)

***


### 요구 사항 및 종속성
* Android 4.0 (API 버전 14) 이상
* Google Play 서비스 10.2.0 이상 권장


***

### Gradle 통합
프로젝트에 소스로 Daisy Mediation SDK를 포함 시키려면 Daisy Mediation base SDK 를 모듈로 추가하십시오.(_**필수**_)


    repositories { 
                 jcenter() 
    }

    dependencies {
                 compile('com.daisy.mediation.base:Daisy-Mediation-Base:0.9.0.6')
    } 

