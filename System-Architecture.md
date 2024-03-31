## CI/CD
![스크린샷 2024-03-22 14 12 26](https://github.com/1e5i-Shark/algobaro-api/assets/87390396/b4a8b3dc-1424-44a5-8981-81bd24457522)

CI/CD는 GitHub Action을 활용하여 구성 <br>
main 브랜치에 push가 발생하면 이미지를 빌드하여 docker hub에 push를 하게 되고, EC2에서 해당 이미지를 pull받아 실행하는 방식


## Infrastructure Perspective Architecture 
![스크린샷 2024-03-22 16 13 23](https://github.com/1e5i-Shark/algobaro-api/assets/87390396/d769873c-2cd9-48b6-9ca5-e819ee006c5d)

도메인 사용을 위해 Route 53, 그리고 Load Balancer 통해 애플리케이션이 실행 중인 EC2에 요청을 전달하는 방식