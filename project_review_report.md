# 코드 리뷰 리포트

생성일시: 2026-05-22 02:49:13

---

## student_management.py (369줄)

### 🔵 스타일 검사

주어진 Python 코드에서 PEP8 규칙을 위반한 부분은 다음과 같습니다.

**변수명 규칙 위반 (snake_case를 사용해야 함)**
- [35번째 줄] 변수명 위반: `studentList` → camelCase 사용, `student_list`로 변경해야 함
- [36번째 줄] 변수명 위반: `totalScore` → camelCase 사용, `total_score`로 변경해야 함
- [37번째 줄] 변수명 위반: `average_Score` → 대문자 혼용, `average_score`로 변경해야 함

**연산자 주변 공백 누락**
- [36번째 줄] 공백 누락: `totalScore=0` → 대입 연산자 양쪽에 공백 필요 (`total_score = 0`)
- [44번째 줄] 공백 누락: `midterm_score*0.3`, `final_score*0.4` 등 → 산술 연산자 양쪽 공백 필요
- [50번째 줄] 공백 누락: `if score>=90` → `if score >= 90`
- [52번째 줄] 공백 누락: `elif score>=70` → `elif score >= 70`

**함수명 규칙 위반 (snake_case를 사용해야 함)**
- [40번째 줄] 함수명 위반: `calculateFinalGrade` → camelCase 사용, `calculate_final_grade`로 변경해야 함

**줄 길이 초과 (최대 79자 권장)**
- [40번째 줄] 줄 길이 초과: `def calculateFinalGrade(midterm_score, final_score, assignment_score, attendance_score, extra_credit_score):` → 79자 초과
- [44번째 줄] 줄 길이 초과: `total = midterm_score*0.3 + final_score*0.4 + assignment_score*0.2 + attendance_score*0.1` → 79자 초과
- [108번째 줄] 줄 길이 초과: SQL INSERT 쿼리 문자열이 79자를 대폭 초과

**한 줄에 여러 문장 작성 (권장하지 않음)**
- [50번째 줄] 스타일 위반: `if score>=90: return 'A'` → 조건문과 실행문은 별도 줄로 분리 권장
- [51번째 줄] 스타일 위반: `elif score >= 80: return 'B'`
- [52번째 줄] 스타일 위반: `elif score>=70: return 'C'`
- [53번째 줄] 스타일 위반: `elif score >= 60: return 'D'`
- [54번째 줄] 스타일 위반: `else: return 'F'`

### 🔴 보안 검사

## 보안 취약점 분석 결과

### 1. SQL Injection (심각도: 높음)

**위치 1: `add_student()` 함수**
- f-string을 이용한 직접 문자열 포맷팅으로 SQL 쿼리를 구성합니다.
- 예: `name`에 `'; DROP TABLE students; --` 입력 시 테이블 삭제 가능
- **수정 제안**: 파라미터 바인딩 사용
```python
cursor.execute(
    "INSERT INTO students (name, student_id, email, department, created_at) VALUES (?, ?, ?, ?, ?)",
    (name, student_id, email, department, created_at)
)
```

**위치 2: `get_student()` 함수**
- 문자열 연결(`+`)로 SQL 쿼리를 구성합니다.
- 예: `student_id`에 `' OR '1'='1` 입력 시 전체 데이터 조회 가능
- **수정 제안**:
```python
cursor.execute("SELECT * FROM students WHERE student_id = ?", (student_id,))
```

> 참고: `delete_student()`는 파라미터 바인딩을 올바르게 사용하여 안전합니다.

---

### 2. 하드코딩된 비밀번호 및 시크릿 키 (심각도: 높음)

**위치: 전역 설정 구역 (상단)**
```python
ADMIN_PASSWORD = "admin1234"
SECRET_KEY = "mysecretkey_12345"
```
- 소스코드에 자격증명이 노출되어 코드 유출 시 즉시 악용 가능합니다.
- **수정 제안**: 환경 변수 또는 별도 시크릿 관리 도구 사용
```python
import os
ADMIN_PASSWORD = os.environ.get("ADMIN_PASSWORD")
SECRET_KEY = os.environ.get("SECRET_KEY")
```

---

### 3. 평문 비밀번호 로그 저장 (심각도: 매우 높음)

**위치: `save_password_to_log()` 함수**
```python
f.write(f"{datetime.datetime.now()} - 로그인 시도: {username} / {password}\n")
```
- 비밀번호가 `auth.log` 파일에 평문으로 저장됩니다. 로그 파일 탈취 시 모든 계정 정보가 노출됩니다.
- **수정 제안**: 비밀번호는 절대 로그에 기록하지 말고, 로그인 시도 여부만 기록
```python
f.write(f"{datetime.datetime.now()} - 로그인 시도: {username}\n")
```

---

### 4. 평문 비밀번호 비교 (심각도: 중간)

**위치: `authenticate_admin()` 함수**
```python
if password == ADMIN_PASSWORD:
```
- 해싱 없이 평문으로 비밀번호를 비교합니다. 메모리 덤프나 디버깅 시 비밀번호 노출 위험이 있습니다.
- **수정 제안**: `hashlib` 또는 `bcrypt` 등을 이용해 해시 비교
```python
import hashlib
hashed_input = hashlib.sha256(password.encode()).hexdigest()
stored_hash = os.environ.get("ADMIN_PASSWORD_HASH")
if hashed_input == stored_hash:
    ...
```
(실제 운영 환경에서는 bcrypt, argon2 등 솔팅(salting)을 지원하는 알고리즘 권장)

---

### 5. `main()`에서 평문 비밀번호 직접 전달 (심각도: 높음)

**위치: `main()` 함수**
```python
save_password_to_log("admin", "admin1234")
authenticate_admin("admin1234")
```
- 코드 내에서 비밀번호를 하드코딩하여 직접 호출하고 있으며, 이는 위 1~4번 취약점을 실제로 작동시키는 코드입니다.
- **수정 제안**: 사용자 입력(예: `getpass` 모듈)으로 대체
```python
import getpass
pwd = getpass.getpass("관리자 비밀번호: ")
authenticate_admin(pwd)
```

---

