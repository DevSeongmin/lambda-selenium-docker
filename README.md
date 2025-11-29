# lambda-selenium-docker

### AWS Lambda에서 Python Selenium을 실행할 수 있는 환경을 구성할 수 있도록 돕는 가이드입니다.

- main.py에 Selenium Code작성
- 필요한 Python Library requirements.txt에 작성

<br><br>

### docker images build

AWS ECR에서 ECR URI 체크
![](/tutorial_images/ECR.png)

```
set DOCKER_BUILDKIT=0

docker build --platform linux/x86_64 -t {함수 명}:latest -f Dockerfile .

docker tag {함수 명}:latest {ECR URI 값}:{함수 명}


# ECR 로그인

# URI, ECR Base URL 예시
# URI : 0123456789.dkr.ecr.ap-northeast-2.amazonaws.com/repository_name
# ECR BASE URL : 0123456789.dkr.ecr.ap-northeast-2.amazonaws.com

aws ecr get-login-password --region {region 값} | docker login --username AWS --password-stdin {ECR Base URL}


# AWS ECR에 업로드
docker push {ECR URI 값}:{함수 명}
```

<br>
<br>
<br>

ECR 업로드 성공
![](/tutorial_images/ECR_result.png)

### Lambda 함수 생성

![](/tutorial_images/lambda1.png)

![](/tutorial_images/lambda2.png)

추가적으로 리소스 및 실행 시간에 따라 구성 요소 편집

![](/tutorial_images/lambda3.png)

![](/tutorial_images/lambda4.png)

AWS Lambda 실행 테스트 결과

![](/tutorial_images/lambda5.png)
