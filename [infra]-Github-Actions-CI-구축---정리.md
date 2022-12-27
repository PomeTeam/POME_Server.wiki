# [infra] Github Actions CI 구축 - 정리

> 해당 위키 페이지는 Github Actions를 이용한 CI 구축 과정을 정리한 것이다.

## 도입 배경

본 프로젝트에서는 테스트 코드 작성을 통해 빌드의 안정성을 확보하고자 한다. 따라서 Jenkins는 배포를 위한 용도로, Github Actions는 빌드 테스트를 위한 용도로 목적에 따라 분리하여 CI/CD 환경을 구성하고자 한다.

## ▶️ CI 구축 Flow

1. [Actions] 탭에서 Java with Gradle 선택

기본 제공되는 yaml 파일에서 원하는 step을 추가 구성할 수 있다.

따라서 아래와 같이 step을 추가하였다.

2. yaml 파일 코드 작성

```` bash
name: DEV CI with Gradle

on:
  pull_request:
    branches: [ "develop" ]

permissions:
  contents: read

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    # 1) 워크플로우 실행 전 기본적으로 체크아웃 필요
    - uses: actions/checkout@v3
    
     # 2) JDK 11 버전 설치
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'

      # 3) Gradle 캐싱 -> 속도 개선을 위함
    - name: Cache Gradle packages
      uses: actions/cache@v2
      with:
        path: |
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
        restore-keys: |
          ${{ runner.os }}-gradle-
          
    # 4) Gradle 권한 부여
    - name: Grant execute permission for gradlew
      run: chmod +x gradlew
    
    # 5) Set for yml -> 암호화 처리 된 yml 파일을 복호화하기 위한 password 전달
    - name: Make application-secret.yml
      run: |
          cd ./src/main/resources
          touch ./application-secret.yml
          echo "${{ secrets.PROPERTIES_TEST }}" > ./application-secret.yml
      shell: bash
      
    # 6) 빌드 테스트
    - name: Test with gradle
      run:  ./gradlew clean build
````

3. yaml 파일 암호화 처리에 사용된 password 전달하기

위의 yaml 파일에서 step 5를 보면,`application-secret.yml`을 새로 만드는 작업을 수행하는 것을 확인할 수 있다. 본 프로젝트에서는 환경변수를 gitignore가 아닌 암호화 처리를 하여 github에 올려두고 사용하고 있다. Jenkins에서는 docker 컨테이너를 띄우면서 shell 명령어를 통해 password 인자를 넘겨주지만, github actions에서는 password 값만을 갖고 있는 yaml 파일을 별도로 두고 사용한다. 이 부분에 있어 좀 더 효율적인 방법이 있는지는 계속해서 고민하고 있다. ( Jenkins 에서 처럼 별도의 yaml 파일 없이 password 값을 넘겨 줄 방법 )

`${{ secrets.PROPERTIES_TEST }}` 이 값은 [settings] > [actions] > [secret] 에서 추가한 값이다.

## 📐 현재 CICD 워크 플로우

![pome_cicd](https://user-images.githubusercontent.com/61505572/209614271-15ab3ee8-810d-416b-8c3e-e5da194667a4.png)

- develop 브랜치에 pr 이벤트가 발생하면, github actions가 CI ( 빌드 테스트 )를 진행한다. 
- develop 브랜치에 pr 이 merge 되면, Jenkins가 CD를 진행한다. ( 이때, dev 서버로 배포한다. )
- main 브랜치에 pr 이벤트가 발생하면, github actions가 CI를 진행한다. 
- main 브랜치에 pr이 merge 되면, Jenkins가 CD를 진행한다. ( 이때, prod1과 prod2 서버로 배포한다. )