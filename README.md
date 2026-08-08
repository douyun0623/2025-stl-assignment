# STL Player Data Analyzer | 250만 객체 정렬·탐색

2,500,000개의 `Player` 객체를 한 번만 적재하고, C++ STL 컨테이너와 알고리즘으로 통계·중복 탐색·다중 기준 검색을 수행한 개인 과제입니다.

| 항목 | 내용 |
| --- | --- |
| 개발자 | 김도윤 |
| 구분 | 2025년 1학기 STL 개인 과제 |
| 기술 | C++, STL, Visual Studio 2022, MSVC v143 |
| 구성 | `Release x64`, `/std:c++latest` |

원본 요구사항은 [과제 PDF](<2025 STL 과제.pdf>)에서 확인할 수 있습니다.

## 핵심 구현

| 단계 | 구현 |
| --- | --- |
| 데이터 적재 | `std::array<Player, 2'500'000>`에 수업 제공 바이너리를 읽는 실험 |
| 통계 계산 | `max_element`와 `accumulate`로 최고 점수와 평균 계산 |
| 중복 ID 탐색 | `unordered_map<size_t, vector<const Player*>>`로 ID별 그룹 구성 |
| 문자 데이터 처리 | 각 버퍼를 정렬하고 `count`로 조건을 만족하는 객체 집계 |
| 반복 검색 | ID·이름·점수 기준 포인터 인덱스를 정렬한 뒤 `lower_bound`·`upper_bound` 사용 |

## 설계 포인트

`Player`는 동적 문자 버퍼를 소유하므로 객체 본체를 정렬 기준마다 복제하지 않았습니다. 원본 배열은 한 번만 유지하고 세 개의 포인터 배열을 ID·이름·점수 기준으로 각각 정렬해, 추가 객체 복사 없이 여러 검색 순서를 유지합니다.

~~~text
players ── 실제 Player 객체
   ├── sortedById    ── ID 기준 포인터 인덱스
   ├── sortedByName  ── 이름 기준 포인터 인덱스
   └── sortedByScore ── 점수 기준 포인터 인덱스
~~~

전처리 정렬은 `O(N log N)`, 각 질의는 일치 객체 수를 `k`라고 할 때 `O(log N + k)`입니다.

## 빌드 및 실행

Developer PowerShell for VS 2022에서 다음과 같이 빌드합니다.

~~~powershell
msbuild ".\2025 STL 과제\2025 STL 과제.sln" /t:Rebuild /p:Configuration=Release /p:Platform=x64
~~~

실행에는 수업에서 제공한 대용량 바이너리 입력 파일이 필요합니다. 저장소에는 입력 파일이 포함되어 있지 않으므로, `player_data.bin`이라는 이름으로 프로젝트 작업 디렉터리에 별도로 배치해야 합니다.

## 빌드 확인

Visual Studio 2022/MSVC v143에서 `Release | x64` 재빌드를 확인했습니다. 현재 저장소만으로 실행하면 입력 파일이 없어 오류 메시지와 함께 종료되며, 전체 데이터 실행 결과는 [비식별화한 제출 보고서](<2025 STL 과제/stl 과제 문서.docx>)에 남아 있습니다.

## 참고

바이너리 로드는 `std::string`과 `unique_ptr`를 포함한 객체 메모리를 직접 덮어쓰는 비이식적 과제 코드입니다. Undefined behavior가 발생할 수 있으므로 일반 직렬화나 다른 프로그램에서 재사용하면 안 됩니다.

약 27MB의 생성 결과 텍스트가 저장소에 포함되어 있어, 추후에는 요약 결과나 작은 샘플로 교체하는 편이 적절합니다.

