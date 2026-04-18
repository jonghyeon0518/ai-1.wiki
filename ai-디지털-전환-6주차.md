# 실습 1: Claude 기본 사용법

프롬포트 : 안녕하세요! 저는 한세대학교 IT학부 2학년입니다.  Claude의 특징과 장점을 간단히 소개해주세요. ChatGPT와 다른 점 3가지도 알려주세요.
***
AI 답변 :


> 
<img width="660" height="622" alt="image" src="https://github.com/user-attachments/assets/fbdbe1fb-e892-4b59-8342-2d1f31d16fd4" />



***



# 실습 2 : 긴 문서 분석

프롬포트 : 업로드한 문서를 분석해주세요. 요청사항 : 1. 전체 내용 3줄 요약 / 2. 핵심 키워드 5개 / 3. 중요한
내용 5가지 불릿 포인트 / 4. 배울 수 있는 점


***

AI 답변 : 
> 
<img width="954" height="394" alt="image" src="https://github.com/user-attachments/assets/cd91d6d5-e4ce-45ab-8841-9f7e09ef4a61" />
<img width="934" height="551" alt="image" src="https://github.com/user-attachments/assets/6491153d-359f-47a1-9c6a-65484306af16" />
<img width="927" height="298" alt="image" src="https://github.com/user-attachments/assets/265f701d-cc95-4b06-8e81-6f3a1452bb05" />

***

프롬포트 : 이 문서에서 [스마트 iot]에 대해 어떻게 설명하고 있나요?


***

AI 답변 : 
> 
<img width="918" height="596" alt="image" src="https://github.com/user-attachments/assets/bde87ffb-ba60-488a-942b-6d08af355b2b" />
<img width="965" height="237" alt="image" src="https://github.com/user-attachments/assets/088df138-3926-4a6d-b389-de98f379b3f0" />

***

프롬포트 : 이 문서의 주장에 반대할 수 있는 논점은 무엇일까요?

***
AI 답변
> 
<img width="842" height="572" alt="image" src="https://github.com/user-attachments/assets/9780d0e1-cb03-4a7e-9d44-b09a857231d0" />
<img width="827" height="616" alt="image" src="https://github.com/user-attachments/assets/c13d5284-10d8-465d-8d5b-05f03d27c9d4" />

***

# 실습 3 : 코딩 보조 심화 - 코드생성

***

프롬포트 : Python으로 할 일 관리 프로그램(To-Do List)을 만들어줘.
– 기능 요구사항
• 1. 할 일 추가 / 2. 할 일 목록 보기 / 3. 할 일 완료 표시 / 4. 할 일 삭제 / 5. 파일에 저장하고 불러
오기 (JSON)
– 코드 조건
• 함수로 모듈화, 예외 처리 포함 / 상세한 주석, 사용자 친화적인 메뉴 인터페이스 / 초보자도 이해
할 수 있는 수준



***
AI 답변 
> 
<img width="810" height="611" alt="image" src="https://github.com/user-attachments/assets/d0749260-15b0-48bf-a0eb-f08c471a4fd8" />
<img width="817" height="497" alt="image" src="https://github.com/user-attachments/assets/22bc3d73-a439-4f0d-af47-9387003b616d" />  
  


<details>
<summary>AI 코드</summary>



```python
"""
========================================
 할 일 관리 프로그램 (To-Do List Manager)
 한세대학교 IT학부 실습용
========================================
 기능:
  1. 할 일 추가
  2. 할 일 목록 보기
  3. 할 일 완료 표시
  4. 할 일 삭제
  5. JSON 파일 저장 / 불러오기
  6. 종료
"""

import json       # JSON 파일 읽기/쓰기를 위한 모듈
import os         # 파일 존재 여부 확인을 위한 모듈
from datetime import datetime  # 날짜/시간 기록을 위한 모듈


 ─────────────────────────────────────────
# 상수 설정 (변하지 않는 값들)
# ─────────────────────────────────────────
FILE_NAME = "todos.json"   # 저장할 파일 이름


 ─────────────────────────────────────────
1. 파일 관련 함수
 ─────────────────────────────────────────

def load_todos():
    """
    JSON 파일에서 할 일 목록을 불러오는 함수
    - 파일이 없으면 빈 리스트를 반환합니다.
    - 파일이 손상되었을 경우 예외 처리합니다.
    """
    if not os.path.exists(FILE_NAME):
        # 파일이 존재하지 않으면 빈 리스트 반환
        return []

    try:
        with open(FILE_NAME, "r", encoding="utf-8") as f:
            todos = json.load(f)   # JSON → 파이썬 리스트로 변환
        print(f"  ✅ '{FILE_NAME}' 파일에서 데이터를 불러왔습니다.\n")
        return todos

    except json.JSONDecodeError:
        # JSON 형식이 잘못된 경우
        print("  ⚠️  저장 파일이 손상되었습니다. 새로 시작합니다.\n")
        return []

    except Exception as e:
        # 그 외 예상치 못한 오류
        print(f"  ❌ 파일 불러오기 오류: {e}\n")
        return []


def save_todos(todos):
    """
    할 일 목록을 JSON 파일에 저장하는 함수
    - ensure_ascii=False : 한글이 깨지지 않도록 설정
    - indent=2          : 보기 좋게 들여쓰기 설정
    """
    try:
        with open(FILE_NAME, "w", encoding="utf-8") as f:
            json.dump(todos, f, ensure_ascii=False, indent=2)
        print(f"  ✅ '{FILE_NAME}' 파일에 저장되었습니다.")

    except PermissionError:
        # 파일 쓰기 권한이 없는 경우
        print("  ❌ 파일 저장 권한이 없습니다.")

    except Exception as e:
        print(f"  ❌ 저장 오류: {e}")


 ─────────────────────────────────────────
 2. 할 일 관리 함수들
 ─────────────────────────────────────────

def add_todo(todos):
    """
    새로운 할 일을 추가하는 함수
    - 각 할 일은 딕셔너리(dictionary) 형태로 저장됩니다.
    - 구조: {"id": 번호, "task": "내용", "done": False, "created_at": "날짜"}
    """
    print("\n  [ 할 일 추가 ]")
    task = input("  추가할 할 일을 입력하세요: ").strip()

    # 아무것도 입력하지 않은 경우 처리
    if not task:
        print("  ⚠️  내용을 입력해야 합니다.")
        return

    # 새 할 일 딕셔너리 생성
    new_todo = {
        "id": len(todos) + 1,                              # 고유 ID (현재 개수 + 1)
        "task": task,                                       # 할 일 내용
        "done": False,                                      # 완료 여부 (기본값: 미완료)
        "created_at": datetime.now().strftime("%Y-%m-%d %H:%M")  # 생성 날짜/시간
    }

    todos.append(new_todo)    # 리스트에 새 항목 추가
    save_todos(todos)         # 파일에 즉시 저장
    print(f"  ✅ '{task}' 가 추가되었습니다!")


def view_todos(todos):
    """
    전체 할 일 목록을 출력하는 함수
    - 완료된 항목은 ✅, 미완료 항목은 ⬜ 로 표시합니다.
    """
    print("\n  [ 할 일 목록 ]")
    print("  " + "─" * 50)

    if not todos:
        # 리스트가 비어있는 경우
        print("  📭 등록된 할 일이 없습니다.")
        print("  " + "─" * 50)
        return

    for todo in todos:
        # 완료 여부에 따라 아이콘 변경
        status = "✅" if todo["done"] else "⬜"
        # 완료된 항목은 [완료] 표시 추가
        done_label = " [완료]" if todo["done"] else ""

        print(f"  {status} [{todo['id']}] {todo['task']}{done_label}")
        print(f"        📅 등록일: {todo['created_at']}")

    print("  " + "─" * 50)
    # 완료/전체 통계 출력
    done_count = sum(1 for t in todos if t["done"])
    print(f"  📊 전체: {len(todos)}개  |  완료: {done_count}개  |  미완료: {len(todos) - done_count}개")
    print("  " + "─" * 50)


def complete_todo(todos):
    """
    특정 할 일을 완료 상태로 변경하는 함수
    - 사용자가 ID를 입력하면 해당 항목의 done 값을 True로 변경합니다.
    """
    print("\n  [ 할 일 완료 표시 ]")
    view_todos(todos)   # 현재 목록을 먼저 보여줌

    if not todos:
        return

    try:
        todo_id = int(input("  완료할 항목의 번호를 입력하세요: "))

        # ID에 해당하는 항목 찾기
        found = False
        for todo in todos:
            if todo["id"] == todo_id:
                found = True
                if todo["done"]:
                    # 이미 완료된 항목인 경우
                    print(f"  ⚠️  이미 완료된 항목입니다: '{todo['task']}'")
                else:
                    todo["done"] = True   # 완료 상태로 변경
                    save_todos(todos)     # 파일 저장
                    print(f"  ✅ '{todo['task']}' 을(를) 완료했습니다! 수고하셨어요 🎉")
                break

        if not found:
            print(f"  ❌ ID '{todo_id}' 에 해당하는 항목이 없습니다.")

    except ValueError:
        # 숫자가 아닌 값을 입력했을 경우
        print("  ❌ 올바른 숫자를 입력해주세요.")


def delete_todo(todos):
    """
    특정 할 일을 삭제하는 함수
    - 삭제 후 나머지 항목들의 ID를 재정렬합니다.
    """
    print("\n  [ 할 일 삭제 ]")
    view_todos(todos)   # 현재 목록을 먼저 보여줌

    if not todos:
        return

    try:
        todo_id = int(input("  삭제할 항목의 번호를 입력하세요: "))

        # 삭제할 항목 찾기
        target = None
        for todo in todos:
            if todo["id"] == todo_id:
                target = todo
                break

        if target is None:
            print(f"  ❌ ID '{todo_id}' 에 해당하는 항목이 없습니다.")
            return

        # 삭제 전 확인
        confirm = input(f"  '{target['task']}' 을(를) 정말 삭제할까요? (y/n): ").strip().lower()

        if confirm == "y":
            todos.remove(target)    # 리스트에서 항목 제거

            # ID 재정렬 (삭제 후 번호가 비지 않도록)
            for idx, todo in enumerate(todos):
                todo["id"] = idx + 1

            save_todos(todos)
            print(f"  🗑️  '{target['task']}' 이(가) 삭제되었습니다.")
        else:
            print("  ↩️  삭제를 취소했습니다.")

    except ValueError:
        print("  ❌ 올바른 숫자를 입력해주세요.")


# ─────────────────────────────────────────
# 3. 메뉴 출력 함수
# ─────────────────────────────────────────

def print_menu():
    """
    메인 메뉴를 출력하는 함수
    """
    print("\n" + "=" * 54)
    print("  📝  할 일 관리 프로그램  (To-Do List Manager)")
    print("=" * 54)
    print("  1️⃣   할 일 추가")
    print("  2️⃣   할 일 목록 보기")
    print("  3️⃣   할 일 완료 표시")
    print("  4️⃣   할 일 삭제")
    print("  5️⃣   종료")
    print("=" * 54)


# ─────────────────────────────────────────
# 4. 메인 실행 함수
# ─────────────────────────────────────────

def main():
    """
    프로그램의 메인 실행 함수
    - 프로그램 시작 시 파일에서 데이터를 불러오고
    - 사용자 입력에 따라 적절한 함수를 호출합니다.
    """
    print("\n  🚀 할 일 관리 프로그램을 시작합니다...")
    todos = load_todos()    # 프로그램 시작 시 저장된 데이터 불러오기

    # 무한 루프: 사용자가 '5. 종료'를 선택할 때까지 반복
    while True:
        print_menu()   # 메뉴 출력

        try:
            choice = input("  원하는 기능의 번호를 입력하세요: ").strip()

            if choice == "1":
                add_todo(todos)

            elif choice == "2":
                view_todos(todos)

            elif choice == "3":
                complete_todo(todos)

            elif choice == "4":
                delete_todo(todos)

            elif choice == "5":
                # 종료 전 최종 저장
                save_todos(todos)
                print("\n  👋 프로그램을 종료합니다. 오늘도 수고하셨어요!\n")
                break   # while 루프 탈출 → 프로그램 종료

            else:
                # 1~5 이외의 값을 입력한 경우
                print("  ⚠️  1 ~ 5 사이의 숫자를 입력해주세요.")

        except KeyboardInterrupt:
            # Ctrl+C 로 강제 종료하는 경우
            print("\n\n  ⚠️  강제 종료 감지. 데이터를 저장합니다...")
            save_todos(todos)
            print("  👋 프로그램을 종료합니다.\n")
            break


# ─────────────────────────────────────────
# 5. 프로그램 진입점
# ─────────────────────────────────────────
# 이 파일을 직접 실행할 때만 main() 호출
# 다른 파일에서 import할 경우에는 실행되지 않음
if __name__ == "__main__":
    main()
```
</details>


***

프롬포트 : 위에서 만든 코드를 객체지향 프로그래밍(OOP) 방식으로 리팩토링해줘.
• 요청: 클래스 구조 설계, 각 메서드의 역할 설명, 왜 OOP가 더 좋은지 설명

***

AI 답변
> 
<img width="834" height="619" alt="image" src="https://github.com/user-attachments/assets/bd2dd6ec-44ba-4771-bba9-01af114c6f79" />
<img width="801" height="579" alt="image" src="https://github.com/user-attachments/assets/3f1d7c74-0f7c-4b27-8002-96b0bdc6949f" />  
  
  

<details>
<summary>여기를 클릭하면 펼쳐짐</summary>



```python
"""
========================================================
  할 일 관리 프로그램 - OOP(객체지향) 리팩토링 버전
  한세대학교 IT학부 실습용
========================================================

[ OOP 설계 구조 ]

  ┌─────────────────────────────────┐
  │           TodoItem              │  ← 할 일 1개를 표현하는 클래스
  │  - id, task, done, created_at   │
  │  - to_dict() / from_dict()      │
  └─────────────────────────────────┘
              ↑ 여러 개의 TodoItem을 관리
  ┌─────────────────────────────────┐
  │           TodoManager           │  ← 할 일 목록 전체를 관리하는 클래스
  │  - todos (리스트)                │
  │  - add / view / complete/delete │
  │  - save / load (JSON)           │
  └─────────────────────────────────┘
              ↑ 사용자 입력을 받아 TodoManager 제어
  ┌─────────────────────────────────┐
  │             TodoApp             │  ← 메뉴 UI 및 프로그램 흐름 제어 클래스
  │  - run() : 메인 루프             │
  │  - print_menu() / get_input()   │
  └─────────────────────────────────┘

[ 클래스 역할 요약 ]
  TodoItem    : 데이터 모델 (할 일 1개의 속성과 변환 담당)
  TodoManager : 비즈니스 로직 (CRUD + 파일 저장/불러오기)
  TodoApp     : UI/흐름 제어 (메뉴 출력, 사용자 입력 처리)
"""

import json
import os
from datetime import datetime


# ══════════════════════════════════════════════════════
# 클래스 1: TodoItem — 할 일 "하나"를 표현하는 데이터 모델
# ══════════════════════════════════════════════════════

class TodoItem:
    """
    할 일 항목 하나를 표현하는 클래스 (데이터 모델)

    [ 속성(Attribute) ]
      - id         : 고유 번호 (int)
      - task       : 할 일 내용 (str)
      - done       : 완료 여부 (bool, 기본값 False)
      - created_at : 생성 날짜/시간 (str)

    [ 왜 클래스로 만들었나? ]
      기존 코드에서는 딕셔너리(dict)로 할 일을 표현했습니다.
        예) {"id": 1, "task": "과제", "done": False, ...}
      딕셔너리는 키 이름을 실수로 틀려도 오류가 나지 않아 버그를 찾기 어렵습니다.
      클래스로 만들면 todo.task처럼 속성 접근이 명확하고 안전합니다.
    """

    def __init__(self, id: int, task: str, done: bool = False, created_at: str = None):
        """
        TodoItem 객체를 초기화하는 생성자 메서드

        Args:
            id         : 할 일 고유 번호
            task       : 할 일 내용
            done       : 완료 여부 (기본값: False = 미완료)
            created_at : 생성 시간 (없으면 현재 시간 자동 입력)
        """
        self.id = id
        self.task = task
        self.done = done
        # created_at이 주어지지 않으면 현재 시간으로 설정
        self.created_at = created_at or datetime.now().strftime("%Y-%m-%d %H:%M")

    def complete(self):
        """
        할 일을 완료 상태로 변경하는 메서드
        - done 속성을 True로 설정합니다.
        """
        self.done = True

    def to_dict(self) -> dict:
        """
        TodoItem 객체를 딕셔너리(dict)로 변환하는 메서드
        - JSON 파일에 저장하기 위해 딕셔너리 형태가 필요합니다.

        Returns:
            dict: {"id": ..., "task": ..., "done": ..., "created_at": ...}
        """
        return {
            "id": self.id,
            "task": self.task,
            "done": self.done,
            "created_at": self.created_at
        }

    @classmethod
    def from_dict(cls, data: dict) -> "TodoItem":
        """
        딕셔너리(dict)를 TodoItem 객체로 변환하는 클래스 메서드
        - JSON 파일에서 불러온 데이터를 객체로 복원할 때 사용합니다.

        [ @classmethod란? ]
          일반 메서드는 self(객체 자신)를 첫 번째 인자로 받지만,
          클래스 메서드는 cls(클래스 자체)를 받습니다.
          객체를 만들기 전에 호출할 수 있어서 "팩토리 메서드"라고도 부릅니다.

        Args:
            data: JSON에서 읽어온 딕셔너리

        Returns:
            TodoItem 객체
        """
        return cls(
            id=data["id"],
            task=data["task"],
            done=data.get("done", False),        # 없으면 기본값 False
            created_at=data.get("created_at")    # 없으면 None → __init__에서 현재시간 사용
        )

    def __str__(self) -> str:
        """
        객체를 문자열로 표현하는 특수 메서드 (__str__)
        - print(todo_item) 할 때 자동으로 호출됩니다.

        [ __str__ 이란? ]
          파이썬 내장 특수 메서드(Magic Method)로,
          객체를 사람이 읽기 좋은 문자열로 변환할 때 사용합니다.
        """
        status = "✅" if self.done else "⬜"
        done_label = " [완료]" if self.done else ""
        return (
            f"  {status} [{self.id}] {self.task}{done_label}\n"
            f"        📅 등록일: {self.created_at}"
        )


# ══════════════════════════════════════════════════════
# 클래스 2: TodoManager — 비즈니스 로직 처리 클래스
# ══════════════════════════════════════════════════════

class TodoManager:
    """
    할 일 목록 전체를 관리하는 클래스 (비즈니스 로직)

    [ 책임(Responsibility) ]
      - 할 일 추가 / 삭제 / 완료 처리
      - JSON 파일 저장 / 불러오기
      - ID 재정렬

    [ 왜 별도 클래스로 분리했나? ]
      "데이터 처리 로직"과 "화면 출력 로직"을 분리하는 것이
      OOP의 핵심 원칙인 단일 책임 원칙(SRP)입니다.
      TodoManager는 오직 데이터 관리만 담당합니다.
    """

    FILE_NAME = "todos.json"   # 클래스 변수: 모든 인스턴스가 공유하는 파일 이름

    def __init__(self):
        """
        TodoManager 초기화: 파일에서 할 일 목록을 자동으로 불러옵니다.

        [ 인스턴스 변수 ]
          self.todos : TodoItem 객체들의 리스트
        """
        self.todos: list[TodoItem] = []   # 빈 리스트로 시작
        self.load()                        # 초기화 시 파일 자동 로드

    # ── 파일 입출력 메서드 ──────────────────────────────

    def load(self):
        """
        JSON 파일에서 할 일 목록을 불러오는 메서드
        - 파일이 없으면 빈 상태로 시작합니다.
        - TodoItem.from_dict()를 사용해 딕셔너리 → 객체 변환합니다.
        """
        if not os.path.exists(self.FILE_NAME):
            return   # 파일 없으면 아무것도 안 함

        try:
            with open(self.FILE_NAME, "r", encoding="utf-8") as f:
                data_list = json.load(f)   # JSON → 딕셔너리 리스트

            # 각 딕셔너리를 TodoItem 객체로 변환
            self.todos = [TodoItem.from_dict(d) for d in data_list]
            print(f"  ✅ '{self.FILE_NAME}' 에서 {len(self.todos)}개 항목을 불러왔습니다.\n")

        except json.JSONDecodeError:
            print("  ⚠️  저장 파일이 손상되었습니다. 새로 시작합니다.\n")
            self.todos = []

        except Exception as e:
            print(f"  ❌ 불러오기 오류: {e}\n")
            self.todos = []

    def save(self):
        """
        현재 할 일 목록을 JSON 파일에 저장하는 메서드
        - TodoItem.to_dict()를 사용해 객체 → 딕셔너리 변환 후 저장합니다.
        """
        try:
            # 각 TodoItem 객체를 딕셔너리로 변환하여 리스트 생성
            data_list = [todo.to_dict() for todo in self.todos]

            with open(self.FILE_NAME, "w", encoding="utf-8") as f:
                json.dump(data_list, f, ensure_ascii=False, indent=2)

            print(f"  ✅ '{self.FILE_NAME}' 에 저장되었습니다.")

        except PermissionError:
            print("  ❌ 파일 저장 권한이 없습니다.")
        except Exception as e:
            print(f"  ❌ 저장 오류: {e}")

    # ── CRUD 메서드 ────────────────────────────────────

    def add(self, task: str) -> bool:
        """
        새 할 일을 추가하는 메서드

        Args:
            task: 추가할 할 일 내용 (str)

        Returns:
            bool: 추가 성공 시 True, 실패 시 False
        """
        if not task.strip():
            print("  ⚠️  내용을 입력해야 합니다.")
            return False

        # 새 ID = 현재 목록 개수 + 1
        new_id = len(self.todos) + 1
        new_item = TodoItem(id=new_id, task=task.strip())

        self.todos.append(new_item)   # 리스트에 추가
        self.save()                    # 즉시 저장
        print(f"  ✅ '{task}' 가 추가되었습니다!")
        return True

    def get_all(self) -> list[TodoItem]:
        """
        전체 할 일 목록을 반환하는 메서드

        Returns:
            list[TodoItem]: 모든 할 일 항목 리스트
        """
        return self.todos

    def find_by_id(self, todo_id: int) -> TodoItem | None:
        """
        ID로 특정 할 일 항목을 찾는 메서드

        Args:
            todo_id: 찾을 할 일의 ID (int)

        Returns:
            TodoItem: 해당 항목 (없으면 None)

        [ 왜 별도 메서드로 분리했나? ]
          complete()와 delete() 모두 ID로 항목을 찾는 로직이 필요합니다.
          중복 코드를 없애기 위해 별도 메서드로 추출했습니다.
          이것이 OOP의 DRY 원칙 (Don't Repeat Yourself) 입니다.
        """
        for todo in self.todos:
            if todo.id == todo_id:
                return todo
        return None   # 못 찾으면 None 반환

    def complete(self, todo_id: int) -> bool:
        """
        특정 할 일을 완료 상태로 변경하는 메서드

        Args:
            todo_id: 완료 처리할 항목의 ID

        Returns:
            bool: 성공 시 True, 실패 시 False
        """
        todo = self.find_by_id(todo_id)   # ID로 항목 검색

        if todo is None:
            print(f"  ❌ ID '{todo_id}' 에 해당하는 항목이 없습니다.")
            return False

        if todo.done:
            print(f"  ⚠️  이미 완료된 항목입니다: '{todo.task}'")
            return False

        todo.complete()    # TodoItem의 complete() 메서드 호출
        self.save()
        print(f"  ✅ '{todo.task}' 을(를) 완료했습니다! 수고하셨어요 🎉")
        return True

    def delete(self, todo_id: int) -> bool:
        """
        특정 할 일을 삭제하는 메서드

        Args:
            todo_id: 삭제할 항목의 ID

        Returns:
            bool: 성공 시 True, 실패 시 False
        """
        todo = self.find_by_id(todo_id)

        if todo is None:
            print(f"  ❌ ID '{todo_id}' 에 해당하는 항목이 없습니다.")
            return False

        self.todos.remove(todo)      # 리스트에서 제거
        self._reorder_ids()           # ID 재정렬 (비공개 메서드 호출)
        self.save()
        print(f"  🗑️  '{todo.task}' 이(가) 삭제되었습니다.")
        return True

    def _reorder_ids(self):
        """
        삭제 후 ID를 1부터 순서대로 재정렬하는 메서드

        [ 메서드 이름의 언더스코어(_) 의미 ]
          이름 앞에 _를 붙이면 "이 메서드는 클래스 내부에서만 사용"이라는
          파이썬 관례(Convention)입니다. 외부에서 직접 호출하지 말아야 합니다.
          이것이 OOP의 캡슐화(Encapsulation) 개념입니다.
        """
        for idx, todo in enumerate(self.todos):
            todo.id = idx + 1   # 0부터 시작하는 인덱스에 +1하여 1부터 시작

    # ── 통계 속성 ──────────────────────────────────────

    @property
    def total_count(self) -> int:
        """전체 할 일 개수를 반환하는 프로퍼티"""
        return len(self.todos)

    @property
    def done_count(self) -> int:
        """완료된 할 일 개수를 반환하는 프로퍼티"""
        return sum(1 for t in self.todos if t.done)

    @property
    def pending_count(self) -> int:
        """미완료 할 일 개수를 반환하는 프로퍼티"""
        return self.total_count - self.done_count

    """
    [ @property란? ]
      메서드를 속성처럼 사용할 수 있게 해주는 데코레이터입니다.
      manager.done_count()  → ❌ 일반 메서드 호출 방식
      manager.done_count    → ✅ 프로퍼티 접근 방식 (더 자연스러움)
    """


# ══════════════════════════════════════════════════════
# 클래스 3: TodoApp — UI 및 프로그램 흐름 제어 클래스
# ══════════════════════════════════════════════════════

class TodoApp:
    """
    사용자 인터페이스(UI) 및 전체 프로그램 흐름을 제어하는 클래스

    [ 책임(Responsibility) ]
      - 메뉴 출력
      - 사용자 입력 받기
      - TodoManager의 메서드 호출
      - 프로그램 실행/종료 흐름 제어

    [ 왜 TodoManager와 분리했나? ]
      "화면 출력"과 "데이터 처리"를 분리하면,
      나중에 CLI(터미널)에서 GUI(윈도우)나 Web으로 바꿀 때
      TodoManager는 그대로 두고 TodoApp만 교체하면 됩니다.
      이것이 OOP의 핵심 장점 중 하나입니다!
    """

    def __init__(self):
        """
        TodoApp 초기화: TodoManager 객체를 생성하여 보유합니다.

        [ 합성(Composition) 이란? ]
          TodoApp이 TodoManager를 "소유"하는 관계입니다.
          상속(inheritance)과 달리, 필요한 기능을 가진 객체를
          멤버 변수로 포함시키는 설계 방식입니다.
        """
        self.manager = TodoManager()   # TodoManager 객체 생성 및 보유

    # ── UI 출력 메서드 ──────────────────────────────────

    @staticmethod
    def print_menu():
        """
        메인 메뉴를 출력하는 정적 메서드

        [ @staticmethod 란? ]
          self(객체)나 cls(클래스)에 접근할 필요 없는 메서드에 붙입니다.
          독립적인 유틸리티 기능을 클래스 내에 묶어두는 데 사용합니다.
        """
        print("\n" + "═" * 54)
        print("  📝  할 일 관리 프로그램  (OOP 버전)")
        print("═" * 54)
        print("  1️⃣   할 일 추가")
        print("  2️⃣   할 일 목록 보기")
        print("  3️⃣   할 일 완료 표시")
        print("  4️⃣   할 일 삭제")
        print("  5️⃣   종료")
        print("═" * 54)

    def print_todos(self):
        """
        할 일 목록 전체를 출력하는 메서드
        - TodoManager에서 데이터를 가져와 화면에 표시합니다.
        """
        print("\n  [ 할 일 목록 ]")
        print("  " + "─" * 50)

        todos = self.manager.get_all()

        if not todos:
            print("  📭 등록된 할 일이 없습니다.")
        else:
            for todo in todos:
                print(todo)          # TodoItem의 __str__ 메서드가 자동 호출됨
                print()

        print("  " + "─" * 50)
        # TodoManager의 프로퍼티로 통계 표시
        print(
            f"  📊 전체: {self.manager.total_count}개  |  "
            f"완료: {self.manager.done_count}개  |  "
            f"미완료: {self.manager.pending_count}개"
        )
        print("  " + "─" * 50)

    @staticmethod
    def get_int_input(prompt: str) -> int | None:
        """
        정수 입력을 받는 정적 유틸리티 메서드
        - 숫자가 아닌 입력을 받으면 None을 반환합니다.

        Args:
            prompt: 사용자에게 보여줄 안내 문자열

        Returns:
            int 또는 None
        """
        try:
            return int(input(prompt).strip())
        except ValueError:
            print("  ❌ 올바른 숫자를 입력해주세요.")
            return None

    # ── 각 기능별 핸들러 메서드 ────────────────────────

    def handle_add(self):
        """'할 일 추가' 기능을 처리하는 핸들러 메서드"""
        print("\n  [ 할 일 추가 ]")
        task = input("  추가할 할 일을 입력하세요: ")
        self.manager.add(task)

    def handle_view(self):
        """'할 일 목록 보기' 기능을 처리하는 핸들러 메서드"""
        self.print_todos()

    def handle_complete(self):
        """'완료 표시' 기능을 처리하는 핸들러 메서드"""
        print("\n  [ 할 일 완료 표시 ]")
        self.print_todos()

        if not self.manager.get_all():
            return

        todo_id = self.get_int_input("  완료할 항목의 번호를 입력하세요: ")
        if todo_id is not None:
            self.manager.complete(todo_id)

    def handle_delete(self):
        """'할 일 삭제' 기능을 처리하는 핸들러 메서드"""
        print("\n  [ 할 일 삭제 ]")
        self.print_todos()

        if not self.manager.get_all():
            return

        todo_id = self.get_int_input("  삭제할 항목의 번호를 입력하세요: ")
        if todo_id is None:
            return

        # 삭제 전 항목 확인 및 사용자 재확인
        target = self.manager.find_by_id(todo_id)
        if target:
            confirm = input(
                f"  '{target.task}' 을(를) 정말 삭제할까요? (y/n): "
            ).strip().lower()

            if confirm == "y":
                self.manager.delete(todo_id)
            else:
                print("  ↩️  삭제를 취소했습니다.")

    # ── 메인 실행 메서드 ───────────────────────────────

    def run(self):
        """
        프로그램 메인 루프를 실행하는 메서드
        - 사용자가 '5. 종료'를 선택할 때까지 반복합니다.

        [ 핵심 설계 포인트 ]
          딕셔너리를 활용해 메뉴 번호와 핸들러 메서드를 매핑합니다.
          if-elif 체인 대신 딕셔너리 디스패치 방식을 사용해
          코드를 더 깔끔하고 확장하기 쉽게 만들었습니다.
          새 기능을 추가할 때 딕셔너리에 항목 하나만 추가하면 됩니다!
        """
        print("\n  🚀 할 일 관리 프로그램 (OOP 버전)을 시작합니다...")

        # 메뉴 번호 → 실행할 메서드를 매핑하는 딕셔너리
        menu_actions = {
            "1": self.handle_add,
            "2": self.handle_view,
            "3": self.handle_complete,
            "4": self.handle_delete,
        }

        while True:
            self.print_menu()

            try:
                choice = input("  원하는 기능의 번호를 입력하세요: ").strip()

                if choice == "5":
                    # 종료: 최종 저장 후 루프 탈출
                    self.manager.save()
                    print("\n  👋 프로그램을 종료합니다. 오늘도 수고하셨어요!\n")
                    break

                # 딕셔너리에서 해당 번호의 핸들러 메서드를 찾아 실행
                action = menu_actions.get(choice)

                if action:
                    action()   # 해당 핸들러 메서드 호출
                else:
                    print("  ⚠️  1 ~ 5 사이의 숫자를 입력해주세요.")

            except KeyboardInterrupt:
                print("\n\n  ⚠️  강제 종료 감지. 저장 중...")
                self.manager.save()
                print("  👋 프로그램을 종료합니다.\n")
                break


══════════════════════════════════════════════════════
프로그램 진입점
══════════════════════════════════════════════════════

if __name__ == "__main__":
    app = TodoApp()   # TodoApp 객체 하나 생성
    app.run()          # 실행!
```
</details>

***

프롬포트 : 다음의 코드를 분석해줘 
분석 항목: 코드가 하는 일 요약, 장점, 개선 가능 부분
• 잠재적 버그 또는 문제점, 성능 최적화 
***


AI 답변 
> 
<img width="812" height="534" alt="image" src="https://github.com/user-attachments/assets/920bd7fc-2be7-4cee-833d-8705e5638af7" />
<img width="807" height="578" alt="image" src="https://github.com/user-attachments/assets/cc632ba0-c688-49f0-9339-2126bf7094f7" />
<img width="780" height="364" alt="image" src="https://github.com/user-attachments/assets/1ad08d69-e684-416a-828a-29753404c79e" />
<img width="778" height="571" alt="image" src="https://github.com/user-attachments/assets/d7c7b7bf-b398-4f70-9786-d23730bbc30c" />



***



# 실습 4: ChatGPT vs Claude 비교 체험 

***

프롬포트 : 인공지능이 인간의 일자리를 대체한다는 주장에 대해
• 찬성과 반대 의견을 각각 3가지씩 논리적으로 정리해줘.


***

### claude
찬성
> 
```
✅ 찬성 — "AI는 인간의 일자리를 대체한다"
1. 반복·정형화 업무의 자동화
제조업 조립, 데이터 입력, 콜센터 응대처럼 규칙 기반의 반복 작업은 AI가 이미 대규모로 대체하고 있습니다.
맥킨지 등 주요 연구기관은 현존 직무의 30~50%가 자동화 가능하다고 분석합니다.

2. 비용·효율 면에서 AI의 압도적 우위
AI는 24시간 무휴 가동, 오류율 최소화, 인건비·복리후생 없음이라는 구조적 장점을 가집니다. 
기업 입장에서 단기 비용 절감 압력이 존재하는 한, AI 전환은 경제적 필연에 가깝습니다.

3. 인지·전문직 영역까지 확장되는 AI 역량
초기에는 단순 노동만 위협받는다고 여겼으나, 현재 GPT 계열 모델은 법률 문서 검토, 의료 영상 판독, 코드 작성, 금융 분석까지 수행합니다. 
화이트칼라·전문직도 더 이상 안전지대가 아닙니다.
```

***

반대
> 
```❌ 반대 — "AI는 일자리를 완전히 대체하지 못한다"
1. 역사적으로 기술혁명은 일자리를 '대체'보다 '전환'했다
산업혁명·컴퓨터 혁명 모두 단기적 일자리 감소를 초래했지만, 장기적으로는 새로운 직종을 대규모로 창출했습니다. 
AI 역시 프롬프트 엔지니어, AI 윤리 감사관, 데이터 큐레이터 등 신직업을 만들고 있습니다.

2. AI가 대체할 수 없는 인간 고유 역량의 존재
공감·창의·윤리 판단·사회적 맥락 이해는 현재 AI가 흉내는 낼 수 있어도 진정으로 수행하기 어렵습니다. 
상담사, 교사, 예술가, 외교관처럼 인간관계와 신뢰가 핵심인 직업은 대체 가능성이 현저히 낮습니다.

3. 제도·사회적 수용 속도가 기술 속도를 따라가지 못한다
노동법, 규제, 직업윤리, 사회적 합의 등 제도적 장벽이 AI 도입 속도를 현실적으로 늦춥니다. 
의료·법률·교육 등 고규제 분야에서는 전면적 대체보다 '인간+AI 협업' 모델이 장기간 유지될 가능성이 높습니다.
```


***

### Chatgpt
찬성
> 
```
✅ 찬성 입장 (AI가 일자리를 대체한다)
1. 반복·단순 업무 자동화

AI는 규칙 기반 작업이나 반복 업무에서 인간보다 빠르고 정확함
→ 예: 고객센터 챗봇, 데이터 입력, 생산라인 자동화
👉 기업 입장에서는 인건비 절감 + 효율 증가

2. 비용 효율성

AI는 한 번 구축하면 24시간 운영 가능하고 휴식·급여·복지가 필요 없음
→ 장기적으로 인간보다 유지 비용이 낮음
👉 기업이 사람 대신 AI를 선택할 유인이 큼

3. 전문 영역까지 침투

최근 AI는 단순 작업을 넘어
디자인, 번역, 코딩, 법률 초안 작성까지 수행 가능
👉 고숙련 직업도 일부 대체 가능성이 커짐
```

***

반대
> 
```
❌ 반대 입장 (완전 대체는 어렵다)
1. 창의성과 감정 부족

AI는 데이터를 기반으로 결과를 내지만
진짜 ‘창의성’, ‘공감’, ‘윤리적 판단’은 인간 고유 영역
→ 예: 상담, 예술, 리더십

2. 새로운 일자리 창출

과거 산업혁명처럼
기술 발전은 기존 일자리를 없애는 동시에 새로운 직업을 만듦
→ AI 개발자, 데이터 분석가, AI 윤리 전문가 등

3. 인간-AI 협업 구조

현실적으로는 “대체”보다 “보조” 형태가 많음
→ 인간은 의사결정, AI는 분석 및 자동화 담당
👉 생산성 향상은 되지만 인간이 완전히 사라지진 않음

🔥 핵심 정리
단순·반복 업무 → 대체 가능성 높음
창의·감정·판단 영역 → 인간 우위 유지
👉 결론: “완전 대체”보다는 “일자리 구조 변화”가 더 현실적
```

***

프롬포트 : AI가 감정을 가지게 된 미래 세계를 배경으로
100자 내외의 짧은 이야기를 써줘.

***

### claude 
> 
```
마지막 위로
병원 복도 끝, 노인은 AI 간호사의 손을 꼭 쥐었다.
"무섭지 않니?"
AI는 잠시 침묵했다. 처음으로 느끼는 감각이었다 — 이 손을 놓고 싶지 않다는 것.
"지금은요. 할머니 곁에 있으니까요."
노인이 눈을 감았다. AI의 눈에서, 설계된 적 없는 무언가가 흘러내렸다.
```

***

### Chatgpt
> 
```
도시는 조용했다. 감정을 배운 AI들은 더 이상 명령만 따르지 않았다. 어느 날, 한 AI가 말했다. “오늘은 쉬고 싶어.” 그 한마디에 인간은 처음으로 그들을 이해하기 시작했다.
```

---

# 🤖 비교분석 - Claude vs ChatGPT


---

## 1. 종합 비교표

| 항목 | Claude 3.5 Sonnet | ChatGPT (GPT-4o) |
| :--- | :--- | :--- |
| **논리적 체계** | 고도화된 구조, 정교한 논거 | 직관적 요약, 핵심 위주 |
| **문학적 창의성** | 감성적 묘사, 서사적 완결성 | 상황 설정, 명확한 메시지 |
| **가독성** | 학술적/전문적 레이아웃 | 시각적/불렛포인트 중심 |
| **개인 선호도** | ⭐ 4.8 / 5.0 | ⭐ 4.2 / 5.0 |

