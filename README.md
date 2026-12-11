VERIDATA

상품 데이터 검수 및 운영 프로세스 자동화 프로젝트

AI-Assisted Product Data Validation & Reporting

⸻

1. Project Overview

본 프로젝트는 상품 운영 과정에서 발생할 수 있는 데이터 누락, 중복 등록, 가격 및 재고 오류 등을 자동으로 검출하기 위해 제작한 개인 실습 프로젝트입니다.

Python과 Pandas를 활용하여 상품 데이터 검수 과정을 구현하고, SQLite 및 SQL을 활용한 데이터 저장·조회 실습과 검수 결과 Excel 보고서 자동 생성을 진행했습니다.

※ 본 프로젝트는 가상 상품 데이터를 활용한 개인 포트폴리오이며, 실제 쿠팡 내부 시스템 및 운영 데이터와는 무관합니다.

2. Project Objectives

* 상품 필수 정보 누락 검출
* 중복 상품코드 확인
* 가격 및 재고 데이터 오류 검출
* 오류 유형별 발생 건수 집계
* SQLite 및 SQL을 활용한 데이터 저장 및 조회
* Excel 검수 보고서 자동 생성

3. Tech Stack

Technology	Purpose
Python	데이터 검수 로직 구현
Pandas	데이터 처리 및 분석
SQLite	데이터베이스 저장
SQL	데이터 조회 및 중복 검사
Google Colab	개발 및 실행 환경
Excel	검수 결과 보고서

4. Main Features

4-1. Product Data Validation

* 상품명 누락 검사
* 카테고리 누락 검사
* 상품코드 중복 검사
* 가격 오류 검사
* 재고 오류 검사

4-2. Database Management

* SQLite 데이터베이스 생성
* 상품 데이터 저장
* SQL 조건 검색
* 중복 상품코드 조회

4-3. Error Analysis

* 오류 상세 내역 출력
* 오류 유형별 발생 건수 집계
* 통합 검수 결과 확인

4-4. Excel Report Automation

Excel 파일에 다음 3개 시트를 생성합니다.

1. 전체상품
2. 오류상세
3. 오류집계

5. Test Results

가상 상품 데이터 5건을 대상으로 테스트를 진행했습니다.

의도적으로 오류 데이터를 추가하여 검수 기능의 정상 작동 여부를 확인했습니다.

Error Type	Detected Count
재고 오류	1
카테고리 누락	1
상품코드 중복	2
상품명 누락	1
가격 오류	1
Total	6

※ 중복 상품코드는 중복된 각 상품 레코드를 오류 건수에 포함했습니다. 따라서 오류 건수 6건은 고유 상품 수가 아닌 오류가 발생한 레코드 기준입니다.

6. Project Structure

VERIDATA/

├── README.md

├── VERIDATA_Automation.ipynb

└── VERIDATA_통합상품검수보고서.xlsx

7. Future Improvements

* Excel 및 CSV 파일 업로드 기능
* 상품 검수 규칙 확장
* 검수 이력 관리 기능
* 데이터 시각화 대시보드
* AI 기반 상품 데이터 이상 탐지 기능 검토

※ 위 항목은 향후 개발 예정 기능이며 현재 구현된 기능과 구분합니다.

8. Project Scope

본 프로젝트는 Python, Pandas, SQLite 및 SQL을 학습하고 상품 데이터 검수 업무의 자동화 가능성을 확인하기 위해 제작한 개인 실습 프로젝트입니다.

개발 과정에서 ChatGPT를 활용해 Python 및 SQL 코드 초안을 생성했으며, Google Colab에 코드를 적용하고 실행 결과를 확인했습니다. 작성된 노트북과 검수 결과 보고서는 GitHub에 업로드했습니다.

본 프로젝트는 가상 데이터를 이용한 프로토타입으로, 실제 서비스 환경에 배포된 시스템이 아니며 기업 내부 시스템과 연동되어 있지 않습니다.
