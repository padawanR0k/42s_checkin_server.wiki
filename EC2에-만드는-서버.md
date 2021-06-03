### EC2란?
- aws가 사용자에게 대여 해주는 가상의 컴퓨터다. 가상의 컴퓨터(인스턴스)를 생성하는데 1분안에 완료되고 사용한 만큼만 요금을 내면 된다.
- [aws 설명](https://aws.amazon.com/ko/ec2/?ec2-whats-new.sort-by=item.additionalFields.postDateTime&ec2-whats-new.sort-order=desc)
- [생활코딩 설명](https://opentutorials.org/course/608/3004)

### 환경 설정 과정
1. ec2 접속
   - `ssh {사용자명}@{ec2 ip}`
   - 이후 필요한 환경 구성
2. git 설치
   - `sudo yum install git`
3. nodejs 설치 및 활성화(nvm활용)
   - `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash`
   - `. ~/.nvm/nvm.sh` 
   - `nvm install node`
4. docker 설치
   1. 도커설치
      - `amazon-linux-extras install -y docker`
5. pm2 설치
   - `npm install -g pm2`
6. yarn 설치
   - `npm inatall -g yarn`

