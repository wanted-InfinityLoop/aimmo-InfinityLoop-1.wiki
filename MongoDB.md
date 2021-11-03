## MongoDB란
방대한 양의 데이터를 빠른 속도로 처리할 수 있는 DB로 RDBMS에서는 이러한 대용량 데이터를 처리하기 힘들다. 비용적인 문제, 수백대의 서버로의 분산등 여러 문제가 존재한다. MongoDB는 이런 문제를 해결하기에 적합한 DB이다.   
  

## MongoDB VS RDBMS구조
|MongoDB|database|
|--|--|
|collection|table|
|document|record or row|
|field|column|
|index|index|
|쿼리 결과로 cursor 반환|쿼리의 결과로 record 반환|

<br>

## Django에 MongoDB 3가지 연결 방법

1. PyMongo: PyMongo는 MongoDB가 Django와 상호 작용할 수 있는 표준 드라이버이다. python과 함께 MongoDB를 사용하는 공식적이며 선호되는 방법이다.      
 
2. MongoEngine : MongoEngine은 ODM으로 관계형 DB의 ORM과 유사하다.      

3. Djongo : SQL과 같은 관계형 데이터베이스를 사용중이고 MongoDB로 마이그레이션하려는 경우 Djongo를 사용할 수 있다. Django ORM을 변경하지 않고 모든 SQL 쿼리를 MongoDB 구문 쿼리로 변환한다.

### Djongo를 프로젝트에 적용한 이유   
짧은 기간 동안 프로젝트를 완성해야 했기 때문에 ORM을 변경하지 않고 filter등의 쿼리를 그대로 쓰기 위해 선택했다

<br>

### Djongo를 이용한 몽고DB 연동 과정

1. 장고에 필요한 패키지 설치
```python
pip install djongo
```

2. MongoDB Atlas로 몽고DB 설정
 [https://www.mongodb.com/](https://www.mongodb.com/)에서 Atlas에 MongoDB설치한다. 나의 로컬 자원이 소모되지 않고 원격 DB가 생성된다.

3. settings에서 DATABASES를 설정해준다. 이미 host안에 username과 password가 담겨있기 때문에 따로 적어주지 않아도 된다
```python
DATABASES = {
    "default": {
        "ENGINE": "djongo",
        "NAME": "Cluster0",
        "CLIENT": {
            "host": env('HOST'),
            "port": 27017,
            # "username": env('USERNAME'),
            # "password": env('PASSWORD'),
            "authSource": "admin",
            "authMechanism": "SCRAM-SHA-1",
        },
    }
}
```

4. 이후 migrations와 migrate를 진행한다(몽고DB는 사실 migrate가 필요없다고 한다)
ORM을 활용해 데이터를 처리한다   

<br>

