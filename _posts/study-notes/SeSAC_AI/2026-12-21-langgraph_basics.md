---
title: "LangGraph 기초"
date: 2026-12-21
categories: [SeSAC_AI]
tags: [LangGraph]
excerpt: "LangGraph의 기본 구조, 구조화된 출력, Agent 기본 패턴 정리"
publish: True
---

<span style="color:#857c74; font-size:0.85em">📍 SeSAC AI Academy 한기영 강사님 강의</span>

> ## Summary
>
> - [LangGraph](#1-langgraph)
> - [구조화된 출력](#2-구조화된-출력)
> - [Agent 기본 패턴](#3-agent-기본-패턴)

## 1. LangGraph

### 1.1 기본 구조

- **Node**
   - 그래프에서 특정 기능을 수행하는 단위.
   - 파이썬 함수로 구현됨.

- **Edge**
   - 노드 간 연결, 작업의 흐름을 정의

- **Conditional Edge**
   - 조건에 따라 노드 간 분기 처리
   - cf. Router: state를 읽고 다음 노드의 이름을 반환하는 함수.
      - e.g., classify가 끝나면 router에 들어가서 다음 노드 이름을 받는다.

        ```python
        graph.add_conditional_edges("classify", route, ["search", "answer"])
        ```

- **State**
   - 모든 노드가 함께 읽고 업데이트하는, 그래프의 현재 상태를 담은 객체 (shared data structure)
      - e.g., `MessagesState`

### 1.2 실행 순서

1. **준비**: State 정의, LLM 초기화

2. **노드 정의**
   1. **꺼내기**: state에서 필요한 정보 가져오기
      - e.g., 사용자의 요청, 이전 LLM 피드백, 이전 AI 답변
   2. **메시지 구성**: `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`
   3. **LLM 호출**: `llm.invoke(messages)`
   4. **State 업데이트**: 바꿀 키만 `return`

3. **그래프 구성**
   1. **초기화**: `builder = StateGraph(State)`
   2. **노드, 엣지 추가**: `add_node()`, `add_edge()`
   3. **컴파일**: `graph = builder.compile()`

4. **그래프 실행**: `graph.invoke({"messages": [...]})`

## 2. 구조화된 출력

- **시스템 메세지** (e.g., "딕셔너리로 출력해") + `ast.literal_eval()`
- **Pydantic** `with_structured_output()`: 정해둔 형식의 객체로 받기
   - `Literal`: 값을 정해진 보기 중 하나로 제한

```python
from typing import Literal
from pydantic import BaseModel, Field

# 받고 싶은 형식
class Inquiry(BaseModel):
    # 셋 중 하나만 가능
    category: Literal["환불", "분실물", "기타"]

    # description은 LLM에게 주는 설명
    reason: str = Field(description="분류한 이유")

structured_llm = llm.with_structured_output(Inquiry)
result = structured_llm.invoke("지갑을 잃어버렸어요.")

result.category    # "분실물"
```

## 3. Agent 기본 패턴

- **순차 흐름**
- **라우팅 (Routing)**
- **반복 (Loop)**: 조건을 만족할 때까지 이전 노드로 돌아가 반복.
   - 무한 반복 방지 (`loop_count`)

## 헷갈렸던 부분

### 1. LLM 출력

- `llm.invoke()`의 결과는 `AIMessage`이고, 글자는 `.content`에 문자열로 들어 있다.

**한눈에 비교**

| 필요한 출력 | 방법 | 돌아오는 것 | 꺼내기 |
|---|---|---|---|
| 문장 | 그대로 사용 | 문자열 | `result.content` |
| 단어 하나 | `.strip()` | 문자열 | `result.content.strip()` |
| 값 여러 개 | `ast.literal_eval()` | 딕셔너리 | `data["months"]` |
| 값 여러 개 (형식 보장) | `with_structured_output()` | Pydantic 객체 | `result.months` |

### 2. 메시지 꺼내기: `[0]` vs `[-1]`

- `state["messages"]`는 메시지가 순서대로 쌓이는 리스트.
- 노드가 `{"messages": result}`를 반환하면 맨 뒤에 추가된다.

```python
[HumanMessage("승진할 수 있나요?"),   # [0]  처음 질문
 AIMessage("제28조에 따르면...")]      # [-1] 가장 최근 메시지
```

| 상황 | 필요한 것 | 꺼내기 |
|---|---|---|
| 질문 분류, 답변 작성 | 처음 질문 | `state["messages"][0].content` |
| 답변 검토 | 방금 나온 답변 | `state["messages"][-1].content` |
| 여러 번 대화하는 챗봇 | 방금 들어온 질문 | `state["messages"][-1].content` |

- 메시지가 하나뿐이면 `[0]`과 `[-1]`은 같다.
- `.content`까지 써야 글자가 나온다.
   - `state["messages"]`는 리스트 전체, `state["messages"][0]`은 메시지 객체다.

> **주의**: 반복(Loop)에서 다시 답변할 때 질문을 `[-1]`로 꺼내면, 질문이 아니라 이전 AI 답변이 나온다.

[실습 노트북 보기 (.ipynb)](https://github.com/chae-youn/chae-youn.github.io/blob/main/assets/study-notes/SeSAC_AI/2026-12-21_langgraph_basics.ipynb)
