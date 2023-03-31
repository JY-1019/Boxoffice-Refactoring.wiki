Welcome to the Boxoffice-re wiki!


# Code Convention 
1. 내려쓰기 원칙 
class 내에서 추상화 수준 높은 method부터 낮은 method 순으로 정리

2. 추상화 수준 맞추기
함수 내에서 사용하는 외부 함수는 추상화 수준이 비슷한 것들끼리 모으기

3. annotation 필수 
type 및 return 값 작성

4. method 에서는 한 가지 기능만을 원칙으로 하기

5. 중복 코드 X, return 값은 하나만, 인자는 최대 2개 까지만
위 항목들은 우선 순위 순으로 나열되었음. 만약 해당 원칙들을 꺠야만 한다면 issue에 작성

6. Black foramtter 사용을 원칙으로 함.

7. decorator (보류



# Branch 정책 
extract
- Data Extract 하는 작업을 할 때 사용함 ex) API로 데이터 가져오기, 크롤링으로 데이터 가져오기

transform
- Data 전처리 하는 작업할 때 사용

model
- Model 적용과 관련된 작업을 할 때 사용함
- Model 결과를 S3에 저장하는 것도 포함

load
- Model 작업 이 후에 S3에 데이터 저장하는 것, 그 데이터를 ElasticSearch에 적재하는 것 까지

Branch Numbering 정책
1. 최초의 Branch는 뒤에 1을 붙인다. ex) extract_1
2. 다른 사람이 같은 작업을 위한 새로운 Branch를 생성할 때는 그 다음 Numbering을 사용한다. ex) extract_1, extract_2
3. Branch 내부에서 기능을 위해 Branch를 생성할 경우 naming은 다음과 같이 한다. ex) extract_1.1, extract_1.2



# Commit 정책
- 기능 추가 : ADD-(추가한 Method)-ing (진행중), done(끝)-참고사함
- 기능 수정 : FIX-(수정한 Method)-ing(진행중), done(끝)-참고사항
- 기능 삭제 : DELETE-(수정한 Method)-참고사항

*참고사항은 필수가 아님



# Issue 작성
프로젝트를 성공적으로 마무리하는 것만큼 중요한 것이 과정에서 공부하는 것. 
직면했던 어려움을 모두 기록하는 것이 중요. 굳이 이런걸? 조금만 있으면 해결될 것 같은데 굳이 Issue? 같은 마인드 금지. 

- Issue는 프로젝트를 진행하다가 마주하게 되는 모든 문제 공유 및 기록 용도
- assign, label, project 부분은 필수

Issue 포맷 
1. 문제 상황
2. 문제가 발생되는 예상 지점과 그 근거 (근거 작성 필수)
3. 현재 해결하고 있는 방향성
4. 다른 팀원에게 원하는 조치 (단순 기록 용은 미작성)


# key 관리
key git에 보여지는 것 절대절대 금지
(보안 사항)


# Log Convention 
(보류)  


