Google GCP 에 대한 기본 아이디어를 가질 필요가 있다.

GCP 는 프로젝트가 based 로 운영된다. 

프로젝트가 있고 Google 의 여러 서비스를 사용할수 있는 API 을 붙이는 식이다. 

그럼 일단 Google Project 을 생성해보자.


위 처럼 생성하였다면 이제 Google API 을 프로젝트에 붙여 보자. 

말은 어렵지만 간단하다. 구글의 Application 및 해당 Application 을 사용해 생성된 데이터들은 각 API 가 있고 

API 가 있어야지만 computing resource 등 자동화된 다운로드, 변경 등이 가능하다. 

(직접 인력을 들여서 사용하는 부분은 가능하지만, 자동화된 시스템은 돈을 내야 한다. ) 

그럼 API 을 프로젝트에 붙여 보자.

위 그림처럼 진행하면 2가지 Application 에 대한 API 을 프로젝트에 붙인걸 확인해 볼 수 있다. 

그럼 이제 API 로 통신이 가능한지 확인해보자

[reference](https://yurimkoo.github.io/python/2019/07/20/link-with-googlesheets-for-Python.html)
[reference](https://betterprogramming.pub/how-to-enable-pythons-access-to-google-sheets-e4264cdb545b)

위 단계까지 진행 되었다면 Json 이 있을것이다. 

Json 내 로그인 정보를 google Spread sheet 연결 하자. 

그다음에 아래 코드를 실행하면 작동하는 것을 확인할 수 있다. 


Spread sheet 에 접근하는 메뉴얼은 아래 reference 을 참조하자. 

[google spread sheet official guide](https://docs.gspread.org/en/latest/user-guide.html)

우리는 단순 Read 파트만 보면 됨으로 [여기](https://docs.gspread.org/en/latest/user-guide.html#getting-a-cell-value) 를 보자

```python
# Google API 계정 인증
scope = ['https://spreadsheets.google.com/feeds',
         'https://www.googleapis.com/auth/drive']
credentials = ServiceAccountCredentials.from_json_keyfile_name('flash-arbor-345908-52dc2cf28500.json', scope)
gc = gspread.authorize(credentials)

# Open WorkSheet
worksheet = gc.open('[PublicAI] FLC_AI 연구소 학생별 수업 참석점검표').worksheet('인공지능의 비밀(달려라 딥레이서)')

# 과목별 이름을 가져옵니다.
subjects = worksheet.row_values(2)[2:]
students = worksheet.col_values(1)[2:]

```
