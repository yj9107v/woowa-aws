# 배포 Hands-on 산출물

## 1. 배포한 서비스 접속 주소

- 서비스 URL: [와이제리 - 방탈출 서비스](http://3.34.142.34:8080/)

---

## 2. AWS 네트워크 구성도
아래 구성도는 이번 미션에서 직접 구축한 AWS 네트워크 구조를 Mermaid로 표현한 것입니다.

```mermaid
flowchart LR
    User["사용자<br/>브라우저"]

    subgraph AWS["AWS Cloud - ap-northeast-2"]
        IGW["Internet Gateway"]
        VPC["VPC<br/>Name: TECHCOURSE-LV2<br/>CIDR: 192.168.0.0/16"]
        Subnet["Public Subnet<br/>Name: techcourse-lv2-public<br/>CIDR: 192.168.x.0/24"]
        RT["Route Table<br/>0.0.0.0/0 → Internet Gateway"]
        SG["Security Group<br/>Inbound: 22(my IP), 8080(anywhere)"]
        EC2["EC2 Instance<br/>Name: ec2-TODO<br/>Public IP: xxx.xxx.xxx.xxx"]
    end

    User -->|"HTTP :8080"| IGW
    IGW --> VPC
    VPC --> Subnet
    Subnet --> SG
    SG --> EC2
    Subnet --> RT
    RT --> IGW

```

---

## 3. 보드게임 완주 여권 사진
아래에 보드게임 완주 여권 사진을 첨부합니다.

| REQUEST PACKET 완주 | RESPONSE PACKET 완주 |
| ----------- | ------------ |
| <img alt="보드게임 완주 여권 사진_Request" src="https://github.com/user-attachments/assets/a7889537-2ca7-4fd5-9702-895930d147bb" height="350" /> | <img alt="보드게임 완주 여권 사진_Response" src="https://github.com/user-attachments/assets/c9b7af09-b894-45fb-aa29-79afa004173a" height="350" /> |
