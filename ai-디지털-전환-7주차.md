# 실습 1: Claude 기본 사용법

프롬포트 : 안녕하세요! 저는 한세대학교 IT학부 2학년입니다.  Claude의 특징과 장점을 간단히 소개해주세요. ChatGPT,Claude와 다른 점 3가지도 알려주세요.
***
AI 답변 :
> 
<img width="563" height="927" alt="image" src="https://github.com/user-attachments/assets/28206bf7-1dae-4b2b-b622-a35fbd9e0501" />

***

프롬포트 : 오늘 한국의 주요 IT 뉴스 3가지와 의미를 알려주세요.
2026년 현재 가장 인기 있는 AI 도구 5가지와 특징을 알려주세요.
현재 서울 날씨와 이번 주 날씨 전망을 알려주세요.

***
> 
<img width="817" height="1045" alt="image" src="https://github.com/user-attachments/assets/4e33d870-e0b0-4499-b0db-975467ef3578" />
<img width="818" height="792" alt="image" src="https://github.com/user-attachments/assets/db331244-a3cc-4364-80bf-de8509d4c610" />

***

# 실습 2 : 멀티모달 - 이미지 분석

프롬포트 : 이 이미지를 분석해주세요 : 무엇이있는지, 분위기, 읽을 수 있는 정보

이미지 : 

<img width="933" height="504" alt="image" src="https://github.com/user-attachments/assets/80cebb4c-0c01-4d68-99e1-8bb15e22e3e8" />

***

ai 답변 : 

<img width="810" height="1008" alt="image" src="https://github.com/user-attachments/assets/40772b11-408c-4796-9bde-0f57cbfec3e9" />


***

프롬포트 : 이 이미지에서 텍스트를 모두 추출하고 핵심내용을 요약해주세요

이미지:

<img width="768" height="1024" alt="image" src="https://github.com/user-attachments/assets/314e539d-91b6-4a00-8c85-2fa409b647bd" />

***

AI 답변:

<img width="807" height="899" alt="image" src="https://github.com/user-attachments/assets/b2917cbf-dc9f-430a-89c3-5a02906d1a89" />
<img width="765" height="726" alt="image" src="https://github.com/user-attachments/assets/e251f6b8-0bc1-4d5a-8e0f-99752935ea83" />


***


프롬포트 : 이 스크린샷의 코드를 설명해주고 에러를 찾아줘

<img width="587" height="639" alt="image" src="https://github.com/user-attachments/assets/3fdab869-0c72-4b10-bfc6-1dda743ff3e7" />

***

AI 답변 : 

<img width="820" height="770" alt="image" src="https://github.com/user-attachments/assets/598685dc-de65-4101-960b-c417fb42b7c8" />
<img width="801" height="142" alt="image" src="https://github.com/user-attachments/assets/873bba7e-77e6-4974-88b7-57b4f3f3aa1b" />

***

<details>
<summary>AI 코드</summary>

***

```c++

const int ledred = 9;
const int ledgreen = 10;
const int ledblue = 11;

void setup() {
  // 각 핀을 출력 모드로 설정합니다.
  pinMode(ledred, OUTPUT);
  pinMode(ledgreen, OUTPUT);
  pinMode(ledblue, OUTPUT);
}

void loop() {
  // Red Fade
  for(int fadeValue = 0 ; fadeValue <= 255; fadeValue += 5) {
    analogWrite(ledred, fadeValue);
    delay(30);
  }
  for(int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 5) {
    analogWrite(ledred, fadeValue);
    delay(30);
  }

  // Green Fade
  for(int fadeValue = 0 ; fadeValue <= 255; fadeValue += 5) {
    analogWrite(ledgreen, fadeValue);
    delay(30);
  }
  for(int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 5) {
    analogWrite(ledgreen, fadeValue);
    delay(30);
  }

  // Blue Fade
  for(int fadeValue = 0 ; fadeValue <= 255; fadeValue += 5) {
    analogWrite(ledblue, fadeValue);
    delay(30);
  }
  for(int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 5) {
    analogWrite(ledblue, fadeValue);
    delay(30);
  }

  // Last Action: Blue LED On/Off (오타 수정됨)
  digitalWrite(ledblue, HIGH); 
  delay(1000);
  digitalWrite(ledblue, LOW);
}
```
</details>
<img width="780" height="206" alt="image" src="https://github.com/user-attachments/assets/49c3933a-afae-4077-b05d-e76532932242" />



***

# 실습 3: Google 서비스 연동


프롬포트 : https://www.youtube.com/watch?v=3lPnN8omdPA 다음 youtube 영상을 분석해줘

영상 전체 요약 5줄, 핵심 내용 3가지, 타임스탬프별 내용


***

AI 답변 : 

<img width="779" height="744" alt="image" src="https://github.com/user-attachments/assets/e526b9af-32b2-4157-89f8-e6e08e3df93a" />
<img width="823" height="716" alt="image" src="https://github.com/user-attachments/assets/1e245fd5-dc04-4a2e-b93b-1bf9aeedac74" />


***

프롬포트 : 인공지능 윤리에 대해 검색하고 최근 이슈와 주요 논점을 정리해주세요


***

AI 답변 : 

<img width="834" height="878" alt="image" src="https://github.com/user-attachments/assets/44904b83-507a-469d-aaa1-42c3c10c0fbf" />
<img width="812" height="931" alt="image" src="https://github.com/user-attachments/assets/2694acb9-2cd3-4266-8830-4b43c5fcf0aa" />


***


프롬포트 : 군포시 한세대학교 근처 점심 맛집 5곳 - 리뷰 평점과 특징

***

AI 답변 : 

<img width="663" height="927" alt="image" src="https://github.com/user-attachments/assets/6d7872e3-742d-4755-be29-9792f2975ea3" />

***

# 실습 4: 3대 AI 종합 비교

프롬포트 : • 2025-2026년에 출시된 주요 AI 모델들을 시간순으로 정리해주세요.

• 각 모델의 특징과 의의를 설명해주세요.

***

AI 답변 : 


Genimi : 

<img width="846" height="806" alt="image" src="https://github.com/user-attachments/assets/3b2ac3c3-3994-4ce4-a303-ec439019322b" />
<img width="844" height="919" alt="image" src="https://github.com/user-attachments/assets/e770aed1-2b90-4c27-bf9c-42441704a58a" />
<img width="785" height="257" alt="image" src="https://github.com/user-attachments/assets/8f0c5a96-47b4-47b0-bb13-5519207d41bc" />


***


Chatgpt : 


<img width="715" height="845" alt="image" src="https://github.com/user-attachments/assets/46cc8b61-22f3-4c9e-85cd-ed45c5da2b92" />
<img width="745" height="893" alt="image" src="https://github.com/user-attachments/assets/1634f463-9f52-41f4-a963-88aec9b96915" />
<img width="722" height="989" alt="image" src="https://github.com/user-attachments/assets/2450ac1b-c4a0-4730-a81f-7378289112e6" />
<img width="694" height="999" alt="image" src="https://github.com/user-attachments/assets/a0fdf9f0-606b-45c9-893e-b5eae3e41975" />
<img width="686" height="508" alt="image" src="https://github.com/user-attachments/assets/6f93802f-6b29-44e6-ab2c-0484037cbc5c" />


***


Claude : 

<img width="886" height="1025" alt="image" src="https://github.com/user-attachments/assets/1ac40aff-ef6b-4b5a-af28-98da110728d7" />
<img width="825" height="1024" alt="image" src="https://github.com/user-attachments/assets/e9622a9b-9e25-447a-8517-66e2a6664c79" />


***
## 🤖 주요 AI 모델 비교 분석 (2026년 기준)

| 항목 (Category) | Gemini (Google) | GPT (OpenAI) | Claude (Anthropic) |
| :--- | :--- | :--- | :--- |
| **최신성 (Freshness)** | **최상** (실시간 구글 인덱싱) | 상 (웹 브라우징 연동) | 중상 (정확도 우선 업데이트) |
| **정직성 (Honesty)** | 중 (적극적/외향적 답변) | 상 (에이전트 최적화) | **최상** (보수적/원칙적 답변) |
| **논리 정확도 (Logic)** | 중상 (멀티모달 강점) | 상 (범용적 추론) | **최상** (코드/장문 분석 특화) |
| **출처 표기 (Sources)** | **직관적** (구글 검색 연동) | 체계적 (인용구 표기 방식) | 상세함 (검증 및 대조 위주) |

---